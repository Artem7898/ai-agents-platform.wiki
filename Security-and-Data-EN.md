# Security, Authorization, and Data Lifecycle

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data) | **English**

The platform combines authentication, object-level checks, execution limits, and separate channels for application content and diagnostic metadata. These controls do not automatically secure a particular hosting environment: TLS, MFA, networking, keys, backups, and approval to handle customer data must be verified in the target environment.

Related pages: [configuration and secrets](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN), [API reference](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN), [operations](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN), and [verified results](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence-EN).

## Report a Vulnerability

Send a private report in English or Russian using the maintainer contact in the
[security policy](https://github.com/Artem7898/ai-agents-platform/blob/main/SECURITY.md).
Include the commit or image digest, affected component, relevant configuration,
and a minimal description of the impact. Keep report details out of public
issues and pull requests while disclosure is coordinated. Omit credentials and
customer data.

## Identity and Access Scope

| Surface | Identity and Boundary |
| --- | --- |
| Token API `/api/v1/`, `/api/v2/` | `Authorization: Token …`, active Django user; ambient browser cookies do not replace a token |
| Browser console `/console/` | Django session and CSRF for state-changing requests; API tokens and LLM keys are not passed to JavaScript |
| Definitions and ordinary run views | Regular users are limited to their own objects; staff have administrative access under each API's rules |
| Triage review | Owner, or an explicit assignment plus active membership; no staff shortcut |
| Management commands | Trusted administrative host with database access; `--owner`/`--operator` are not remote authentication |
| Local helpdesk ingress | Server-configured source, HMAC of the original bytes, bounded signature age; the payload cannot choose the owner, workflow, or URL |

Changing a password successfully in the console revokes the account's existing
API token and invalidates its other browser sessions. The session that changed
the password stays signed in. An API client that still needs access must use a
new token. [Console authentication](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/console.md#sign-in-and-permissions)

In the opt-in local onboarding pilot, a new signup starts inactive with a pending
activation. Local verification can activate only an eligible pending signup.
Clearing **Active** in Django Admin for an active user revokes outstanding
local verification and password-reset tokens. To cancel a signup that is already
inactive, use **Disable selected users and revoke local account tokens** in the
Users list. Review older inactive accounts before enabling them. The user can
then sign in and request a fresh verification token. A successful local
password reset also revokes existing browser sessions and the API token.
[Local account administration](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas.md)

An already owned Agent/Workflow cannot be transferred through an ordinary model save. For historical or imported ownership changes, reading a run also checks the frozen billing owner. Knowing another object's identifier does not authorize reading or modifying it.

Every tool is checked against the frozen node, current owner, and account activity. If the node references an agent, checks also cover its activity and both allowlists: frozen and current `tool_ids`. A server-owned `tool_exec` without an agent derives authorization from the frozen node's exact `tool_id`, rather than an agent list. Checks cover both explicit `tool_exec` and model-proposed Tool Calls. Fresh authorization of the executable node is checked before LLM reservation and physical dispatch. Transport retries repeat this check.

Revocation before dispatch blocks a call. It does not cancel a request that has already crossed the network boundary. Checks, leases, and fencing do not provide a universal exactly-once guarantee in an external service.

## Input and Budget Limits

| Setting | Default | Purpose |
| --- | --- | --- |
| `EXECUTION_MAX_BODY_BYTES` | `65536` | Limit for the command body and serialized JSON in the service |
| `EXECUTION_BODY_TIMEOUT_SECONDS` | `10` | ASGI body-read limit before parsing/dispatch |
| `EXECUTION_RATE_LIMIT` | `60` | Accepted new runs per owner over 60 seconds |
| `EXECUTION_MAX_PENDING_RUNS` | `100` | Owner's combined `pending`, `running`, `waiting_human`, and `waiting_access` runs |

Admission takes place in the run/outbox creation transaction under a PostgreSQL owner-row lock: different workflows belonging to the same customer share the limit. Idempotent replay is handled before new admission. Limits on accepted runs do not replace ingress protection against unauthenticated flooding or separate [LLM quotas](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN). Under WSGI, the server is responsible for the body-read deadline.

Operators can revoke tools through `TOOL_DISABLED_OWNER_IDS` / `TOOL_DISABLED_IDS`. The local helpdesk also has current source/write flags. The server configures these values; the model cannot select them through arguments.

## SQL and PostgreSQL

User-supplied filter values pass through the ORM as data. SQL parameterization and row authorization address different concerns and are tested by different scenarios. Public fields and operators must conform to fixed server contracts.

CI runs `scripts/audit_sql.py src config`: the AST gate tracks `raw`, `RawSQL`, `extra`, cursor calls, and several aliases, rejecting dynamic SQL and unparameterized placeholders. A static gate does not prove the absence of every SQL injection and does not replace review of dynamic imports or helper functions.

Deployment supports separate migration/runtime roles and a read-only privilege report. The runtime role must not be a superuser, own schemas/tables, or have DDL/escalation privileges. CRUD/sequence and negative DDL tests have run against a fresh isolated PostgreSQL instance; actual privileges in the target installation require separate verification.

```bash
uv run --frozen python manage.py deployment_security_report \
  --process-label web --fail-on-unsafe-role
```

Repeat the command in the worker environment using its application credential.
In the packaged image, run `python manage.py` directly for these management
commands. The PID belongs to the command itself and `--process-label` is
supplied by the operator. Use the image smoke check to verify the actual web
and worker runtime versions. [Database roles](https://github.com/Artem7898/ai-agents-platform/blob/main/deploy/postgres/README.md) · [Operations](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN)

## Application Content and Diagnostics

| Store/Channel | Permitted Content |
| --- | --- |
| Run/checkpoint/frozen snapshots | Operational content needed for recovery; access follows owner/resource authorization |
| Owner-authorized event API | Operational events and authorized snapshots; not a de-identified operational export |
| Diagnostic logging | Registered event code, opaque IDs, known states, trace/span IDs, bounded counters |
| Metadata-only export | IDs, status, event type/sequence, and timestamps without ticket/prompt/body/context |
| Receipts/deduplication identity | Stable operation identity and evidence of the first result, retained under a separate policy |

The logging allowlist excludes arbitrary text, headers, exception messages, traceback locals, and unknown fields. LLM/tool spans do not add automatic exception bodies; an LLM error retains its status without a description. Tracing is off by default. An external collector or independently installed auto-instrumentation agent needs its own capture-configuration review.

New V2 triage and local ingress retain only bounded `ticket_id`, `subject`, and `text`, masking recognized email/phone patterns before creating a run. Regex is not a complete DLP solution: names, addresses, specialized identifiers, and secrets require a customer policy. Existing V1 content and arbitrary user prompts are not automatically rewritten.

## Diagnostic Export

The command creates a new file and does not overwrite an existing one. POSIX permissions are `0600`; Windows file permissions are governed by the operating system.

```bash
read -r -p 'Existing run UUID: ' DIAGNOSTIC_RUN_ID
read -r -p 'Path for a new diagnostic JSON file: ' DIAGNOSTIC_OUTPUT
uv run --frozen python manage.py export_run_diagnostics \
  --run-id "$DIAGNOSTIC_RUN_ID" --event-limit 100 --output "$DIAGNOSTIC_OUTPUT"
```

This is administrative database access from the host, rather than a public endpoint. Do not substitute an unrestricted event/environment dump for this export.

## Retention: Start with a Dry Run

The policy is not enabled automatically. Agree on a retention period with the data owner; the example does not prescribe one.

```bash
read -r -p 'Numeric owner ID: ' RETENTION_OWNER_ID
read -r -p 'Agreed retention period in days: ' RETENTION_DAYS
uv run --frozen python manage.py retain_run_content \
  --retention-days "$RETENTION_DAYS" --owner-id "$RETENTION_OWNER_ID" --limit 100
```

After reviewing the result, applying the change requires a separate flag and an existing active staff operator:

```bash
read -r -p 'Staff operator for the agreed deletion: ' RETENTION_OPERATOR
uv run --frozen python manage.py retain_run_content \
  --retention-days "$RETENTION_DAYS" --owner-id "$RETENTION_OWNER_ID" \
  --limit 100 --apply --operator "$RETENTION_OPERATOR"
```

The command caps each batch at 1000, locks and rechecks runs, transactionally clears content from terminal records, and creates an append-only `ContentErasure` tombstone. It protects:

- active/waiting runs, execution tokens, and any lease;
- pending/processing commands;
- LLM reservations with unresolved usage;
- external operations whose outcome is not `accepted`.

IDs, deduplication keys, event metadata, financial accounting, and immutable receipts/operational ledgers are retained. Replaying an old command after content erasure does not create a new run under the occupied key; if payload comparison is no longer possible, the replay is rejected.

The operation's scope is **`run_content_only`**. It does not delete provider payloads, external helpdesk/index content, caches, existing exports, or backups. After restoring an old backup, subsequent erasures must be reapplied separately; this command does not replicate that erasure journal.

## Production Acceptance

Before handling customer data, agree on the processing map, LLM inference location, allowed fields, and retention for each copy. Verify private PostgreSQL/Redis networking, TLS, trusted proxies, HTTPS origins, secure cookies, MFA for privileged accounts, encryption, and a restore drill. Django admin does not supply MFA by itself.

```bash
uv run --frozen python manage.py check --deploy --settings=config.settings.prod
```

Shared Redis is required for production login limits; runtime admission also uses PostgreSQL. The `security.W021` preload decision must be agreed for the particular domain, rather than disabled to produce clean output. An isolated successful `check --deploy` does not verify actual TLS, Redis connectivity, MFA, or RPO/RTO.

[Tool authorization checks](https://github.com/Artem7898/ai-agents-platform/blob/main/src/agents/tool_access.py) ·
[Admission limits](https://github.com/Artem7898/ai-agents-platform/blob/main/src/api/limits.py) ·
[Privacy and retention](https://github.com/Artem7898/ai-agents-platform/blob/main/src/core/privacy.py) ·
[Operational acceptance](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/security-operations.md) ·
[Implementation boundaries](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations-EN)
