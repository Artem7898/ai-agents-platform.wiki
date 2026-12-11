# Эксплуатация и восстановление

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN)

Web, worker и миграционный процесс должны использовать согласованный release,
схемы и БД. Checkpoint обеспечивает восстановление состояния исполнения;
операция в стороннем API требует отдельной идемпотентности и сверки результата.
Готовность конкретной установки определяется эксплуатационной приёмкой.

## Состав установки

| Компонент | Назначение |
| --- | --- |
| ASGI web | Консоль, API, сохранение команд |
| `runworker` | Потребление outbox и выполнение графа |
| PostgreSQL | Runs, snapshots, checkpoints, события, outbox и ledgers |
| Redis в production | Общий cache для лимитов входа между процессами |
| LLM/search/helpdesk | Отдельные сервисы с собственными правами и SLA |
| Exporters/alerting | Настраиваются оператором; наличие метрик не отправляет уведомления |

Для production используйте `config.settings.prod`, случайный `SECRET_KEY` от
50 символов, PostgreSQL, явные `ALLOWED_HOSTS`, HTTPS origins и защищённые
credentials. TLS/proxy, MFA, приватная сеть, шифрование и backup policy проверяются
на целевом стенде. См. [Безопасность и данные](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data).

Готовый образ по умолчанию использует production-профиль и отказывается
запускаться с неполными или небезопасными обязательными настройками. Список
доверенных адресов для Uvicorn изначально пуст. Если ограничения по IP зависят
от адреса, который передаёт обратный прокси, задайте реальные адреса доверенных
прокси в `FORWARDED_ALLOW_IPS`. Прокси должен перезаписывать forwarded-заголовки
и закрывать прямой доступ к приложению. Локальный Compose явно выбирает
настройки разработки. [Production-настройки](https://github.com/Artem7898/ai-agents-platform/blob/main/README_RU.md#production)

## Поставка и обновление

1. Зафиксируйте Git SHA, `uv.lock`, image ID/digest и результаты CI. Web и worker
   получают один immutable image; зависимостям нельзя обновляться неявно.
2. Подтвердите backup и недавнее успешное восстановление. Закройте допуск новых
   команд; остановите прежние workers штатно. Не смешивайте старый worker с новым
   web: старый код не знает новых team/source-разрешений.
3. Проверьте настройки и один раз выполните миграции **миграционной** ролью.
   При установке из исходников сначала синхронизируйте зависимости, затем
   соберите статические файлы после миграции:

   ```bash
   export DJANGO_SETTINGS_MODULE=config.settings.prod
   uv sync --frozen --no-dev
   uv run --frozen python manage.py check --deploy
   uv run --frozen python manage.py migrate --noinput
   uv run --frozen python manage.py collectstatic --noinput
   ```

   Статические файлы и зависимости готовятся при сборке образа. В готовом
   образе используйте установленный интерпретатор и защищённую конфигурацию
   целевого стенда:

   ```bash
   python manage.py check --deploy --settings=config.settings.prod
   python manage.py migrate --noinput --settings=config.settings.prod
   ```

4. Штатный `migrate` применяет весь граф зависимостей. Релиз плана безопасности
   добавил `core/0001`, `triage/0002` и `helpdesk/0001`. Для старых внешних
   операций `0002` фиксирует начало доступной истории переходов. Обновление
   безопасности аккаунтов добавляет `accounts/0002_distinguish_signup_activation`.
   Перед продолжением локального подтверждения старой неактивной учётной записи
   может потребоваться проверка администратором Django. [Миграция локальных аккаунтов (EN)](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas.md)
5. Запустите web и worker с **application** ролью БД и одной конфигурацией.
   Проверьте readiness, фактические версии процессов и безопасный workflow.
   Проверьте возобновление V1 до выдачи новых team/source-прав.
6. Перенесите прежний общий URL поиска в профиль владельца. Включайте новый
   helpdesk сначала в наблюдении, затем отдельно разрешайте подтверждаемую запись.
7. Верните допуск команд после сверки и наблюдайте queue age, lease, ошибки,
   бюджеты и неопределённые внешние операции.

При установке из исходников явно добавьте дополнения AWS/GCP, если используете
эти хранилища секретов. В готовом образе они уже установлены, а
`python manage.py` и `uvicorn` запускаются напрямую. Для установки или
обновления зависимостей пересоберите образ. [Конфигурация и секреты](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets)

Если legacy-таблицы созданы вне миграций, сначала сравните схему на восстановленной
копии. `--fake-initial` допустим только при подтверждённом совпадении таблиц;
он не исправляет несовместимые колонки. Не сбрасывайте рабочую БД ради миграции.

## Разделение ролей БД

Для новой пустой БД provisioner по умолчанию выполняет preflight:

```bash
uv run --frozen python deploy/postgres/provision_roles.py --migration-role agents_migrate --application-role agents_app
```

Подключение задаётся защищённой конфигурацией libpq DBA. После проверки результата
отдельный вызов с `--apply` создаёт новые роли; пароли настраиваются отдельно и не
печатаются. Скрипт отказывается работать с непустой БД и существующими ролями.
Для действующей установки нужен отдельный план переноса ownership на копии.

`agents_migrate` владеет схемой/созданными таблицами. `agents_app` получает
необходимые DML и sequence-права, не получает DDL, superuser или членство в
миграционной роли. Права SQL не заменяют owner/team-авторизацию приложения.

```bash
uv run --frozen python manage.py deployment_security_report --process-label web --fail-on-unsafe-role
uv run --frozen python manage.py deployment_security_report --process-label worker --fail-on-unsafe-role
```

Каждую команду запускайте в соответствующем окружении с его учётными данными
приложения. В готовом образе уберите префикс `uv run --frozen`. Отчёт
выполняет только чтение. Метку задаёт оператор, PID принадлежит самой команде.
Контейнерный smoke-тест проверяет реальные версии web и worker, отказ при
неполной production-конфигурации по умолчанию и отсутствие `uv`, `pip` и
`ensurepip` в runtime. TLS и MFA проверьте на целевом стенде.
[Проверка образа](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/security-dependency-checks.md)

## Очередь, lease и неопределённый результат

В примерах используется установка из исходников. В готовом образе запускайте
те же команды напрямую через `python manage.py`.

```bash
uv run --frozen python manage.py runworker
# Ограниченная обработка одного batch для отдельной диагностики:
uv run --frozen python manage.py runworker --once --batch-size 5
```

`--once` может исполнить реальные команды выбранной БД. Не запускайте его как
проверку подключения к неизвестной среде. `OUTBOX_LEASE_SECONDS` по умолчанию
`600`, `OUTBOX_MAX_ATTEMPTS` — `3`; polling interval по умолчанию — 1 секунда.

Доставка команд — at least once. Падение после принятия запроса внешним сервисом
может произойти до сохранения checkpoint. Сохраните исходный `run_id` и operation
key. Не создавайте новый запуск и не меняйте вручную `processing` на `pending`,
`unknown` на `failed` или checkpoint JSON. Сначала изучите попытки, lease, журнал
и квитанции получателя. Возможность повтора зависит от договора провайдера.

HITL возобновляется через авторизованный resume endpoint с нужным `node_id`.
Изменение статуса в БД не является подтверждением человека. Отмена не откатывает
уже выполненный внешний эффект; текущий вызов останавливается по timeout или на
допустимой границе исполнения. Подробнее — [Workflow Engine](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine).

## Наблюдаемость

| Проверка | Что подтверждает |
| --- | --- |
| `/health/` | Web отвечает |
| `/ready/` | Web смог проверить БД |
| `GET /api/v2/operations` | Staff Token: агрегаты очереди/runs и token usage |
| `monitor_effects --format json` | Read-only сигналы внешних операций |
| `monitor_effects --format prometheus` | Текст для подключения вашего monitoring |

Ни один из этих сигналов сам по себе не доказывает, что свободный worker жив.
Настройте контроль возраста команд, просроченных lease, ошибок, бюджетов и
возраста `unknown`; назначьте дежурного и внешний канал оповещения. Порог SLA не
разрешает автоматический resend. Payload и checkpoint — защищаемые рабочие данные;
metadata-only диагностика описана в [Security and Data](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data).

## Backup, restore и журнал удалений

Используйте provider backups/PITR или logical dump, шифрование и отдельное
хранилище. Предпочтителен защищённый libpq service/password file, без URL с
паролем в history:

```bash
# PGSERVICE настроен DBA для нужной БД; каталог вне рабочей копии и app volume.
read -r -p 'Защищённый каталог резервных копий: ' PLATFORM_BACKUP_DIR
umask 077
PLATFORM_BACKUP_PATH="$(mktemp "$PLATFORM_BACKUP_DIR/agents-XXXXXXXX.dump")" &&
pg_dump --format=custom --file="$PLATFORM_BACKUP_PATH"
# Восстановление только в заранее подготовленную отдельную БД/service:
pg_restore --no-owner --dbname='service=agents_restore' "$PLATFORM_BACKUP_PATH"
```

До включения восстановленных workers:

1. Проверьте схему, миграции, owners/grants, версии snapshots и сохранённые runs.
2. Примените согласованный журнал удалений и retention к восстановленным данным;
   отдельно обработайте индекс, cache и экспорты. `run_content_only` не удаляет
   копии в независимых провайдерах и backups.
3. Сверьте незавершённые внешние эффекты по исходным ключам и provider binding.
   Старые outbox-команды могут появиться снова после restore.
4. Выполните безопасный workflow и восстановление активного V1 на изолированной
   копии; зафиксируйте фактические RTO/RPO и разрешение на включение записи.

Rollback кода не отменяет миграции или сторонние действия. Предпочитайте
совместимые изменения и исправление вперёд; совместимость старого кода со схемой
и checkpoint проверяется на копии. Проверенная процедура восстановления целевого
хостинга остаётся обязанностью эксплуатации.

## Исходники

- [Основной runbook](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/operations.md).
- [Приёмка целевого стенда](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/security-operations.md).
- [Роли PostgreSQL](https://github.com/Artem7898/ai-agents-platform/blob/main/deploy/postgres/README.md).
- [Worker и параметры](https://github.com/Artem7898/ai-agents-platform/blob/main/src/runs/management/commands/runworker.py).
