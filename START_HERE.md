# Начните здесь

## 1. Проверьте окружение (15 минут)
```bash
node -v            # 22+
docker -v && docker compose version
git --version
gh --version       # GitHub CLI, по желанию
kubectl version --client   # понадобится в модуле 8
```
Для модуля 8 нужен локальный кластер: `brew install kind` (или включите Kubernetes в Docker Desktop).

## 2. Убедитесь, что эталон работает (20 минут)
Это ваша точка отсчёта: вы увидите, к чему идёте.
```bash
git clone https://github.com/Andriikryl/taskboard-reference.git
cd taskboard-reference
docker compose up --build -d
```
Откройте: приложение http://localhost:8080 · Grafana http://localhost:3001 · Prometheus http://localhost:9090.
Создайте пару задач, найдите их метрики в Grafana. Затем остановите стек: `docker compose down -v`.

## 3. Создайте свой репозиторий
```bash
mkdir taskboard-<имя> && cd taskboard-<имя> && git init -b main
mkdir docs && cp <путь-к-курсу>/templates/learning-log.md LEARNING_LOG.md
cp <путь-к-курсу>/PROGRESS.md PROGRESS.md
```
**Свой проект пишите сами.** Эталон открывайте только после своей попытки: в нём нет учебной ценности как в готовом решении, она появляется, когда вы сравниваете.

## 4. Идите по модулям
[modules/00-intro.md](modules/00-intro.md) → [modules/01-product.md](modules/01-product.md) → …
Шаблоны документов лежат в [templates/](templates).

## Если застряли
1. Прочитайте сообщение об ошибке целиком и воспроизведите минимальным примером.
2. Запишите в `LEARNING_LOG.md`, что ожидали и что получили.
3. Сверьтесь с эталоном: сначала с тестами и конфигами, потом с кодом.
4. Только после этого спрашивайте. Вопрос с логом и шагами воспроизведения получает ответ за минуты.

## Нормальные затраты времени
6–8 часов в неделю. Модули 8 и 10 самые объёмные: заложите на них по 1,5 недели, если опыта с k8s и мониторингом нет.
