# callable.cloud

Hosted MCP Relay & Instance Service

**INTERNAL - CONFIDENTIAL**

Product Architecture & Business Design  
tmai.llc - Not for distribution  
March 2026

## 1. Executive Summary

callable.cloud is a hosted relay and instance management service that extends the callable.js framework to the cloud. It enables developers to expose their callable.js-instrumented applications as MCP (Model Context Protocol) endpoints accessible from anywhere, while allowing end users to connect their own local LLM to their live application instance without any AI infrastructure managed by the developer or the service.

### The Core Idea

The intelligence stays on the user's machine. The application state lives in the developer's deployment. callable.cloud is the thin, authenticated relay between them—routing MCP calls, managing per-user instance identity, and optionally syncing the ASP chronicle for cross-device continuity.

This creates a three-way separation:

- **LLM inference:** User machine (Ollama, LM Studio, or any OpenAI-compatible endpoint)
- **Application logic and state:** Developer deployment
- **Relay and auth:** callable.cloud (auditable, replaceable, and self-hostable)

## 2. The Problem callable.cloud Solves

### 2.1 Developer Problem

- App is deployed, users’ LLMs are local, and there is no standard bridge.
- Building relay + auth + per-user routing from scratch is expensive.
- Fragmentation occurs if every team builds their own relay pattern.

### 2.2 User Problem

- Users want local-model control with no AI API billing.
- There is no consistent endpoint model for local-LLM to remote-app MCP.
- Users want confidence that inference data is not logged by an AI vendor.

### 2.3 The Missing Layer

MCP provides protocol-level standardization and callable.js provides instrumentation. callable.cloud provides the deployment-layer bridge: auth, routing, and instance isolation without owning inference or app logic.

## 3. System Architecture

### 3.1 Overview

- App registry (MCP server per app)
- Auth + ACL
- Session router (user → instance mapping)
- Relay layer (SSE/WebSocket) between local agent and remote app instance

### 3.2 What callable.cloud Does / Does Not Do

**Does**

- Relay MCP calls
- Authenticate callers
- Enforce ACLs
- Route users to proper app instances
- Optionally sync chronicle
- Provide usage metrics

**Does not**

- Run LLM inference
- Execute developer app logic
- Store app user data
- Force model selection
- Bill for token inference

## 4. End-to-End Flow

### 4.1 Developer Setup

```ts
framework.useMCP({
  transport: 'callable-cloud',
  appId: 'my-story-editor',
  apiKey: process.env.CALLABLE_API_KEY,
  expose: ['storyEditor', 'imageEditor'],
  instanceId: (req) => req.userId,
})
```

### 4.2 User Setup

```json
{
  "mcpServers": {
    "my-story-editor": {
      "url": "https://mcp.callable.cloud/apps/my-story-editor",
      "auth": "user-token-abc123"
    }
  }
}
```

### 4.3 Call Routing

1. Local LLM emits MCP tool call.
2. callable.cloud validates auth + ACL.
3. callable.cloud resolves user→instance endpoint.
4. App instance executes callable.js flow.
5. callable.cloud returns result to local client.

## 5. Instance Model

Three supported patterns:

1. Shared server with isolated per-user state
2. Per-user serverless instances
3. Self-hosted app + callable.cloud relay routing only

Registry stores routing metadata only (e.g., appId, userId, endpoint, lastSeen), not application state.

## 6. Auth & ACL

Supported auth:

- Developer API keys
- User tokens
- OAuth2/OIDC

ACL is function-level and enforced in relay before app invocation.

## 7. Chronicle Sync (Optional)

Sync is explicit opt-in. If disabled, callable.cloud has no chronicle visibility.

```ts
framework.useMCP({
  transport: 'callable-cloud',
  chronicle: {
    sync: true,
    retention: '30d',
    export: ['jsonify'],
    encryption: 'client-key',
  },
})
```

## 8. Package & Code Structure

### 8.1 callable.js Transport Adapter (inside callable.js package)

- `local-http.ts` (existing)
- `callable-cloud.ts` (new)
- `self-hosted-relay.ts` (new)

### 8.2 Relay Service (separate open-source repo)

- Core relay
- Instance routing
- Auth/ACL
- Chronicle sync (optional)
- Dashboard + metrics APIs
- Redis/Postgres infrastructure adapters

## 9. Pricing Model

Usage is priced on relay infrastructure, not token inference.

- Free
- Developer
- Team
- Enterprise
- Self-hosted (free/open source)

## 10. Competitive Positioning

callable.cloud differentiates at the intersection of:

- MCP compatibility
- local LLM bridging
- per-user instance routing
- callable.js-native integration

## 11. Go-to-Market

- Phase 1: private beta with callable.js early adopters
- Phase 2: free/developer public launch
- Phase 3: team/enterprise expansion

Primary growth loop: callable.js docs and transport adoption path.

## 12. Open Questions

Examples:

- Chronicle encryption strategy by tier
- SSE default vs WebSocket opt-in
- Rate limiting granularity
- Storage backend choices
- MCP version compatibility policy

## Appendix A: Threat Model (Summary)

- Token theft/replay → short-lived tokens + TLS
- ACL bypass → relay-side enforcement
- Routing collisions → validated instance identity
- Chronicle exfiltration → opt-in + client-key encryption options
- Relay MITM concerns → self-host option
- DDoS → user/app rate limiting + dedicated capacity for enterprise

## Appendix B: Draft APIs

### Developer APIs

- `POST /api/apps`
- `GET /api/apps/{appId}`
- `PUT /api/apps/{appId}/acl`
- `POST /api/apps/{appId}/tokens`
- `DELETE /api/apps/{appId}/tokens/{id}`
- `GET /api/apps/{appId}/metrics`

### MCP Endpoint APIs

- `GET /mcp/{appId}`
- `POST /mcp/{appId}/tools/{toolName}`
- `GET /mcp/{appId}/stream`

### Chronicle Sync APIs (if enabled)

- `GET /chronicle/{appId}/{userId}`
- `GET /chronicle/{appId}/{userId}/jsonify`
- `GET /chronicle/{appId}/{userId}/sessions`
- `DELETE /chronicle/{appId}/{userId}/{sessionId}`
