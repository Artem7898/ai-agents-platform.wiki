# HTTP API

**Русский** | [English](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN)

Платформа имеет два token API и отдельный session API консоли. Пути и примеры сверены с коммитом [`ff181cf`](https://github.com/Artem7898/ai-agents-platform/tree/ff181cf1ea900f51a93cc7a115f04151a128d160). API не предоставляет прямую запись статуса или checkpoint запуска: исполнение управляется командами.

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

Источник: [token authentication](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/auth.py), [область доступа DRF](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/drf/viewsets.py).

## API v1: ресурсы

У DRF-путей ниже есть завершающий `/`. Списки используют limit/offset pagination, стандартный размер страницы — 50.

| Путь `/api/v1/` | Назначение |
|---|---|
| `agents/`, `agents/{id}/` | Создание, чтение, изменение и удаление допустимых определений агентов |
| `workflows/`, `workflows/{id}/` | Определения графов; владелец назначается сервером |
| `runs/`, `runs/{id}/` | Только чтение запусков; поле UUID здесь называется `id` |
| `runtimes/` | Управляемые LLM runtime; изменения требуют административных прав |
| `output-schemas/` | Только чтение серверного каталога схем результата |
| `llm-calls/` | Учёт LLM-вызовов |
| `llm-quotas/`, `llm-quota-windows/`, `llm-rates/` | Квоты, окна и ставки учёта |
| `billing-plans/`, `billing-subscriptions/` | Планы и подписки |
| `billing-periods/`, `billing-invoices/`, `billing-payments/` | Периоды, счета и платежные записи |
| `external-operations/` | Отдельный API внешних действий и review |

У финансовых и административных ресурсов действуют собственные права на чтение и изменение: наличие строки в таблице не означает общий CRUD для каждого пользователя. Подробности — [Billing и квоты](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas) и [Интеграции](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations).

UUID, владелец и timestamps определений выдаются сервером. Ссылки на агентов проверяются в области владельца workflow. Удаление используемого определения может вернуть `409` из-за защищённых зависимостей.

Источник: [DRF router](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/drf/urls.py).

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

По умолчанию допускается 60 новых запусков владельца за 60 секунд и 100 незавершённых запусков (`pending`, `running`, `waiting_human`). Это отдельные ограничения от DRF throttling и LLM-квот. Повтор существующей идемпотентной команды не считается новым запуском.

Форматы ошибок DRF, FastAPI и console отличаются. Например, изменённые данные при повторе ключа могут дать `400` в v2 и `409` в console. Не полагайтесь на одинаковый JSON envelope всех адаптеров.

## Browser API и служебные пути

`GET /console/api/session/` возвращает состояние сессии и `csrf_token`. Для записей браузер отправляет session cookie и `X-CSRFToken`; token API не нужно выдавать JavaScript. Console-команды: `/console/api/execute/`, `/console/api/runs/{id}/resume/`, `cancel/`, `events/`. Triage-очередь и подтверждение используют специализированные маршруты и права.

`/health/` проверяет процесс; `/ready/` — соединение с БД. При `DEBUG=true` доступны `/api/v2/docs`, `/api/v2/redoc`, `/api/v2/openapi.json`; в production-конфигурации эти страницы отключены.

Источники: [FastAPI routes](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/fastapi/routers.py), [командные лимиты](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/limits.py), [console routes](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/console/urls.py), [режим документации FastAPI](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/fastapi/application.py).
