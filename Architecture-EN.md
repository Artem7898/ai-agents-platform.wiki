# Platform Architecture

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Architecture) | **English**

AI Agents Platform combines Django, FastAPI, and a separate command worker in one application. PostgreSQL stores definitions, runs, checkpoints, and the command queue. This allows processing to recover after a worker stops, but does not replace an external service's guarantees when a request is sent again.

The application behavior described here was checked against [`7b75451`](https://github.com/Artem7898/ai-agents-platform/tree/7b7545196d1ec2823e6872d01e84a5ecaba7010d). Local contracts and recovery checks apply to their tested setup and revision. A real helpdesk and email provider still need acceptance on the target deployment. See [Platform Capabilities](https://github.com/Artem7898/ai-agents-platform/wiki/Platform-Capabilities-EN) for the current scope.

## Components and Data Flow

```mermaid
flowchart LR
    Browser["Browser: React Console"] -->|"Session and CSRF"| Web["Shared ASGI web application"]
    Client["API client"] -->|"Authorization: Token"| Web
    Web --> Django["Django: CRUD, Console, Admin"]
    Web --> FastAPI["FastAPI: /api/v2/ commands"]
    Django --> Services["Shared domain services"]
    FastAPI --> Services
    Services --> DB[("PostgreSQL")]
    Worker["Separate runworker"] -->|"Claim, lease, checkpoint"| DB
    Worker --> LLM["AsyncOpenAI: Ollama or a cloud runtime"]
    Worker --> Tools["Authorized tools"]
    Tools --> External["External service or local test store"]
    Services --> Cache[("Redis: shared cache and login limits")]
    Secrets["Server-side secret resolution"] --> LLM
```

The web application accepts a command and saves it to the outbox. The worker retrieves the command from the same database and executes the workflow. If only the web process is running, a new run may remain `pending`.

### ASGI Routing

| Path | Handler | Purpose |
|---|---|---|
| `/api/v2/…` | FastAPI | Execute, resume, cancel, events |
| `/api/v1/…` | Django REST Framework | Definitions and resource reads |
| `/console/…` | Django and React | User console |
| `/console/api/…` | Django | Console API with session authentication and CSRF |
| `/admin/` | Django Admin | Administration |
| `/health/` | Django | Process liveness without a database check |
| `/ready/` | Django | Database availability check using `SELECT 1` |

The shared entry point is `config.asgi:application`. Django initializes before the ORM-backed FastAPI routes are imported. The outer ASGI wrapper bounds request bodies and applies HTTP security settings. WebSocket connections are closed; workflow events are available through bounded polling rather than WebSocket or SSE.

Sources: [ASGI dispatcher](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/config/asgi.py), [Django URLconf](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/config/urls.py), [HTTP security](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/api/security.py).

## Domain Modules

| Module | Responsibility |
|---|---|
| `src/agents` | Agent definitions, AsyncOpenAI client, tool registry and permissions |
| `src/workflows` | DAG validation, limits, server-side output schema registry |
| `src/runs` | Runs, snapshots, checkpoints, events, outbox, and executor |
| `src/runtimes` | LLM runtimes, provider connections, model routing, and server-side secret resolution |
| `src/accounts`, `src/saas` | Opt-in local identity, workspace membership, and command authorization |
| `src/trials` | Managed workspace trial limits, execution admission, and access holds |
| `src/usage` | Accounting for physical LLM attempts, tokens, quotas, and usage rates |
| `src/billing` | Subscriptions, periods, invoices, and payment records through a shared layer |
| `src/triage` | Ticket classification, typed confirmation, team, and queue |
| `src/helpdesk` | Optional local contract for signed ticket intake |
| `src/side_effects` | External operation lifecycle, uncertain outcomes, and reconciliation |
| `src/core` | Shared checks, operational logs, and scoped data deletion |
| `src/api`, `src/console` | HTTP adapters and user interface |

## What PostgreSQL Stores

| Object | Role |
|---|---|
| `Agent`, `Workflow` | Editable definitions with an owner |
| `WorkflowRun` | Status, input, output, frozen definitions, and checkpoint |
| `RunEvent` | Ordered event journal with a unique sequence number within the run |
| `OutboxMessage` | Command, attempts, availability time, lease, and ownership token |
| `SaasRunScope`, `SaasCommandAuthorization` | Immutable workspace and owner for a scoped run, plus the actor and action for each queued command in that scope |
| `TrialGrant` | One trial per workspace with frozen dates and limits and persistent usage counters |
| LLM usage and billing records | Consumption and financial records, separate from workflow status |
| `ExternalOperation` | External action intent, result, and evidence state |

New events are saved in `RunEvent`. The legacy `WorkflowRun.events` JSON field remains for compatibility and is not the primary journal for new events.

Sources: [run models](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/models.py), [external operation models](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/side_effects/models.py).

## Run Creation Transaction Boundary

When accepting `execute`, the shared service:

1. Checks workflow visibility, input data, and admission limits.
2. Processes `Idempotency-Key`, if provided.
3. Captures snapshots of the workflow, agents, runtimes, and output schemas.
4. Creates `WorkflowRun`, the initial event, and the outbox command in one transaction. For a managed run, the same transaction records its workspace scope and the actor who requested the command.

A failure before commit does not leave a run without its command. A successful HTTP `202` means that the command was accepted; business process completion must be checked through the run's state and result.

Admission of new runs for one owner is serialized through a lock on the user row, including across different workflows. This is separate from token limits, subscription quotas, and the provider's external rate limit.

Repeating the same command with the same key and data returns the existing run. Changed data with the previous key is rejected. Without a key, two `execute` requests may create two separate runs.

Sources: [command services](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/services.py), [admission limits](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/api/limits.py).

## Configuration Snapshots and Current Permissions

Snapshots keep existing runs on their saved definitions. The worker checks current permissions when processing those runs.

- Ownership and runtime assignment are checked when the run is created. New runs freeze the selected provider/model and any explicitly configured fallback destinations. The worker checks current endpoint and credential authorization before dispatch.
- Tool calls are constrained by the registry, the agent's allow-list, and current authorization checks.
- Delegated triage confirmation is checked when the command is queued and again before the worker resumes execution.
- Secrets are resolved on the server through authorized references; plaintext keys are not required in a workflow, browser, or snapshot.

In the opt-in local SaaS mode, `X-Workspace-ID` selects a workspace. The server checks active membership and permission for the requested action. Resource and billing ownership stays with the workspace owner. The authenticated user remains the actor. The worker checks the recorded actor and current entitlement when claiming a command. The executor rechecks authorization before LLM and tool calls. On explicit enrollment, existing runs are recorded as a fixed historical set. A new managed run requires a valid workspace scope. [Workspace authorization code](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/saas/access.py) · [Trial policies](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/local-saas.md)

A definition's `version` is an explicit field. Editing a record does not, by itself, create a new immutable version. A reproducible release requires a separate version and preservation of the Git SHA, snapshots, and model digest.

See [Workflow Execution and Recovery](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine-EN), [Configuration and Secrets](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN), and [Security and Data](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data-EN).

## Worker, Leases, and Recovery

The worker claims an available outbox command under a lock, receives a new execution token, and periodically renews the lease. The same token links the command and the run. A late handler that has lost its lease must not save a checkpoint or acknowledge the command on behalf of its successor.

After a worker stops, a command whose lease has expired can be processed again. The saved checkpoint identifies the nodes that have already completed. Redis is not the workflow queue: the queue and its ownership are stored in PostgreSQL.

Command delivery can repeat. There is an uncertainty window between an external service accepting a request and the checkpoint being committed. Such an action requires a stable operation key, a provider deduplication contract, and/or independent verification of the result. A PostgreSQL status alone is insufficient.

Details: [Operations and Recovery](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN), [Testing and Evidence](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence-EN). Code: [outbox](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/outbox.py), [persistence](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/persistence.py).

## Security and Deployment Boundaries

| Boundary | Current behavior |
|---|---|
| External API | DRF token, active user validation, and access scope checks |
| Browser | Django session; CSRF for state-changing requests |
| Administration | Staff access to administrative operations; specialized review permissions are checked separately |
| LLM endpoint | Configured runtime, URL restrictions, and server-side secret retrieval |
| Execution data | Inputs, outputs, and context may contain business data; access must be restricted |
| Uncertain external action | Hold/reconciliation/review instead of unconditional retry |

Web and worker run as separate processes using a coordinated application version and one database. The final image defaults to production settings. Local Compose selects development settings explicitly. Recovery checks require the same database and compatible schema/code versions. Changes to permissions or queue formats must account for workers that are already running; an old process does not automatically acquire new checks.

The `/ready/` health check confirms only database connectivity. It does not establish Ollama availability, correct operation of every tool, remaining quota, or worker execution.

Start with the [Linux Quick Start](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux-EN) or [Windows 11 Installation](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11-EN). Current limitations and integrations that have not yet been verified are listed in the [Roadmap and Limitations](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations-EN).
