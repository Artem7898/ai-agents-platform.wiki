# LLM Accounting, Quotas, and Billing

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas) | **English**

The platform implements inference-attempt accounting, technical quotas, an opt-in local workspace trial, and subscriptions with capped paid overage. A payment integration is still needed for actual charges, hosted checkout, verified callbacks, recurring collection, taxes, and refunds.

## Accounting and Access-Control Layers

| Layer | What it limits or records |
| --- | --- |
| Run execution limits | Steps, tools, time, and token budget for a specific workflow |
| `OwnerQuota` | Technical owner limits within a fixed time window |
| `LLMInvocation` and `LLMRate` | Physical LLM attempts, measured tokens, and optional provider-cost estimates |
| Managed local trial | Workspace access with frozen time, usage, concurrency, and platform-funded cost limits |
| Subscription and invoices | A paid calendar period, included quantities, and a consented retail overage cap |

Provider cost estimates, subscription prices and invoices are tracked separately. The usage ledger, technical quotas and managed workspace admission still apply when billing is disabled.

## Account for Every Attempt

A workflow creates a record before each actual request, including transport retries, repairs of invalid structured or tool outputs, and permitted fallback attempts. `logical_call` links attempts within a node and `attempt` distinguishes individual provider requests. A quota-rejected attempt is recorded without dispatch. The ledger meters calls made with workflow invocation context. Standalone `LLMService` calls remain outside that context.

The ledger stores identifiers, state, counters, and estimated cost; it does not store prompts, completions, tool arguments, API keys, or raw provider errors. Accounting ownership is frozen from the run's `billing_owner`: changing the workflow owner does not transfer historical records to another user.

| Token API | Purpose |
| --- | --- |
| `GET /api/v1/llm-calls/` | Attempts; filters include `run_id` and `billing_period_id` |
| `GET /api/v1/llm-calls/{id}/` | Current state of one attempt |
| `GET /api/v1/llm-quotas/` | Quota policies |
| `GET /api/v1/llm-quota-windows/` | Time-window counters |
| `GET /api/v1/llm-rates/` | Visible estimated-rate versions |

`Authorization: Token <key>` is required. Ordinary owners read their own records; staff can inspect all records. Lists use limit/offset with a maximum `limit=200`. The `/api/v2/runs/{id}/events` API exposes `llm.reserved`, `llm.dispatched`, `llm.finalized`, `llm.quota_denied`, and `llm.reconciled`; read the current accounting record through the ledger API.

## Technical Quotas

Staff creates a policy through `POST /api/v1/llm-quotas/`; replace `42` with the actual owner ID:

```json
{"owner":42,"request_limit":500,"token_limit":1000000,"period_seconds":86400,"enabled":true}
```

An owner has at most one policy. `null` removes the limit for that dimension; a missing or disabled policy removes owner-quota admission enforcement while retaining accounting and execution limits. A policy's owner and window duration are immutable after creation. Lowering a limit does not reset counters.

Windows are anchored to the policy's `created_at` and follow elapsed time in UTC. The default of 86,400 s defines a fixed window, not a calendar day or subscription month. Old reservations retain their original window after a new one opens.

Before dispatch, the platform reserves one attempt and an input estimate plus an output bound. PostgreSQL row locks serialize concurrent admissions. A request is counted at dispatch; every retry needs a new reservation. Actual token usage exceeding the estimate is preserved in full and can block subsequent attempts. This is not an exact cap on the external provider's invoice.

The run's `max_tokens` budget includes measured tokens **and unresolved reservations** through the ledger, across retries and restarts. Checkpoint `usage.total_tokens` contains reported totals; `usage.budget_tokens` includes holds and can be larger.

## Unknown Outcomes and Reconciliation

`null` token counts mean unknown usage, not zero cost. A timeout, provider error, or worker crash does not prove that no request was sent. An uncertain reservation remains held until reconciliation; a request definitely cancelled before dispatch can release it.

Staff calls `POST /api/v1/llm-calls/{id}/reconcile/` **after independently checking** provider records. Example measured-data format:

