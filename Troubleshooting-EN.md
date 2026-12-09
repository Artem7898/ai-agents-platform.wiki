# Troubleshooting a local installation

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Troubleshooting) | **English**

Run the Linux commands below from the repository root after configuring `.env`
and installing frozen dependencies. First identify where web, worker, and
infrastructure run: natively, in the main Compose stack, or in dedicated triage
infrastructure. These modes use different addresses and databases.

## Check each layer

```sh
uv run --frozen python -m django --version
uv run --frozen python manage.py check
curl --fail-with-body http://127.0.0.1:8010/health/
curl --fail-with-body http://127.0.0.1:8010/ready/
```

`/health/` checks the HTTP application; `/ready/` checks the database. Successful
readiness alone does not establish worker availability, model availability, or
integration readiness. Inspect queue state separately.

## `Address already in use` / port 8000

Another process already owns the port. Do not terminate an unidentified process
to start the demo.

```sh
ss -ltnp '( sport = :8000 )'
uv run --frozen uvicorn config.asgi:application --host 127.0.0.1 --port 8010 --reload
```

Open `http://127.0.0.1:8010/console/`. The chosen port must be free; `--reload` is
for local development. The worker does not need a listening port:

```sh
uv run --frozen python manage.py runworker
```

## Docker cannot bind `127.0.0.1:5432`

A host PostgreSQL instance or another container is already listening. If that is
the intended database, use its configuration and an appropriate role. For an
isolated local lab, use the provided triage infrastructure:

```sh
docker compose -f deploy/triage/compose.yaml up -d postgres
docker compose -f deploy/triage/compose.yaml ps
```

It publishes PostgreSQL on `55433` with **development-only** credentials:

```sh
export DATABASE_URL='postgresql://triage:local-triage-only@127.0.0.1:55433/triage'
uv run --frozen python manage.py migrate
```

Web, worker, and CLI must use the same database and configuration. Inspect saved
settings before switching databases. Do not use `down -v` to fix a port conflict:
it deletes volumes containing data and model weights.

Windows infrastructure uses port `55434`; see
[Windows 11 installation](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11-EN).

## `Select an existing active operator with --operator`

`existing-username` in an old example is a placeholder, not an account. List active
users in the database actually used by the CLI:

```sh
uv run --frozen python manage.py shell -c "from django.contrib.auth import get_user_model; print('\n'.join(get_user_model().objects.filter(is_active=True).values_list('username', flat=True)))"
```

If no suitable user exists, create one using the supported command:

```sh
uv run --frozen python manage.py createsuperuser
```

Choose an existing operator:

```sh
read -r -p 'Django operator username: ' TRIAGE_OPERATOR
export TRIAGE_OPERATOR
```

If web sees the user but the CLI does not, compare their database configurations
first. Investigate before creating duplicate accounts.

## `Enable the explicitly local DEMO_TRIAGE_ENABLED setting first`

The feature is disabled by default. For an isolated demo:

```sh
export DEMO_TRIAGE_ENABLED=true
export OUTBOX_LEASE_SECONDS=15
export LLM_ALLOWED_BASE_URLS='["http://127.0.0.1:11435/v1"]'
```

Apply these settings to every participating process. For persistent local
configuration, put the values in a protected `.env` and restart web and worker.
The `15`-second lease is intended for a short demonstration.

## Missing `scenario.json` or `run.json`

This often follows a failed `seed` or `start`. Run the next command only after
the previous command succeeds. Use one session directory and an operator from
the current database:

```sh
mkdir -p deploy/triage/reports
TRIAGE_SESSION="$(mktemp -d deploy/triage/reports/session-XXXXXX)"
export TRIAGE_SESSION
```

The [triage walkthrough](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN)
shows the full sequence and extraction of the real `run_id`. `RUN_UUID` is not a
valid UUID. Do not edit statuses or checkpoints manually to bypass a failed step.

## `Real Ollama structured probe failed`

The runtime stays disabled until the model probe succeeds. Check connectivity,
available models, memory, and the structured-output probe response:

```sh
docker compose -f deploy/triage/compose.yaml exec -T ollama ollama list
curl --fail-with-body http://127.0.0.1:11435/api/version
```

Diagnose the V2 schema from the CLI:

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
    print(error.response.text[:2000])  # Local diagnostics; do not publish logs
except Exception as error:
    print(type(error).__name__, str(error))
else:
    print(result["validated_output"])
PY
```

Do not enable the runtime through a direct database update after a failed probe.
A real model needs its exact digest recorded and support for the required schema
version verified.

## The model requires more memory than is available

Downloaded file size is not the same as inference memory consumption. A
successful `ollama pull` does not prove that the model fits in RAM/VRAM.

If `qwen2.5:7b` does not fit, test a smaller model:

```sh
docker compose -f deploy/triage/compose.yaml exec -T ollama ollama pull qwen2.5:3b
```

Repeat the probe/seed with `--model qwen2.5:3b`. A smaller model cannot be assumed
to match a larger model's quality; evaluate classification separately.

## `/v1` returns 404 in the browser

Open `/console/triage/` on the **web application**, for example
`http://127.0.0.1:8010/console/triage/`. Ollama on `11435` serves an API rather than
the AgentOps console. Chat completions use `POST /v1/chat/completions`.

## The command was accepted, but the run stays `pending`

Check the separate worker, its database, and its revision. Web returns `202` after
persisting a command; this is not confirmation of a completed workflow. For local
diagnostics, process one bounded iteration:

```sh
uv run --frozen python manage.py runworker --once
```

Do not start an unrestricted worker for a controlled crash pilot while unrelated
commands share its database. The pilot supervisor uses a restricted scope.

## `outcome_unknown`, `429`, and unavailable search

| Symptom | Action |
| --- | --- |
| Unknown external outcome | Reconcile provider observations and current authorization; do not allow a blind retry |
| `429 execution_rate_exceeded` | Check the owner's rate limit, intervals, and idempotent replay |
| `429 execution_backlog_exceeded` | Check the active queue and permitted backlog; retry after conditions change |
| Search is disabled after an update | Configure `KNOWLEDGE_BASE_PROFILES` for the owner; the old global URL does not authorize search |
| CLI prints `cache_invalidation_connected` or a JSON log | This is program output; do not enter it as a shell command |

See [Quotas](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN),
[Integrations](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN),
and [Recovery](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN).
