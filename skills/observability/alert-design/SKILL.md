---
name: alert-design
description: Design, review, and improve alerting systems to maximize signal quality and eliminate alert fatigue. Use when creating new alerts, auditing an existing alert ruleset, fighting alert fatigue, implementing SLO-based burn rate alerts, or deciding what severity level an alert should have.
---

# Alert Design

An alert wakes a human up or interrupts their work. That is an expensive, high-stakes action. Every alert must justify that cost every single time it fires.

**The test for any alert:** "Is there something a human can do right now, that cannot be automated, that will prevent or reduce user impact if they act immediately?"

If the answer is no, the alert should be a ticket, a dashboard panel, or deleted.

## The Four Questions

Answer all four before creating or keeping any alert:

1. **Is this urgent?** Does ignoring it for an hour cause measurable user harm?
2. **Is this actionable?** Is there a specific, known response a human should take?
3. **Is this novel?** Or would the same response be taken every single time, which means automation should handle it?
4. **Is this symptomatic?** Does it directly measure user experience, or just an internal system state?

An alert that fails any one of these questions should be downgraded or deleted.

## Symptom-Based vs. Cause-Based Alerting

**Alert on symptoms (user-visible impact). Put causes in dashboards.**

| Cause-based alert (wrong) | Symptom-based alert (right) |
|---------------------------|------------------------------|
| CPU usage > 80% | P99 response time above SLO threshold |
| Disk usage > 90% | Users cannot upload files (write error rate elevated) |
| Pod restart count > 3 | Service error rate above 1% |
| Cache miss rate > 30% | Request success rate below SLO |
| Memory usage > 85% | Service returning OOM errors to users |

Causes belong in dashboards for investigation. Only page when users are actually affected or will be within a provably short window.

**Exception:** Alert on causes when you have strong historical evidence they will become user-visible within a predictable time window and a human action can prevent it. Certificate expiry is the canonical example: `cert_expiry_days < 14` gives enough lead time for a human to renew before users see errors.

## SLO-Based Burn Rate Alerting

This is the highest-impact change you can make to an alerting system. Instead of alerting on raw metrics, alert when your error budget is burning faster than sustainable. This automatically accounts for traffic volume and gives a direct measure of SLO risk.

**Burn rate:** How fast you are consuming your error budget relative to the pace that exactly exhausts it by the end of the window. Burn rate 1.0 = on track to exactly exhaust the budget. Burn rate 14.4 = you will exhaust the budget in 1/14.4th of the window.

**Multi-window, multi-burn-rate alert configuration (Google SRE model):**

For a 99.9% SLO (0.1% error budget, 30-day window = 43.2 minutes total allowed downtime):

| Alert | Short window | Long window | Burn rate | Severity | What it means |
|-------|-------------|-------------|-----------|----------|---------------|
| Page now | 5 minutes | 1 hour | 14.4x | SEV1 | Budget exhausted in 2 hours at this rate |
| Investigate | 30 minutes | 6 hours | 6x | SEV2 | Budget exhausted in 5 days at this rate |
| Watch | 6 hours | 3 days | 1x | Ticket | On track to exactly exhaust budget |

The two-window requirement prevents false positives: both the short window (sensitive) and the long window (confirms the trend is real) must exceed the burn rate threshold simultaneously.

**PromQL for the SEV1 burn rate alert:**
```promql
(
  sum(rate(http_requests_total{status_code=~"5..", service="payment-api"}[1h]))
    /
  sum(rate(http_requests_total{service="payment-api"}[1h]))
) > (14.4 * 0.001)
AND
(
  sum(rate(http_requests_total{status_code=~"5..", service="payment-api"}[5m]))
    /
  sum(rate(http_requests_total{service="payment-api"}[5m]))
) > (14.4 * 0.001)
```

Adjust `0.001` to match your error rate budget (e.g., 0.001 for 99.9% SLO, 0.0001 for 99.99% SLO).

## Alert Severity Levels

Define exactly four severity levels. More than four creates confusion; fewer than four forces inappropriate paging.

| Level | Meaning | Action required | Paging mode |
|-------|---------|-----------------|-------------|
| SEV1 | Immediate user impact or SLO burn rate critical | Page now; wake up on-call | Loud: phone call + push |
| SEV2 | Significant degradation; SLO at risk within hours | Page; respond within 30 minutes | Push notification |
| SEV3 | Minor degradation or predictable risk | Create ticket; investigate next business day | Slack message only |
| SEV4 | Informational; trend to watch | Dashboard panel only | No notification |

## Complete Alert Anatomy

Every alert must include all of these fields:

```yaml
# Prometheus alerting rule example
groups:
  - name: payment-api
    rules:
      - alert: PaymentAPIHighErrorRate
        expr: |
          (
            sum(rate(http_requests_total{status_code=~"5..", service="payment-api"}[5m]))
              /
            sum(rate(http_requests_total{service="payment-api"}[5m]))
          ) > 0.01
        for: 5m
        labels:
          severity: sev2
          team: payments
          service: payment-api
          env: production
        annotations:
          summary: "Payment API error rate above 1%"
          description: "Error rate is {{ $value | humanizePercentage }} over the last 5 minutes. Threshold: 1%."
          runbook_url: "https://wiki.internal/runbooks/payment-api-high-error-rate"
          dashboard_url: "https://grafana.internal/d/payment-api/overview?orgId=1&var-env=production"
```

