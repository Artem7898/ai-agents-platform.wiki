# Конфигурация и управление секретами

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN)

Web и worker должны использовать одну версию приложения, одну PostgreSQL и согласованные настройки доступа. Конфигурация загружается из окружения процесса и корневого `.env` через Pydantic Settings. Переменные окружения имеют приоритет; пустые значения игнорируются. Списки и словари задаются JSON, а не строками с разделителями.

## Профили настроек

| Модуль | Назначение |
| --- | --- |
| `config.settings.dev` | Локальная разработка; базовый fallback БД — SQLite. |
| `config.settings.dev_postgres` | Локальная работа с PostgreSQL. |
| `config.settings.test` | Тесты; `DATABASE_URL` выбирает отдельную PostgreSQL. |
| `config.settings.prod` | Production-настройки с отказом при небезопасной обязательной конфигурации. |

Для параллельных workers и проверки блокировок нужна PostgreSQL. SQLite не подтверждает гарантии конкурентного исполнения. Начните с [Установки Linux](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux) или [Windows 11](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11).

Готовый Docker-образ по умолчанию использует `config.settings.prod` и отказывается
запускаться без допустимого секретного ключа, URL PostgreSQL и списка разрешённых
хостов. Локальный Compose явно выбирает профиль разработки с PostgreSQL.
Зависимости устанавливаются при сборке образа. В итоговом образе нет `uv`, `pip`
и `ensurepip`. Запускайте `python manage.py` и `uvicorn` напрямую.
[Развёртывание](https://github.com/Artem7898/ai-agents-platform/blob/main/README_RU.md#production) · [Проверка образа](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/security-dependency-checks.md)

## Основные переменные

| Настройка | По умолчанию | Смысл |
| --- | --- | --- |
| `DJANGO_SETTINGS_MODULE` | Production в готовом образе | Явно задайте профиль при установке из исходников и использовании других точек входа. |
| `SECRET_KEY` | Небезопасное dev-значение | Production требует случайный ключ не короче 50 символов. |
| `DATABASE_URL` | Локальная SQLite | Production принимает PostgreSQL URL; для развёртывания рекомендуется разделить роли миграций и runtime. |
| `ALLOWED_HOSTS` | `['localhost','127.0.0.1']` | Production требует явные нелокальные имена без `*`. |
| `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS` | `[]` | Явные origins; deploy checks требуют HTTPS без wildcard. |
| `REDIS_URL` | Пусто | Без него cache process-local. Общие production-лимиты входа требуют Redis. |
| `NOVA_TRACING_ENABLED` | `false` | Внешний tracing включается после проверки политики данных. |
| `TRUST_PROXY_HEADERS` | `false` | Разрешает Django учитывать заголовок HTTPS только за доверенным прокси, который перезаписывает заголовок и закрывает прямой доступ. |
| `FORWARDED_ALLOW_IPS` | Пусто в готовом образе | Доверенные адреса прокси для Uvicorn. Если лимиты по IP используют переданный клиентский адрес, явно задайте адреса прокси и настройте перезапись заголовков. |
| `OUTBOX_LEASE_SECONDS` | `600` | Срок lease команды, допустимо 3–86400 секунд. |
| `OUTBOX_MAX_ATTEMPTS` | `3` | Максимум попыток команды, диапазон 1–100. |

`prod` включает secure cookies, HTTPS redirect по настройке, HSTS и защитные заголовки. Это не создаёт TLS, MFA, частную сеть, backup или Redis. Фактическая проверка стенда описана в [Эксплуатации](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery). `security.W021` о HSTS preload требует решения для конкретного домена.

## Лимиты и отключённые функции

| Настройка | Default | Область действия |
| --- | --- | --- |
| `EXECUTION_MAX_BODY_BYTES` | `65536` | Байты HTTP-команды и сериализованного сервисного ввода. |
| `EXECUTION_BODY_TIMEOUT_SECONDS` | `10` | ASGI deadline чтения тела команды. WSGI требует timeout сервера. |
| `EXECUTION_RATE_LIMIT` | `60` | Принятые запуски владельца за последние 60 секунд. |
| `EXECUTION_MAX_PENDING_RUNS` | `100` | Общая очередь владельца в состояниях `pending`, `running`, `waiting_human` и `waiting_access`. |
| `BILLING_ENABLED`, `BILLING_MODE` | `false`, `test` | Учёт подписок не включён автоматически. |
| `LOCAL_SAAS_ENABLED` | `false` | Локальная проверка аккаунтов и пробного периода. Режим требует `DEBUG` и `LOCAL_ACCOUNT_OUTBOX_KEYS` для зашифрованных уведомлений. |
| `DEMO_TRIAGE_ENABLED` | `false` | Локальная демонстрация и её sink. |
| `HELPDESK_LOCAL_ENABLED` | `false` | Подписанный локальный вход helpdesk. |
| `SIDE_EFFECTS_ENABLED` | `false` | Отдельный реестр внешних операций. |
| `SIDE_EFFECTS_POLICY` | `strict` | Отсутствие квитанции не разрешает повтор. |
| `KNOWLEDGE_BASE_PROFILES` | `{}` | Явные профили поиска по владельцу. Старый общий URL не разрешает поиск. |

Сервисные лимиты запуска, LLM-квоты и оплаченные периоды — разные механизмы. См. [Квоты и биллинг](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas). После изменения `.env` согласованно перезапустите затронутые web/worker процессы.

## Alias вместо ключа в БД

Managed runtime хранит `secret_ref`, но не API key. Сервер сопоставляет alias с одним backend и locator. Значения локального `LLM_RUNTIME_SECRETS` разбираются как `SecretStr`; заполненный словарь остаётся только в защищённой конфигурации.

Три backend можно использовать одновременно. Например, значение `LLM_SECRET_BINDINGS`:

```json
{
  "vault-team": {"backend":"vault","path":"ai-agents/team-a","field":"api_key"},
  "aws-team": {"backend":"aws","secret_id":"ai-agents/team-b","field":"api_key"},
  "gcp-team": {"backend":"gcp","project":"123456789012","secret_id":"team-c-llm","field":"api_key"}
}
```

В `.env` разместите JSON одним значением в одной строке. Это примеры locator, не существующие секреты. Если alias присутствует во внешних bindings, ошибка чтения не приводит к fallback на локальный словарь или глобальный ключ.

| Backend | Настройка и полномочия |
| --- | --- |
| Vault KV v2 | `LLM_VAULT_URL` с HTTPS, mount `secret` по умолчанию; namespace необязателен. Ровно один bootstrap: `LLM_VAULT_TOKEN_FILE` или `LLM_VAULT_TOKEN`. |
| AWS Secrets Manager | SDK credential chain и `LLM_AWS_REGION` при необходимости. Read policy ограничивается указанными secret IDs. |
| Google Secret Manager | Application Default Credentials; project задаётся числовым project number. Доступ ограничивается нужными секретами/версиями. |

Готовый образ уже содержит SDK AWS и GCP. При установке из исходников установите
дополнения в окружение, которое используют оба процесса:

```sh
uv sync --frozen --extra aws --extra gcp
```

Для разработки со всеми extras используйте `uv sync --frozen --all-extras`. Приложение не создаёт IAM policy, Vault login, renewal или сам секрет. Поиску выделяйте отдельный read-only ключ; ключ подписания helpdesk и ключ записи sink тоже разделяются.

## Обновление ключа и аварийный отзыв

| Настройка | Default | Граница |
| --- | --- | --- |
| `LLM_SECRET_CACHE_TTL_SECONDS` | `30` | Положительный cache, 0–300 секунд; ноль читает перед каждым lease клиента. |
| `LLM_SECRET_CACHE_MAX_ENTRIES` | `128` | Не более 1–1024 записей на процесс. |
| `LLM_SECRET_TIMEOUT_SECONDS` | `5` | Ожидание получения секрета, 0.1–30 секунд. |

Запуск фиксирует endpoint, модель и alias; значение ключа разрешается при dispatch. Новая версия секрета используется после refresh, уже отправленный запрос остаётся со своим leased client. Неуспешный refresh после TTL блокирует новые запросы. Менять секрет во внешнем хранилище можно без переписывания frozen workflow.

Для штатной ротации: создать новый ключ → временно разрешить старый и новый у провайдера → обновить значение секрета за прежним alias → дождаться TTL и завершения активных запросов → отозвать прежний ключ и проверить отказ. Смена окружения или locator требует reconfiguration процессов.

Для экстренного отзыва сначала отключите live runtime/источник или снимите действующие права в БД. Положительный cache означает, что одного отзыва backend IAM может быть недостаточно до TTL. Отзыв не отзывает уже ушедший сетевой запрос.

Агенты с `runtime_id: null` используют прежний глобальный `OPENAI_API_KEY` / `OPENAI_BASE_URL`; внешняя ротация managed aliases к ним не применяется. Для неё назначьте managed runtime.

## Проверяемые источники

- [Настройки окружения и значения по умолчанию](https://github.com/Artem7898/ai-agents-platform/blob/main/config/settings/base.py).
- [Проверка production-настроек](https://github.com/Artem7898/ai-agents-platform/blob/main/config/settings/prod.py).
- [Сборка и настройки образа](https://github.com/Artem7898/ai-agents-platform/blob/main/Dockerfile).
- [Контракты хранилищ, IAM и процедура ротации](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/secret-manager.md).
- [Настройка локальных аккаунтов и пробного периода](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas-ru.md).

Далее: [LLM и GGUF](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF) · [Интеграции](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations) · [Безопасность и данные](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data).
