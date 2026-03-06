# callable.cloud Product Plan

## Goal

Deliver callable.cloud as a hosted MCP relay and instance-routing service that enables users to connect local LLMs to live, per-user application instances while keeping inference local and app state in developer infrastructure.

---

## 1) Product Definition

### Product promise

callable.cloud provides:

- hosted protocol relay,
- authentication and access control,
- per-user instance routing,
- optional chronicle sync,
- operational metrics.

It does **not** provide hosted inference or developer app logic execution.

### Primary users

- **Developers** integrating callable.js apps with remote MCP access.
- **End users** operating local LLM clients against their own app sessions.
- **Platform buyers/teams** requiring policy, observability, and deployment options.

---

## 2) Product Requirements

## 2.1 Functional

1. App registration and endpoint publishing.
2. Runtime auth (developer + user auth modes).
3. Function-level ACL enforcement.
4. User-to-instance routing with low-latency lookups.
5. Relay transport support (SSE default, WebSocket option).
6. Metrics dashboard (calls, errors, latency, adoption).
7. Optional chronicle sync with retention controls.
8. Self-host-compatible relay build.

## 2.2 Non-functional

- p95 relay overhead target: low tens of milliseconds in-region.
- Zero inference dependency in hosted service.
- Multi-tenant isolation guarantees.
- Clear audit trails for authz-sensitive events.

---

## 3) Build Plan (Execution Roadmap)

## Phase A — Foundation (Weeks 1–2)

- Finalize product spec and API contracts.
- Lock data model for apps, tokens, ACLs, routes.
- Publish security baseline and threat model.

**Outputs**
- OpenAPI draft
- schema migrations
- architecture diagrams

## Phase B — Core Hosted Relay (Weeks 3–6)

- Implement app registry APIs.
- Implement token auth flow and runtime validation middleware.
- Implement ACL engine with deny-by-default posture.
- Build relay request/response path for MCP calls.
- Add structured logging and initial metrics.

**Outputs**
- Running hosted alpha
- SDK transport integration points
- staging smoke tests

## Phase C — Instance Routing + Tenant Hardening (Weeks 7–10)

- Implement route resolver (user/app → endpoint).
- Add route freshness/health validation.
- Add per-user/per-app rate limits.
- Add token rotation and revocation APIs.

**Outputs**
- multi-tenant staging validation
- routing failover behavior
- abuse and quota controls

## Phase D — Developer Experience + Dashboard (Weeks 11–13)

- Dashboard for app setup, ACL editing, token issuance.
- Usage analytics screens and export endpoints.
- Docs for 5-minute setup path from callable.js app to live endpoint.

**Outputs**
- beta-ready onboarding flow
- DX docs and quickstart

## Phase E — Optional Chronicle Sync (Weeks 14–16)

- Implement opt-in chronicle store + retention policies.
- Add encryption mode options.
- Add export/delete/session APIs.

**Outputs**
- continuity/recovery workflows
- compliance-aligned data lifecycle controls

## Phase F — Self-Hosted Relay Release (Weeks 17–18)

- Container image + compose deployment.
- Environment templates for cloud/on-prem.
- Operations runbook and upgrade instructions.

**Outputs**
- self-host GA package
- parity checklist vs hosted core relay

---

## 4) Technical Workstreams

1. **Control Plane**
   - app lifecycle APIs
   - auth configuration
   - ACL and policy management

2. **Data Plane**
   - relay transport handlers
   - route resolution and forwarding
   - observability hooks

3. **Identity & Security**
   - API keys, user tokens, OIDC adapters
   - rotation/revocation
   - policy test harness

4. **Developer Tooling**
   - callable.js transport adapter support
   - CLI/SDK examples
   - integration test fixtures

5. **Operations**
   - deployment automation
   - SLO monitoring
   - incident response playbooks

---

## 5) Milestones and Gates

- **M1 (Week 2):** spec freeze + architecture sign-off
- **M2 (Week 6):** hosted alpha relay end-to-end in staging
- **M3 (Week 10):** secure multi-tenant routing pass
- **M4 (Week 13):** public beta with dashboard + docs
- **M5 (Week 16):** chronicle sync optional module complete
- **M6 (Week 18):** self-host release candidate

Each milestone requires security review + performance report + rollback plan.

---

## 6) GTM and Packaging

### Packaging model

- **Free**: 1 app, low user cap, short retention
- **Developer**: multiple apps, OAuth support, richer ACL and metrics
- **Team**: higher limits, stronger continuity/security options
- **Enterprise**: private region/deployment features and support
- **Self-hosted**: full relay source/deployability

### Launch sequence

1. private beta with existing callable.js users,
2. public launch for Free + Developer,
3. Team/Enterprise motion after usage pattern validation.

---

## 7) Success Metrics

### Adoption

- activated apps per week
- first-call success rate
- time-to-first-live-endpoint

### Reliability

- relay success rate
- p95/p99 latency
- routing lookup failure rate

### Security/Trust

- unauthorized call attempts blocked
- token rotation adoption
- policy misconfiguration incidents

### Business

- free → paid conversion
- paid retention
- self-host to hosted expansion opportunities

---

## 8) Risks and Product Responses

- **Developer setup friction** → one-line transport migration path + quickstarts.
- **Trust concerns in hosted relay** → transparent architecture + self-host option.
- **Multi-tenant security incidents** → strict policy engine, scoped tokens, continuous audits.
- **Protocol changes** → compatibility matrix + staged deprecation windows.
- **Cost creep in storage-heavy features** → optional sync defaults + tiered retention.

---

## 9) Immediate Next Actions (30 Days)

1. Finalize MVP scope and freeze API schema.
2. Build staging relay skeleton with auth + ACL middleware.
3. Integrate callable.js transport prototype against staging.
4. Stand up metrics dashboard MVP.
5. Recruit 5–10 design partners for private beta.
6. Publish security + architecture whitepaper (internal).
