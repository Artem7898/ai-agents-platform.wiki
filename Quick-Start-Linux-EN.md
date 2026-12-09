# Quick Start: Linux

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux) | **English**

This setup runs PostgreSQL in a separate Docker Compose stack, with the web
process and worker in the working copy's Python environment. It is intended for
local development and synthetic data. Production setup is covered in
[Operations and Recovery](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN).

## Requirements

| Component | Requirement |
| --- | --- |
| Python | 3.12; `uv` can install the interpreter |
| uv | Support for the committed `uv.lock` |
| Node.js | Version 24 and npm to build the console |
| PostgreSQL | PostgreSQL is required for queue locking and recovery |
| Docker | Docker Engine and Compose v2 with `up --wait` support |
| Git | Fetching the source and identifying the version |

Check your installation: `git --version`, `uv --version`, `node --version`,
`docker version`, and `docker compose version`. A real LLM is not required to
sign in to the interface or run a workflow containing a single condition.

## 1. Working Copy and Dependencies

```bash
git clone https://github.com/Artem7898/ai-agents-platform.git
cd ai-agents-platform
if [ ! -f .env ]; then install -m 600 .env.example .env; fi
uv python install 3.12
uv sync --frozen --extra dev --python 3.12
npm --prefix frontend ci
npm --prefix frontend run build
```

An existing `.env` is preserved. Check which environment it belongs to before
continuing. For AWS/GCP Secret Manager, install the corresponding extras using
the [configuration guide](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN).
They are optional for a standard local setup.

## 2. Isolated PostgreSQL

The following commands use the supplied local Compose configuration in
`deploy/triage`: only the PostgreSQL service, on port `55433`, with database
`triage`. The database name does not restrict application functionality.
This command does not start Ollama.

```bash
docker compose -f deploy/triage/compose.yaml up -d --wait postgres
export DJANGO_SETTINGS_MODULE=config.settings.dev_postgres
export DATABASE_URL='postgresql://triage:local-triage-only@127.0.0.1:55433/triage'
uv run --frozen python manage.py check
uv run --frozen python manage.py migrate --noinput
uv run --frozen python manage.py collectstatic --noinput
uv run --frozen python manage.py createsuperuser
```

The password in this example is a public local Compose setting. A server needs
separate credentials and [separate database privileges](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data-EN).
Remember the actual username of the Django user you create. Use that username
and password to sign in to the console.

Environment variables take precedence over `.env`. **Repeat both `export` lines
in every web/worker terminal** so that the processes use the same database.
To preserve these settings between sessions, update the two parameters in your
local `.env`, then restart the processes together.

## 3. Separate Web and Worker Processes

First terminal, from the repository root:

```bash
export DJANGO_SETTINGS_MODULE=config.settings.dev_postgres
export DATABASE_URL='postgresql://triage:local-triage-only@127.0.0.1:55433/triage'
uv run --frozen uvicorn config.asgi:application --host 127.0.0.1 --port 8010
```

Second terminal:

```bash
export DJANGO_SETTINGS_MODULE=config.settings.dev_postgres
export DATABASE_URL='postgresql://triage:local-triage-only@127.0.0.1:55433/triage'
uv run --frozen python manage.py runworker
```

The web process stores commands and serves the API. The worker consumes the
outbox and executes the graph. A running web process alone does not establish
that queue processing works.

```bash
curl --fail http://127.0.0.1:8010/health/
curl --fail http://127.0.0.1:8010/ready/
```

`/health/` checks the web response; `/ready/` checks database availability.
Neither is a worker heartbeat. Open `http://127.0.0.1:8010/console/` and sign in
with the Django user you created. Browser sign-in does not require an API token.

## 4. Your First Workflow Without a Model

In a third terminal with the same environment variables, create a safe condition:

```bash
read -r -p 'Created Django username: ' PLATFORM_OPERATOR
export PLATFORM_OPERATOR
uv run --frozen python manage.py shell <<'PY'
import os
from django.contrib.auth import get_user_model
from src.workflows.models import Workflow

owner = get_user_model().objects.get(
    username=os.environ['PLATFORM_OPERATOR'], is_active=True,
)
flow, _ = Workflow.objects.get_or_create(
    owner=owner, name='First safe workflow', version=1,
    defaults={
        'nodes': [{'id': 'check', 'kind': 'condition',
                   'config': {'condition': {'path': 'input.enabled', 'op': 'truthy'}}}],
        'edges': [],
    },
)
print('Workflow UUID:', flow.pk)
PY
```

In the console, select **New run**, workflow `First safe workflow`, and input
`{"enabled":true}`. On the Runs / Traces page, verify the completed run,
condition result, and events. This checks the web → database → worker path
without an LLM, cloud charges, or external writes. Continue with the
[classification scenario](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN)
or the [Token API](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN).

## Ports and Shutdown

| Setup | Web | PostgreSQL | Ollama |
| --- | --- | --- | --- |
| This guide | `8010` | `55433` | Not running |
| Root `compose.yaml` | `8000` | `5432` | Not configured |
| Full triage Compose stack | Separate web process | `55433` | `11435` |

For `Address already in use`, inspect listeners with `ss -ltnp`. Choose an
available port and update the connection string accordingly; do not terminate
unidentified processes. For this web process, you can use `--port 8011`.
Stop your web/worker with Ctrl+C; stop infrastructure with
`docker compose -f deploy/triage/compose.yaml stop`. Volumes are preserved.
See [Troubleshooting](https://github.com/Artem7898/ai-agents-platform/wiki/Troubleshooting-EN).

## Sources

- [README and supported commands](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/README.md).
- [Isolated infrastructure](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/deploy/triage/compose.yaml).
- [Configuration template](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/.env.example).
