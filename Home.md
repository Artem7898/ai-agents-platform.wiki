# AI Agents Platform — technical documentation

**English** · [Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Home-RU)

**AI Agents Platform** executes AI workflows with persisted state, a background
worker, and controlled tool invocation. The web application accepts commands and
displays results; a separate worker executes the graph, saves checkpoints, and
continues the same run after a supported recovery.

This documentation is intended for integration developers, operators, and
operations engineers. It describes implemented mechanisms, setup procedures, and
the conditions that still need verification on a specific deployment.

[Explore the platform capabilities](https://github.com/Artem7898/ai-agents-platform/wiki/Platform-Capabilities-EN) for the complete operator and integrator overview.

## Where to start

| Task | Page |
| --- | --- |
| Run the application on Linux | [Linux quick start](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux-EN) |
| Install on Windows 11 | [Windows installation](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11-EN) |
| Create an agent and review a ticket | [Triage walkthrough](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN) |
| Understand the platform | [Architecture](https://github.com/Artem7898/ai-agents-platform/wiki/Architecture-EN) and [workflow engine](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine-EN) |
| Integrate over HTTP | [API reference](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN) |
| Prepare operations and recovery | [Operations](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN) |
| Assess readiness and remaining work | [Roadmap and limitations](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations-EN) |

## Core scenario

```text
Ticket → LLM category suggestion → operator decision
       → authorization and approval checks → local write
```

The demonstration uses fictional Spanish-language tickets. Support for other
languages and classification quality depend on the chosen model. A real Ollama
runtime requires downloaded weights and a successful probe of the selected JSON
schema; automated tests with a simulated provider do not evaluate model quality.

An approved decision is persisted. In V2, rejection and handoff are distinct
outcomes and do not authorize a write to the test receiver. Tickets awaiting a
decision appear in a dedicated queue; another operator requires an explicit
assignment to access them.

## Capabilities

| Area | Implemented mechanism | Documentation |
| --- | --- | --- |
| Browser console | Agent and workflow editing, run inspection, approvals and operational views | [Console](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/console.md) |
| Workspaces and trial | Opt-in local onboarding, role-scoped workspaces and a 14-day trial | [Local SaaS](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas.md) |
| Workflows | Validated DAG, conditions, limits, and frozen snapshots | [Workflow engine](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine-EN) |
| Background execution | PostgreSQL outbox, leases, fencing, and checkpoints | [Recovery](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN) |
| LLMs | AsyncOpenAI, managed runtimes, and capability checks | [LLM runtimes and GGUF](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF-EN) |
| Provider connections | Owner-scoped BYOK, optional account authorization, model probes and explicit fallback | [Provider connections](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/provider-connections.md) |
| Secrets | Server-side aliases, Vault/AWS/GCP, and TTL-based refresh | [Configuration and secrets](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN) |
| Operator workflow | Approval, V1/V2, queue, teams, and access revocation | [Triage](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN) |
| Integrations | Scoped search and a signed local helpdesk contract | [Integrations](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN) |
| Costs | LLM attempt ledger, reservations, quotas, and internal billing | [Billing and quotas](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN) |
| Data protection | Authorization checks, minimization, and metadata-only diagnostics | [Security and data](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data-EN) |
| Evidence | Crash scenarios, an independent receiver, and a verifier | [Testing and evidence](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence-EN) |

## Technology stack

| Component | Purpose |
| --- | --- |
| Python 3.12+ | Backend and worker |
| Django 5.2 LTS / Django REST Framework | Models, administration, CRUD, and sessions |
| FastAPI / Uvicorn | Asynchronous command API and ASGI |
| django-nova / Pydantic | Typed contracts and domain-model integration |
| PostgreSQL | Application database, command queue, state, and ledgers |
| React / TypeScript / Vite, Node.js 24 | AgentOps console and frontend build |
| Redis | Shared cache for production login limits |
| Ollama or an OpenAI-compatible endpoint | Separate inference service |

`uv.lock` pins exact backend versions; `package-lock.json` pins frontend
dependencies. Patched minimum versions include Django 5.2.20 and DRF 3.18.2.
Keep the frozen dependency installation when reproducing an acceptance scenario.

## User interface and routes

This Wiki uses `http://127.0.0.1:8010` for native execution.

| Path | Purpose |
| --- | --- |
| `/console/` | AgentOps console; Django session login |
| `/console/triage/` | Operator queue when the demo is enabled |
| `/console/side-effects/` | External-operation review when enabled |
| `/admin/` | Django administration |
| `/health/` and `/ready/` | Liveness and database availability |
| `/api/v1/` | Token API for definitions and ledgers |
| `/api/v2/` | Token API for execution, resumption, and events |

Ollama's `/v1` is an inference API prefix, not a user interface. The application's
standard Compose publishes port `8000`; the dedicated triage and Windows
infrastructure use their own ports. See the setup guides for exact commands.

## Status and boundaries

The repository includes PostgreSQL, browser and crash-recovery checks. The
[evidence guide](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence-EN) links each published result to
its source revision. Availability and deployment acceptance require their own checks.

Real email/helpdesk providers and automatic payment collection are not connected.
GGUF has a portable configuration; a real cloud pilot needs selected weights,
infrastructure, and a budget. Local command retries do not establish a universal
exactly-once guarantee in an external system. Full document ACLs, deletion across
systems, and production acceptance remain separate work items.

## Source code and demonstrations

[![AgentOps tutorial preview](https://raw.githubusercontent.com/Artem7898/ai-agents-platform/main/docs/presentations/agentops-guide-en-ru/preview.jpg)](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/presentations/agentops-guide-en-ru/agentops-demo-en-ru.mp4)

The 9:34 walkthrough includes English and Russian subtitles. It shows local onboarding, connection setup, agent and workflow editing, and a ticket reviewed by a person. It uses fictional data and simulated model and provider responses. [Video guide and chapters](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/agentops-video-guide.md)

- [Repository](https://github.com/Artem7898/ai-agents-platform) · [Source documentation](https://github.com/Artem7898/ai-agents-platform/tree/main/docs) · [Security policy](https://github.com/Artem7898/ai-agents-platform/blob/main/SECURITY.md)
- [Earlier short demonstration](https://youtu.be/JJQbyxYIONE) · [Author](https://github.com/Artem7898)

The home page and capabilities guide were reviewed against application revision [`7b75451`](https://github.com/Artem7898/ai-agents-platform/commit/7b7545196d1ec2823e6872d01e84a5ecaba7010d) on 11 December 2026.
