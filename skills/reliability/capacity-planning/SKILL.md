---
name: capacity-planning
description: Forecast resource needs, prevent saturation-driven outages, and plan infrastructure procurement ahead of demand. Use when preparing for a traffic growth event, sizing a new service, planning for a product launch, running load tests, or reviewing whether current resources will hold through a projected growth period.
---

# Capacity Planning

Capacity planning is the practice of ensuring your systems have enough resources to handle future demand before that demand arrives. Saturation-driven outages are among the most preventable failures in production.

**Core principle:** Plan for the capacity you will need, not the capacity you have. Reactive scaling is too slow. At P99 traffic, you cannot add resources fast enough to prevent an outage.

## The Capacity Planning Cycle

```
Measure baseline → Model demand growth → Map demand to resources
   → Identify bottleneck → Validate with load test → Procure / provision → Repeat quarterly
```

## Phase 1: Establish Baseline

Before modeling growth, measure what you currently have and how you use it.

For each service, capture:

| Metric | How to measure | Target |
|--------|---------------|--------|
| Current peak RPS | `max_over_time(rate(http_requests_total[5m])[30d])` | Know your peak:average ratio |
| CPU utilization at peak | `max_over_time(container_cpu_usage_rate[30d])` | Below 70% sustained |
| Memory utilization at peak | `max_over_time(container_memory_usage_bytes[30d] / limit)` | Below 80% |
| Database connections at peak | `max_over_time(db_connections_active[30d])` | Below 80% of max |
| P99 latency at peak | `max_over_time(histogram_quantile(0.99, rate(duration_bucket[5m]))[30d])` | Within SLO |
| Throughput/saturation ratio | Throughput at 70% CPU vs at 100% CPU | Know your headroom |

**Headroom rule:** Always maintain at least 30% headroom above your measured peak. This accounts for traffic spikes, noisy neighbors, and the time lag between when you detect saturation and when new capacity is available.

## Phase 2: Model Demand Growth

Use historical growth trends plus known future events to project demand.

### Historical growth model

Pull 6-12 months of daily peak RPS data and fit a trend:

```promql
# Daily peak RPS over the past 6 months
max_over_time(
  sum(rate(http_requests_total{service="payment-api", env="production"}[5m]))[6:00:00]
)
```

Common growth models:
- **Linear growth:** steady organic user base growth; project forward with `y = mx + b`
- **Exponential growth:** rapid early-stage growth; project with `y = a * e^(bt)`
- **Seasonal:** spikes at predictable times (holiday traffic, month-end billing, events); model with seasonal decomposition

### Known event multipliers

Beyond baseline growth, account for:
- Product launches: traffic typically spikes 2x to 10x at launch, then stabilizes 1.5x to 3x above pre-launch
- Marketing campaigns: model expected scale based on historical campaign data
- Partnerships or integrations: estimate inbound traffic from partner traffic data
- Regulatory requirements: any deadline-driven user action triggers a spike

**Demand model template:**
```
Current peak RPS: 1,200
Monthly growth rate: 8% (from historical data)
Projected peak in 6 months: 1,200 * (1.08^6) = 1,905 RPS
Holiday traffic multiplier: 3x
Projected peak during holiday: 5,715 RPS

Capacity needed: 5,715 RPS with 30% headroom = 7,430 RPS
```

## Phase 3: Map Demand to Resources

For each resource type, calculate how many units you need to serve the projected demand.

### CPU capacity model

```
required_pods = ceil(projected_rps / rps_per_pod_at_70_percent_cpu)

Example:
  Current pod handles 400 RPS at 70% CPU
  Projected demand: 7,430 RPS
  Required pods = ceil(7,430 / 400) = 19 pods
  Current pod count: 8
  Gap: 11 pods
```

### Memory capacity model

```
required_memory = pod_baseline_memory + (incremental_memory_per_request * in_flight_requests)
in_flight_requests = rps * p99_latency_seconds

Example:
  Pod baseline: 512 MB
  Memory per request: 2 KB
  In-flight at 400 RPS, 200ms P99: 400 * 0.2 = 80 requests
  Memory per pod: 512 MB + (80 * 2 KB) ≈ 512 MB (request memory is negligible here)
```

### Database capacity model

```
required_db_connections = max_application_pod_count * connections_per_pod

Example:
  19 pods * 20 connections per pod = 380 connections
  Current RDS max connections (db.r6g.xlarge): 700
  Gap: No gap at current instance size (380 < 700 * 0.8 = 560)
  At 2x scaling: 38 pods * 20 = 760 connections - exceeds safe limit
  Action: Plan to move to connection pooling (PgBouncer) or upgrade instance before 2x
```

See [MODELS.md](MODELS.md) for complete resource model formulas and worked examples.

## Phase 4: Identify the Bottleneck

After modeling each resource, find which one runs out first as demand grows. That is the bottleneck. Fix the bottleneck, then re-run the model to find the next one.

Common bottlenecks and how to address them:

