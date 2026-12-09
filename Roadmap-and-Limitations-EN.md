# Implementation status and roadmap

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations) | **English**

This page separates implemented platform mechanisms from results that still
require a customer pilot or verification on the target hosting environment. The
source revision is
[`ff181cf`](https://github.com/Artem7898/ai-agents-platform/commit/ff181cf1ea900f51a93cc7a115f04151a128d160);
the documentation was checked on 9 December 2026.

## Implemented

| Area | Present in the code |
| --- | --- |
| Execution | Validated workflows, PostgreSQL queue, frozen configuration, checkpoints, leases/fencing |
| LLMs | AsyncOpenAI, runtime profiles, structured results, and bounded repair loops |
| Financial accounting | Physical-attempt accounting, tokens and reservations, owner quotas, internal subscriptions/invoices |
| Access | Token API, sessions/CSRF, owner scoping, and live checks before LLM/tool dispatch |
| Operator workflow | Pending queue, signed cursor, teams/memberships/assignments, and decision ledger |
| Triage | V1/V2, approval, distinct rejection/handoff, and an idempotent local sink |
| Local helpdesk | HMAC ingress, event/revision uniqueness, atomic event/run/outbox, and observation mode |
| External effects | Separate intent ledger, `unknown`, reconciliation, and versioned decisions |
| Data | New V2/webhook input minimization, sanitized diagnostics, and scoped run-content retention |
| Delivery | Patched dependencies, security CI, minimal runtime image, and native Windows scripts |

Each mechanism's details and boundaries are documented on its Wiki page. An
extension point does not mean a complete integration with every external vendor.

## Partial implementation and external prerequisites

| Area | Current state | Required next step |
| --- | --- | --- |
| Document search | Server-side owner profile and owner-only response validation | An index enforcing ACLs before fragment retrieval, with independent verification of that enforcement |
| Document revocation | New tool requests undergo current authorization checks | A policy and mechanism for revoking historical fragments in saved runs/responses |
| Draft replies | Existing LLM and condition nodes are available | A verified workflow with sources, versions, and human handoff when no suitable source exists |
| CRM | Schema-first building blocks | A chosen CRM, an allowed operation, and approval of target/version/content before writing |
| Retention | `run_content_only` for eligible completed records | Lifecycle management of provider payloads, indexes, caches, exports, and backups |
| Payments | Internal accounting, test/live scope, and manual confirmations | A real processor, its webhooks, reconciliation, and verification of monetary operations |
| GGUF | Portable llama.cpp pilot and model artifacts | Selected weights/digest, hardware, private endpoint, and measured budget |
| Windows | Native CI: PowerShell, Python, imports, hashes, and evaluator | Manual Windows 11 installation with Docker Desktop and the target model |

## Three principal weaknesses of the current pilot proposal

### 1. Quality and usefulness have not been measured on independent data

Synthetic tickets test contracts and recovery. They do not establish model
accuracy on a customer's tickets or prove that operators save time. Claiming
otherwise would be incorrect.

The next stage needs approved de-identified data, separate tuning and held-out
threads, labels, pinned model digest/prompt/schema, and real operator timings.
Use the [evaluator](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN)
and report per-category support, errors by language, escalations, every retry,
and unknown costs.

### 2. External-effect guarantees depend on the actual provider

The local sink and independent HTTP/SQLite receiver verify their own contracts.
They do not prove real email delivery or a write to a customer's helpdesk. An
absent record in a delayed log does not prove that a send was not accepted.

Before implementing a real adapter, choose the provider, verify webhook
signatures, account/resource/version binding, and the scope and lifetime of its
idempotency key. Obtain receipts and check delivery counts outside the
application's PostgreSQL. The current project decision is to retain a local
contract. See [Integrations](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN).

### 3. CI alone cannot establish operational readiness

Calling a deployment production-ready before checking its actual environment is
premature. CI does not configure TLS, trusted proxies, MFA, private
PostgreSQL/Redis, encryption, retention periods, or backup restoration. It also
does not measure throughput, latency, RPO/RTO, or business SLAs.

Required work includes [operational checks](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN),
least-privilege roles, approved data access, write disabling, a restore drill, and
a controlled return to manual processing. Windows additionally needs manual
acceptance of Docker Desktop and the local model.

## Suggested sequence for the next pilot

1. Deploy one isolated installation for one customer. Agree on permitted fields,
   model/processing location, retention, and responsible people.
2. Evaluate the real model on an independent sample. Illustrative targets from
   the plan are macro-F1 of 0.85, critical-category recall of 0.95, and a 25%
   reduction in median handling time. These are targets to agree on, not measured
   results.
3. Select one helpdesk and one outbound operation. Start in observation mode;
   allow approved writes only after verifying receipts and duplicate handling.
4. Exercise an incident: disable writes, revoke a key, restore the database,
   reapply erasures, and reconcile unfinished effects.
5. Expand RAG, draft replies, and CRM only after verifying permissions and pilot
   results.

The deployment owner makes the acceptance decision based on evidence, rather
than the model name or the repository's general description.

## Primary references

- [Security audit and implementation matrix](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/audits/security-roadmap-2026-12-09.md).
- [Recovery Safety / Evidence / UX audit](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/audits/recovery-evidence-ux.md).
- [Testing and evidence](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence-EN).
