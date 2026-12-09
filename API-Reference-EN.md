# HTTP API

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference) | **English**

The platform has two token APIs and a separate session API for the console. Paths and examples were checked against commit [`ff181cf`](https://github.com/Artem7898/ai-agents-platform/tree/ff181cf1ea900f51a93cc7a115f04151a128d160). The API does not allow direct writes to a run's status or checkpoint: execution is controlled through commands.

## Authentication and Access Scope

| Interface | Authentication | Purpose |
|---|---|---|
| `/api/v1/…` | `Authorization: Token <key>` | DRF CRUD and resource reads |
| `/api/v2/…` | `Authorization: Token <key>` | Execution commands and event polling |
| `/console/api/…` | Django session and CSRF for writes | Browser console |
| Local helpdesk | Separate signed contract | Optional integration message intake |
| Demo sink | Separate local contract | Verification of idempotent triage writes |

The token APIs require an active user. The prefix is `Token`, not `Bearer`; a browser cookie does not replace an API token. A regular user sees their own definitions and the owner's runs that fall within their access scope. An inaccessible object normally returns `404`.

Staff have broader access to certain resources and administrative metrics. Specialized triage/review permissions are checked separately; a delegated operator does not receive universal access to every team resource.

Create a token for an existing user in the application's environment:

```bash
read -r -p 'Existing Django user: ' DJANGO_OPERATOR
uv run --frozen python manage.py drf_create_token "$DJANGO_OPERATOR"
read -r -s -p 'API token: ' API_TOKEN
printf '\n'
export API_TOKEN
export API_BASE_URL='http://127.0.0.1:8010'
```

`drf_create_token` prints a sensitive key: do not publish the terminal output. Set `API_BASE_URL` to the actual web address, not the Ollama port. This command does not create a user; environment setup and startup are covered in the [Quick Start](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux-EN).

Sources: [token authentication](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/auth.py), [DRF access scope](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/drf/viewsets.py).

## API v1: Resources

The DRF paths below have a trailing `/`. Lists use limit/offset pagination with a default page size of 50.

| Path under `/api/v1/` | Purpose |
|---|---|
| `agents/`, `agents/{id}/` | Create, read, update, and delete authorized agent definitions |
| `workflows/`, `workflows/{id}/` | Graph definitions; the owner is assigned by the server |
| `runs/`, `runs/{id}/` | Read-only runs; the UUID field here is named `id` |
| `runtimes/` | Managed LLM runtimes; changes require administrative permissions |
| `output-schemas/` | Read-only server-side output schema catalog |
| `llm-calls/` | LLM call accounting |
| `llm-quotas/`, `llm-quota-windows/`, `llm-rates/` | Quotas, windows, and usage rates |
| `billing-plans/`, `billing-subscriptions/` | Plans and subscriptions |
| `billing-periods/`, `billing-invoices/`, `billing-payments/` | Periods, invoices, and payment records |
| `external-operations/` | Separate API for external actions and review |

Financial and administrative resources have their own read and write permissions: inclusion in this table does not imply general CRUD access for every user. See [Billing and Quotas](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN) and [Integrations](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN).

Definition UUIDs, owners, and timestamps are assigned by the server. Agent references are checked within the workflow owner's scope. Deleting an in-use definition may return `409` because of protected dependencies.

Source: [DRF router](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/drf/urls.py).

## API v2: Commands and Events

| Method and path | Body/parameters | Result |
|---|---|---|
| `POST /api/v2/runs/execute` | `workflow_id`, `input_data` | `202`: `run_id`, `status` |
| `POST /api/v2/runs/{id}/resume` | Optional `node_id`, `input` object | `202`: `run_id`, `status: queued` |
| `POST /api/v2/runs/{id}/cancel` | No body | `202`: current cancellation status |
| `GET /api/v2/runs/{id}` | UUID of an existing run | Status, input, output, timestamps |
| `GET /api/v2/runs/{id}/events` | `after >= 0`, `limit: 1…200` | Event page and next cursor |
| `GET /api/v2/operations` | Staff only | Run/command counts, queue age, expired leases, tokens |

`execute` and `resume` accept an `Idempotency-Key` header of 1–128 characters. The key is scoped to a command and actor. A replay with the original data returns the existing acceptance result; the original key with different data is rejected.

`queued` in a `resume` response describes the command queue, not a new `WorkflowRun` state. For `waiting_human`, the `input` shape is scenario-specific; the general API does not guarantee that `{"approved":true}` is a sufficient triage decision.

## Complete Safe Example

The web application and a separate `runworker` must be running, with an existing API token in `API_TOKEN`. This example creates a workflow with one condition, obtains a real UUID, and executes and replays the command with the same key. It does not call an LLM or any tools.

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
    raise SystemExit("Run did not finish: check the separate worker")
print(json.dumps(run, ensure_ascii=False, indent=2))
assert run["status"] == "completed", "Check events and worker logs"
events = api("GET", "/api/v2/runs/" + run_id + "/events?after=0&limit=200")
print(json.dumps(events, ensure_ascii=False, indent=2))
PY
```

The example leaves a test definition and run in the database. The v1 response body uses `id`, while the v2 command uses `run_id`; do not mechanically replace them with a single field name.

## Reading Events

The response contains `run_id`, `status`, `events`, `next_after`, and `has_more`. An event has `id`, `sequence`, `type`, `payload`, `context_snapshot`, and `timestamp`.

Start with `after=0`, then send `next_after`. If `has_more=true`, fetch the next page; otherwise, pause before requesting again. Replaying a page is allowed: the client deduplicates events by run and `sequence`. This is polling; there is no persistent SSE stream.

Events and context may contain input texts and work results. Apply the same access restrictions to exports as to the tickets themselves.

## Limits and Errors

| Condition | Behavior |
|---|---|
| No valid token | `401`, `WWW-Authenticate: Token` |
| No staff permission for `/operations` | `403` |
| Resource inaccessible | `404` |
| Invalid v2 command schema | `422` |
| Semantically invalid v2 command | Usually `400`; integrity conflict — `409` |
| Body too large | `413`; default command limit is 65 536 bytes |
| ASGI command read deadline exceeded | `408`; default is 10 seconds |
| Run admission limit exceeded | `429`, `Retry-After: 60` |

The defaults allow 60 new runs per owner in 60 seconds and 100 unfinished runs (`pending`, `running`, `waiting_human`). These limits are separate from DRF throttling and LLM quotas. Replaying an existing idempotent command does not count as a new run.

DRF, FastAPI, and console error formats differ. For example, changed data when reusing a key may produce `400` in v2 and `409` in the console. Do not assume that all adapters use the same JSON envelope.

## Browser API and Service Endpoints

`GET /console/api/session/` returns session state and `csrf_token`. For writes, the browser sends the session cookie and `X-CSRFToken`; an API token does not need to be exposed to JavaScript. Console commands: `/console/api/execute/`, `/console/api/runs/{id}/resume/`, `cancel/`, `events/`. The triage queue and confirmation use specialized routes and permissions.

`/health/` checks the process; `/ready/` checks database connectivity. With `DEBUG=true`, `/api/v2/docs`, `/api/v2/redoc`, and `/api/v2/openapi.json` are available; these pages are disabled in the production configuration.

Sources: [FastAPI routes](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/fastapi/routers.py), [command limits](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/limits.py), [console routes](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/console/urls.py), [FastAPI documentation mode](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/api/fastapi/application.py).
