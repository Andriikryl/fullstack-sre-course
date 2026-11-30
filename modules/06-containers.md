# Модуль 6. Контейнеры и окружения

**Цель:** одинаково запускать систему локально, в CI и в проде.

## Теория
- **Образ vs контейнер.** Образ — неизменяемый артефакт; контейнер — его запущенный экземпляр.
- **Multi-stage сборка:** зависимости/сборка отдельно, в финальном образе только нужное. Порядок слоёв = кэш: сначала `package*.json`, потом исходники.
- **Безопасность образа:** не root (`USER node`), минимальная база (alpine), `npm ci --omit=dev`, `.dockerignore`.
- **12-factor:** конфиг в env, логи в stdout, процессы stateless, зависимости явные.
- **Healthcheck и порядок старта:** `depends_on: condition: service_healthy`.
- **Тома** — для данных БД; контейнер приложения должен быть одноразовым.
- **Теги:** неизменяемый тег по SHA коммита, а не `latest`.

## Практика
Эталон: [`api/Dockerfile`](https://github.com/Andriikryl/taskboard-reference/blob/main/api/Dockerfile), [`web/Dockerfile`](https://github.com/Andriikryl/taskboard-reference/blob/main/web/Dockerfile), [`docker-compose.yml`](https://github.com/Andriikryl/taskboard-reference/blob/main/docker-compose.yml).
1. Напишите Dockerfile для API и web (nginx со статикой и прокси `/api`).
2. Соберите, сравните размеры: `docker images`. Уменьшите образ API и объясните как.
3. Поднимите всю систему: `docker compose up --build`. Откройте http://localhost:8080.
4. Убедитесь: данные переживают `docker compose restart api` и пропадают после `down -v`.
5. Остановите БД (`docker compose stop db`): `/readyz` → 503, `/healthz` → 200. Верните БД: API восстанавливается без перезапуска?
6. Проверьте корректный shutdown: `docker compose stop api` занимает секунды, а не 10 с таймаута (иначе SIGTERM не обрабатывается).

## Готово, когда
- [ ] Одна команда поднимает весь стек с нуля.
- [ ] Образ API не запускается от root: `docker compose exec api id`.
- [ ] Изменение исходника не инвалидирует слой установки зависимостей.
- [ ] Prometheus (http://localhost:9090/targets) видит API как `UP`.

## Частые ошибки
`latest` в проде; секреты в образе (`ENV PASSWORD=`); `COPY . .` до `npm ci`; приложение как PID 1 без обработки сигналов.
