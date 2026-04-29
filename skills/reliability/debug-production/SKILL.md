---
name: debug-production
description: Safe methodology for investigating production systems without causing additional harm. Phases: stabilize, read-only investigation, hypothesis testing, controlled changes. Use when asked to debug a production issue, investigate a live system, trace a user complaint, or diagnose a performance regression in a running system.
---

# Debug Production

Debugging production is not the same as debugging development. The system is serving real users. Every action you take risks making things worse. Move deliberately.

**Core principle (from Google SRE):** Your first instinct is to start troubleshooting and find the root cause as quickly as possible. Resist it. Stabilize first, then investigate.

## Safety Protocol

Before touching anything in production, run through this checklist:

- [ ] Have I read the current state before making any change? (Read before write)
- [ ] Is there a rollback plan for every change I am about to make?
- [ ] Am I making one change at a time, not multiple simultaneous changes?
- [ ] Is the session being recorded or is my activity logged? (Audit trail)
- [ ] Have I stated what I am about to do in the incident channel before doing it?
- [ ] Is there a second pair of eyes on significant changes? (Two-person rule for high-blast-radius actions)

**Security gotcha:** Every action taken on production infrastructure during a debug session should be traceable to you. Use audited session tools (Teleport, AWS SSM Session Manager, GCP IAP). Never use personal SSH keys to access production hosts directly. Never share credentials to get access faster.

## Phase 1: Stabilize

Do not investigate the root cause while users are actively being harmed. If there is a mitigation available, apply it first.

Stabilization options:
1. **Rollback** the last deployment: fastest option if a recent deploy is suspected
2. **Feature flag off** the broken path
3. **Reroute traffic** to a healthy region or instance
4. **Scale up** to buy headroom under load
5. **Rate limit** to protect healthy components
6. **Degraded mode**: serve cached data, disable writes temporarily

After applying a mitigation, watch the metrics for 5-10 minutes before shifting to investigation mode. Confirm the mitigation is actually working.

## Phase 2: Read-Only Investigation

Start every investigation by reading state, never by modifying it. Build a complete picture before touching anything.

### Metrics

Open your observability dashboard and check in this order:
1. Golden signals: Error rate, P99 latency, Traffic (RPS), Saturation
2. Time of first anomaly: Find the earliest signal in metrics, not when the alert fired
3. Correlate with changes: Overlay deployment annotations on the error rate graph
4. Downstream dependency health: DB response time, cache hit rate, external API error rate
5. Resource utilization: CPU, memory, connection pools, disk I/O

### Traces

Find a specific failing trace ID from your tracing backend. Walk through each span:
- Which service first returned an error?
- Where does the latency accumulate?
- Is the same service slow every time, or is it nondeterministic?

### Logs

Use the trace ID from the trace to pull correlated logs across services:
```logql
{env="production"} |= "[your-trace-id]" | json | sort @timestamp asc
```

Look for the first error in the timeline, not the most recent one.

### Safe Read-Only Commands (Kubernetes)

See [SAFE-COMMANDS.md](SAFE-COMMANDS.md) for the full list. Quick reference:

```bash
# Read pod status and events
kubectl get pods -n [namespace] -l app=[service]
kubectl describe pod [pod-name] -n [namespace]

# Read recent logs (does not modify anything)
kubectl logs [pod-name] -n [namespace] --tail=100 --previous

# Read recent deployments
kubectl rollout history deployment/[service] -n [namespace]

# Read resource usage
kubectl top pods -n [namespace]
kubectl top nodes

# Read HPA state
kubectl get hpa -n [namespace]
```

