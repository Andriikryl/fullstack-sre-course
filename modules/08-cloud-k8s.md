# Модуль 8. Облако, IaC и Kubernetes

**Цель:** развернуть сервис в кластере декларативно, с автоматическим восстановлением и масштабированием.

## Теория
- **IaC:** инфраструктура описана кодом (Terraform/OpenTofu, Pulumi), проходит ревью и CI. Ручные правки в консоли облака — долг.
- **Kubernetes в минимуме:** Pod → Deployment (желаемое состояние, rolling update) → Service (стабильный адрес) → Ingress (внешний вход). ConfigMap/Secret для конфигурации.
- **Пробы:** `readinessProbe` решает, слать ли трафик; `livenessProbe` — перезапускать ли. Перепутать — каскадные перезапуски.
- **Ресурсы:** `requests` (планирование) и `limits` (потолок). Нет requests → непредсказуемый шедулинг; память без limit → OOM-соседи.
- **Доступность:** ≥ 2 реплики, `maxUnavailable: 0`, PodDisruptionBudget, `preStop` + `terminationGracePeriodSeconds` для плавного завершения.
- **Автомасштабирование:** HPA по CPU/кастомной метрике; ограничение `max` = защита от «денежного» каскада.
- **Управляемая БД** (RDS/Cloud SQL) вместо своей в кластере: бэкапы, failover, патчи — не ваша забота.
- **Стоимость — тоже метрика надёжности.**

## Практика
Эталон: [`k8s/api.yaml`](https://github.com/Andriikryl/taskboard-reference/blob/main/k8s/api.yaml).
1. Поднимите локальный кластер: `kind create cluster`. Загрузите образ: `kind load docker-image api:local`.
2. Создайте секрет `api-secrets` с `DATABASE_URL`, поднимите Postgres (Helm-чарт или StatefulSet) и примените манифесты.
3. Эксперименты (запишите наблюдения):
   - `kubectl delete pod -l app=api` — трафик прерывается? Почему нет?
   - сломайте readiness (временно верните 503) — что делает кластер с подом?
   - `kubectl set image` на несуществующий тег — как rolling update защищает от простоя?
   - `kubectl rollout undo deployment/api`.
4. Нагрузите (`k6`, модуль 10) и наблюдайте работу HPA: `kubectl get hpa -w`.
5. Опишите в Terraform (или Pulumi) managed Postgres и bucket для бэкапов — достаточно `plan` без реального apply.
6. Настройте бэкап БД и **проверьте восстановление** в чистую базу. Бэкап без проверки восстановления — не бэкап.

## Готово, когда
- [ ] Удаление пода и rolling update не дают ни одной 5xx под умеренной нагрузкой.
- [ ] Вы можете объяснить разницу readiness/liveness на примере падения БД.
- [ ] Восстановление из бэкапа выполнено и измерено (это ваш реальный RTO).
- [ ] IaC проходит `terraform validate` / `plan`.

## Проверка без кластера
Схему манифестов можно проверить заранее, без кластера:
```bash
docker run --rm -v "$PWD/k8s:/k8s:ro" ghcr.io/yannh/kubeconform:latest -strict -summary /k8s
```
Эталонный манифест проходит эту проверку. **Но в реальный кластер он автором не применялся** — вы будете первым: прогоните шаги практики и поправьте образ (`ghcr.io/OWNER/REPO/api:TAG`). Всё найденное — отличный материал для `LEARNING_LOG.md` и PR в эталон.
