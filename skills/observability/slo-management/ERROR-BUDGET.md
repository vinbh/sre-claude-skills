# Error Budget Reference

## Error Budget Tables

Monthly error budget by SLO target (30-day / 720-hour / 43,200-minute window):

| SLO Target | Error Budget (%) | Downtime per month | Downtime per week | Downtime per day |
|------------|------------------|-------------------|-------------------|------------------|
| 99.0% | 1.0% | 7 hours 12 min | 1 hour 41 min | 14 min 24 sec |
| 99.5% | 0.5% | 3 hours 36 min | 50 min 24 sec | 7 min 12 sec |
| 99.9% | 0.1% | 43 min 12 sec | 10 min 5 sec | 1 min 26 sec |
| 99.95% | 0.05% | 21 min 36 sec | 5 min 2 sec | 43 sec |
| 99.99% | 0.01% | 4 min 19 sec | 1 min | 8.6 sec |
| 99.999% | 0.001% | 25.9 sec | 6 sec | 0.86 sec |

Rolling 28-day error budget (recommended window):

| SLO Target | Total minutes | Error budget (minutes) |
|------------|---------------|------------------------|
| 99.0% | 40,320 | 403.2 min |
| 99.5% | 40,320 | 201.6 min |
| 99.9% | 40,320 | 40.3 min |
| 99.95% | 40,320 | 20.2 min |
| 99.99% | 40,320 | 4.03 min |

## Budget Consumed Per Incident

How much budget a single incident of a given duration and error rate consumes:

```
Budget consumed (minutes) = incident_duration_minutes * error_rate

Examples for a 99.9% SLO (40.3 min total budget):
  10 min at 100% error rate  → 10 min consumed (24.8% of budget)
  30 min at 50% error rate   → 15 min consumed (37.2% of budget)
  60 min at 10% error rate   → 6 min consumed  (14.9% of budget)
  5 min at 100% error rate   → 5 min consumed  (12.4% of budget)
```

A 30-minute full outage on a 99.9% SLO exhausts 74.4% of the monthly budget in one incident.

## Budget Remaining Formula

```promql
# Error budget remaining, in minutes (positive = remaining, negative = overrun)
(
  (
    sum(rate(http_requests_total{status_code!~"5..", service="payment-api"}[28d]))
      /
    sum(rate(http_requests_total{service="payment-api"}[28d]))
  ) - 0.999
) * 28 * 24 * 60
```

Replace `0.999` with your SLO target (e.g., `0.9999` for 99.99%).

**Budget remaining as a percentage of total budget:**
```promql
100 * (
  (
    sum(rate(http_requests_total{status_code!~"5..", service="payment-api"}[28d]))
      /
    sum(rate(http_requests_total{service="payment-api"}[28d]))
  ) - 0.999
) / (1 - 0.999)
```

## Burn Rate Calculation

Burn rate tells you how fast you are consuming your budget relative to the sustainable pace.

```
Burn rate = current_error_rate / error_budget_fraction

For a 99.9% SLO (0.1% error budget):
  Current error rate 0.5%  → burn rate = 0.5 / 0.1 = 5x  (budget exhausted in 6 days)
  Current error rate 1.44% → burn rate = 1.44 / 0.1 = 14.4x (budget exhausted in 2 hours)
  Current error rate 0.1%  → burn rate = 0.1 / 0.1 = 1.0x  (on track to exactly exhaust budget)
```

**Burn rate to exhaustion time (for 30-day window):**

| Burn rate | Budget exhausted in |
|-----------|---------------------|
| 1x | 30 days (end of window) |
| 2x | 15 days |
| 6x | 5 days |
| 14.4x | 2 hours |
| 720x | 1 minute (full outage) |

## Multi-Window Burn Rate Alert Thresholds

For a 99.9% SLO with a 30-day window (Google SRE-recommended values):

| Alert level | Short window | Long window | Burn rate | Time to exhaustion |
|-------------|-------------|-------------|-----------|-------------------|
| SEV3 (ticket) | 3 days | 6 hours | 1x | End of window |
| SEV2 (page) | 6 hours | 30 min | 6x | 5 days |
| SEV1 (page now) | 1 hour | 5 min | 14.4x | 2 hours |

**Scaling burn rate thresholds for different SLOs:**

The thresholds above are calculated for a 30-day window. For the same alert meaning ("budget exhausted in 2 hours"), the burn rate threshold scales directly with the window length. For a 28-day window, the SEV1 threshold is:

```
28-day burn rate for 2h exhaustion = (28 * 24) / 2 = 336x the budget fraction

At 0.1% budget: 336 * 0.001 = 0.336 error rate = 33.6% errors (that is correct; a 2-hour outage at this rate is severe)
```

For practical purposes, use the same burn rate multipliers (1x, 6x, 14.4x) and adjust the SLO target percentage in the PromQL expression instead.

## Error Budget Policy Decision Matrix

| Error budget remaining | Release allowed? | SRE review required? | Focus guidance |
|-----------------------|-----------------|---------------------|----------------|
| > 50% | Yes | No | Ship freely; invest in features |
| 25-50% | Yes | Recommended for high-risk changes | Monitor reliability; investigate trends |
| 10-25% | Yes, with caution | Yes, required | Prioritize reliability fixes alongside features |
| < 10% | Limited (low-risk only) | Yes, required | Reliability work takes priority |
| Exhausted | Security and P0 only | Yes, mandatory | All-hands on reliability; postmortem in progress |

**What counts as "exhausted":** The current observed SLI over the rolling 28-day window is below the SLO target.

## Attribution and Exclusions

Not all error budget consumption is equal. Track attribution to make policy decisions fair:

**Excludable consumption (does not count against the team's budget):**
- Errors caused by a dependency team's outage (their budget is charged)
- Errors caused by load tests or known synthetic traffic
- Errors from a platform-level failure (network, DNS, load balancer)
- Errors caused by a security attack that the team could not reasonably have prevented

**Always counts:**
- Deployment-caused errors
- Configuration errors
- Code bugs
- Runbook failures

Track attribution in postmortems. The error budget policy should specify who arbitrates disputed attribution (commonly: the SRE team, with escalation to engineering leadership).
