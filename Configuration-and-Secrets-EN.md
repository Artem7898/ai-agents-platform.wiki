# Configuration and Secret Management

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets) | **English**

Web and worker processes must use the same application version, PostgreSQL database, and coordinated access settings. Pydantic Settings loads configuration from the process environment and the root `.env` file. Environment variables take precedence; empty values are ignored. Lists and dictionaries use JSON rather than delimiter-separated strings.

## Settings Profiles

| Module | Purpose |
| --- | --- |
| `config.settings.dev` | Local development; the default database fallback is SQLite. |
| `config.settings.dev_postgres` | Local operation with PostgreSQL. |
| `config.settings.test` | Tests; `DATABASE_URL` selects a separate PostgreSQL database. |
| `config.settings.prod` | Production settings that reject unsafe required configuration. |

PostgreSQL is required for parallel workers and lock verification. SQLite cannot establish concurrent execution guarantees. Start with [Linux Installation](https://github.com/Artem7898/ai-agents-platform/wiki/Quick-Start-Linux-EN) or [Windows 11](https://github.com/Artem7898/ai-agents-platform/wiki/Installation-Windows-11-EN).

The packaged Docker image defaults to `config.settings.prod` and refuses to
start without a valid production secret key, PostgreSQL URL, and allowed hosts.
The local Compose file explicitly selects the development PostgreSQL profile.
Dependencies are installed when the image is built. The final runtime omits
`uv`, `pip`, and `ensurepip`; run `python manage.py` and `uvicorn` directly
in the packaged image. [Production setup](https://github.com/Artem7898/ai-agents-platform/blob/main/README.md#production) · [Image checks](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/security-dependency-checks.md)

## Main Environment Variables

| Setting | Default | Meaning |
| --- | --- | --- |
| `DJANGO_SETTINGS_MODULE` | Production in the packaged image | Set the profile explicitly for source installations and other entry points. |
| `SECRET_KEY` | Unsafe development value | Production requires a random key of at least 50 characters. |
| `DATABASE_URL` | Local SQLite | Production accepts a PostgreSQL URL; separate migration and runtime database roles are recommended for deployment. |
| `ALLOWED_HOSTS` | `['localhost','127.0.0.1']` | Production requires explicit non-local hostnames without `*`. |
| `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS` | `[]` | Explicit origins; deployment checks require HTTPS without wildcards. |
| `REDIS_URL` | Empty | Without it, the cache is process-local. Shared production login limits require Redis. |
| `NOVA_TRACING_ENABLED` | `false` | Enable external tracing after reviewing the data policy. |
| `TRUST_PROXY_HEADERS` | `false` | Lets Django trust the HTTPS forwarding header only when the trusted proxy overwrites it and blocks direct access. |
| `FORWARDED_ALLOW_IPS` | Empty in the packaged image | Uvicorn's trusted proxy addresses. Set explicit proxy addresses if client IP-based limits depend on forwarded addresses, and have the proxy overwrite forwarded headers. |
| `OUTBOX_LEASE_SECONDS` | `600` | Command lease duration; 3–86400 seconds allowed. |
| `OUTBOX_MAX_ATTEMPTS` | `3` | Maximum command attempts; range 1–100. |

`prod` enables secure cookies, configurable HTTPS redirection, HSTS, and security headers. It does not provision TLS, MFA, a private network, backups, or Redis. Deployment verification is described in [Operations](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN). The HSTS preload warning `security.W021` requires a decision for the specific domain.

## Limits and Disabled Features

| Setting | Default | Scope |
| --- | --- | --- |
| `EXECUTION_MAX_BODY_BYTES` | `65536` | Bytes in an HTTP command and serialized service input. |
| `EXECUTION_BODY_TIMEOUT_SECONDS` | `10` | ASGI deadline for reading a command body. WSGI requires a server timeout. |
| `EXECUTION_RATE_LIMIT` | `60` | Accepted runs per owner over the preceding 60 seconds. |
| `EXECUTION_MAX_PENDING_RUNS` | `100` | Total owner backlog in `pending`, `running`, `waiting_human`, and `waiting_access`. |
| `BILLING_ENABLED`, `BILLING_MODE` | `false`, `test` | Subscription accounting is not enabled automatically. |
| `LOCAL_SAAS_ENABLED` | `false` | Opt-in local account and trial rehearsal. It requires `DEBUG` and `LOCAL_ACCOUNT_OUTBOX_KEYS` for encrypted notifications. |
| `DEMO_TRIAGE_ENABLED` | `false` | Local demonstration and its sink. |
| `HELPDESK_LOCAL_ENABLED` | `false` | Signed local helpdesk ingress. |
| `SIDE_EFFECTS_ENABLED` | `false` | Separate external-operation ledger. |
| `SIDE_EFFECTS_POLICY` | `strict` | A missing receipt does not authorize a retry. |
| `KNOWLEDGE_BASE_PROFILES` | `{}` | Explicit owner-scoped search profiles. The old global URL does not authorize search. |

Run execution limits, LLM quotas, and paid periods are separate mechanisms. See [Quotas and Billing](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN). After editing `.env`, coordinate restarts of the affected web and worker processes.

## Store an Alias Instead of a Key in the Database

A managed runtime stores `secret_ref`, not an API key. The server maps the alias to one backend and locator. Local `LLM_RUNTIME_SECRETS` values are parsed as `SecretStr`; the populated dictionary remains in protected configuration only.

All three backends can be used together. For example, `LLM_SECRET_BINDINGS` can contain:

```json
{
  "vault-team": {"backend":"vault","path":"ai-agents/team-a","field":"api_key"},
  "aws-team": {"backend":"aws","secret_id":"ai-agents/team-b","field":"api_key"},
  "gcp-team": {"backend":"gcp","project":"123456789012","secret_id":"team-c-llm","field":"api_key"}
}
```

In `.env`, put the JSON in a single value on one line. These are example locators, not existing secrets. When an alias is present in external bindings, a retrieval failure does not fall back to the local dictionary or the global key.

| Backend | Configuration and permissions |
| --- | --- |
| Vault KV v2 | HTTPS `LLM_VAULT_URL`; mount defaults to `secret`; namespace is optional. Exactly one bootstrap credential: `LLM_VAULT_TOKEN_FILE` or `LLM_VAULT_TOKEN`. |
| AWS Secrets Manager | SDK credential chain and `LLM_AWS_REGION` when needed. Restrict the read policy to the specified secret IDs. |
| Google Secret Manager | Application Default Credentials; set the project as a numeric project number. Restrict access to the required secrets and versions. |

The packaged image includes the AWS and GCP SDK extras. In a source installation,
install the extras in the environment used by both processes:

```sh
uv sync --frozen --extra aws --extra gcp
```

For development with all extras, use `uv sync --frozen --all-extras`. The application does not create IAM policies, perform Vault login or renewal, or create the secret itself. Give search a separate read-only key; keep helpdesk signing and sink-write keys separate as well.

## Key Rotation and Emergency Revocation

| Setting | Default | Boundary |
| --- | --- | --- |
| `LLM_SECRET_CACHE_TTL_SECONDS` | `30` | Positive-result cache, 0–300 seconds; zero retrieves the value before each client lease. |
| `LLM_SECRET_CACHE_MAX_ENTRIES` | `128` | Between 1 and 1024 entries per process. |
| `LLM_SECRET_TIMEOUT_SECONDS` | `5` | Secret retrieval timeout, 0.1–30 seconds. |

A run freezes the endpoint, model, and alias; the key value is resolved at dispatch. A new secret version is used after refresh, while an already dispatched request retains its leased client. An unsuccessful refresh after TTL blocks new requests. The external secret can change without rewriting the frozen workflow.

For routine rotation: create a new key → temporarily accept both old and new keys at the provider → update the secret value behind the existing alias → wait for TTL and active requests to finish → revoke the old key and verify rejection. Changes to the environment or locator require process reconfiguration.

For emergency revocation, first disable the live runtime/source or remove the active database permissions. A positive cache means that revoking backend IAM alone may be insufficient before TTL expires. Revocation cannot recall a network request already sent.

Agents with `runtime_id: null` use the legacy global `OPENAI_API_KEY` / `OPENAI_BASE_URL`; external rotation of managed aliases does not apply to them. Assign a managed runtime to use that mechanism.

## Verifiable Sources

- [All EnvSettings and defaults](https://github.com/Artem7898/ai-agents-platform/blob/main/config/settings/base.py).
- [Production validation](https://github.com/Artem7898/ai-agents-platform/blob/main/config/settings/prod.py).
- [Image build and runtime settings](https://github.com/Artem7898/ai-agents-platform/blob/main/Dockerfile).
- [Backend contracts, IAM, and rotation procedure](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/secret-manager.md).
- [Local account and trial configuration](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/local-saas.md).

Next: [LLM and GGUF](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF-EN) · [Integrations](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN) · [Security and Data](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data-EN).
