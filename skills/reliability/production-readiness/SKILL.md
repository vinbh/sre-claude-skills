---
name: production-readiness
description: Evaluate whether a service is ready for production traffic using a structured readiness review. Use before launching a new service, before a major traffic event, after a significant architecture change, or to audit whether an existing service meets current reliability standards.
---

# Production Readiness Review

A Production Readiness Review (PRR) is a structured checkpoint that verifies a service meets the operational standards required to run reliably in production and to be managed safely by the on-call team.

**Core principle:** The cost of a PRR is an hour of careful review. The cost of skipping it is an unmanageable incident at 2am six months later.

## When to Run a PRR

- Before a new service receives its first production traffic
- Before a service goes from internal users to external users
- Before a traffic event that will 10x the service's scale
- After a major architecture change (new database, new caching layer, new region)
- When onboarding an existing service to SRE support for the first time
- As a periodic audit (annually for critical services)

## PRR Checklist

### Observability

- [ ] **Golden signals instrumented:** Error rate, latency (P50/P95/P99), traffic (RPS), and saturation (CPU/memory/connections) are all emitted as metrics
- [ ] **Structured logging:** Logs are emitted as JSON with timestamp, level, service, version, trace_id, request_id, and message fields
- [ ] **Tracing configured:** Distributed tracing is enabled via OpenTelemetry; trace IDs are present in logs
- [ ] **Dashboard exists:** A service dashboard shows the golden signals, downstream dependencies, and resource utilization
- [ ] **No PII in logs:** A log scrubbing review has confirmed no PII, credentials, or payment data leaks into operational logs
- [ ] **Audit logging:** Sensitive operations (auth events, admin actions, config changes) are written to an append-only audit log

### Alerting

- [ ] **SLO defined:** An SLO target and SLI query are documented and agreed upon by the team and stakeholders
- [ ] **Error budget policy:** A written policy exists defining what happens at 50%, 25%, 10%, and 0% error budget remaining
- [ ] **Burn rate alerts configured:** Multi-window burn rate alerts are set up (at minimum: SEV1 and SEV2 burn rates)
- [ ] **All alerts have runbooks:** Every alert that pages a human has a linked, up-to-date runbook
- [ ] **Alerts tested:** Alerts have been manually triggered in staging to confirm they fire, route to the correct team, and contain the correct information

### Deployments and Rollbacks

- [ ] **Automated deployment pipeline:** Deployments go through CI/CD; no manual steps required for a normal deployment
- [ ] **Rollback is tested:** A deployment rollback has been rehearsed and confirmed to work within 5 minutes
- [ ] **Staged rollout:** Deployments use canary or blue/green strategy; they do not replace all instances simultaneously
- [ ] **Deployment smoke test:** An automated smoke test runs against the new version before traffic shifts to it
- [ ] **Feature flags:** High-risk features can be toggled off without a deployment
- [ ] **No config in code:** Configuration (secrets, endpoints, feature flags) is injected at runtime, not baked into the image

### Capacity and Scaling

- [ ] **Auto-scaling configured:** HPA (or equivalent) is configured with appropriate min/max bounds based on a load test
- [ ] **Load test completed:** The service has been tested at 2x expected peak traffic; behavior was validated
- [ ] **Resource limits set:** All containers have CPU and memory limits explicitly set (no unbounded resource consumption)
- [ ] **Database connection limits:** Connection pool size is sized to stay within the database's max connection limit at maximum pod count
- [ ] **Capacity headroom documented:** A capacity model exists showing the service can handle 30% above projected peak

### Failure Handling

- [ ] **Timeouts configured:** All outbound calls (HTTP, gRPC, database, cache, message queue) have explicit timeouts
- [ ] **Retries with backoff:** Retries use exponential backoff with jitter; they do not hammer a degraded dependency
- [ ] **Circuit breakers:** Calls to non-critical dependencies have circuit breakers that allow the service to degrade gracefully
- [ ] **Graceful shutdown:** The service handles SIGTERM, drains in-flight requests, and terminates cleanly within the Kubernetes termination grace period
- [ ] **Readiness probe:** The readiness probe accurately reflects whether the service is ready to receive traffic (not just alive)
- [ ] **Health check endpoint:** A `/health` or `/ready` endpoint returns structured status information

