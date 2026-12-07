---
title: Release notes
weight: 20
description: What's new, changed, and fixed in each agentgateway on Kubernetes release.
---

Review the release notes for agentgateway on Kubernetes.

> [!NOTE]
> For more details, review the [GitHub release notes in the agentgateway repository](https://github.com/agentgateway/agentgateway/releases).

## 🐛 Fixes {#v19-fixes}

**LLM**

- API key budget usage follows the server-managed API key ID, so regenerating an API key no longer resets budget usage. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4284 -->
- CEL expressions that depend on `request.body` now receive the body for path-model LLM requests. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4636 -->
- Streamed Chat Completions requests to Azure OpenAI record `llm.responseModel`, `llm.responseId`, and `llm.serviceTier` when the stream starts with a prompt-filter chunk. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4661 -->
- Streamed Responses from Gemini now preserve thought signatures on tool-call deltas, so the next turn of a tool loop can include the required signature. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4624 -->
- Vendor guardrails skip request or response scopes whose collected text is empty or whitespace, so Google Model Armor no longer returns `503` for tool-call responses with blank reasoning content. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4524 -->

**MCP**

- MCP target discovery treats `server/discover` rejections from stdio and SSE targets as unsupported discovery, so modern clients can fall back to `initialize` instead of receiving `503` errors. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4453 -->
- Retry policies now retry MCP upstream transport failures, so transient connection drops can reach a healthy backend attempt. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4699 -->

**Traffic management**

- For HTTPS traffic, CEL network authorization policies can now match Server Name Indication by using `destination.hostname`. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4660 -->
- Gateway status now reports `Programmed=False` with reason `DeploymentFailed` and the underlying resource error when a required deployment resource is unavailable. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4494 -->
- When HTTP/1 requests are rejected before the body is read, responses linger on close so clients behind reverse proxies receive the rejection instead of a `503`. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4667 -->

**Security**

- JWKS fetches now resolve BackendTLSPolicy `caCertificateRefs` that point to ClusterTrustBundle resources and reject unsupported reference kinds instead of treating them as ConfigMaps. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4656 -->

**Operations**

- The UI resolves LLM and MCP playground endpoints from runtime configuration and keeps readable resource kinds visible when another kind is forbidden. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4635 -->