**Required fields:**
- `summary`: One sentence, plain English, understandable by any engineer at 3am
- `description`: What the current value is and what the threshold is (include the numbers)
- `runbook_url`: Direct URL to the specific runbook, not the runbook index
- `dashboard_url`: Direct link to the relevant panel or dashboard

**Required labels:**
- `severity`: Drives routing in Alertmanager or PagerDuty
- `team`: Routes to the correct on-call rotation
- `service`: For grouping and filtering
- `env`: Prevents staging alerts routing to production on-call

**The `for` duration:** Almost every alert needs a `for` duration of at least 2-5 minutes. Without it, a transient 1-second spike pages someone. The right value depends on how quickly a real problem at this threshold would cause user harm.

## Alert Anti-Patterns

| Anti-pattern | Problem | Fix |
|-------------|---------|-----|
| No `for` duration | Fires on transient spikes; constant noise | Add `for: 5m` or appropriate duration |
| Raw count thresholds | "500 errors/min" sounds alarming but may be 0.001% of traffic | Use ratios: `errors / total` |
| Missing runbook URL | On-call has to figure it out at 3am without context | Link every alert to a specific runbook |
| Same threshold across environments | Staging has 1% of production traffic; 10 errors is noise in prod, critical in staging | Use per-environment thresholds or disable alerts in staging entirely |
| Alerts that always fire on deployment | Rolling deploys cause transient errors | Add a maintenance window or use `for` duration longer than the deploy window |
| Duplicate alerts for the same symptom | Multiple phones ring for one problem | Group and deduplicate in Alertmanager |
| Paging for informational events | "Disk at 60%" is a dashboard item, not a page | Use appropriate severity; SEV3 at best |
| No owner label | Alert fires and nobody knows who to call | Every alert must have a `team` label |

## Alert Routing and Inhibition (Alertmanager)

Route alerts to the right team based on labels:

```yaml
# alertmanager.yaml
route:
  receiver: default
  group_by: [alertname, env, service]
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    - match:
        team: payments
        severity: sev1
      receiver: payments-pagerduty
    - match:
        team: payments
        severity: sev2
      receiver: payments-slack
    - match:
        team: platform
      receiver: platform-pagerduty

# Inhibition: if a SEV1 fires, suppress SEV2 alerts for the same service
inhibit_rules:
  - source_match:
      severity: sev1
    target_match:
      severity: sev2
    equal: [service, env]
```

## Alert Quality Review Process

Run this review quarterly and after any week with more than 10 pages:

1. Pull the past 30 days of page history from your alerting tool (PagerDuty, OpsGenie, Alertmanager)
2. For each alert: count firings, count meaningful human actions, count automatable responses
3. Calculate the actionable rate: `meaningful-actions / total-firings`
4. Target: 30-50% actionable rate. Below 10% is a crisis.
5. Identify the top 5 alerts by frequency
6. For each top-5 alert: automate the response, improve the threshold, or delete the alert
7. Identify alerts that never fired in 30 days: are they testing the right thing?

## Alerting Tool Comparison

| Tool | Best for | Integration notes |
|------|---------|-------------------|
| Prometheus + Alertmanager | Kubernetes-native, complex routing | Requires managing your own HA setup |
| Grafana Alerting | Multi-data-source alerts from one UI | Works with Prometheus, Loki, CloudWatch, and more |
| Datadog Monitors | Full-stack SAAS with ML anomaly detection | High cost at scale; excellent for teams without dedicated ops |
| PagerDuty | Escalation, on-call routing, postmortem tracking | Integrates with most alert sources |
| OpsGenie | Similar to PagerDuty; Atlassian ecosystem | Good if your org uses Jira |
| VictorOps / Splunk On-Call | Enterprise, complex on-call structures | More setup overhead |

## Security Gotchas

- Security alerts (unauthorized access attempts, cert expiry, unexpected privilege escalations, anomalous data access) must never be silenced for noise reduction without a security team review. A security alert that is noisy needs a better threshold, not silence.
- Alert routing configurations (Alertmanager YAML, PagerDuty API keys, OpsGenie webhook secrets) contain credentials. Store them in a secrets manager and inject at runtime. Never commit them to version control.
- Alert payload annotations sent to third-party SAAS tools (PagerDuty, OpsGenie) may include metric label values that contain system architecture details. Review what you expose in alert descriptions.
- Verify that alert suppression rules and maintenance windows cannot be exploited to conceal a real security incident during a scheduled maintenance period. Security alerts should have an override that bypasses maintenance windows.
- Review alert routing rules after any on-call team changes to ensure alerts are not silently dropped due to a missing team membership.

## Reference Files

- [EXAMPLES.md](EXAMPLES.md): Complete alert rule examples for common SRE scenarios (latency, saturation, certificate expiry, queue depth, SLO burn rate)
