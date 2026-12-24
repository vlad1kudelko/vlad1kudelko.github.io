---
title: "Мониторинг ML-пайплайна: Kafka Consumer Lag и аномалии предсказаний"
description: "Kafka Consumer Lag через kafka-exporter, гистограмма уверенности модели и доля предсказанных классов в Prometheus, плюс правила алертов с for и минимальным объёмом выборки."
heroImage: "../../../../assets/imgs/2026/12/24-ml-pipeline-observability-kafka-lag.jpg"
pubDate: "2026-12-24"
---

# HTTP 200 от ML-сервиса ничего не говорит о качестве предсказаний

Контейнеры запущены, CPU и память в норме, `/predict` отвечает `200 OK`, а модель уже месяц выдаёт Equipment на любой запрос. Инфраструктурные healthcheck такую поломку пропускают, и она вылезает наружу через жалобы пользователей при пустом журнале ошибок.

Стенд из пяти звеньев: генератор событий пишет JSON в Kafka, consumer перекладывает их в ClickHouse, FastAPI отдаёт предсказание `LogisticRegression` внутри `sklearn.pipeline.Pipeline` со `StandardScaler`, Prometheus собирает метрики, Alertmanager разводит уведомления.

## Consumer Lag: LEO минус Committed Offset

Kafka нумерует сообщения партиции последовательными offset. Log End Offset (LEO) — позиция сразу после последнего записанного сообщения, Committed Offset — позиция следующего сообщения, которое группа прочитает после перезапуска. Для партиции lag равен `LEO - Committed Offset`, для группы — сумма по её партициям.

Метрики отдаёт `danielqsj/kafka-exporter` на `:9308`. В Prometheus хватает `scrape_interval: 5s` и static target на `kafka-exporter:9308`, рядом target `api:8000`. Суммарный lag по группе и топику:

```promql
sum(kafka_consumergroup_lag) by (consumergroup, topic)
```

Проверка на стенде показала, зачем смотреть динамику. База до теста — 7 сообщений, порогом восстановления считали lag не выше 8 на трёх замерах подряд. Consumer остановили на 60 секунд: committed lag вырос с 2 до 113 к 56-й секунде. Через 6 секунд после старта контейнера lag прыгнул до 136, пока процесс поднимал соединение с брокером. На 12-й секунде — 17, на 17-й — 2, стабилизация подтвердилась на 28-й секунде со значением 4. При этом kafka-exporter в том прогоне показывал максимум 25 сообщений.

Порог алерта выбирают по обычному фону, скорости поступления событий, скорости обработки и допустимой задержке для бизнеса. Максимальный единичный пик для этого не годится.

## Скорость обработки offset

Одного графика lag мало: 5 000 сообщений критичны для одного потока и нормальны для другого. Метрика `kafka_consumergroup_current_offset` имеет тип gauge, поэтому `rate()` на ней даст мусор. Работает `deriv()` с защитой от сброса смещений:

```promql
sum(clamp_min(deriv(kafka_consumergroup_current_offset{consumergroup="orders_consumer_group", topic="orders_topic"}[1m]), 0)) by (consumergroup)
```

Точный счётчик обработанных событий надёжнее поднять в своём `consumer.py` с инкрементом после успешной вставки в ClickHouse.

## Аномалии предсказаний без разметки

Правильная метка появляется через часы или дни, иногда никогда. Accuracy и F1 в момент выдачи предсказания не посчитать, прокси-метрики доступны сразу.

`predictions_total` — счётчик с лейблом `category`, показывает частоту каждого класса. `prediction_confidence` — гистограмма максимальной вероятности из `predict_proba`. `predict_proba` вызывается при промахе кэша, метрики обновляются для каждого отданного ответа, включая попадания в кэш:

```python
PREDICTION_COUNTER = Counter('predictions_total', 'Total predictions made', ['category'])
PREDICTION_CONFIDENCE = Histogram(
    'prediction_confidence', 'Maximum predicted class probability',
    buckets=[0.1, 0.2, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 0.95, 0.99, 1.0]
)

probs = clf_local.predict_proba(X_pred)[0]
pred_idx = int(np.argmax(probs))
category = le_cat_local.inverse_transform([pred_idx])[0]
PREDICTION_COUNTER.labels(category=category).inc()
PREDICTION_CONFIDENCE.observe(float(probs[pred_idx]))
```

Доля классов в потоке — `sum(rate(predictions_total[5m])) by (category) / ignoring(category) group_left sum(rate(predictions_total[5m]))`, квантили уверенности — `histogram_quantile(0.50, sum(rate(prediction_confidence_bucket[5m])) by (le))`.

