# DataPipeline Lifecycle Report

## 1) Система labels и annotations

В проекте применена единая схема метаданных:

- Общие labels: `app.kubernetes.io/name`, `app.kubernetes.io/instance`, `app.kubernetes.io/version`, `app.kubernetes.io/component`, `app.kubernetes.io/part-of`, `app.kubernetes.io/managed-by`.
- Дополнительные labels: `tier`, `data-sensitivity`, `backup-policy`.
- Namespace `datapipeline` размечен business labels (`environment=production`, `team=data-engineering`, `project=analytics`) и аннотациями ownership/назначения.
- Для Deployment добавлены аннотации сопровождения: `maintainer`, `documentation`, `runbook`.
- Для мониторинга метрик добавлены аннотации `prometheus.io/*`.

Это позволяет стабильно фильтровать ресурсы, отделять критичные данные и связывать эксплуатационную документацию с рабочими объектами.

## 2) Различия probe'ов: startup / readiness / liveness

- `startupProbe` защищает медленный старт приложения: пока не пройдена, `livenessProbe` и `readinessProbe` не учитываются.
- `readinessProbe` управляет включением Pod в Service endpoints (доступность для трафика).
- `livenessProbe` определяет, нужно ли перезапустить контейнер при зависании/деградации.

Практически:

- `slow-startup-app` успешно стартует благодаря `startupProbe` (готовность файла `/tmp/ready` через ~120s).
- `unhealthy-app` уходит в `CrashLoopBackOff`, так как `livenessProbe` постоянно падает.
- У `database` readiness отрабатывает позже старта процесса, что корректно задерживает прием трафика.

## 3) Сравнение Job-паттернов

- `data-import-job`: `completions=1`, `parallelism=1`, последовательная загрузка.
- `data-transform-job`: `completions=6`, `parallelism=3`, обработка в 2 волны; существенное сокращение wall-clock времени.
- `failed-job`: демонстрация `backoffLimit=3` и корректного fail состояния.
- `retry-job`: вероятностный успех/ошибка с `restartPolicy=Never` и ретраями на уровне Job.

## 4) CronJob расписания и concurrency

- `database-backup`: `0 2 * * *`, `Forbid`, история: success=3, failed=1.
- `data-cleanup`: `0 1 * * 0`, `Replace`.
- `health-report`: `*/15 * * * *`, `Allow`.
- `conditional-job`: `0 * * * *`, условный запуск обработки.

`Forbid` исключает конкурентные бэкапы, `Replace` полезен для maintenance-задач, `Allow` подходит для легких мониторинговых проверок.

## 5) Результаты health-check тестов и влияние на доступность

- `web-frontend`: быстрый выход в Ready, перезапусков нет.
- `api-server`: корректная последовательность startup/readiness/liveness на порту 8080.
- `database`: readiness подтверждает готовность к подключениям позже старта контейнера.
- `unhealthy-app`: постоянная недоступность и перезапуски, не попадает в endpoints.
- `slow-startup-app`: нет ложных перезапусков при длительной инициализации.

## 6) Startup и readiness по компонентам

Сводные данные вынесены в `monitoring/startup-times.csv`.

Ключевые наблюдения:

- `web-frontend`: startup ~2s, readiness ~7s.
- `api-server`: startup ~4s, readiness ~19s.
- `database`: startup ~12s, readiness ~27s.
- `slow-startup-app`: startup ~120s, readiness ~130s.

## 7) Рекомендации по оптимизации lifecycle

- Вынести чувствительные переменные (`POSTGRES_PASSWORD`) в `Secret`.
- Для критичных workload добавить `PodDisruptionBudget`.
- Для `database-backup` использовать PVC/S3, а не `emptyDir`.
- Для `lifecycle-monitor` оставлять минимальный RBAC (реализовано: `get/list/watch events` только в namespace).
- Для probe'ов добавить `timeoutSeconds` и `failureThreshold` под реальные SLA.

## 8) Troubleshooting guide

1. Pod не Ready:
   - Проверить `kubectl describe pod ...` и сообщения readiness probe.
   - Проверить соответствие Service selector и Pod labels.
2. CrashLoopBackOff:
   - Проверить `kubectl logs --previous`.
   - Смягчить `livenessProbe` (delay/threshold), если приложение стартует долго.
3. Job не завершается:
   - Проверить `backoffLimit`, `completions`, `parallelism`.
   - Анализировать события `kubectl describe job ...`.
4. CronJob пропускает запуск:
   - Проверить `schedule` (UTC), `suspend`, `concurrencyPolicy`.
5. Мониторинг событий не работает:
   - Проверить ServiceAccount/Role/RoleBinding и доступ к `events`.

