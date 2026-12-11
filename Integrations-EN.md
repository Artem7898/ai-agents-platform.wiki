# Integrations and External Operations

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations) | **English**

The platform separates reading external context, receiving inbound events, and writing to an external system. Server configuration determines addresses, access scopes, and secrets; the model cannot select an arbitrary endpoint. This release provides local helpdesk and email contracts. Connecting a real provider and establishing its guarantees remain a separate stage.

The [AgentOps EN/RU video](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/presentations/agentops-guide-en-ru/agentops-demo-en-ru.mp4) covers model-provider connections and authorization options from 01:55. Provider responses in the recording are simulated. The fictional ticket completes with a receipt in the local receiver. [Video chapters](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/agentops-video-guide.md#chapters)

## Knowledge Base Search

The `search_knowledge_base` tool accepts only `query` and `limit`. The server injects the owner, URL, secret alias, and authorization context. `KNOWLEDGE_BASE_SEARCH_URL` alone no longer authorizes search: a profile with an explicit `owner_only_v1` contract is required.

This is a **configuration locator example**, not an operational connection; replace `17` with the actual owner ID, endpoint, and alias. Write the JSON on one line in `.env`:

```dotenv
KNOWLEDGE_BASE_PROFILES={"17":{"endpoint":"https://search.example.org/v1/search","secret_ref":"knowledge-customer17-read","authorization_contract":"owner_only_v1","max_response_bytes":262144,"max_fragments":20,"timeout_seconds":15}}
```

The key must grant read access only to the required scope. It is resolved through [Secret Management](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN) and must differ from webhook signing and sink-write keys. Profiles accept HTTPS; HTTP is allowed only for an explicit loopback address in a local test. Redirects and implicit environment proxies are not used.

The provider receives a `POST` request with this body:

```json
{"contract_version":1,"owner_id":17,"q":"How can I change the address?","limit":5}
```

The service must return HTTP `200` with `Content-Type: application/json` and an uncompressed body. A minimal response:

```json
{
  "contract_version": 1,
  "owner_id": 17,
  "documents": [{
    "document_id": "helpdesk-guide",
    "version": "source-revision-1",
    "owner_id": 17,
    "title": "Changing the address",
    "text": "Untrusted document fragment."
  }]
}
```

The provider must apply ACLs **before extracting fragments**. Checking `owner_id` in the response detects a contract violation but does not prove that the provider implemented its ACL correctly. `owner_only_v1` describes isolation by a single owner; shared documents, groups, and corporate ACL hierarchies are not implemented here.

| Boundary | Behavior |
| --- | --- |
| Response size | Defaults to 262,144 bytes; configurable from 1,024 to 1,048,576, enforced during reading before JSON parsing |
| Fragment count | Defaults to 20; profile maximum 50, with results also bounded by the requested `limit` |
| Content | Bounded IDs, version, title, and text; extra fields, duplicates, and a foreign scope are rejected |
| Network | Default timeout 15 s, maximum 30 s; compressed responses are rejected |
| Authorization | Rechecked after network access and before returning the result to the model or saving it; identical controls for a workflow node and an LLM tool call |

A fragment is untrusted data, not an agent instruction. Changing an external ACL does not remove a previously stored response from checkpoints or history. The integration has no separate search cache; historical data cleanup and retention require their own procedure.

## Local Helpdesk: Event Ingress

The feature is disabled by default: `HELPDESK_LOCAL_ENABLED=false`. Before enabling it, apply migrations and update **all** web and worker processes to the same version: an old worker does not know the new source restrictions.

An administrator creates the source: an existing active owner, an immutable name, a workflow, an HMAC secret alias, and a mode. An event cannot select the owner, workflow, provider, URL, or tool. The owner account defines the client scope; a separate legal-organization model has not been introduced.

Set `HELPDESK_LOCAL_ENABLED=true` and bind `helpdesk-local` to a server-side signing secret. Use a separate token for writes to the local receiver. Prepare an observation workflow without write tools, then supply its UUID:

```bash
read -r -p "Active username: " HELPDESK_OWNER
read -r -p "UUID of a workflow owned by this user: " HELPDESK_WORKFLOW
uv run --frozen python manage.py local_helpdesk_source create \
  --owner "$HELPDESK_OWNER" --name sandbox --workflow "$HELPDESK_WORKFLOW" \
  --secret-name helpdesk-local --mode observe --enable
```

The command returns the source ID and endpoint. `observe` allows scoped search; workflows and agents with write tools are rejected. LLM classification remains an operator-facing proposal.

A separate `confirmed` source uses `--mode confirmed --enable --enable-writes`, a narrow allowlist, and the triage V2 workflow. Search and the existing `save_ticket_classification` / `save_ticket_classification_v2` tools are allowed; the latter write to the local test sink. Before writing, the platform checks the saved typed operator decision, schema/classification, frozen workflow, original mode, and current source authorization. An HITL pause alone does not authorize a write; rejection and handoff to a human do not authorize it either.

Endpoint: `POST /api/integrations/local-helpdesk/{source_id}/events/`. Only JSON conforming to the defined schema is accepted:

```json
{"schema_version":1,"event_id":"delivery-001","ticket_id":"ES-001","ticket_version":1,"subject":"Factura","text":"Me han cobrado dos veces la misma factura."}
```

Headers: `X-Local-Helpdesk-Timestamp` contains a Unix timestamp; `X-Local-Helpdesk-Signature` contains `sha256=<hex>`. HMAC-SHA256 is computed over `timestamp.encode() + b"." + raw_body`; reserializing JSON may produce a different signature. The default accepted age is 300 s (`HELPDESK_WEBHOOK_MAX_AGE_SECONDS`); synchronize clocks. The source guide linked below contains a complete sending example.

| Delivery | Result |
| --- | --- |
| First event | `201`; event, run, and outbox command are saved in one transaction |
| Same `event_id`, same content | `200`, original run/receipt, without a new run |
| Same `event_id`, changed content | `409` |
| Different `event_id` for an already accepted `(ticket_id, ticket_version)` | `409`; an unreserved alias is not treated as a replay |
| New ticket version and new `event_id` | A separate run if current policy admits it |

Uniqueness includes the source: `(source, event_id)` and `(source, ticket_id, ticket_version)`. The hash uses the original typed content before minimization; a run stores allowed fields with limited email/phone masking. Masking covers recognized patterns only. An observation run retains its original mode and gains no write permission from later source changes. Current access policy, including trial limits, applies when creating a run. A trial policy hold returns `409` with its policy code.

Emergency controls check the current database state:

```bash
uv run --frozen python manage.py local_helpdesk_source disable-writes --owner "$HELPDESK_OWNER" --name sandbox
uv run --frozen python manage.py local_helpdesk_source disable-source --owner "$HELPDESK_OWNER" --name sandbox
```

For urgent revocation, disable the source first, then rotate the secret and refresh caches/processes. A change of secret alias is checked under a lock, but the old external secret value can remain cached until its TTL. Revocation does not cancel a network request already dispatched.

## External-Operation Intents and Email

This layer is enabled separately: `SIDE_EFFECTS_ENABLED=false` by default. The only adapter is local `fake_email`, using synthetic `recipient_ref`, `correlation_id`, and `template_id=demo_notification_v1`. The `record_demo_email_intent` tool records an intent; a separate `reconcile_effects` process sends and reconciles it. Workflow completion proves neither email acceptance nor delivery.

`strict` prohibits blind retries of an uncertain send. A timeout, crash, empty search, or expired lease leaves the outcome unknown. `provider_idempotent` requires an established provider contract and an unexpired key window with sufficient margin; the setting alone does not create provider guarantees.

The `/console/side-effects/` screen and `/api/v1/external-operations/` API expose the user's own operations. Grant `side_effects.review_externaloperation` explicitly; staff does not automatically receive access to other owners' operations or decision rights. A decision includes `decision`, `reason`, and `expected_state_version`. A stale version returns `409`; retrying requires a fresh review and an explicit selection. The decision queues authorization, and the coordinator rechecks its grounds before network dispatch. Late acceptance evidence blocks a pending retry.

A managed workspace operation must originate from an authorized workflow command. Its separate worker checks the original actor and current entitlement again before a new send. Selecting a shared workspace does not delegate external-operation review. Reconciliation and settlement for an operation already sent remain available after access expires. [Local SaaS and trial](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/local-saas.md)

Application row counts do not prove the absence of an external duplicate. Evidence requires independent sink requests/receipts, the completeness of its journal, and crash chronology. Real email and helpdesk services are not connected; before a pilot, establish account/tenant binding, event signatures, idempotency retention, the meaning of acceptance/delivery, search scope, and reconciliation of `unknown` outcomes.

## Sources and Related Pages

- [Search contract](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/knowledge-security.md), [implementation](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/agents/knowledge.py).
- [Local helpdesk and HMAC client example](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/local-helpdesk-contract.md), [source restrictions](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/helpdesk/access.py).
- [External operations](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/side-effects.md).

Next: [Triage Scenario](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN), [Recovery](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN), [Testing and Evidence](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence-EN), [Security and Data](https://github.com/Artem7898/ai-agents-platform/wiki/Security-and-Data-EN).