| Bottleneck | Early warning signal | Resolution |
|-----------|---------------------|------------|
| CPU saturation | CPU throttling rate rising | Scale out pods; optimize hot code paths |
| Memory saturation | Memory usage approaching limit; OOM kills | Increase memory limits; fix memory leaks; add swap |
| DB connections | Connection pool > 70% full | Add connection pooler (PgBouncer, pgpool); upgrade DB instance |
| DB IOPS | High disk I/O wait; slow query times | Upgrade storage type (gp2 → gp3 or io1); add read replicas; cache |
| Network bandwidth | Network saturation on nodes | Distribute traffic across nodes; optimize payload size |
| File descriptor limits | `too many open files` errors | Increase OS limits; review connection pooling |
| DNS lookup bottleneck | Latency spikes under load | DNS caching at the application level; reduce lookups |

## Phase 5: Load Test to Validate

The model tells you what you expect. The load test tells you what actually happens.

### Load testing methodology

1. **Define the test scenario:** Realistic user flows, not just raw RPS. A checkout test should include auth, product lookup, cart operations, and payment, not just HTTP GET on the home page.

2. **Warm up first:** Ramp traffic gradually over 5-10 minutes before reaching target load. JIT compilation, connection pools, and caches all need warmup time.

3. **Test at multiple levels:**
   - 50% of projected peak: validate the system is healthy
   - 100% of projected peak: confirm SLOs hold
   - 150% of projected peak: understand where degradation begins
   - 200% of projected peak: understand the failure mode (graceful degradation vs. hard crash)

4. **Watch these metrics during the test:**
   - Error rate (must stay within SLO at 100%)
   - P99 and P99.9 latency (must stay within SLO at 100%)
   - CPU, memory, connection pool utilization
   - Auto-scaler behavior (did it scale out fast enough?)
   - Recovery time after ramping back down

**Load testing tools:**

| Tool | Best for | Notes |
|------|---------|-------|
| k6 | Developer-friendly, scriptable, JavaScript | Excellent for API-level tests |
| Locust | Python-based, flexible user behavior modeling | Great for complex user flow simulation |
| Apache JMeter | Feature-rich GUI-based testing | Long history; can be complex |
| Gatling | Scala-based, high throughput, good reporting | Good for high-concurrency tests |
| Artillery | Node.js based, YAML config, cloud execution | Simple setup for HTTP and WebSocket |
| wrk / wrk2 | Extremely fast, minimal footprint | HTTP benchmarking; not full scenario simulation |
| AWS Distributed Load Testing | Managed, scalable, AWS-native | Good for AWS services |

**k6 example (realistic load test for an API):**
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate } from 'k6/metrics';

const errorRate = new Rate('errors');

export const options = {
  stages: [
    { duration: '5m', target: 100 },   // Ramp up
    { duration: '10m', target: 500 },  // Target load
    { duration: '5m', target: 1000 },  // Stress test at 2x
    { duration: '5m', target: 0 },     // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(99)<500'],  // 99th percentile under 500ms
    errors: ['rate<0.01'],             // Error rate under 1%
  },
};

export default function () {
  const res = http.post('https://api.example.com/v1/checkout', JSON.stringify({
    cart_id: `cart-${Math.random()}`,
  }), {
    headers: { 'Content-Type': 'application/json', 'Authorization': `Bearer ${__ENV.API_TOKEN}` },
  });

  check(res, {
    'status is 200': (r) => r.status === 200,
    'latency below 500ms': (r) => r.timings.duration < 500,
  });

  errorRate.add(res.status !== 200);
  sleep(1);
}
```

## Phase 6: Procurement and Provisioning Timeline

Plan capacity lead times:
- **Cloud auto-scaling:** seconds to minutes (but the maximum scale-out rate is bounded)
- **Cloud instance provisioning (manual):** 5-15 minutes for compute
- **Managed database upgrades (RDS, Cloud SQL):** 30-60 minutes with a brief failover
- **New service regions:** days to weeks (DNS, TLS, data replication, testing)
- **Hardware procurement (bare metal, on-prem):** weeks to months

**Rule:** Have capacity provisioned before you need it, not when you need it. For major events (launches, holidays), provision at least 2 weeks in advance and run a load test 1 week in advance.

## Security Gotchas

- Load tests against production systems must be authenticated and authorized. Unauthenticated load tests can be treated as DDoS attacks and trigger WAF blocks, IP bans, or security alerts. Inform your security and networking teams before running production load tests.
- Load test traffic can consume your SLO error budget. If you run a load test that degrades production performance, that consumption counts against your error budget. Run the majority of load tests in staging or against a dark traffic copy.
- Capacity models that include external API dependencies must account for rate limiting. A 3x scale-up may cause your calls to Stripe, Twilio, or a third-party data API to exceed their rate limits and generate errors that look like your own outage. Check vendor rate limits and request increases before your scale event.
- Autoscaling security: if an attacker can generate artificial traffic that triggers autoscaling, they can inflate your cloud bill. Set maximum autoscaling bounds explicitly and alert when the maximum is reached.
- Do not expose load testing endpoints or debug data generation endpoints in production. These are common paths for abuse.
