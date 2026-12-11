# Workflow Execution, Human Approval, and Recovery

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/Workflow-Engine) | **English**

A workflow is defined as an acyclic graph and validated by Pydantic before execution. A run stores a snapshot of its definition, input data, and intermediate state. Editing the source workflow does not replace the snapshot of an existing run.

This page describes the implementation at [`7b75451`](https://github.com/Artem7898/ai-agents-platform/tree/7b7545196d1ec2823e6872d01e84a5ecaba7010d). HTTP commands are documented in the [API Reference](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN). See the [Triage Guide](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN) for a concrete scenario and [Platform Capabilities](https://github.com/Artem7898/ai-agents-platform/wiki/Platform-Capabilities-EN) for the current feature scope.

## Node Types

| `kind` | Purpose | Required configuration |
|---|---|---|
| `llm_call` | Call an LLM through the selected agent | `agent_id` |
| `tool_exec` | Explicitly call a registered tool | `tool_id`; a matching tool name, if specified |
| `condition` | Perform a bounded comparison of context data | `config.condition` |
| `hitl_approval` | Pause until human input is submitted | Form data and rules for subsequent validation |

The `hitl_approval` node itself pauses execution. Authorization to write must be explicitly checked by a subsequent node or a specialized tool. There is no general rule that any resume authorizes an external action.

### Definition Structure

Fields: `name`, `version`, `nodes`, `edges`, `limits`, and optional `output_node_id`. The server assigns the UUID and owner. A node ID contains Latin letters, digits, `_`, and `-`, with a maximum length of 128 characters.

Graph validation rejects duplicate node IDs, references to missing nodes, duplicate edges, and cycles. The maximum is 1000 nodes and 10 000 edges. A boolean edge condition is allowed only after a `condition` node.

Example request body for creating a safe workflow without an LLM or external actions:

```json
{
  "name": "Check input",
  "version": 1,
  "nodes": [
    {
      "id": "check",
      "kind": "condition",
      "config": {
        "condition": {"path": "input.enabled", "op": "eq", "value": true}
      }
    }
  ],
  "edges": [],
  "output_node_id": "check"
}
```

`condition` resolves paths through context dictionaries and lists, without executing Python or traversing attributes. Operators: `eq`, `ne`, `gt`, `gte`, `lt`, `lte`, `in`, `not_in`, `truthy`, `falsy`, `exists`. The `in`/`not_in` operators require a list. A missing path evaluates to false, except for the dedicated `exists` check.

Sources: [graph schemas](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/workflows/schemas.py), [API validation](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/api/drf/viewsets.py).

## Versioned Output

Only an `llm_call` node can select `output_schema`. The reference has the form `{"id":"ticket_classification","version":2}`; its ID and version must exist in the server-side registry. The available catalog is `/api/v1/output-schemas/`.

The client selects a registered contract rather than supplying an executable Python class or import path. When a run is created, the schema and its fingerprint are saved. Changing the implementation of a previously released schema must be treated as a compatibility break: versions referenced by resumable runs must remain available.

The executor requests structured output, validates the response, and permits a bounded number of repair attempts. JSON schema support for a particular model and API must be checked with a separate probe; describing an endpoint as OpenAI-compatible does not establish that support.

Source: [output registry](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/workflows/output_schemas.py). Model configuration: [LLM Runtimes and GGUF](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF-EN).

## Execution Limits

| `limits` field | Default | Meaning |
|---|---:|---|
| `max_steps` | 1000 | Number of executor steps |
| `max_duration_seconds` | 300 | Execution time budget |
| `max_tool_calls` | 32 | Number of tool calls |
| `max_tool_repairs` | 2 | Repairs of invalid tool arguments |
| `max_output_repairs` | 2 | Repairs of structured output |
| `max_tokens` | 32 000 | Run token budget |
| `max_output_tokens` | 1024 | Requested model output limit |
| `tool_timeout_seconds` | 30 | Tool timeout |

These fields have server-side bounds and operate alongside owner quotas, workspace entitlements, and provider restrictions. Each physical LLM attempt counts separately, including transport retries, repairs, and fallback attempts. Usage is attributed to the runtime and model that actually received the call.

An owner can explicitly allow fallback to up to two compatible runtime/model pairs. A new run freezes that route. Current permissions can still block a frozen destination. Only eligible transient failures can move a metered call to an approved backup after bounded retries. Fallback stops after the first streamed chunk or once the conversation contains tool calls or results. [Provider connections and fallback](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/provider-connections.md#explicit-fallback)

## Run States

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> running: "Worker claimed the command"
    pending --> cancelled: "Cancelled before execution"
    pending --> failed: "Command cannot be processed"
    pending --> waiting_access: "Admission revoked before processing"
    running --> waiting_human: "Operator decision required"
    waiting_human --> running: "Authorized resume command executed"
    waiting_human --> cancelled: "Cancelled"
    waiting_human --> failed: "Resume processing failed"
    waiting_human --> waiting_access: "Queued resume held on access check"
    running --> waiting_access: "Policy blocks further execution"
    waiting_access --> pending: "Execution requeued after access restored"
    waiting_access --> waiting_human: "Human resume command requeued"
    waiting_access --> cancelled: "Authorized cancellation"
    running --> completed: "Execution completed"
    running --> failed: "Error or exhausted limit"
    running --> cancelled: "Cancellation request processed"
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
```

`WorkflowRun.status` has seven values shown above. A human `resume` response with status `queued` reports command acceptance. Read the run to see its execution state.

### Creation

`execute` saves snapshots of the workflow, agents, runtimes, and output schemas, together with the initial event and outbox command, in one transaction. Managed runs also record workspace scope and the command's actor. Use `Idempotency-Key` for a repeatable HTTP request. A replay with changed input is rejected.

### Operator Approval

`resume` is allowed only for a run waiting for human input. If several nodes are waiting, `node_id` must be specified explicitly. The command contains an `input` object; its required fields depend on the scenario's contract.

Competing active resume commands with different decisions are not created for the same waiting node. Triage records the actor and binds the decision to the checkpoint; before resuming, the worker checks current authorization and consistency with the expected state again. Team membership does not grant general access to all of the owner's definitions and runs.

Revoking a permission after a command is queued can prevent its execution. The next decision must be a separate authorized action; replaying an old key must not replace the original decision with a new one.

### Access Hold

In the opt-in local SaaS flow, the worker checks the queued command's actor and the workspace's current entitlement when claiming it and rechecks authorization before LLM and tool calls. A policy hold, such as trial expiry or revoked authorization, can put the run in `waiting_access`. The run keeps its checkpoint and operation identifiers.

Once access is restored, an authorized workspace member can use the console's access-resume action (`POST /console/api/trial/runs/{run_id}/resume/`). The action rechecks current access and queues another command for the same run. A pending human decision still follows the usual approval rules. [Trial policy](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/docs/local-saas.md#trial-policy) · [Worker admission](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/outbox.py)

### Cancellation

For `pending`, `waiting_human`, and `waiting_access`, authorized cancellation is recorded immediately. For `running`, it sets a cooperative cancellation flag. This command cannot turn a completed or failed run into a cancelled run. Cancellation does not automatically roll back an action already accepted by an external service.

Sources: [run and resume services](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/services.py), [worker](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/management/commands/runworker.py).

## Checkpoint and Event Journal

The checkpoint stores the context, completed/skipped/waiting nodes, human input, node states, and budget counters. It is internal scheduler state; these fields cannot be edited through the general CRUD API.

`RunEvent.sequence` increases monotonically within a run. Events include status changes, node entry/exit, HITL waiting/resume, validation failures, tool calls, and token usage. Domain scenarios add their own event types.

The events API may return `payload` and `context_snapshot` containing business data. This is an authorized execution journal and must not be treated as a publicly accessible, anonymized operational log.

## Recovery and the External Action Boundary

The outbox supports processing with possible redelivery. The default lease is `OUTBOX_LEASE_SECONDS=600`, and the maximum number of attempts is `OUTBOX_MAX_ATTEMPTS=3`. A heartbeat renews ownership; after the lease expires, another worker can claim the same command with a new token.

| Repetition | What it protects | What it does not establish |
|---|---|---|
| Repeating `execute` with a key | Prevents a second run for the same command | Prevention of a repeated external request within the run |
| Outbox redelivery | Allows processing to recover | Single acceptance of a request by the provider |
| Checkpoint recovery | Preserves committed graph progress | That no action occurred when its response was lost |
| Stable tool key | Provides an operation identity for deduplication | That every external service supports that key |

A tool call uses the stable key `{run_id}:{node_id}:{tool_call_id}`; for an explicit `tool_exec`, the last component is `tool`. The store/adapter must atomically return the first result when the same key is repeated and reject the same key with different data.

An outbox status of `completed` means that the command handler finished. The workflow itself may have status `failed`. An uncertain external outcome requires reconciliation with the provider rather than automatically creating a new workflow.

Sources: [executor](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/executor.py), [outbox and fencing](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/outbox.py), [checkpoint persistence](https://github.com/Artem7898/ai-agents-platform/blob/7b7545196d1ec2823e6872d01e84a5ecaba7010d/src/runs/persistence.py).

Practical verification: [Operations and Recovery](https://github.com/Artem7898/ai-agents-platform/wiki/Operations-and-Recovery-EN), [Testing and Evidence](https://github.com/Artem7898/ai-agents-platform/wiki/Testing-and-Evidence-EN), [Integrations](https://github.com/Artem7898/ai-agents-platform/wiki/Integrations-EN).
