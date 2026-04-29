# Runbook Template

Copy this template for every alert that pages a human. Replace every `[placeholder]` with specific, actionable content. A runbook that requires the on-call engineer to "figure out what to do" is not a runbook; it is a note.

The test for a complete runbook: an engineer who has never seen this alert before, paged at 3am, can diagnose and mitigate using only this document.

---

```markdown
# Runbook: [Exact Alert Name]

**Alert:** [Alert name exactly as it appears in your alerting tool]
**Severity:** SEV[N]
**Service:** [Service name]
**Owner team:** [Team Slack handle or name]
**Last updated:** YYYY-MM-DD
**Updated by:** @name

---

## What This Alert Means

[One or two sentences in plain English. What user-facing behavior is broken or at risk?
What is the system failing to do? Avoid internal jargon.]

**Example:** The payment API is returning 5xx errors above the 1% threshold. Users attempting to check out may see failures or retries on the payment step.

---

## User Impact

- **Affected users:** [Who is affected? All users, a subset, a specific region?]
- **Symptoms users see:** [What error message or behavior do affected users experience?]
- **Workaround for users:** [Is there one? e.g., "Users can retry after 30 seconds" or "No workaround available"]

---

## Immediate Triage (First 2 Minutes)

Run these commands or open these dashboards within the first 2 minutes of receiving the page:

1. Open the service dashboard: [direct link to Grafana/Datadog/CloudWatch dashboard]
   - Check: Error Rate panel, P99 Latency panel, Active Requests panel
2. Check pod or instance health: `kubectl get pods -n [namespace] -l app=[service]`
3. Check recent deployments: `kubectl rollout history deployment/[service] -n [namespace]`
4. Check recent config changes: [link to your config management audit log or feature flag history]
5. Stream error logs: [direct link to Loki/CloudWatch Insights/Datadog log query filtered to errors]

**Is this a false positive?**
- This alert is known to fire falsely when: [describe known false-positive condition, e.g., "a load test runs against the staging endpoint by mistake"]
- If [specific condition]: acknowledge and close without action, and file a ticket to fix the alert threshold

---

## Decision Tree

Work through these scenarios in order. Each has specific commands; do not substitute generic ones.

### Scenario A: All pods are healthy, no recent deployment in the past 2 hours

Most likely causes:
1. Upstream dependency is degraded
2. Database connection pool is exhausted
3. An external API is rate-limiting or timing out

**Step 1:** Check upstream service health:
```bash
# Check dependency service status
kubectl get pods -n [dependency-namespace] -l app=[dependency-service]
# Check dependency error rate in Grafana: [direct link to dependency dashboard]
```

**Step 2:** Check database connection pool:
```sql
-- Run this as read-only; safe to execute
SELECT count(*), state
FROM pg_stat_activity
WHERE datname = '[database-name]'
GROUP BY state;
```
If `waiting` count is high or total count approaches `[max-connections-value]`, the pool is exhausted.

**Mitigation for pool exhaustion:** Restart the service to release connections: `kubectl rollout restart deployment/[service] -n [namespace]`

**Step 3:** Check external API status:
- [Third-party status page URL]
- Check your outbound request logs: [direct link to log query for external API calls]

If an external API is the cause: enable the circuit breaker via [feature flag name/link] or degrade gracefully by [describe degraded mode].

---

### Scenario B: One or more pods are crash-looping or in CrashBackOffLoop

Most likely causes:
1. OOMKilled (memory limit too low, or a memory leak)
2. Failed readiness or liveness probe (dependency unavailable at startup)
3. Bad configuration injected by a recent deployment

**Step 1:** Check pod events for the crashing pod:
```bash
kubectl describe pod [pod-name] -n [namespace]
# Look for: OOMKilled, readiness probe failed, configuration error
```

**Step 2:** Check pod logs for the crash reason:
```bash
kubectl logs [pod-name] -n [namespace] --previous
```

**If OOMKilled:**
- Short-term: restart with more memory: edit `resources.limits.memory` in the Helm values or via the [config link] and redeploy
- Or rollback: `kubectl rollout undo deployment/[service] -n [namespace]`

**If readiness probe failing:**
- Check whether the probe's target dependency is available
- Temporarily disable the readiness probe via [config link] if the dependency itself is being brought back up

**If bad config:**
- Identify the config that changed: `kubectl rollout history deployment/[service] -n [namespace]`
- Rollback: `kubectl rollout undo deployment/[service] -n [namespace]`

---

### Scenario C: A deployment happened in the past 2 hours

Rollback is almost always the fastest mitigation path:

```bash
# Confirm the deployment history
kubectl rollout history deployment/[service] -n [namespace]

# Roll back to the previous version
kubectl rollout undo deployment/[service] -n [namespace]

# Watch rollout progress
kubectl rollout status deployment/[service] -n [namespace]
```

Monitor the error rate for 5 minutes after the rollback completes. If the error rate does not drop, continue to Scenario A.

---

## Escalation

If you cannot mitigate within 30 minutes, escalate. Post in the incident channel before you call:

- **Primary owner:** @name (Slack), PagerDuty schedule link: [link]
- **Secondary owner:** @name
- **Escalation path:** Primary on-call → Secondary on-call → Engineering manager (@name) → VP Engineering (@name)
- **Database issues:** DBA on-call @name or [DBA PagerDuty rotation link]

Escalation message template:
```
Escalating on [alert name]. 
Symptom: [current error rate / p99 / user impact]
Tried: [list what you attempted]
Current best hypothesis: [your top guess]
Need: [what you need from the escalatee]
```

---

## Related Alerts

- **[Related alert A]:** Fires when [condition]. Often co-occurs because [reason]. Investigate [alert name] first.
- **[Related alert B]:** This alert is a downstream symptom of [alert name]. If both fire together, resolve [alert name] first.

---

## Known Issues and Context

[Any architectural quirks, historical context, or known reliability issues about this service that would help an unfamiliar on-call engineer.]

Example: "This service uses a global connection pool with a hard limit of 100 connections set in the Helm chart. The limit was set conservatively after a 2024-03 incident where unlimited connections crashed the database. Changing it requires a Helm upgrade and a rolling restart."

---

## Post-Incident Notes

Add a brief note here after every incident involving this alert:

| Date | What happened | What the runbook got right | What needs updating |
|------|---------------|---------------------------|---------------------|
| YYYY-MM-DD | [brief] | [what worked] | [what to fix] |
```
