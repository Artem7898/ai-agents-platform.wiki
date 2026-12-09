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

All boolean capabilities are disabled by default. A request requiring tools, structured output, or streaming stops before HTTP when its capability is disabled; there is no silent provider switch or replacement of JSON with plain text. `usage=true` does not establish a quota. Missing counters remain unknown/null.

Allowed tools are determined by the agent's `tool_ids` and current server authorization, not by a provider capability. A frozen run retains its original model, endpoint, and schema version. Disabling the live runtime, user, or agent permissions blocks subsequent requests; an already sent request cannot be recalled.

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

- [Runtime schema and capabilities](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/runtimes/schemas.py).
- [Live endpoint policy](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/src/runtimes/policies.py).
- [Runtime snapshots and permissions](https://github.com/Artem7898/ai-agents-platform/blob/ff181cf1ea900f51a93cc7a115f04151a128d160/docs/llm-runtimes.md).

Related pages: [Secrets](https://github.com/Artem7898/ai-agents-platform/wiki/Configuration-and-Secrets-EN) · [Quotas and Billing](https://github.com/Artem7898/ai-agents-platform/wiki/Billing-and-Quotas-EN) · [Limitations](https://github.com/Artem7898/ai-agents-platform/wiki/Roadmap-and-Limitations-EN).