```json
{"prompt_tokens":120,"completion_tokens":30,"total_tokens":150}
```

If the operator has established that the request was never sent, use `{"not_sent":true}`. Do not enter guessed token counts to unblock a quota. Reconciliation is prohibited during an active execution lease, does not overwrite known usage, allows an identical repeated decision, and rejects a conflict. There is no blanket reset; retain the reconciliation evidence in a protected external audit record.

`LLMRate` is an immutable Decimal rate version per million input/output tokens for a runtime and model, with an effective timestamp. Admission freezes the version. Without a rate, cost is `null`; without a reliable input/output split, cost is also unknown. Cached/reasoning/batch pricing and reconciliation with the provider's actual invoice require separate support.

## Managed Local Trial

The local rehearsal requires `DEBUG=true` and `LOCAL_SAAS_ENABLED=true`. A locally verified workspace owner starts one trial explicitly. The grant lasts exactly 14 × 24 hours in server UTC, and repeat start requests return the original grant. The grant freezes its dates and policy.

| Setting | Default |
| --- | --- |
| `TRIAL_RUN_LIMIT` | 200 accepted runs |
| `TRIAL_CALL_LIMIT` | 1,000 physical LLM attempts |
| `TRIAL_TOKEN_LIMIT` | 200,000 tokens |
| `TRIAL_MEMBER_LIMIT` | 3 active members |
| `TRIAL_WORKFLOW_LIMIT` | 1 workflow definition |
| `TRIAL_CONCURRENT_COMMAND_LIMIT` | 1 executing command |
| `TRIAL_PLATFORM_COST_LIMIT_MINOR` | 500 USD minor units of platform-funded inference cost |

Physical retries, repairs, and fallback use separate reservations. Unknown usage retains its hold until reconciliation. Platform-funded cloud attempts require a known USD rate. BYOK charges belong to the customer's provider account, while trial request/token limits and expiry still apply. Local Ollama attempts also count. The workflow limit applies to creation and preserves existing definitions.

Managed admission applies even when `BILLING_ENABLED=false`, including workflows with tools and no LLM call. For an eligible workspace, a qualifying paid period in the configured mode takes precedence. Otherwise, the local grant supplies access while it remains valid. The trial creates no invoice, payment receipt, or `paid_at` value. Usage settlement remains tied to the original grant after expiry or after new work moves to an existing paid period.

The worker checks live actor access and entitlement again before dispatch. After a policy refusal, use the explicit access-resume action for the same `waiting_access` run once access is restored. It keeps the checkpoint and operation IDs. A run waiting on a human decision does not occupy an executing command slot. Standalone managed test and catalog refresh requests are blocked until those attempts can be metered. Legacy provider routes retain their existing contract, and credential removal remains an owner-only operation.

See [local onboarding, trial, and access controls](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/local-saas.md).

## Enable Subscriptions

```dotenv
BILLING_ENABLED=false
BILLING_MODE=test
```

Start with migrations and a complete test cycle from plan creation to subscription, invoice, verified payment attestation, usage, reconciliation, and closing. All web and worker processes use the same database, version, and mode. With `BILLING_ENABLED=true`, legacy execution under subscription billing requires a valid **paid** period for the frozen billing owner, including for staff. Managed workspaces follow the entitlement rules above.

A missing owner/period, blocked account, exhausted allowance, or prior debt prevents a new admission. With the flag disabled, start/renew returns `503 billing_disabled`; reading, plan configuration, cancellation, future cap changes, closing, and recording verified payments remain available. Disabling the feature does not delete reservations or debt.

`test` and `live` are separated in immutable financial records. A test attestation cannot fund a live period; changing the setting does not migrate subscriptions or balances. Do not create fictional attestations in `live`.

## Plans, Subscriptions, and Payment Attestations

Staff creates plans with `POST /api/v1/billing-plans/`. The following illustrates the structure, **not a recommended price**:

```json
{
  "code":"example-monthly","version":"2026-11","name":"Example monthly plan",
  "price_minor":1000,"currency":"USD",
  "included_tokens":1000000,"included_requests":1000,
  "overage_per_million_tokens_minor":50,"overage_per_request_minor":1,"enabled":true
}
```

