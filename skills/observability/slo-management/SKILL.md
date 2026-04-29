---
name: slo-management
description: Define, implement, and manage Service Level Objectives (SLOs) using SLIs, error budgets, and burn rate alerting. Use when creating SLOs for a service, reviewing whether existing SLOs are set correctly, calculating how much error budget remains, deciding whether to halt a release based on error budget, or building a burn rate alert.
---

# SLO Management

SLOs translate reliability into a business language. An SLO answers "what does good look like?" in a specific, measurable way. An error budget answers "how much can we afford to break things while still shipping features?"

**The three-layer hierarchy:**
- **SLI (Service Level Indicator):** The metric you measure. "Fraction of HTTP requests returning 2xx."
- **SLO (Service Level Objective):** The target you hold yourself to. "99.9% of requests return 2xx over a rolling 30-day window."
- **SLA (Service Level Agreement):** The contractual commitment with consequences. "We guarantee 99.5% availability; if we miss it, you get a credit."

SLOs are internal targets. SLAs are external commitments. Set your SLO tighter than your SLA. The gap is your buffer.

## Choosing the Right SLI

The best SLIs directly measure what users care about. Proxy metrics (CPU, queue depth) are useful for dashboards and debugging but make poor SLIs because they do not directly correlate with user experience.

**Good SLIs:**

| Dimension | SLI definition |
|-----------|----------------|
| Availability | `successful_requests / total_requests` |
| Latency | `requests_under_threshold / total_requests` (e.g., "fraction of requests completed under 500ms") |
| Freshness | `data_updated_within_window / total_data_points` (e.g., "fraction of events processed within 60 seconds of arrival") |
| Correctness | `correct_results / total_results` |
| Throughput | `time_above_minimum_rate / total_time` (e.g., "fraction of minutes where throughput was above 1,000 RPS") |

**SLI implementation (PromQL for availability):**
```promql
# Availability SLI: fraction of successful requests
sum(rate(http_requests_total{status_code!~"5..", service="payment-api"}[28d]))
  /
sum(rate(http_requests_total{service="payment-api"}[28d]))
```

**SLI implementation (PromQL for latency SLI):**
```promql
# Latency SLI: fraction of requests completing under 500ms
sum(rate(http_request_duration_seconds_bucket{le="0.5", service="payment-api"}[28d]))
  /
sum(rate(http_request_duration_seconds_count{service="payment-api"}[28d]))
```

## Setting the Right SLO Target

**Start with your users' expectations, not with your current performance.**

Questions to ask:
1. What is the minimum reliability level at which users stop noticing degradation?
2. What is the minimum reliability level at which users stop complaining to support?
3. What is the minimum reliability level at which users churn or lose trust permanently?

Then set the SLO at the minimum level that keeps users in category 2 (not complaining to support), with a buffer. This is usually lower than current performance for mature services.

**Common SLO targets by service type:**

| Service type | Typical SLO range |
|-------------|-------------------|
| Consumer product (web/mobile) | 99.5% - 99.95% |
| Internal APIs with human users | 99.0% - 99.9% |
| Background/batch processing | 95.0% - 99.5% |
| Real-time financial transactions | 99.95% - 99.99% |
| Infrastructure primitives (DNS, load balancer) | 99.99% - 99.999% |

**Avoid 100%.** A 100% SLO is unachievable, eliminates any error budget for deployment risk, and prevents all feature development. Even AWS S3 targets 99.99%, not 100%.

**Use rolling 28-day windows** (not calendar month). Rolling windows provide a consistent measure of recent reliability. Calendar months have different lengths and produce inconsistent budget calculations.

## Error Budget Calculation

Error budget is the allowed unreliability in absolute time over the SLO window.

```
Error budget = (1 - SLO target) * window duration

Examples for a 30-day window:
  99.9%  SLO  → 0.1%  of 43,200 min = 43.2  minutes of downtime allowed
  99.95% SLO  → 0.05% of 43,200 min = 21.6  minutes of downtime allowed
  99.99% SLO  → 0.01% of 43,200 min = 4.32  minutes of downtime allowed
```

See [ERROR-BUDGET.md](ERROR-BUDGET.md) for calculation tables and budget remaining formulas.

## Error Budget Policy

The error budget policy defines what the team does based on how much budget remains. It must be written down and agreed upon before the first budget breach.

**Standard error budget policy (adapt to your org):**

| Budget remaining | State | Action |
|-----------------|-------|--------|
| > 50% | Healthy | Ship freely; take calculated risks |
| 25% - 50% | Caution | Additional review on high-risk releases; investigate any ongoing incidents |
| 10% - 25% | Warning | All non-critical releases require SRE sign-off; focus engineering capacity on reliability |
| < 10% | Critical | Freeze all non-critical and non-security releases; all-hands on reliability work |
| Exhausted | Breach | No releases until budget recovers; mandatory postmortem; escalate to engineering leadership |