**What you should NOT do without explicit necessity and a stated justification:**
- `kubectl exec` into a production pod (modifies the running process's context; creates unlogged state)
- `kubectl delete pod` (unless you are deliberately triggering a restart as a mitigation, and have stated so)
- `kubectl edit` on live resources (use `kubectl apply` with a version-controlled manifest instead)
- Direct database writes (use read-only connection strings for investigation)

## Phase 3: Form and Rank Hypotheses

Before testing anything, generate 3 to 5 ranked hypotheses. Single-hypothesis investigation anchors on the first plausible idea.

Format:
> "If [X] is the cause, then [Y] will change when I [Z]."

Post the ranked list in the incident channel. Domain experts often re-rank instantly based on context you do not have. This step costs 5 minutes and can save hours.

**Generic hypothesis generators:**
1. What changed recently? (Deployments, config, data, traffic, external deps)
2. What is different about this failure mode from normal behavior?
3. Which component in the request path is the first to show the error?
4. Is the failure correlated with a specific host, pod, region, or user cohort?
5. Has this happened before? Check the postmortem archive.

## Phase 4: Test Hypotheses with Minimal Footprint

Test hypotheses in order from least risky to most risky. For each test:

1. State what you expect to happen if the hypothesis is correct
2. Make one change or observation at a time
3. Wait for the effect to be visible in metrics or logs before the next step
4. Log the result (confirmed, refuted, inconclusive) in the incident channel

**Tools for hypothesis testing (in order of risk):**

| Tool | Risk level | Use for |
|------|-----------|---------|
| Read-only metric queries | Zero risk | "Is X correlated with Y?" |
| Read-only log queries | Zero risk | "Did this error exist before the deploy?" |
| Trace investigation | Zero risk | "Which service is failing?" |
| Read-only DB queries | Very low | "How many rows are affected? Is the data correct?" |
| Traffic replay to staging | Low | "Does this behavior reproduce in staging?" |
| Canary configuration change | Medium | "Does this config change fix it for 5% of traffic?" |
| Restart a single pod | Medium | "Does the error rate drop after a restart?" |
| Rollback | Medium-high | "Does the previous version not have this problem?" |
| Scale up | Low-medium | "Is this a resource saturation issue?" |

## Phase 5: Apply and Observe

When you have enough evidence to make a targeted change:
- [ ] State the change and the expected effect in the incident channel before acting
- [ ] Apply the change to the smallest possible scope first (one pod, one region, 5% of traffic)
- [ ] Wait for observable confirmation that the effect matches the expectation
- [ ] Confirm via metrics, not just via absence of new errors
- [ ] If the effect is not what you expected, roll back before trying the next hypothesis

## Phase 6: Clean Up

After resolution:
- [ ] Remove any temporary debugging configurations (elevated log levels, debug flags, temporary feature flags)
- [ ] Restore normal resource configurations (if you scaled up for headroom, scale back down once stable)
- [ ] Close the investigation session and ensure audit logs are intact
- [ ] Rotate any credentials that were accessed during the investigation (precautionary)
- [ ] Document what you found in the incident timeline, even if it is "I investigated X and ruled it out"

## Debugging Specific Systems

### Database Debugging (Read-Only)

```sql
-- Check active connections and their states (safe, read-only)
SELECT state, count(*), max(now() - state_change) as longest
FROM pg_stat_activity
WHERE datname = 'your_database'
GROUP BY state;

-- Check for blocking queries (safe, read-only)
SELECT blocked_locks.pid, blocking_locks.pid as blocking_pid,
       blocked_activity.query as blocked_query
FROM pg_catalog.pg_locks blocked_locks
JOIN pg_catalog.pg_locks blocking_locks ON (blocking_locks.locktype = blocked_locks.locktype
  AND blocking_locks.DATABASE IS NOT DISTINCT FROM blocked_locks.DATABASE
  AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation)
JOIN pg_catalog.pg_stat_activity blocked_activity ON blocked_activity.pid = blocked_locks.pid
WHERE NOT blocked_locks.granted;

-- Slow query log (safe, read-only)
SELECT query, calls, mean_exec_time, stddev_exec_time, rows
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 20;
```

### Kubernetes Debugging

```bash
# Events sorted by time (shows what recently changed)
kubectl get events -n [namespace] --sort-by='.lastTimestamp' | tail -30

# Check resource quotas
kubectl describe resourcequota -n [namespace]

# Check network policies (are they blocking traffic?)
kubectl get networkpolicies -n [namespace] -o yaml

# Check if HPA is scaling appropriately
kubectl describe hpa -n [namespace]
```

### Network Debugging (from inside a debug pod, not from a service pod)

```bash
# Test DNS resolution
nslookup service-name.namespace.svc.cluster.local

# Test connectivity to a service
curl -v http://service-name.namespace.svc.cluster.local/health

# Check if a port is reachable
nc -zv service-name.namespace 8080

# Trace network path (may require elevated permissions)
traceroute service-name.namespace.svc.cluster.local
```

## Security Gotchas

- Never use `kubectl exec` into a production pod to "just look at something" without logging the session. Even read-only shell access in production modifies the running process's file descriptor table and creates unaudited state. Use application-level APIs, logs, and metrics instead.
- Do not work around Kubernetes RBAC by asking a colleague with broader permissions to run commands for you. This bypasses the audit trail. Get the proper permission through your normal process, even during an incident.
- Never copy production data (DB dumps, log exports containing PII) to your local machine during debugging. Use jump servers or in-cluster debugging pods that stay within the production environment boundary.
- If you suspect the incident might be a security breach rather than a reliability failure, stop debugging and escalate to the security team immediately. Do not take actions that might alert an attacker still in the system (changing passwords, closing connections) without coordinating with security first.
- After the debug session ends, revoke any temporary access grants or break-glass credentials issued during the investigation.