Рост доли одного класса — повод проверить входные данные, предобработку и бизнес-поток. Уверенные 0.99 бывают и у ошибочного предсказания. Перекос в `predictions_total` называют Prediction Drift, и он не доказывает ни дрейф входных признаков (Data Drift), ни смену зависимости между признаками и целью (Concept Drift), ни падение Accuracy: Concept Drift подтверждается только по истинным меткам. Training-Serving Skew — отдельная ошибка пайплайна при разном расчёте признаков на обучении и инференсе.

## Три сбоя, которые прошли через HTTP 200

**Модель застряла на одной категории.** `/predict` для разных `user_id` и `amount` почти всегда возвращал Equipment. При обучении числовые признаки масштабировались `StandardScaler`, а код инференса передавал значения в исходном масштабе: модель опиралась почти на один крупный признак. Плюс в экспериментальном наборе нашёлся агрегированный признак, раскрывавший целевую категорию, — Target Leakage, завышавший валидацию. Утечку убрали, `StandardScaler` и `LogisticRegression` объединили в один `Pipeline`.

**Гонка при фоновом переобучении.** В логах `Models retrained on 3584 samples`, затем `Prediction error: 'LogisticRegression' object has no attribute 'coef_'` и тут же `GET /predict/44 ... 200 OK`. Код сначала присваивал глобальной переменной новый `Pipeline`, потом вызывал `.fit()`, а обучение шло через `asyncio.to_thread`. Запрос попадал в окно между действиями. Исправление: обучение в локальной переменной `new_clf` и публикация после успешного `fit()`. Модель и энкодер публикуются кортежем с номером версии, версия входит в ключ кэша `pred_{model_version}_{user_id}_{amount}`, после публикации кэш очищается.

**Ошибка внутри тела ответа.** Маршрут может вернуть текст `error` со статусом 200, поэтому доля 5xx такой отказ не ловит. Для него живёт отдельный `prediction_errors_total`, растущий при исключении в инференсе.

## Перцентили latency

Среднее время ответа прячет медленные запросы. По `/predict` нужны p95 и p99:

```promql
histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket{endpoint=~"/predict.*"}[5m])) by (le))
```

RPS по эндпоинту: `sum(rate(http_requests_total[1m])) by (endpoint)`. В middleware `endpoint` пишется как шаблон `/predict/{user_id}`, иначе каждый идентификатор создаст свой временной ряд. Лейбла `status_code` в метрике нет, так что график показывает интенсивность без разбивки на 2xx, 4xx и 5xx.

Прогон Locust на 100 виртуальных пользователей дал 79,4 RPS: 1 166 запросов за 14,7 секунды, 0 % ошибок. Из них 46,7 RPS — `/predict` с попаданием в кэш (p50 = 4 мс, p95 = 140 мс), 16,5 RPS — промахи кэша, 16,1 RPS — `/health`.

## Правила алертов с for и минимальной выборкой

Правила лежат в `alert.rules.yml`, уведомления разводит Alertmanager. Порог на устойчивый рост очереди — 1 000 сообщений и выдержка пять минут (`for: 5m`, severity warning). Для стенда с фоном 7 сообщений значение условное, в продакшене его считают от скорости потока и допустимого ожидания.

Деградация задержки API — p95 выше 500 мс при интенсивности больше 1 RPS и выдержке три минуты; второе условие отсекает срабатывание на одиночный запрос в тихое время. Перекос классов — доля одного класса выше 85 % при минимум 30 предсказаниях за окно, выдержка три минуты, критический уровень:

```yaml
- alert: ModelPredictionClassSkew
  expr: |
    ( sum(rate(predictions_total[5m])) by (category)
      / ignoring(category) group_left
      sum(rate(predictions_total[5m])) ) > 0.85
    and on()
    ( sum(increase(predictions_total[5m])) > 30 )
  for: 3m
  labels:
    severity: critical
```

`on()` в операторе `and` нужен для сопоставления векторных выражений без общих лейблов. Статус INACTIVE подтверждает только отсутствие нарушений в штатном режиме: правило стоит прогнать тестовой нагрузкой и увидеть переход в firing.

## Порядок внедрения

Сначала RPS и p95/p99 у API с шаблоном маршрута и лейблом `status_code`. Затем `kafka-exporter`, Consumer Lag и счётчик обработанных сообщений в consumer. Потом `Pipeline` вокруг scaler и estimator плюс проверка схемы признаков. Далее `predictions_total` и `prediction_confidence` с учётом кэша. Правила Prometheus и provisioning Grafana лежат в репозитории рядом с кодом. Метрики ClickHouse и контейнеров — следующий ряд дашборда.
