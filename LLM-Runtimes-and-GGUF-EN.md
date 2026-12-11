# LLM Runtimes and Portable GGUF

[Русский](https://github.com/Artem7898/ai-agents-platform/wiki/LLM-Runtimes-and-GGUF) | **English**

The platform uses the official asynchronous `openai.AsyncOpenAI` SDK. The compatible transport can route requests to OpenAI, Ollama, or an operator-managed OpenAI-compatible endpoint. Models still differ in JSON Schema support, tools, quality, and price.

## Managed Runtime

`LLMRuntime` binds an owner, endpoint, allowed models, and capabilities. Agents select it through `runtime_id`. Administration at `/api/v1/runtimes/` is restricted to staff; an ordinary user reads only their own runtimes and cannot assign another owner's UUID.

| API field | Purpose |
| --- | --- |
| `owner` | Runtime owner; defaults to the staff creator on creation. |
| `name` | Configuration name. |
| `profile` | `openai`, `ollama`, or `openai_compatible`. |
| `base_url` | Exact canonical endpoint from the server allowlist. |
| `secret_ref` | Write-only alias; the API does not expose the key value. |
| `allowed_models` | Non-empty list of exact names without duplicates. |
| `capabilities` | Explicit declarations of feature support. |
| `enabled` | Live admission control for subsequent calls. |
| `revision` | Configuration version incremented by the server. |

The default allowlist contains only `https://api.openai.com/v1`. Cloud profiles require HTTPS and an alias; HTTP is allowed only for explicitly approved Ollama endpoints. URL credentials, query/fragment components, and redirects are prohibited. See [Configuration](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN).

## Provider Connections and Verified Models

In AgentOps, open **Model connections** at `/console/connections/`. Owners can add a connection with their own API key (BYOK), or authorize an account through a configured OpenRouter or Hugging Face flow. Each connection creates an owner-scoped runtime that an agent can select. Staff still manage server-configured runtimes. Agents without `runtime_id` use the global `OPENAI_API_KEY` and `OPENAI_BASE_URL` configuration.

The operator approves every exact endpoint and configures a writable secret store. The default `LLM_CONNECTION_SECRET_BACKEND=disabled` blocks credential writes. Connection credentials stay in the selected backend. The encrypted file backend is for development only. OpenRouter and Hugging Face account authorization uses session-bound PKCE, configured callbacks and server-side credential storage. Other catalog entries use BYOK.

Test the actual model before using its connection in a workflow. A basic probe verifies text completion and can incur provider charges. Tool and JSON Schema probes check those capabilities separately, and the tool probe does not execute the test tool. Verified models on the same connection share the intersection of their tested capabilities. Rotation requires another verification. Revoking a connection removes the platform's stored copy and stops subsequent execution. Revoke the original key with the provider to disable it in other clients.

Catalog availability and metadata depend on the provider and account. If discovery is unavailable, enter the exact model ID and test it. Missing prices and capabilities stay unknown. Displayed prices are advisory and independent of configured rates and billing. Standalone probe and catalog requests remain blocked for managed local workspaces until metered authorization is available.

[Provider setup and support matrix](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/provider-connections.md) · [Connection API](https://github.com/Artem7898/ai-agents-platform/wiki/API-Reference-EN) · [Platform Capabilities](https://github.com/Artem7898/ai-agents-platform/wiki/Platform-Capabilities-EN)

## Explicit Fallback

When configuring a connection, the owner can consent to send inputs to up to two enabled, compatible runtime/model pairs they own, in priority order. A run keeps the route configured at creation. Changes apply to new runs, and live endpoint policy, access checks and revocation still govern each attempt.

Fallback is available to metered workflow calls after bounded retries for eligible connection failures, timeouts, ordinary rate limits and transient server errors. Invalid credentials, provider balance failures, application quotas, validation and capability failures stop fallback. A stream cannot change target after its first chunk. A conversation with previous tool calls or results cannot switch targets. Every attempt records the actual target and needs a separate allowance in the remaining budget. Unknown usage retains its reservation. [Fallback contract](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/provider-connections.md#explicit-fallback)

## Local Ollama Example

The model must already be installed and reachable from **the worker's network**. For a local process this may be `http://127.0.0.1:11435/v1`; inside Compose, `localhost` refers to the container itself, so a service hostname such as `http://ollama:11434/v1` is usually required.

First add the exact selected URL to `LLM_ALLOWED_BASE_URLS` and restart the processes. Staff then creates a runtime. Example request body for the local endpoint:

```json
{
  "name":"Local multilingual model",
  "profile":"ollama",
  "base_url":"http://127.0.0.1:11435/v1",
  "secret_ref":null,
  "allowed_models":["qwen2.5:3b"],
  "capabilities":{
    "tools":false,"strict_tools":false,"structured_outputs":false,
    "streaming":false,"usage":false,"temperature":false,
    "token_limit_parameter":"max_tokens"
  },
  "enabled":true
}
```

Without `owner`, the runtime belongs to the staff creator. For another existing owner, add their actual numeric ID. Assign the returned `id` through `PATCH /api/v1/agents/{agent_id}/` with `runtime_id`, and set `model_name` from `allowed_models`. Obtain all UUIDs from API responses, not from examples.

This example does not certify the model. For the prepared triage scenario, use [its seed/probe](https://github.com/Artem7898/ai-agents-platform/wiki/Triage-Guide-EN), which tests the required JSON schema before admitting the runtime.

## Verify Capabilities Separately

| Capability | What it permits |
| --- | --- |
| `tools` | Requests containing tool definitions. |
| `strict_tools` | Strict tool schemas; requires `tools=true`. |
| `structured_outputs` | A JSON Schema structured result. |
| `streaming` | A streaming API call. |
| `usage` | Declared token-usage reporting support. |
| `temperature` | Including the agent's temperature in the wire request. |
| `token_limit_parameter` | Defaults to `max_completion_tokens` for OpenAI and `max_tokens` for other profiles. |

All boolean capabilities are disabled by default. Before dispatch, a request requiring tools, structured output or streaming must pass the target's capability checks. A requested structured result requires JSON Schema validation. `usage=true` declares reporting support. Quotas are configured separately, and missing counters remain unknown/null.

The agent's `tool_ids` and current server authorization determine allowed tools. A run retains the model, endpoint and schema configuration snapshotted at creation, together with any explicitly selected fallback targets. Credentials are resolved at dispatch. Live runtime, user and agent access checks can block subsequent requests. The provider can still process a request that was already sent.

## What GGUF Means

GGUF is a weights format. Languages, response formats, and tool calling depend on the model, chat template, quantization, context, and server build. A name such as `latest` is insufficient for reproducibility.

`deploy/gguf` provides CPU llama.cpp, an optional NVIDIA override, a TLS proxy, a verifier, and a bounded probe/benchmark. Creating a runtime does not download weights, rent a GPU, or launch a cloud instance. This release does not establish a real cloud pilot or measured budget.

Keep the artifact outside Git. Its manifest records:

| Group | Required identity |
| --- | --- |
| Format | `schema_version: 1`, `model_file: model.gguf`. |
| Version | Versioned `model_alias`, SHA-256, exact `size_bytes`. |
| Provenance | HTTPS source URL, immutable 40/64-hex revision. |
| Terms and parameters | License identifier/URL, quantization, context size. |
| Model input | `chat_template: embedded`, declared language tags. |

The repository's example manifest has unfilled fields and intentionally fails validation. A checksum establishes byte identity, not redistribution rights or model quality.

## GGUF Pilot Procedure

1. Select licensed weights, language, and workload; validate the manifest against the local file.
2. Prepare a separate secret file, UID/GID, and directories; complete `deploy/gguf/.env`.
3. Check Compose with `config --quiet`, then perform a controlled `up -d --force-recreate`, including the verifier.
4. Verify model loading, TLS, rejection of missing/incorrect keys, and an authenticated completion.
5. Test the required tools and structured output separately; enable only capabilities that passed.
6. Add the exact HTTPS endpoint and alias to the platform; execute a workflow through a real worker and inspect the ledger and quotas.

The base local configuration exposes TLS on loopback `8443`; inference remains on a private Docker network. The GPU override requires separately verified drivers and toolkit. The cloud TLS override requires your own DNS, certificates, firewall, and cost decision.

For complete verified commands, required parameters, and key files, see the [GGUF guide](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/cloud-gguf.md). Bare `docker compose restart` does not rerun preflight; use the documented controlled procedure.

## Measurements and Rotation

Record the weights SHA, source revision, alias, context, template, and server image with the results. Request wall latency includes prompt processing and overhead; it is not a separate decoding speed or time-to-first-token measurement. Without usage, instance price, or paid runtime, leave the corresponding metric unknown.

File size is not the memory requirement: KV cache, context, concurrency, and buffers add overhead. GPU cost also depends on startup/idle time, disks, traffic, and provider billing rules. Comparing cloud token tariffs with GPU cost without these inputs is incorrect.

llama.cpp reads accepted API keys at startup. For rotation with overlap, the server temporarily accepts both old and new keys; after a controlled redeploy and probe, update Secret Manager, wait for TTL and active requests, and remove the old key with another redeploy. Stopping local Compose does not stop a separately rented VM or end its charges.

## Sources

- [Runtime schema and capabilities](https://github.com/Artem7898/ai-agents-platform/blob/main/src/runtimes/schemas.py).
- [Live endpoint policy](https://github.com/Artem7898/ai-agents-platform/blob/main/src/runtimes/policies.py).
- [Runtime snapshots and permissions](https://github.com/Artem7898/ai-agents-platform/blob/main/docs/llm-runtimes.md).

Related pages: [Secrets](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN) · [Quotas and Billing](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN) · [Limitations](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations-EN).
