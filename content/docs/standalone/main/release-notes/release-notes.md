---
title: Release notes
weight: 20
description: What's new, changed, and fixed in each agentgateway standalone release.
---

Review the release notes for agentgateway standalone.

> [!NOTE]
> For more details, review the [GitHub release notes in the agentgateway repository](https://github.com/agentgateway/agentgateway/releases).

## 🌟 New features {#v19-new-features}

### Operations {#v19-operations}

- **API keys can be generated on the server**: Standalone config resource API and UI requests can create `llm.apiKey` resources without a `key` or `keyHash`; the response shows the generated key once and stores only the hash. The `agctl standalone keys create` command can attach metadata during creation, and budgets are added through the update workflow. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4558 -->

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
- When HTTP/1 requests are rejected before the body is read, responses linger on close so clients behind reverse proxies receive the rejection instead of a `503`. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4667 -->

**Operations**

- The standalone UI home page shows the configured LLM and MCP listener ports, including the `default` gateway port when a surface does not set its own `port`. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4668 -->
- The UI resolves LLM and MCP playground endpoints from runtime configuration and keeps readable resource kinds visible when another kind is forbidden. <!-- ref: https://github.com/agentgateway/agentgateway/pull/4635 -->
