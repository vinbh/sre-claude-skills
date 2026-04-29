---
name: toil-reduction
description: Identify, measure, and systematically eliminate operational toil through automation, better tooling, and architectural changes. Use when the on-call rotation is overwhelmed, when SREs are spending more than 50% of their time on operational work, when the same alert fires repeatedly with the same fix, or when planning a toil elimination initiative.
---

# Toil Reduction

Toil is operational work that is manual, repetitive, automatable, tactical, and scales with service growth without providing enduring engineering value. It is the opposite of engineering work. Left unchecked, it crowds out reliability improvements, contributes to burnout, and grows with the system.

**The 50% rule:** SRE teams should spend no more than 50% of their time on toil (operations + incident response + manual tasks). The rest should be engineering work that reduces future toil. If you are above 50%, you are in a toil spiral: too busy fighting fires to build the systems that prevent fires.

## Identifying Toil

Toil is not just anything that feels annoying. A task is toil if it is:

- **Manual:** A human does it every time (not automated)
- **Repetitive:** You do the same thing more than once
- **Automatable:** A script or tool could do it without human judgment
- **Tactical:** It is reactive (responding to events) not strategic (improving the system)
- **No enduring value:** Doing it once does not reduce future occurrences

**Common toil examples:**
- Manually restarting a service when a health check fails
- Copying data between systems on a schedule
- Responding to alerts by running the same 3 commands every time
- Manually approving or triggering deployments that could be automated
- Rotating credentials that could be auto-rotated
- Updating documentation after every release manually
- Answering "what is the current status of X?" questions that a dashboard could answer

**Non-toil examples (even if repetitive):**
- Postmortem facilitation (requires human judgment)
- On-call response to novel incidents (novel by definition)
- Architecture review (requires human judgment)
- Mentoring new engineers (irreducibly human)

## Measuring Toil

You cannot reduce what you do not measure. Run a toil audit:

### 5-day shift log method

For one full week, every team member logs each operational task:

| Task | Trigger | Steps | Time spent | Frequency |
|------|---------|-------|------------|-----------|
| Restart payment-api pod | Alert: pod not ready | 2 steps | 5 min | 3x per week |
| Reset user session | Support ticket | 3 steps | 8 min | 10x per week |
| Update dependency version | Security scanner alert | 4 steps | 20 min | 2x per week |

Calculate: `toil_hours_per_week = sum(time_spent * frequency)` across all tasks.

Calculate: `toil_percentage = toil_hours_per_week / total_work_hours_per_week * 100`

Target: below 50%. Red zone: above 70%.

### Prioritization formula

Score each toil item: `score = frequency * time_per_occurrence * (risk_if_not_done + 1)`

Sort by score descending. Eliminate the top items first. The combination of high frequency and high time per occurrence yields the biggest immediate payoff.

## The Toil Elimination Framework

For each toil item, work through this decision tree in order:

### 1. Delete it

Can you eliminate this work entirely?
- Is this process actually necessary? Does anyone notice or care if you skip it?
- Is this a workaround for a bug in a system you could fix?
- Is this a manual step in a pipeline that should not exist?

**Example:** A team ran a weekly manual audit of IAM permissions because they did not trust their automation. The fix was to write tests for the automation, not to keep doing the manual audit.

### 2. Automate it

If you cannot delete it, can a script or system do it instead of a human?
- Does the same response get taken every time this task triggers? (Script it)
- Is this a runbook step that follows a deterministic decision tree? (Convert to auto-remediation)
- Is this a scheduled task? (Cron it, or use a CI/CD pipeline)

**Automation tiers:**

| Tier | What it does | Example |
|------|-------------|---------|
| Runbook | Documents the steps; human follows them | On-call manual with commands |
| Script | Human runs a script; script does the work | `restart-service.sh` |
| Triggered automation | Alert fires; system runs a script automatically | Kubernetes operator, Lambda on SNS |
| Self-healing | System detects and fixes without human involvement | HPA, pod restart policy, circuit breaker |

Move as far right as the risk profile allows.

### 3. Improve it

