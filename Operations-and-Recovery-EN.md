# Operations and Recovery

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery) | **English**

The web process, worker, and migration process must use a consistent release,
schemas, and database. A checkpoint supports recovery of execution state;
an operation through a third-party API requires separate idempotency and result
reconciliation. Readiness of a particular deployment is established through
operational acceptance.

## Deployment Components

| Component | Purpose |
| --- | --- |
| ASGI web | Console, API, and command persistence |
| `runworker` | Outbox consumption and graph execution |
| PostgreSQL | Runs, snapshots, checkpoints, events, outbox, and ledgers |
| Redis in production | Shared cache for login limits across processes |
| LLM/search/helpdesk | Separate services with their own permissions and SLAs |
| Exporters/alerting | Configured by the operator; metrics alone do not send notifications |

For production, use `config.settings.prod`, a random `SECRET_KEY` of at least
50 characters, PostgreSQL, explicit `ALLOWED_HOSTS`, HTTPS origins, and protected
credentials. TLS/proxy, MFA, private networking, encryption, and backup policy
must be verified in the target environment. See
[Security and Data](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data-EN).

The packaged image defaults to production settings and fails startup when
required configuration is missing or unsafe. Uvicorn starts with an empty
proxy allowlist. Behind a trusted reverse proxy, set `FORWARDED_ALLOW_IPS` to
the actual proxy addresses if client IP-based limits depend on forwarded IPs.
Configure that proxy to overwrite forwarded headers and prevent direct access
to the application. The local Compose setup explicitly selects development
settings. [Production settings](https://github.com/Artem7898/ai-agents-platform/blob/main/README.md#production)

## Deployment and Upgrades

1. Record the Git SHA, `uv.lock`, image ID/digest, and CI results. The web process
   and worker receive the same immutable image; dependencies must not update
   implicitly.
2. Verify the backup and a recent successful restore. Stop admitting new
   commands; shut down the previous workers gracefully. Do not mix an old worker
   with a new web process: old code does not understand new team/source permissions.
3. Run deployment checks and migrate once with the **migration** role. In a
   source installation, sync dependencies first and collect static files after
   the migration:

   ```bash
   export DJANGO_SETTINGS_MODULE=config.settings.prod
   uv sync --frozen --no-dev
   uv run --frozen python manage.py check --deploy
   uv run --frozen python manage.py migrate --noinput
   uv run --frozen python manage.py collectstatic --noinput
   ```

   In the packaged image, static files and dependencies are prepared at build
   time. Run management commands with the installed interpreter and the
   deployment's protected configuration:

   ```bash
   python manage.py check --deploy --settings=config.settings.prod
   python manage.py migrate --noinput --settings=config.settings.prod
   ```

4. Standard `migrate` applies the full dependency graph. The security roadmap
   release introduced `core/0001`, `triage/0002`, and `helpdesk/0001`.
   For existing side-effect operations, `0002` records the start of available
   transition history. The account hardening update adds
   `accounts/0002_distinguish_signup_activation`. Older inactive accounts
   may need review by a Django administrator before local verification can
   resume. [Account migration guidance](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas.md)
5. Start the web process and worker with the **application** database role and
   the same configuration. Check readiness, actual process versions, and a safe
   workflow. Verify V1 resumption before granting new team/source permissions.
6. Move the previous shared search URL into the owner's profile. Enable the new
   helpdesk in observation mode first, then separately permit confirmed writes.
7. Resume command admission after reconciliation, and monitor queue age, leases,
   errors, budgets, and external operations with unknown outcomes.

For source installations, add the AWS/GCP extras explicitly if using those
secret backends. The packaged image includes the extras and runs
`python manage.py` and `uvicorn` directly. Install or update dependencies
by rebuilding the image. [Configuration and secrets](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN)

If legacy tables were created outside migrations, compare the schema on a
restored copy first. `--fake-initial` is acceptable only after confirming that
the tables match; it does not fix incompatible columns. Do not reset the live
database to apply migrations.

## Database Role Separation

For a new, empty database, the provisioner runs a preflight by default:

```bash
uv run --frozen python deploy/postgres/provision_roles.py --migration-role agents_migrate --application-role agents_app
```

The connection is supplied through protected DBA libpq configuration. After
reviewing the result, a separate invocation with `--apply` creates new roles;
passwords are configured separately and are not printed. The script refuses
to operate on a nonempty database or existing roles. An existing deployment
requires a separate ownership migration plan tested on a copy.

`agents_migrate` owns the schema and the tables it creates. `agents_app` receives
the required DML and sequence privileges, but no DDL, superuser status, or
membership in the migration role. SQL privileges do not replace application
owner/team authorization.

```bash
uv run --frozen python manage.py deployment_security_report --process-label web --fail-on-unsafe-role
uv run --frozen python manage.py deployment_security_report --process-label worker --fail-on-unsafe-role
```

Run each command in the corresponding runtime with its application credential.
For the packaged image, drop the `uv run --frozen` prefix from these commands.
The report performs reads; the operator supplies the label, and the PID belongs
to the command itself. Use the image smoke test to verify actual web and worker
versions, production-default startup validation, and the absence of
`uv`, `pip`, and `ensurepip` at runtime. Check TLS and MFA in the target
deployment. [Image checks](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/security-dependency-checks.md)

## Queue, Leases, and Unknown Outcomes

These examples use a source installation. In the packaged image, invoke the
same management commands directly with `python manage.py`.

```bash
uv run --frozen python manage.py runworker
# Process one bounded batch for separate diagnostics:
uv run --frozen python manage.py runworker --once --batch-size 5
```

`--once` may execute real commands from the selected database. Do not use it
as a connection check against an unidentified environment. The default
`OUTBOX_LEASE_SECONDS` is `600`, `OUTBOX_MAX_ATTEMPTS` is `3`, and the default
polling interval is 1 second.

Command delivery is at least once. A crash after an external service accepts
a request may occur before the checkpoint is saved. Preserve the original
`run_id` and operation key. Do not create a new run or manually change
`processing` to `pending`, `unknown` to `failed`, or the checkpoint JSON.
First inspect attempts, leases, the journal, and recipient receipts.
Whether a retry is safe depends on the provider's contract.

HITL resumes through an authorized resume endpoint with the required `node_id`.
Changing a database status is not human approval. Cancellation does not roll
back an external effect that has already occurred; the current call stops on
timeout or at a permitted execution boundary. See
[Workflow Engine](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine-EN).

## Observability

| Check | What It Establishes |
| --- | --- |
| `/health/` | The web process responds |
| `/ready/` | The web process was able to check the database |
| `GET /api/v2/operations` | Staff token: queue/run aggregates and token usage |
| `monitor_effects --format json` | Read-only signals for external operations |
| `monitor_effects --format prometheus` | Text for integration with your monitoring |

None of these signals alone establishes that an idle worker is alive.
Configure monitoring of command age, expired leases, errors, budgets, and time
spent in `unknown`; assign an on-call operator and an external notification
channel. An SLA threshold does not authorize automatic resend. Payloads and
checkpoints are protected operational data; metadata-only diagnostics are
described in [Security and Data](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data-EN).

## Backup, Restore, and Deletion Journal

Use provider backups/PITR or a logical dump, encryption, and separate storage.
Prefer a protected libpq service/password file, with no password-bearing URL
in shell history:

```bash
# DBA-configured PGSERVICE; directory outside the working copy and app volume.
read -r -p 'Protected backup directory: ' PLATFORM_BACKUP_DIR
umask 077
PLATFORM_BACKUP_PATH="$(mktemp "$PLATFORM_BACKUP_DIR/agents-XXXXXXXX.dump")" &&
pg_dump --format=custom --file="$PLATFORM_BACKUP_PATH"
# Restore only into a separate database/service prepared in advance:
pg_restore --no-owner --dbname='service=agents_restore' "$PLATFORM_BACKUP_PATH"
```

Before enabling restored workers:

1. Verify the schema, migrations, owners/grants, snapshot versions, and stored runs.
2. Apply the agreed deletion journal and retention policy to restored data;
   handle the index, cache, and exports separately. `run_content_only` does not
   delete copies held by independent providers or in backups.
3. Reconcile unfinished external effects using the original keys and provider
   binding. Old outbox commands may reappear after a restore.
4. Run a safe workflow and recover an active V1 on an isolated copy; record
   actual RTO/RPO and authorization to enable writes.

A code rollback does not reverse migrations or third-party actions. Prefer
compatible changes and forward fixes; test old-code compatibility with the
schema and checkpoints on a copy. A verified recovery procedure for the target
hosting environment remains an operational responsibility.

## Sources

- [Main runbook](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/operations.md).
- [Target environment acceptance](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/security-operations.md).
- [PostgreSQL roles](https://github.com/Artem7898/ai-agents-platform/blob/main/deploy/postgres/README.md).
- [Worker and parameters](https://github.com/Artem7898/ai-agents-platform/blob/main/src/runs/management/commands/runworker.py).
