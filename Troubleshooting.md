# Диагностика локальной установки

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/Troubleshooting-EN)

Команды Linux ниже выполняются из корня клона репозитория после настройки `.env`
и установки frozen-зависимостей. Перед операциями определите, где запущены web,
worker и инфраструктура: native, основной Compose или dedicated triage. Эти
режимы имеют разные адреса и БД.

## Проверка по слоям

```sh
uv run --frozen python -m django --version
uv run --frozen python manage.py check
curl --fail-with-body http://127.0.0.1:8010/health/
curl --fail-with-body http://127.0.0.1:8010/ready/
```

`/health/` показывает работу HTTP-приложения, `/ready/` проверяет БД. Успешный
readiness сам по себе не подтверждает наличие worker, доступность модели или
готовность интеграции. Состояния очереди проверяются отдельно.

## `Address already in use` / порт 8000

Порт уже занят. Не завершайте неизвестный процесс ради запуска демонстрации.

```sh
ss -ltnp '( sport = :8000 )'
uv run --frozen uvicorn config.asgi:application --host 127.0.0.1 --port 8010 --reload
```

Откройте `http://127.0.0.1:8010/console/`. Выбранный порт должен быть свободен;
`--reload` предназначен для локальной разработки. Для worker порт не нужен:

```sh
uv run --frozen python manage.py runworker
```

## Docker не может открыть `127.0.0.1:5432`

На хосте уже работает PostgreSQL или другой контейнер. Если это нужная БД,
используйте её настройки и подходящую роль. Для отдельной локальной лаборатории
можно выбрать предусмотренную инфраструктуру triage:

```sh
docker compose -f deploy/triage/compose.yaml up -d postgres
docker compose -f deploy/triage/compose.yaml ps
```

Она публикует PostgreSQL на `55433` с **development-only** реквизитами:

```sh
export DATABASE_URL='postgresql://triage:local-triage-only@127.0.0.1:55433/triage'
uv run --frozen python manage.py migrate
```

Web, worker и CLI должны использовать одну БД и одинаковую конфигурацию. Перед
переключением проверьте сохранённые настройки; не запускайте `down -v` для
устранения конфликта порта. Эта команда удаляет тома с данными и весами.

В Windows-инфраструктуре используется другой порт — `55434`; см.
[Установку Windows 11](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11).

## `Select an existing active operator with --operator`

`existing-username` в старом примере — заполнитель, не готовая учётная запись.
Выведите активных пользователей именно той БД, которую использует CLI:

```sh
uv run --frozen python manage.py shell -c "from django.contrib.auth import get_user_model; print('\n'.join(get_user_model().objects.filter(is_active=True).values_list('username', flat=True)))"
```

Если подходящего пользователя нет, создайте его штатно:

```sh
uv run --frozen python manage.py createsuperuser
```

Выберите существующего оператора:

```sh
read -r -p 'Имя оператора Django: ' TRIAGE_OPERATOR
export TRIAGE_OPERATOR
```

Если пользователь виден web, но отсутствует в CLI, сначала сравните конфигурацию
БД двух процессов. Не создавайте дубли до выяснения причины.

## `Enable the explicitly local DEMO_TRIAGE_ENABLED setting first`

Функция по умолчанию выключена. Для изолированного демо:

```sh
export DEMO_TRIAGE_ENABLED=true
export OUTBOX_LEASE_SECONDS=15
export LLM_ALLOWED_BASE_URLS='["http://127.0.0.1:11435/v1"]'
```

Эти переменные должны применяться ко всем участвующим процессам. Для постоянной
локальной настройки внесите значения в защищённый `.env` и перезапустите web и
worker. Значение lease `15` предназначено для короткой демонстрации.

## Нет `scenario.json` или `run.json`

Это часто следствие предыдущего неуспешного `seed` или `start`. Следующую команду
запускайте только после успешного завершения предыдущей. Используйте один каталог
сессии и оператора из текущей БД:

```sh
mkdir -p deploy/triage/reports
TRIAGE_SESSION="$(mktemp -d deploy/triage/reports/session-XXXXXX)"
export TRIAGE_SESSION
```

Полная последовательность с получением настоящего `run_id` приведена на странице
[Triage](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide). `RUN_UUID` не является допустимым UUID. Не изменяйте
статусы и checkpoint вручную для обхода неуспешного этапа.

## `Real Ollama structured probe failed`

Runtime остаётся выключенным, пока проверка модели не прошла. Проверьте
подключение, список моделей, память и ответ структурированной проверки:

```sh
docker compose -f deploy/triage/compose.yaml exec -T ollama ollama list
curl --fail-with-body http://127.0.0.1:11435/api/version
```

Диагностика V2-схемы из CLI:

```sh
uv run --frozen python manage.py shell <<'PY'
import httpx
from src.triage.management.commands.triage_demo import probe_ollama

try:
    result = probe_ollama(
        "http://127.0.0.1:11435/v1", "qwen2.5:3b",
        timeout=300, schema_version=2,
    )
except httpx.HTTPStatusError as error:
    print("HTTP:", error.response.status_code)
    print(error.response.text[:2000])  # локальная диагностика, не публикация логов
except Exception as error:
    print(type(error).__name__, str(error))
else:
    print(result["validated_output"])
PY
```

Не включайте runtime прямым обновлением БД после неуспешного probe. Для настоящей
модели нужно подтвердить её точный digest и поддержку нужной версии схемы.

## Модель требует больше памяти, чем доступно

Размер скачанного файла не равен памяти, нужной для инференса. Успешный `ollama
pull` не доказывает возможность загрузить модель в RAM/VRAM.

При недостатке памяти для `qwen2.5:7b` можно проверить меньшую модель:

```sh
docker compose -f deploy/triage/compose.yaml exec -T ollama ollama pull qwen2.5:3b
```

Затем заново выполните probe/seed с `--model qwen2.5:3b`. Нельзя автоматически
приписывать меньшей модели качество большей; для классификации нужна отдельная
оценка.

## `/v1` возвращает 404 в браузере

Откройте `/console/triage/` у **web-приложения**, например
`http://127.0.0.1:8010/console/triage/`. Ollama на `11435` предоставляет API, а не
консоль AgentOps. Вызов chat completions использует `POST /v1/chat/completions`.

## Команда принята, а run остаётся `pending`

Проверьте отдельный worker, его БД и ревизию. Web возвращает `202` после записи
команды; это не подтверждение выполненного workflow. Для локальной диагностики
можно выполнить один ограниченный проход:

```sh
uv run --frozen python manage.py runworker --once
```

Не используйте произвольный запуск worker для контролируемого crash-пилота с
чужими командами в той же БД; его supervisor использует ограниченный контур.

## `outcome_unknown`, `429` и недоступный поиск

| Симптом | Действие |
| --- | --- |
| Неизвестный внешний исход | Сверить журнал провайдера и текущие полномочия; не разрешать слепой повтор |
| `429 execution_rate_exceeded` | Проверить owner rate limit, интервалы и idempotent replay |
| `429 execution_backlog_exceeded` | Проверить активную очередь и допустимый backlog; повторять после изменения условий |
| Поиск выключен после обновления | Настроить `KNOWLEDGE_BASE_PROFILES` для владельца; старый глобальный URL не разрешает поиск |
| CLI пишет `cache_invalidation_connected` или JSON лог | Это вывод программы; не вводить его как shell-команду |

См. [Квоты](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas), [Интеграции](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations) и
[Восстановление](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery).