If you cannot automate it fully, can you make it faster, safer, or less error-prone?
- Reduce the number of steps
- Add a confirmation step to catch mistakes
- Provide better tooling (replace a 5-step SSH debug with a single CLI command)
- Add observability so you spend less time diagnosing before acting

### 4. Delegate it

If the task provides enduring value for another team, can it be moved?
- Should the team that owns the service own this operational task?
- Is there a platform team that should own this class of work?

Delegation is not dumping toil; it is ensuring ownership is with the right party.

## Automation Patterns

### Auto-remediation (Kubernetes operator pattern)

```yaml
# Kubernetes: automatically restart pods that are OOMKilled more than twice in 10 minutes
# Using kube-trigger or a custom operator
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: auto-remediation
spec:
  groups:
    - name: auto-remediation
      rules:
        - alert: PodFrequentOOMKill
          expr: |
            increase(kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}[10m]) > 2
          for: 0m
          labels:
            severity: sev3
            auto_remediate: "true"
          annotations:
            action: "restart_pod"
```

### Runbook-to-script conversion pattern

Take a runbook with this pattern:
```
1. Check if service X is down: kubectl get pods -n ns -l app=x
2. If pod is in CrashLoopBackOff: kubectl rollout restart deployment/x -n ns
3. If still failing after 5 min: escalate to @oncall
```

Convert to a script:
```bash
#!/usr/bin/env bash
# auto-remediate-crashloop.sh
# Triggered by: Alertmanager webhook on PodCrashLoopBackOff alert
set -euo pipefail

NAMESPACE="${1:?}"
DEPLOYMENT="${2:?}"

echo "[$(date -u)] Checking pod status for ${DEPLOYMENT} in ${NAMESPACE}"

FAILING_PODS=$(kubectl get pods -n "${NAMESPACE}" -l "app=${DEPLOYMENT}" \
  -o jsonpath='{.items[?(@.status.containerStatuses[0].state.waiting.reason=="CrashLoopBackOff")].metadata.name}')

if [[ -z "${FAILING_PODS}" ]]; then
  echo "[$(date -u)] No pods in CrashLoopBackOff. Alert may have self-resolved. Exiting."
  exit 0
fi

echo "[$(date -u)] Triggering rolling restart for ${DEPLOYMENT}"
kubectl rollout restart "deployment/${DEPLOYMENT}" -n "${NAMESPACE}"
kubectl rollout status "deployment/${DEPLOYMENT}" -n "${NAMESPACE}" --timeout=5m

echo "[$(date -u)] Restart complete. Check dashboards."
```

### Credential rotation automation

Replace: "An engineer rotates the database password every 90 days, updates it in three places, and tests it manually."

With: a scheduled Lambda or GitHub Actions workflow that:
1. Generates a new password
2. Updates the database user
3. Updates the secret in AWS Secrets Manager
4. Rotates the Kubernetes secret (via External Secrets Operator)
5. Triggers a rolling restart of affected deployments
6. Runs a smoke test
7. Alerts on failure

## Tracking Progress

After starting a toil reduction initiative:
- Measure toil percentage monthly (using the shift log method)
- Target: 10% reduction per quarter until below 50%
- Track the number of repeat pages per week (should decrease as toil is automated)
- Track mean time spent on operational tasks per on-call shift
- Report toil percentage in your quarterly engineering review

## Security Gotchas

- Automation that handles credentials or secrets must follow the same security controls as human access: secrets manager for storage, audit logging for access, principle of least privilege for the automation service account.
- Auto-remediation that restarts services or modifies configurations creates an audit trail gap if it is not logged. Every automated action must be logged with the trigger, timestamp, action taken, and outcome.
- Be careful about auto-remediation that can be triggered by user-controlled input. An attacker who can trigger specific alerts could abuse an auto-remediation script to restart services, flush caches, or modify configurations. Rate-limit and scope auto-remediation triggers carefully.
- Toil involving certificate rotation or IAM permission changes should never be fully automated without a human review step unless the automation is extremely well-tested and the blast radius is bounded.
