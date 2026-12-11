# What AI Agents Platform does

**English** · [Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Platform-Capabilities) · [Wiki home](https://github.com/Artem7898/ai-agents-platform/wiki/Home)

AI Agents Platform runs configured AI workflows with a persistent record of what happened. You can define an agent, choose the model and tools it can use, build a graph, run it with input, and review its result. A workflow can pause for a person to make a decision and continue from the same run after that decision. The browser console gives operators access to this process. The HTTP APIs give integrators access to definitions and execution commands.

## Build and inspect a workflow in AgentOps

Open `/console/` on your installation and sign in with an active Django account. The pages and actions available to you depend on your role, the selected workspace and the deployment settings.

| Console area | What you can do |
| --- | --- |
| Dashboard | See recent runs, queued work, run activity and reported use in the selected scope. |
| Agents | Create an agent, edit its instructions, select its runtime and exact model, and specify which registered tools the model may request. |
| Workflow Builder | Assemble a versioned graph, configure branches and limits, validate it, and queue a run with input. |
| Runs / Traces | Inspect status, permitted inputs and outputs, run events and invocation usage. Submit a pending approval or request cancellation when permitted. |
| Model Connections | Manage owner-scoped provider connections, rotate or revoke a credential, and inspect the catalog and probe results available for the connection. |
| Workspace (Espacio de trabajo) | View local onboarding, membership and trial controls when the local SaaS pilot is enabled. |
| Triage (Solicitudes) | Open the operator queue when the ticket triage demo is enabled. |
| Knowledge & Memory | See whether an owner-scoped search connection is configured. |
| Observability | Inspect operational signals. Authorized platform staff can also access aggregate backlog and lease statistics. |
| Billing & Usage and Settings | Review available billing records and manage profile and password. Staff-managed runtime settings require separate permissions. |

The console uses a Django session with CSRF protection for writes. External API clients authenticate with a Django API token. Changing a password through Settings revokes the previous API token and invalidates other browser sessions. The browser session that made the change stays signed in. [Console guide](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/console.md) · [API reference](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN)

## Accounts, workspaces and trial access

An operator can provision users through Django Admin. An isolated development deployment can also enable the local SaaS pilot with `DEBUG` and `LOCAL_SAAS_ENABLED`. The pilot exercises registration, local identity confirmation, password reset, invitations, and workspace enrollment. One-use messages live in an encrypted local outbox for a trusted operator to inspect. This flow tests the application contract locally and does not send email or verify ownership of an external mailbox.

Managed workspaces separate the resource and billing owner from the person taking an action. The owner controls definitions, execution, members, provider credentials and finance. Owners can export bounded workspace metadata and close a workspace. Closing blocks new work and retains its history and financial records. A workspace admin can manage definitions, ordinary membership and execution. An operator can review assigned triage work. A billing member can access permitted financial views and operations. Platform staff permissions remain separate. The server checks workspace membership and object scope, and the worker checks current access before execution.

After local verification, an eligible workspace can start one trial explicitly. The grant lasts 14 days from its UTC start time. Its run, physical LLM attempt, token, membership, workflow, concurrency and platform-cost limits are fixed at creation. The trial has its own admission and accounting rules. [Local SaaS guide](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas.md) · [Quotas and billing](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN)

## How execution works

A workflow is a validated directed acyclic graph. Available node types call a model, execute a registered tool, evaluate a condition or wait for human input. Definitions can limit execution steps, runtime duration, tool calls, repairs, total tokens and model output tokens. Ready nodes execute sequentially in the current engine.

1. The web process validates the request and access, then records the run, frozen definition and configuration snapshots, initial event and queue command in PostgreSQL.
2. A separate worker leases the command and executes the graph. It records checkpoints and run events as it proceeds.
3. An approval node pauses the run. An authorized caller can submit a decision for the waiting node, which queues continuation for the worker. A cancellation request is handled cooperatively at execution boundaries.
4. When a run completes, its permitted results and events are available in the console and through the API. Recoverable interrupted work can continue using the saved state and the worker lease rules.

For an integration, use `/api/v1/` for supported resource management and inspection. Use `/api/v2/` for execution, resumption, cancellation, status and paginated events. An accepted command means work was durably queued. Check run status and events to learn its outcome.

Tool batches are validated before dispatch. Agents can request tools from their configured allowlist. Registered tools are server code, and sensitive tools enforce their own object-level permissions. A model node can request a registered version of a structured output schema. The platform validates the response and can perform bounded repairs when configured and supported by the model. The result passed to later nodes can be a validated JSON object. [Workflow engine](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine-EN) · [Schema-first tools](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/schema-first-tools.md) · [Structured results](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/structured-results.md)

## Model runtimes and provider connections

Deployments can configure OpenAI, Ollama or compatible HTTP endpoints. Operators choose the allowed endpoints, models and capabilities. Owners can bring their own credential through a configured provider connection and secret store. Supported account authorization flows include OpenRouter and Hugging Face when configured by the operator. Credentials remain server-side. Connection responses and model catalogs expose metadata and controlled diagnostic results.

A catalog lists advertised models and available metadata. A targeted probe checks the selected model and the requested capabilities in the configured account. Probe availability depends on the workspace and provider. Managed workspaces restrict standalone diagnostics, which would otherwise sit outside workflow metering.

An owner can explicitly consent to a workflow fallback route with up to two compatible runtime/model targets. New runs freeze the route. A live revocation can still block access to a frozen destination. Fallback is limited to eligible transient transport failures after bounded retries. It stops after a stream has started or the conversation contains tool history. Each dispatched attempt is accounted for against the destination it actually used.

Local inference is available through an operator-provided Ollama or OpenAI-compatible service. The GGUF pilot documents a separate llama.cpp service, model artifact verification, network placement and capability checks. Select the exact model artifact and verify its structured output and tool support before depending on either. [Runtimes and GGUF](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF-EN) · [Provider connections](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/provider-connections.md)

## Review a support ticket

1. Configure an eligible runtime, then create an agent using the ticket classification schema.
2. Create a graph that asks the model to recommend a category and waits for an operator to decide.
3. Submit a fictional support ticket in the demo environment. The model recommendation appears with the waiting run.
4. An assigned operator reviews the recommendation and can accept or correct it. Triage V2 also represents rejection and handoff as separate outcomes.
5. The worker checks authorization and the saved decision before writing an approved result to the local receiver. The receiver deduplicates repeated deliveries, and the run records the outcome and receipt.

The demo uses a controlled local receiver. Knowledge search and helpdesk integration have their own contracts. Search uses an operator-configured, owner-scoped profile and bounded responses. The search service is responsible for document authorization. The local helpdesk intake verifies signed events and deduplicates repeated intake. The triage guide includes a separate worker-crash recovery exercise. [Triage guide](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN) · [Integrations](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN)

## Usage, limits and payment records

Usage accounting records each dispatched LLM attempt, including retries, repairs and fallback. It attributes attempts to the actual model and runtime and tracks reported tokens and optional cost estimates. When the provider supplies no reliable usage, the record remains unknown and relevant reservations stay in place until reconciled. Workflow limits, technical owner quotas, local trial grants and paid subscription admission are distinct controls.

Billing is disabled by default. When configured, the platform supports versioned monthly plans, paid calendar periods, internal invoices, and explicitly capped overage. Payment confirmation is a staff attestation of an external payment. Test and live records are separated. Using a real payment processor requires a separate integration and acceptance checks. [Quotas and billing](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN)

## Recovery, data and deployment

The PostgreSQL queue uses leases and fenced checkpoints to support at-least-once processing. External destinations need idempotency at the provider boundary. An optional external-operation pilot tracks intent, attempts, provider evidence and operator review. It can retain an uncertain outcome for reconciliation before any eligible retry. The included provider is a local simulator. The separate recovery exercises check the recorded requests and receipts as well as application state.

Web and worker run as separate processes from the same release. Start both for execution. `/health/` checks web liveness and `/ready/` checks database readiness. Use run/queue observations to assess the worker. The Docker image selects production settings by default and requires the corresponding configuration. The supplied local Compose deployment explicitly selects development settings.

Production acceptance includes trusted TLS and proxy configuration, database roles, secret storage, retention, monitoring and tested restore procedures. The current project demonstrates local paths and documented safeguards. Real provider behavior, document permissions in external systems and production service targets require deployment-specific verification. Use the repository security policy for private vulnerability reports. [Security and data](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data-EN) · [Operations and recovery](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN) · [Security policy](https://github.com/Artem7898/ai-agents-platform/blob/main/SECURITY.md)

This overview was checked against application revision [`7b75451`](https://github.com/Artem7898/ai-agents-platform/commit/7b7545196d1ec2823e6872d01e84a5ecaba7010d).
