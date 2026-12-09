# Ticket Classification and Operator Review

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide) | **English**

Triage is a ready-to-use scenario built on the shared workflow engine: a local model proposes a decision for a fictional ticket, an operator reviews it, and an authorized tool saves the confirmed result to a test HTTP receiver. The model's category alone does not authorize a write.

This page describes the implementation at the verified `main` revision listed on the [home page](https://github.com/Artem7898/ai-agents-platform/wiki/Home-EN). To set up the environment, follow the [Linux](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux-EN) or [Windows 11](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11-EN) guide.

## Scenario and Categories

```mermaid
flowchart LR
    A["Ticket: ticket_id, subject, text"] --> B["classify: structured JSON"]
    B --> C["approval: operator decision"]
    C --> D{"approved equals true?"}
    D -->|Yes| E["save_ticket: validation and local receipt"]
    D -->|No| F["Complete without writing"]
```

| Category | Type of Request |
| --- | --- |
| `Facturación` | Invoices, payments, duplicate charges, refunds |
| `Acceso` | Sign-in, passwords, authentication, account lockouts |
| `Soporte técnico` | Errors and features that do not work |
| `Otros` | Other requests |

For example, “Me han cobrado dos veces la misma factura” belongs to `Facturación`. Reference labels are stored separately from model input. Spanish, English, and Russian support depends on the selected model weights and must be evaluated separately from JSON validity.

## What Seeding Creates

`triage_demo seed` creates a managed Ollama runtime, an active agent with no allowed tools, and a new version of the `classify → approval → approved → save_ticket` workflow. The agent uses `temperature=0`; the saving tool is exposed through a separate server-owned graph node.

The runtime starts disabled. The command reads the Ollama version and model digest, performs a real structured-output probe using the selected schema, and strictly validates the response. Only a successful probe enables the runtime. A failure leaves it disabled and writes `probe-failure.json`; the command does not download weights or silently substitute a mock.

Seeding again creates a new version while preserving existing run definitions. The runtime, agent, and workflow UUIDs can then be inspected through the administrative APIs and interface. You do not need to create another agent manually for this scenario; the general creation process is described in [architecture](https://github.com/Artem7898/ai-agents-platform/wiki/Architecture-EN) and the [API reference](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN).

## Prepare the Local Scenario

You need an existing active Django user, PostgreSQL, and model weights already downloaded into Ollama. Web and worker must use the same configuration and database. The optional `deploy/triage/compose.yaml` provides isolated demo infrastructure: PostgreSQL on `55433` and Ollama on `11435`.

```bash
docker compose -f deploy/triage/compose.yaml up -d --wait
docker compose -f deploy/triage/compose.yaml exec -T ollama ollama pull qwen2.5:3b
```

`qwen2.5:3b` is an example candidate. RAM requirements depend on quantization and context size; successfully downloading weights does not establish that the model fits in available memory. If Ollama reports `model requires more system memory`, select a smaller model or allocate more memory. Repeating `pull` for the same model does not address this cause.

Configure a shared, protected `.env` using the [configuration example](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/deploy/triage/.env.example), preserving the existing file and access to the intended database:

| Setting | Value for an Isolated Demo |
| --- | --- |
| `DJANGO_SETTINGS_MODULE` | `config.settings.dev_postgres` |
| `DATABASE_URL` | The actual local PostgreSQL database for this demo |
| `DEMO_TRIAGE_ENABLED` | `true` |
| `LLM_ALLOWED_BASE_URLS` | `["http://127.0.0.1:11435/v1"]` |
| `DEMO_TRIAGE_SINK_URL` | `http://127.0.0.1:8010/api/demo/triage/sink/` |
| `DEMO_TRIAGE_SINK_TOKEN` | One random test secret shared by both processes |
| `BILLING_ENABLED` | `false` |
| `OUTBOX_LEASE_SECONDS` | `15` for a short crash proof |

Do not use the example's placeholder token in a running installation. Do not generate different sink tokens for web and worker. See [configuration and secrets](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN) for secret storage.

## Create and Start V2

Run the following Bash commands from the checkout root. The scenario is created only after a successful seed; a fresh directory keeps evidence from different runs separate.

```bash
set -euo pipefail
read -r -p 'Existing active Django username: ' TRIAGE_OPERATOR
export TRIAGE_OPERATOR
uv run --frozen python manage.py migrate
mkdir -p deploy/triage/reports
TRIAGE_SESSION="$(mktemp -d deploy/triage/reports/session-XXXXXX)"

uv run --frozen python manage.py triage_demo seed \
  --operator "$TRIAGE_OPERATOR" \
  --base-url http://127.0.0.1:11435/v1 --model qwen2.5:3b \
  --schema-version 2 --output "$TRIAGE_SESSION/seed"

uv run --frozen python manage.py triage_demo start \
  --operator "$TRIAGE_OPERATOR" --scenario "$TRIAGE_SESSION/seed/scenario.json" \
  --ticket ES-001 --output "$TRIAGE_SESSION/review"

TRIAGE_RUN_ID="$(uv run --frozen python -c \
  'import json,sys; print(json.load(open(sys.argv[1]))["id"])' \
  "$TRIAGE_SESSION/review/run.json")"
printf 'Created run: %s\n' "$TRIAGE_RUN_ID"
```

`start` processes only the new run until `waiting_human` and does not approve it automatically. Use the UUID from the result rather than the literal text `RUN_UUID`. If seeding fails, do not proceed to the next step.

Start web in another terminal using the same `.env`:

```bash
uv run --frozen uvicorn config.asgi:application --host 127.0.0.1 --port 8010
```

Open `http://127.0.0.1:8010/console/triage/` as the selected user. Ollama's `/v1` address is an API prefix; a browser `404` there is not a test of the platform interface.

Review the recommendation, select the final category or a negative outcome, and submit an explicit decision. Then process this specific run from the original terminal:

```bash
uv run --frozen python manage.py triage_demo_worker --run-id "$TRIAGE_RUN_ID"
```

## Decision Contracts

| Version | Model Output | Human Decision and Write |
| --- | --- | --- |
| V1 | `category`, `reason` | `ConfirmedCategoryV1` requires strictly `approved=true` and a category |
| V2 | `outcome`, `category`, `reason` | `confirm` permits a validated write; `handoff`/`reject` require `approved=false`, `category=null`, and a rationale |

In V2, the model can return `classify`, `handoff`, or `reject`. Every outcome goes through human review. An operator may explicitly classify a ticket that the model handed off for human attention.

The interface provides confirmation/correction and the V2 actions `Derivar a atención humana` / `Rechazar sin guardar`. A negative decision completes the current demo run and skips the save node. Handoff records an outcome for a manual process; it does not create another helpdesk queue or automatically deliver the ticket to another operator.

A separate internal owner-only path preserves strict rejection with `approved=false` for frozen V1 workflows: it follows the original branch without writing. It does not broaden `ConfirmedCategoryV1`, the public form, or delegated V1 permissions. The string `"false"` and the number `0` are not valid strict-false decisions.

## Queue and Team Access

The queue contains only runs awaiting a decision; completed runs appear in history. The signed cursor is bound to the user and scope. It provides stable pagination for an unchanged result set, rather than a snapshot of the entire queue's state.

An owner sees their own triage runs. Another operator needs active team membership and an active assignment for the specific run; `is_staff` alone does not grant triage access. Delegation does not expose workflow/runtime configuration or billing.

Grant access from a trusted administrative host using existing active accounts. `create-team` returns JSON with an `id` field; enter that UUID at the next prompt:

```bash
uv run --frozen python manage.py triage_access create-team \
  --owner "$TRIAGE_OPERATOR" --name 'Equipo de soporte'
read -r -p 'Created team UUID: ' TRIAGE_TEAM_ID
read -r -p 'Existing team operator username: ' TRIAGE_TEAM_OPERATOR
uv run --frozen python manage.py triage_access grant \
  --owner "$TRIAGE_OPERATOR" --team "$TRIAGE_TEAM_ID" --user "$TRIAGE_TEAM_OPERATOR"
uv run --frozen python manage.py triage_access assign \
  --owner "$TRIAGE_OPERATOR" --team "$TRIAGE_TEAM_ID" \
  --run-id "$TRIAGE_RUN_ID" --user "$TRIAGE_TEAM_OPERATOR"
```

To revoke access, run `triage_access revoke` with the same `--owner`, `--team`, and `--user`. An assignment without `--user` is available to active members of the specified team. The full [queue guide](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/triage-operator-queue.md) describes scope and decision conflicts.

A decision records the actor, run/command/assignment IDs, and input hash in the same transaction as its command. The worker rechecks authorization and the exact input. A command revoked before processing does not resume the run. After revocation, a new explicit decision and a new command key are required.

## Saving and Recovery

The saving adapter checks the frozen graph, model result, and stored approval; a caller-supplied `true` alone cannot replace these checks. The operation key `<run_id>:save_ticket:tool` comes from server context. The receiver atomically stores the first receipt; a repeat with the same content returns that receipt, while a changed payload is rejected.

The full V1 `triage_demo proof` is a separate Linux/WSL scenario using PostgreSQL, a real SIGKILL of its own worker, and a wait for lease expiry. It does not create a new run after the crash. This legacy command does not establish V2 recovery; see [testing and evidence](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence-EN).

## Model Quality

`evaluate_triage` evaluates supplied predictions against separate labels; it does not call an LLM. The 12 synthetic ES/EN/RU examples test the evaluator, rather than establishing a real model's macro-F1 or operator time savings. A pilot needs approved de-identified data, independent threads, the exact weights digest, prompt/schema fingerprints, and actual paired timing measurements.

Sources: [scenario](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/triage/scenario.py), [schemas](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/triage/schemas.py), and [saving tool](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/triage/tools.py). See also [integrations](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN) and [limitations](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations-EN).
