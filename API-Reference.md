# HTTP API

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN)

Платформа предоставляет два API с токеном и отдельный API консоли с аутентификацией по сессии. Для исполнения отправляйте команды и проверяйте состояние и события через запросы на чтение. Сервер управляет статусами и контрольными точками запусков. Область применения функций описана на странице [Возможности платформы](https://github.com/Artem7898/ai-agents-platform/wiki/Platform-Capabilities).

## Аутентификация и область доступа

| Интерфейс | Аутентификация | Назначение |
|---|---|---|
| `/api/v1/…` | `Authorization: Token <key>` | DRF CRUD и чтение ресурсов |
| `/api/v2/…` | `Authorization: Token <key>` | Команды исполнения и polling событий |
| `/console/api/…` | Django session и CSRF для записи | Браузерная консоль |
| Локальный helpdesk | Отдельный подписанный контракт | Опциональный приём интеграционных сообщений |
| Demo sink | Отдельный локальный контракт | Проверка идемпотентной записи в triage |

Для token API нужен активный пользователь. Префикс — `Token`, не `Bearer`; cookie браузера не заменяет API token. Обычный пользователь видит свои определения и допустимые запуски владельца. Недоступный объект обычно возвращает `404`.

Staff имеет расширенный доступ к ряду ресурсов и административным метрикам. Специализированные разрешения triage/review проверяются отдельно; делегированный оператор не получает универсальный доступ ко всем ресурсам команды.

Создание token для существующего пользователя выполняется в окружении приложения:

```bash
read -r -p 'Существующий пользователь Django: ' DJANGO_OPERATOR
uv run --frozen python manage.py drf_create_token "$DJANGO_OPERATOR"
read -r -s -p 'API token: ' API_TOKEN
printf '\n'
export API_TOKEN
export API_BASE_URL='http://127.0.0.1:8010'
```

`drf_create_token` выводит чувствительный ключ: не публикуйте вывод терминала. Укажите в `API_BASE_URL` фактический адрес web, а не порт Ollama. Команда не создаёт пользователя; создание и запуск окружения описаны в [Быстром старте](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux).

[Аутентификация по токену](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/auth.py) · [Область доступа DRF](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/drf/viewsets.py)

## API v1: ресурсы

У DRF-путей ниже есть завершающий `/`. Списки используют limit/offset pagination, стандартный размер страницы — 50.

| Путь `/api/v1/` | Назначение |
|---|---|
| `agents/`, `agents/{id}/` | Создание, чтение, изменение и удаление допустимых определений агентов |
| `workflows/`, `workflows/{id}/` | Определения графов; владелец назначается сервером |
| `runs/`, `runs/{id}/` | Только чтение запусков; поле UUID здесь называется `id` |
| `runtimes/` | Управляемые LLM runtime; изменения требуют административных прав |
| `provider-connections/` | Ключи владельца, проверенные модели и явно заданные резервные маршруты |
| `output-schemas/` | Только чтение серверного каталога схем результата |
| `llm-calls/` | Журнал обращений к LLM с необязательными фильтрами `run_id` и `billing_period_id` |
| `llm-quotas/`, `llm-quota-windows/`, `llm-rates/` | Квоты, окна и ставки учёта |
| `billing-plans/`, `billing-subscriptions/` | Планы и подписки |
| `billing-periods/`, `billing-invoices/`, `billing-payments/` | Периоды, счета и платежные записи |
| `external-operations/` | Отдельный API внешних действий и review |

У финансовых и административных ресурсов действуют собственные права на чтение и изменение: наличие строки в таблице не означает общий CRUD для каждого пользователя. Подробности — [Billing и квоты](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas) и [Интеграции](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations).

UUID, владелец и timestamps определений выдаются сервером. Ссылки на агентов проверяются в области владельца workflow. Удаление используемого определения может вернуть `409` из-за защищённых зависимостей.

Если расход неизвестен, сотрудник с соответствующими правами может сверить вызов через `POST /api/v1/llm-calls/{id}/reconcile/`, предварительно проверив записи провайдера или установив, что запрос не отправлялся. До сверки резерв сохраняется. [Маршруты DRF](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/drf/urls.py) · [Учёт и квоты LLM](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/llm-usage.md)

## Подключения провайдеров

Используйте `/api/v1/provider-connections/` с заголовком Token или `/console/api/provider-connections/` с сессией и CSRF для записи.

| Метод и суффикс | Назначение |
| --- | --- |
| `GET providers/` | Просмотр описаний провайдеров и состояния настройки |
| `GET`, `POST` для коллекции | Просмотр своих подключений или создание подключения со своим ключом (BYOK) |
| `GET`, `PATCH {id}/` | Просмотр подключения или изменение имени, состояния и явного резервного маршрута |
| `POST {id}/test/` | Проверка конкретной модели и запрошенных возможностей |
| `POST {id}/sync-models/` | Обновление ограниченного набора метаданных каталога |
| `POST {id}/rotate-key/`, `POST {id}/revoke/` | Замена ключа с повторной проверкой либо удаление сохранённого ключа и отключение среды |

Если настроена авторизация аккаунтов OpenRouter или Hugging Face, начните её из браузера с активной сессией через `POST /console/api/provider-connections/oauth/{provider}/start/`. Провайдер возвращает браузер на `GET /console/api/provider-connections/oauth/{provider}/callback/`. Авторизация PKCE привязана к сессии. Запуск этого процесса по токену API запрещён.

Значения ключей доступны только для записи. Разрешённые оператором адреса и актуальные права проверяются при сохранении подключения и выполнении запросов. Проверка модели и обновление каталога могут обращаться к реальному провайдеру. Отдельные диагностические вызовы управляемых локальных пространств заблокированы до появления проверок допуска с учётом расхода. Подробнее на странице [LLM и GGUF](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF) и в [контракте API провайдеров](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/provider-connections-ru.md).

## API v2: команды и события

| Метод и путь | Тело/параметры | Результат |
|---|---|---|
| `POST /api/v2/runs/execute` | `workflow_id`, `input_data` | `202`: `run_id`, `status` |
| `POST /api/v2/runs/{id}/resume` | Необязательный `node_id`, объект `input` | `202`: `run_id`, `status: queued` |
| `POST /api/v2/runs/{id}/cancel` | Без тела | `202`: текущий статус отмены |
| `GET /api/v2/runs/{id}` | UUID существующего запуска | Статус, вход, выход, timestamps |
| `GET /api/v2/runs/{id}/events` | `after >= 0`, `limit: 1…200` | Страница событий и следующий cursor |
| `GET /api/v2/operations` | Только staff | Счётчики запусков/команд, возраст очереди, истёкшие lease, токены |

`execute` и `resume` принимают заголовок `Idempotency-Key` длиной 1–128 символов. Ключ относится к конкретной команде и актору. Повтор с прежними данными возвращает существующий результат приёма; прежний ключ с другими данными отклоняется.

`queued` в ответе `resume` описывает очередь команды, а не новое состояние `WorkflowRun`. Для `waiting_human` форма `input` определяется сценарием; общий API не гарантирует, что `{"approved":true}` является достаточным решением triage.

## Полный безопасный пример

Нужны запущенные web и отдельный `runworker`, существующий API token в `API_TOKEN`. Пример создаёт workflow с одним условием, получает настоящий UUID, выполняет и повторяет команду с тем же ключом. LLM и инструменты не вызываются.

```bash
python3 <<'PY'
import json, os, time, uuid
from urllib.request import Request, urlopen

base = os.environ.get("API_BASE_URL", "http://127.0.0.1:8010").rstrip("/")
token = os.environ["API_TOKEN"]

def api(method, path, body=None, key=None):
    headers = {"Authorization": "Token " + token}
    if key:
        headers["Idempotency-Key"] = key
    data = None
    if body is not None:
        headers["Content-Type"] = "application/json"
        data = json.dumps(body).encode("utf-8")
    with urlopen(Request(base + path, data=data, headers=headers,
                         method=method), timeout=15) as response:
        return json.load(response)

workflow = api("POST", "/api/v1/workflows/", {
    "name": "wiki-check-" + uuid.uuid4().hex[:12], "version": 1,
    "nodes": [{"id": "check", "kind": "condition", "config": {
        "condition": {"path": "input.enabled", "op": "eq", "value": True}
    }}], "edges": [], "output_node_id": "check"
})
body = {"workflow_id": workflow["id"], "input_data": {"enabled": True}}
key = uuid.uuid4().hex
accepted = api("POST", "/api/v2/runs/execute", body, key)
replay = api("POST", "/api/v2/runs/execute", body, key)
assert replay["run_id"] == accepted["run_id"]
run_id = accepted["run_id"]
for _ in range(40):
    run = api("GET", "/api/v2/runs/" + run_id)
    if run["status"] in {"completed", "failed", "cancelled"}:
        break
    time.sleep(0.5)
else:
    raise SystemExit("Запуск не завершился: проверьте отдельный worker")
print(json.dumps(run, ensure_ascii=False, indent=2))
assert run["status"] == "completed", "Проверьте события и логи worker"
events = api("GET", "/api/v2/runs/" + run_id + "/events?after=0&limit=200")
print(json.dumps(events, ensure_ascii=False, indent=2))
PY
```

Пример оставляет тестовое определение и запуск в БД. Тело ответа v1 использует `id`, а команда v2 — `run_id`; их нельзя механически подменять одним полем.

## Чтение событий

Ответ содержит `run_id`, `status`, `events`, `next_after`, `has_more`. У события есть `id`, `sequence`, `type`, `payload`, `context_snapshot`, `timestamp`.

Начните с `after=0`, затем передавайте `next_after`. При `has_more=true` дочитайте следующую страницу; иначе делайте паузу перед новым запросом. Повтор страницы допустим: клиент дедуплицирует события по запуску и `sequence`. Это polling, постоянного SSE-потока нет.

События и контекст могут содержать входные тексты и результаты работы. Храните выгрузки с теми же ограничениями доступа, что и сами заявки.

## Лимиты и ошибки

| Условие | Поведение |
|---|---|
| Нет действующего token | `401`, `WWW-Authenticate: Token` |
| Нет staff-права на `/operations` | `403` |
| Ресурс недоступен | `404` |
| Неверная схема команды v2 | `422` |
| Семантически недопустимая команда v2 | Обычно `400`; конфликт целостности — `409` |
| Слишком большое тело | `413`; стандартный лимит команд — 65 536 байт |
| Истёк ASGI deadline чтения команды | `408`; стандартно 10 секунд |
| Превышен лимит приёма запусков | `429`, `Retry-After: 60` |

По умолчанию допускается 60 новых запусков владельца за 60 секунд и 100 незавершённых запусков (`pending`, `running`, `waiting_human`, `waiting_access`). Это отдельные ограничения от DRF throttling и LLM-квот. Повтор существующей идемпотентной команды не считается новым запуском.

Форматы ошибок DRF, FastAPI и console отличаются. Например, изменённые данные при повторе ключа могут дать `400` в v2 и `409` в console. Не полагайтесь на одинаковый JSON envelope всех адаптеров.

## Browser API и служебные пути

`GET /console/api/session/` возвращает состояние сессии и `csrf_token`. Для записи браузер передаёт cookie сессии и `X-CSRFToken`. Консоль использует `/console/api/execute/` и собственные маршруты `/console/api/runs/{id}/resume/`, `cancel/` и `events/`. Очередь triage и подтверждение используют отдельные маршруты и разрешения. При смене пароля через консоль прежний токен API отзывается.

В локальном окружении с `DEBUG=true` и `LOCAL_SAAS_ENABLED=true` доступны дополнительные маршруты под префиксом `/console/api/`.

| Путь | Назначение |
| --- | --- |
| `accounts/register/`, `accounts/verify/`, `accounts/verification/request/` | Локальная регистрация и подтверждение одноразовым токеном |
| `accounts/reset/request/`, `accounts/reset/confirm/` | Локальный сброс пароля |
| `accounts/invitations/`, `accounts/invitations/accept/` | Приглашения с проверкой роли в рабочем пространстве |
| `workspaces/`, `workspaces/{id}/`, `workspaces/{id}/members/` | Управление рабочим пространством в пределах прав участника |
| `trial/`, `trial/start/`, `trial/runs/{id}/resume/` | Проверка и запуск локального пробного периода, возобновление остановленного запуска после восстановления доступа |

Заголовок `X-Workspace-ID` выбирает рабочее пространство. Сервер проверяет активное участие, разрешение на действие и владельца ресурса. В локальной репетиции токены подтверждения помещаются в зашифрованную очередь уведомлений. Условия запуска, разрешения и дополнительные маршруты участников, закрытия и экспорта описаны в [справке по локальной регистрации](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas-ru.md).

`/health/` проверяет процесс; `/ready/` — соединение с БД. При `DEBUG=true` доступны `/api/v2/docs`, `/api/v2/redoc`, `/api/v2/openapi.json`; в production-конфигурации эти страницы отключены.

[Маршруты FastAPI](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/fastapi/routers.py) · [Лимиты команд](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/limits.py) · [Маршруты консоли](https://github.com/Artem7898/ai-agents-platform/blob/main/src/console/urls.py) · [Режим справки FastAPI](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/fastapi/application.py)
