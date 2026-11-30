# Фулстек для фронтендера: от продукта до SRE

Практический курс на ~12 недель. Вы ведёте одно приложение (**Taskboard**) от продуктовой гипотезы до продакшена с SLO, алертами и разбором инцидентов.

**Новичок в курсе? Начните с [START_HERE.md](START_HERE.md).** Прогресс отмечайте в [PROGRESS.md](PROGRESS.md), шаблоны документов — в [templates/](templates).

## Программа
0. [Как устроен курс](modules/00-intro.md)
1. [Продукт: проблема, гипотеза, PRD](modules/01-product.md)
2. [Дизайн системы и контракт API](modules/02-system-design.md)
3. [Backend: Node, Postgres, миграции](modules/03-backend.md)
4. [Интеграция фронтенда: сбои сети, оптимистичные апдейты](modules/04-frontend-integration.md)
5. [Тестирование](modules/05-testing.md)
6. [Контейнеры и окружения](modules/06-containers.md)
7. [CI/CD и безопасные релизы](modules/07-cicd.md)
8. [Облако, IaC, Kubernetes](modules/08-cloud-k8s.md)
9. [Observability](modules/09-observability.md)
10. [SRE: SLO, алерты, инциденты, постмортемы](modules/10-sre.md)
11. [Безопасность](modules/11-security.md)
12. [Capstone](modules/12-capstone.md)

## Репозитории
Курс разделён на два репозитория:

| Репозиторий | Назначение |
|---|---|
| **этот** (`fullstack-sre-course`) | Тексты курса: модули, задания, чек-листы |
| [`taskboard-reference`](https://github.com/Andriikryl/taskboard-reference) | Рабочая эталонная реализация (API, web, Docker, CI, k8s, алерты, runbook'и) |

Ваш собственный проект создавайте в третьем репозитории (`taskboard-<имя>`) и сверяйтесь с эталоном только после своей попытки.
Ссылки на эталон в модулях ведут на `Andriikryl/taskboard-reference`. Если делаете форк курса, замените логин в ссылках.

Команды из модулей (`docker compose`, `k6`, `npm test`) выполняются из корня репозитория проекта.
