# HTTP API

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference) | **English**

The platform has two token APIs and a separate session API for the console. Submit execution commands and read the resulting state and events. The server manages run statuses and checkpoints. See [Platform Capabilities](https://github.com/Artem7898/ai-agents-platform/wiki/Platform-Capabilities-EN) for the scope of each feature.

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

See [token authentication](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/auth.py) and [DRF access scope](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/drf/viewsets.py).

## API v1: Resources

The DRF paths below have a trailing `/`. Lists use limit/offset pagination with a default page size of 50.

| Path under `/api/v1/` | Purpose |
|---|---|
| `agents/`, `agents/{id}/` | Create, read, update, and delete authorized agent definitions |
| `workflows/`, `workflows/{id}/` | Graph definitions; the owner is assigned by the server |
| `runs/`, `runs/{id}/` | Read-only runs; the UUID field here is named `id` |
| `runtimes/` | Managed LLM runtimes; changes require administrative permissions |
| `provider-connections/` | Owner-managed provider credentials, verified models and explicit fallback routes |
| `output-schemas/` | Read-only server-side output schema catalog |
| `llm-calls/` | Invocation ledger with optional `run_id` and `billing_period_id` filters |
| `llm-quotas/`, `llm-quota-windows/`, `llm-rates/` | Quotas, windows, and usage rates |
| `billing-plans/`, `billing-subscriptions/` | Plans and subscriptions |
| `billing-periods/`, `billing-invoices/`, `billing-payments/` | Periods, invoices, and payment records |
| `external-operations/` | Separate API for external actions and review |

Financial and administrative resources have their own read and write permissions: inclusion in this table does not imply general CRUD access for every user. See [Billing and Quotas](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN) and [Integrations](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN).

Definition UUIDs, owners, and timestamps are assigned by the server. Agent references are checked within the workflow owner's scope. Deleting an in-use definition may return `409` because of protected dependencies.

Staff can reconcile a call with missing usage through `POST /api/v1/llm-calls/{id}/reconcile/` after verifying the provider record or establishing that the request was never sent. Missing usage keeps its reservation until it is resolved. [DRF routes](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/drf/urls.py) · [LLM usage and quotas](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/llm-usage.md)

## Provider Connections

Use `/api/v1/provider-connections/` with Token authentication or `/console/api/provider-connections/` with a session and CSRF for writes.

| Method and suffix | Purpose |
| --- | --- |
| `GET providers/` | Read provider definitions and operator configuration status |
| `GET`, `POST` on the collection | List owned connections or create a bring-your-own-key (BYOK) connection |
| `GET`, `PATCH {id}/` | Inspect a connection or update its name, enabled state or explicit fallback |
| `POST {id}/test/` | Probe a specific model and requested capabilities |
| `POST {id}/sync-models/` | Refresh bounded catalog metadata |
| `POST {id}/rotate-key/`, `POST {id}/revoke/` | Replace the stored credential and require re-verification, or remove it and disable the runtime |

Start configured OpenRouter or Hugging Face account authorization with `POST /console/api/provider-connections/oauth/{provider}/start/` from a signed-in browser. The provider returns to `GET /console/api/provider-connections/oauth/{provider}/callback/`. These flows use session-bound PKCE. Token authentication cannot start them.

Credential values are write-only. The operator's approved endpoints and live authorization apply when saving and executing connections. Model tests and catalog refreshes can make real provider requests. Standalone diagnostics for managed local workspaces remain blocked until metered admission is available. See [LLM Runtimes and GGUF](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF-EN) and the [provider API contract](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/provider-connections.md#api).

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

The defaults allow 60 new runs per owner in 60 seconds and 100 unfinished runs (`pending`, `running`, `waiting_human`, `waiting_access`). These limits are separate from DRF throttling and LLM quotas. Replaying an existing idempotent command does not count as a new run.

DRF, FastAPI, and console error formats differ. For example, changed data when reusing a key may produce `400` in v2 and `409` in the console. Do not assume that all adapters use the same JSON envelope.

## Browser API and Service Endpoints

`GET /console/api/session/` returns session state and `csrf_token`. For writes, the browser sends the session cookie and `X-CSRFToken`. The console uses `/console/api/execute/` and its own `/console/api/runs/{id}/resume/`, `cancel/` and `events/` routes. The triage queue and confirmation use specialized routes and permissions. Changing a password through the console revokes the previous API token.

With `DEBUG=true` and `LOCAL_SAAS_ENABLED=true` in a local environment, the console exposes these additional routes under `/console/api/`.

| Path | Purpose |
| --- | --- |
| `accounts/register/`, `accounts/verify/`, `accounts/verification/request/` | Local account registration and one-time verification |
| `accounts/reset/request/`, `accounts/reset/confirm/` | Local password reset |
| `accounts/invitations/`, `accounts/invitations/accept/` | Role-scoped workspace invitations |
| `workspaces/`, `workspaces/{id}/`, `workspaces/{id}/members/` | Workspace administration within membership permissions |
| `trial/`, `trial/start/`, `trial/runs/{id}/resume/` | Check or start local trial access and resume a held run after restoring access |

`X-Workspace-ID` selects a workspace. The server still checks active membership, the requested action and the resource owner. Verification tokens travel through an encrypted local outbox in this rehearsal. See the [local onboarding route reference](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas.md#http-routes) for prerequisites, permissions and additional member, closure and export routes.

`/health/` checks the process; `/ready/` checks database connectivity. With `DEBUG=true`, `/api/v2/docs`, `/api/v2/redoc`, and `/api/v2/openapi.json` are available; these pages are disabled in the production configuration.

[FastAPI routes](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/fastapi/routers.py) · [Command limits](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/limits.py) · [Console routes](https://github.com/Artem7898/ai-agents-platform/blob/main/src/console/urls.py) · [FastAPI documentation mode](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/fastapi/application.py)