Money uses integer minor units; for USD, `1000` means USD 10.00. Fractions, numeric strings, and booleans are rejected. Currency is a three-letter code; support by a future processor must be checked separately. A version's price, quantities, and rates are immutable; only `enabled` can change. A zero rate permits free excess for that dimension: use a technical quota for a hard usage limit.

The owner calls `POST /api/v1/billing-subscriptions/` with an actual `plan_id` from the API and an integer `overage_limit_minor` (default 0). The response contains a period and base invoice. The client cannot supply the owner, price, counters, or `paid` status. An `active` label or client redirect does not prove payment: admission checks the paid period and its dates.

After external verification, staff calls `/api/v1/billing-invoices/{id}/record-payment/`. Test attestation format:

```json
{"provider":"manual","merchant_account":"test-merchant","external_payment_id":"test-payment-001","amount_minor":1000,"currency":"USD","evidence_ref":"test-verification-001"}
```

Amount and currency must match the invoice exactly. This is an operator attestation, not automatic processor-signature or bank-settlement verification. Uniqueness covers provider + merchant account + mode + external payment ID; an identical replay is idempotent, while a conflict is rejected. An invoice has at most one confirmed payment. The receipt records actor/time; staff-only evidence IDs are hidden from ordinary owners. Do not put keys, card data, or raw payloads in `evidence_ref`.

## Periods, Overage, and Closing

A period is a calendar month in UTC with a preserved day anchor: January 31 → February 28 → March 31. It is not a sequence of 30-day windows. A new start after a gap sets a new anchor. `renew/` creates the next base invoice and **does not charge money**. `cancel/` ends service after funded time and voids unpaid base invoices; usage, uncertainty, and debt remain.

`set-overage-limit/` accepts `overage_limit_minor` only for periods created later. An already created current/future period retains its original consent; changing the setting does not retroactively authorize a higher invoice.

Retail overage is calculated for the whole period with one upward rounding:

```text
ceil((excess_tokens * overage_per_million_tokens_minor
      + excess_requests * overage_per_request_minor * 1000000) / 1000000)
```

`excess` is the positive amount above the included quantity. The final invoice is `min(raw_overage_minor, overage_limit_minor)`. Full usage and the uncapped raw amount are preserved; exceeding an estimate can stop new calls but cannot increase the consented invoice. The retail invoice cap does not guarantee a cap on the platform's provider costs.

`POST /api/v1/billing-periods/{id}/close/` is available after a paid period ends and all invocation holds are resolved. Even zero counters do not prove the absence of an unknown reservation. Closing idempotently creates one overage invoice: a zero balance receives `zero_balance` without a fictional payment; a positive balance stays open until verified attestation.

An ended paid period with a positive consent cap blocks new billable admissions and renewals while an unknown hold or unpaid capped overage remains, even before the invoice is issued. A new base payment does not clear old debt. A consented zero cap produces no collectible overage.

```bash
uv run --frozen python manage.py billing_close_periods --dry-run --limit 100
uv run --frozen python manage.py billing_close_periods --limit 100
```

`--limit`: 1–1000, default 100. The command excludes unresolved periods before applying the limit; it does not submit payments, invent usage, or remove holds. Configure a deployment scheduler separately. Read subscriptions, periods, invoices, and receipts through `/api/v1/billing-{subscriptions,periods,invoices,payments}/` within the owner's scope; financial mutations have their own access checks.

## Sources and Boundaries

[Accounting and quotas](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/llm-usage.md), [subscriptions and API](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/subscriptions-billing.md), [billing entitlement](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/billing/entitlements.py), and [managed trial entitlement](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/trials/services.py).

An internal invoice is not a fiscal receipt or processor statement. The next stage requires merchant/customer binding, verified callbacks, outbound idempotency, uncertain-payment reconciliation, refunds, tax documents, and a collection policy. Financial-record retention and protected exports must be configured separately.

See [Configuration](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN), [LLM Runtimes](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF-EN), [API](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN), [Recovery](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN), and [Remaining Stages](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations-EN).