### Security

- [ ] **No hardcoded secrets:** All secrets (API keys, DB passwords, TLS certs) are stored in a secrets manager and injected at runtime
- [ ] **TLS on all endpoints:** All network communication uses TLS in transit; no plaintext HTTP endpoints exposed to other services
- [ ] **Authentication required:** All API endpoints require authentication; unauthenticated endpoints are explicitly documented and justified
- [ ] **Authorization enforced:** The service enforces authorization at the resource level, not just at the API level
- [ ] **RBAC configured:** Service accounts and IAM roles follow the principle of least privilege; no wildcard permissions
- [ ] **Container runs as non-root:** The container does not run as UID 0
- [ ] **Image is scanned:** The container image has been scanned for known CVEs; no critical or high vulnerabilities are unaddressed
- [ ] **SBOM generated:** A Software Bill of Materials has been generated for the service image
- [ ] **Dependency audit:** Direct and transitive dependencies have been audited; no known vulnerable versions remain
- [ ] **Egress is bounded:** The service only communicates with the external services it needs; unnecessary egress is blocked by network policy

### On-Call Readiness

- [ ] **On-call rotation assigned:** The service is assigned to a named on-call rotation
- [ ] **Runbooks exist for top alerts:** At least the top 5 expected alert scenarios have complete runbooks
- [ ] **On-call team trained:** The engineers in the on-call rotation have been walked through the service architecture and the runbooks
- [ ] **Escalation path documented:** There is a documented escalation path for incidents involving this service
- [ ] **Data retention policy:** Log and metric retention periods are defined and configured; they comply with any regulatory requirements

### Documentation

- [ ] **Architecture diagram:** A current architecture diagram exists showing dependencies, data flows, and critical components
- [ ] **Failure mode analysis:** The top 5 most likely failure modes and their mitigations are documented
- [ ] **Runbook index:** All runbooks for this service are listed in a single, findable location
- [ ] **Ownership is clear:** The service has a named owner team and a primary engineering contact

## PRR Process

1. **Self-assessment:** The team that owns the service completes the checklist and marks each item as pass, fail, or N/A with justification for N/A items.

2. **Review meeting:** A reviewer (SRE or a senior engineer from another team) walks through the results with the owning team. Fails are flagged as blockers or tracked risks.

3. **Blockers vs. tracked risks:** Some fails are blockers (the service cannot go to production until resolved). Others are tracked risks (acceptable gaps with a documented mitigation plan and a deadline to fix).

4. **Sign-off:** The reviewer signs off once all blockers are resolved and tracked risks are documented with owners and due dates.

5. **Post-launch review:** 30 days after launch, review the checklist again with real production data. Tracked risks that remain unresolved after 30 days become blockers for the next major feature.

## PRR for Existing Services

Run the checklist against existing services when onboarding them to SRE support. Do not require all items to pass before granting SRE support; use the fails to prioritize the reliability roadmap.

Common gaps found in existing services:
- Runbooks exist but are out of date
- Alerts do not have runbook links
- No SLO defined or measured
- Load test never performed
- Secrets not in a secrets manager
- No graceful shutdown handling

## Security Gotchas

- The container security items (non-root, image scan, SBOM) should be automated in the CI pipeline, not manually checked in a PRR. If they require manual checking, that is a toil item to fix.
- "TLS on all endpoints" is a blocker, not a tracked risk. Services communicating in plaintext inside a Kubernetes cluster are not protected against lateral movement if a pod is compromised.
- The RBAC review should include checking for service accounts with wildcard permissions (`resources: ["*"]` or `verbs: ["*"]`). These are common in quickly scaffolded services and are a significant privilege escalation risk.
