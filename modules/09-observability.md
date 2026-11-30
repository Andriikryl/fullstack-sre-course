# Модуль 9. Observability: логи, метрики, трейсы

**Цель:** по внешним сигналам отвечать на вопрос «что сломалось, где и почему» без доступа на сервер.

## Теория
- **Три столпа + события:** логи (что случилось), метрики (сколько/как быстро, дёшево и агрегируемо), трейсы (путь запроса через сервисы).
- **Структурные логи (JSON)** с `requestId`; уровни; никаких секретов и ПДн.
- **Метрики:** Counter (только растёт), Gauge (текущее), Histogram (распределение → перцентили). **Средняя задержка врёт — смотрите p95/p99.**
- **Методы:** RED для сервисов (Rate, Errors, Duration), USE для ресурсов (Utilization, Saturation, Errors), «4 золотых сигнала» (latency, traffic, errors, saturation).
- **Кардинальность:** label = `route` (шаблон `/api/tasks/:id`), **не** фактический URL и не userId — иначе взрыв памяти Prometheus.
- **Трейсинг:** OpenTelemetry; контекст пробрасывается заголовком `traceparent`.
- **Дашборд отвечает на вопрос**, а не показывает всё подряд.

## Практика
Эталон: метрики в [`api/src/app.ts`](https://github.com/Andriikryl/taskboard-reference/blob/main/api/src/app.ts), конфиги в [`ops`](https://github.com/Andriikryl/taskboard-reference/blob/main/ops).
1. Поднимите стек: `docker compose up --build -d`. Prometheus: :9090, Grafana: :3001.
2. Откройте готовый дашборд «Taskboard: сервис и SLO» в Grafana и посмотрите, какие вопросы он закрывает. Изучите `/metrics`. Найдите `http_request_duration_seconds_bucket` и `tasks_created_total`.
3. Напишите PromQL (проверьте в Prometheus):
   - RPS: `sum(rate(http_request_duration_seconds_count[1m]))`
   - доля ошибок: `sum(rate(...{status=~"5.."}[5m])) / sum(rate(...[5m]))`
   - p95: `histogram_quantile(0.95, sum by (le,route) (rate(http_request_duration_seconds_bucket[5m])))`
4. Соберите **свой** дашборд в Grafana: RPS, error ratio, p50/p95/p99, saturation (event loop lag, CPU). Экспортируйте JSON в `ops/grafana/dashboards/` и подключите через provisioning (`dashboards.yml`). Сначала сделайте сами, потом сравните с эталоном «Taskboard: сервис и SLO» — какие панели вы не предусмотрели?
5. Переведите логи на JSON (Fastify/pino уже делает) и добавьте `requestId` в ответ клиенту. Найдите запрос по id.
6. Добавьте OpenTelemetry auto-instrumentation и посмотрите трейс в Jaeger (`jaegertracing/all-in-one`).
7. Добавьте клиентскую телеметрию (Web Vitals, JS-ошибки) и сопоставьте с серверной по `requestId`.
8. Сломайте API (`FAULT_LATENCY_MS=700`) — докажите по дашборду, **что** сломалось, не глядя в код.

## Готово, когда
- [ ] Дашборд за 30 секунд отвечает: «здоров ли сервис сейчас?»
- [ ] Из жалобы пользователя («не сохранилось в 14:32») находите запрос в логах по `requestId`.
- [ ] Нет метрик с неограниченной кардинальностью.
- [ ] Вы можете объяснить, почему p95 важнее среднего.