**Additional mandatory triggers (from Google SRE):**
- Any single incident consuming over 20% of the monthly error budget triggers a mandatory postmortem with at least one P0 action item
- Any single incident class that consumed over 20% of quarterly error budget requires a P0 item in the next quarter's planning

**Security override:** Security patches and critical vulnerability remediations are always allowed regardless of error budget state. Do not let the error budget policy block security work.

## Implementing SLOs in Prometheus

**Calculate current SLO compliance over a 28-day rolling window:**
```promql
# Availability SLO: is the service currently meeting 99.9%?
(
  sum(rate(http_requests_total{status_code!~"5..", service="payment-api"}[28d]))
    /
  sum(rate(http_requests_total{service="payment-api"}[28d]))
) * 100
```

**Error budget remaining (in minutes):**
```promql
# Minutes of error budget remaining in the current window
(
  (
    sum(rate(http_requests_total{status_code!~"5..", service="payment-api"}[28d]))
      /
    sum(rate(http_requests_total{service="payment-api"}[28d]))
  ) - 0.999
) * 28 * 24 * 60
```
A positive result means budget remaining. Negative means you have already exceeded the SLO.

**Burn rate (how fast budget is being consumed):**
```promql
# Current burn rate relative to the sustainable pace (1.0 = on track to exactly exhaust budget)
(1 - (
  sum(rate(http_requests_total{status_code!~"5..", service="payment-api"}[1h]))
    /
  sum(rate(http_requests_total{service="payment-api"}[1h]))
)) / (1 - 0.999)
```

## SLO Tooling

| Tool | What it provides | Best for |
|------|-----------------|---------|
| Prometheus + Grafana | Manual SLO dashboards with PromQL | Teams already on the Prometheus stack |
| Sloth | Generates SLO rules and burn rate alerts from a simple YAML spec | Reducing boilerplate for Prometheus SLOs |
| Nobl9 | Dedicated SLO management platform, multi-source | Orgs with mixed observability backends |
| Datadog SLOs | Built-in SLO tracking in Datadog | Teams already on Datadog |
| Google Cloud Monitoring | Native SLO support for GCP services | GCP-native services |
| Pyrra | OSS Prometheus-native SLO management | Kubernetes-native teams wanting Nobl9-like UX |

**Sloth SLO definition example (generates Prometheus rules automatically):**
```yaml
version: "prometheus/v1"
service: "payment-api"
labels:
  team: payments
  env: production
slos:
  - name: availability
    objective: 99.9
    description: "99.9% of payment API requests succeed"
    sli:
      events:
        error_query: >
          sum(rate(http_requests_total{service="payment-api", status_code=~"5.."}[{{.window}}]))
        total_query: >
          sum(rate(http_requests_total{service="payment-api"}[{{.window}}]))
    alerting:
      name: PaymentAPIAvailability
      page_alert:
        labels:
          severity: sev1
      ticket_alert:
        labels:
          severity: sev3
```

## SLO Review Cadence

| Frequency | Activity |
|-----------|---------|
| Weekly | Review error budget consumption. Are you on track? Any incident contribution? |
| Monthly | Full SLO review: did you meet the SLO? Update the error budget policy if needed. |
| Quarterly | Review SLO targets. Are they still calibrated to user expectations? Have usage patterns changed? |
| After major incidents | Assess whether the SLO should be adjusted based on incident impact data |

## Common SLO Mistakes

| Mistake | Problem | Fix |
|---------|---------|-----|
| Setting 100% SLO | Unachievable; eliminates all room for releases | Start at 99.9% and calibrate from user complaint data |
| SLO on mean latency | Means hide outliers; a 1-second P50 can coexist with a 60-second P99 | SLO on P99 or use a latency threshold fraction as the SLI |
| Calendar month windows | Different month lengths make comparisons inconsistent | Use rolling 28-day windows |
| Separate SLOs per region | Creates confusion about which region's SLO is "the" SLO | One global SLO, debug by region using metrics labels |
| SLO tighter than the SLA | No buffer; any SLO breach automatically violates the SLA | SLO should be tighter than SLA by at least 0.1-0.5 percentage points |
| SLO set at current performance | No incentive to improve; any incident is a breach | Set SLO at the minimum acceptable level, not the current level |

## Security Gotchas

- Error budget policies can be gamed: if error rate from internal health checks is included in the SLI denominator, bots can inflate the "good request" count artificially. Exclude non-user-originated traffic from SLI calculations.
- SLO dashboards that are publicly accessible or shared with external stakeholders expose information about system reliability and failure patterns. Treat SLO data as internal; share summaries rather than raw time-series.
- Security incidents that cause user-facing impact consume error budget just like availability incidents. Explicitly call this out in the error budget policy to prevent "that was a security incident, not an ops incident" arguments about budget attribution.
