# Metrics Reference

## Naming Conventions

Follow the `namespace_subsystem_unit` pattern. Units must be unprefixed base SI units. This makes PromQL queries predictable and tooling auto-suggest reliable.

**Correct:**
```
http_request_duration_seconds
http_requests_total
db_connections_active
cache_hit_ratio
queue_depth_messages
process_memory_bytes
```

**Incorrect:**
```
httpReqDurationMs        # wrong case, wrong unit prefix
errors                   # no namespace, too generic
my_service_thing_count_2 # meaningless versioning in name
request_latency          # missing unit
```

The `_total` suffix is mandatory for counters. The `_seconds`, `_bytes`, `_ratio` suffixes communicate the unit without needing documentation.

## Metric Types

| Type | Use for | Notes |
|------|---------|-------|
| Counter | Monotonically increasing events | Never decreases; resets to 0 on restart. Use `rate()` in PromQL. |
| Gauge | Values that go up and down | Current value: temperature, queue depth, memory usage |
| Histogram | Latency distributions with configurable buckets | Aggregatable across instances. Prefer over Summary. |
| Summary | Pre-computed client-side quantiles | Not aggregatable. Use only for client-side percentile accuracy with a single instance. |

Always use histograms for latency, not summaries. Histograms can be aggregated across replicas with `histogram_quantile()`. Summaries cannot.

## Histogram Bucket Configuration

The default Prometheus Go client buckets (.005, .01, .025, .05, .1, .25, .5, 1, 2.5, 5, 10 seconds) are wrong for most services. Define buckets that straddle your SLO target, with density where your traffic actually falls.

```go
// For an API with a 200ms P99 SLO:
prometheus.NewHistogramVec(prometheus.HistogramOpts{
    Name:    "http_request_duration_seconds",
    Help:    "HTTP request latency in seconds",
    Buckets: []float64{0.005, 0.010, 0.025, 0.050, 0.100, 0.150, 0.200, 0.300, 0.500, 1.0},
}, []string{"method", "endpoint", "status_code"})

// For a batch job with a 30s P99 SLO:
Buckets: []float64{0.5, 1, 2, 5, 10, 15, 20, 30, 60, 120}
```

Rule of thumb: put 4-6 buckets below your SLO target, 2-3 above it, and none above 10x your target.

## Label Design

Labels are the most powerful and most dangerous part of Prometheus. Every unique combination of label values creates a separate time series.

**Always include:**

| Label | Example values | Purpose |
|-------|----------------|---------|
| `service` | `payment-api` | Which service emits this metric |
| `env` | `production`, `staging` | Separate environments in the same TSDB |
| `version` | `1.4.2` | Correlate regressions with deployments |
| `method` | `GET`, `POST` | HTTP verb for request metrics |
| `status_code` | `200`, `500` | Response code (group into 2xx/5xx if cardinality is a concern) |
| `endpoint` | `/api/v1/checkout` | Normalized route, never raw URL with path params |

**Never use as labels:**
- User IDs
- Request IDs or trace IDs
- IP addresses
- Any high-cardinality or user-controlled value

**Cardinality rule:** The total number of unique label value combinations for a single metric must stay below 10,000. Exceeding this in Prometheus causes memory explosion and query slowdowns.

## Core PromQL Patterns

**Request error rate (5xx fraction):**
```promql
sum(rate(http_requests_total{status_code=~"5.."}[5m]))
  /
sum(rate(http_requests_total[5m]))
```

**P99 latency from histogram:**
```promql
histogram_quantile(
  0.99,
  sum by (le, service) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)
```

**P99 latency comparison across versions (for canary deploys):**
```promql
histogram_quantile(0.99,
  sum by (le, version) (
    rate(http_request_duration_seconds_bucket{service="payment-api"}[5m])
  )
)
```

**Memory utilization per pod (Kubernetes):**
```promql
container_memory_usage_bytes{namespace="production"}
  /
container_spec_memory_limit_bytes{namespace="production"}
```

**CPU throttling rate (often-missed saturation signal):**
```promql
rate(container_cpu_throttled_seconds_total[5m])
  /
rate(container_cpu_usage_seconds_total[5m])
```
When this ratio exceeds 0.25, the container is frequently throttled and latency will be spiky.

**Connection pool saturation:**
```promql
db_pool_connections_waiting{service="payment-api"}
  /
db_pool_connections_max{service="payment-api"}
```

**Deployment-correlated error spike (using annotations):**
```promql
increase(http_requests_total{status_code=~"5.."}[30m])
```
Overlay deployment timestamps as Grafana annotations on the same panel for instant visual correlation.

## USE Method Metrics (Infrastructure)

### CPU
```promql
# Utilization
1 - avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) by (node)

# Saturation (load relative to core count)
node_load15 / count(node_cpu_seconds_total{mode="system"}) by (node)

# Errors (hardware faults, if available via IPMI/DCMI)
node_hwmon_fault_total
```

### Memory
```promql
# Utilization
(node_memory_MemTotal_bytes - node_memory_MemAvailable_bytes)
  /
node_memory_MemTotal_bytes

# Saturation (swap I/O indicates memory pressure)
rate(node_vmstat_pswpin[5m]) + rate(node_vmstat_pswpout[5m])

# Errors
node_memory_HardwareCorrupted_bytes > 0
```

### Disk
```promql
# Utilization (I/O time fraction)
rate(node_disk_io_time_seconds_total[5m])

# Saturation (I/O wait time, weighted)
rate(node_disk_io_time_weighted_seconds_total[5m])

# Errors
rate(node_disk_read_errors_total[5m]) + rate(node_disk_write_errors_total[5m])
```

### Network
```promql
# Utilization (bytes out as fraction of interface capacity)
rate(node_network_transmit_bytes_total{device!="lo"}[5m])

# Saturation (drops indicate bandwidth saturation)
rate(node_network_transmit_drop_total{device!="lo"}[5m])

# Errors
rate(node_network_transmit_errs_total{device!="lo"}[5m])
```

## Dashboard Layout Standard

One dashboard per service, structured in this order:

1. **Service health header:** SLO status badge, error budget remaining gauge, current severity if an incident is open
2. **Golden signals row:** Latency (P50/P99), Error rate, Traffic (RPS), Saturation (CPU + memory)
3. **Downstream dependencies row:** Database response time, cache hit rate, external API latency and error rate
4. **Resource details row:** Per-pod CPU, memory, restart count, disk usage
5. **Deployment marker:** Annotations showing deploy timestamps overlaid on all panels

Dashboard settings:
- Default time range: last 1 hour (enough to catch recent issues)
- Include a last 24 hours shortcut for trend analysis
- Use template variables for `namespace`, `cluster`, and `env` to avoid duplicate dashboards per environment

## Metrics Backend Comparison

| Backend | Best for | Key limitation |
|---------|---------|----------------|
| Prometheus | Kubernetes-native, rich PromQL ecosystem | Short default retention; no built-in HA |
| VictoriaMetrics | High cardinality, long retention, fast ingest | Smaller ecosystem than Prometheus |
| Thanos | Long-term Prometheus storage, global query view | Operational complexity |
| Grafana Mimir | Managed Prometheus at scale, multi-tenancy | Requires Grafana stack |
| Datadog Metrics | Unified with logs/traces/APM, excellent UX | High cost at scale |
| CloudWatch | AWS-native, zero setup for AWS services | Cost; limited query language |
| Google Cloud Monitoring | GCP-native | Vendor lock-in; limited outside GCP |
