---
name: observability
description: Instrument and interpret the three pillars of observability (metrics, logs, traces) using OpenTelemetry and major backends. Use when setting up observability for a new service, deciding what signals to collect, reviewing instrumentation coverage, diagnosing why a system behaves unexpectedly, or asking "how do I know this is working?"
---

# Observability

Observability means being able to answer arbitrary questions about your system's behavior from its external outputs alone, without deploying new code. A system is truly observable when you can diagnose any production problem using only the telemetry it already emits.

**The three pillars:**
- **Metrics:** What is the system doing at aggregate scale, right now? (Time-series numbers)
- **Logs:** What happened to a specific operation, and why? (Immutable event records)
- **Traces:** Which path did a request take, and how long did each step take? (Request journey maps)

They answer different questions. Metrics surface the "what." Traces narrow the "where." Logs explain the "why." Use all three together.

## Observability Gap Checklist

If you cannot answer any of these questions from existing telemetry, you have a gap to close:

- [ ] Is the service healthy right now? (Metrics gap)
- [ ] What happened to this specific user request 3 days ago? (Log gap)
- [ ] Which microservice is responsible for this tail latency? (Trace gap)
- [ ] When did this behavior start? (Metrics gap: insufficient history or resolution)
- [ ] How often does this error occur for real users? (Metrics gap or log gap)
- [ ] What changed right before the problem started? (Deployment annotation gap)

## Instrumentation Strategy

Use **OpenTelemetry (OTel)** as the instrumentation layer. OTel provides vendor-neutral instrumentation that exports to any backend (Prometheus, Grafana Tempo, Jaeger, Datadog, Honeycomb, AWS X-Ray, Google Cloud Trace) without changing application code.

Architecture:
```
Application
  └─ OTel SDK (auto-instrumentation + manual spans)
       └─ OTel Collector
            ├─ Prometheus (metrics)
            ├─ Tempo / Jaeger (traces)
            └─ Loki / Elasticsearch (logs)
```

Your application code exports to the collector. The collector routes to backends. Switching backends requires only collector config changes, not code changes.

### Instrumentation Priority for a New Service

1. **Auto-instrumentation first** (OTel zero-code agent): immediate HTTP, gRPC, and DB metrics and traces with no code changes
2. **Structured JSON logging with trace IDs**: enables log-to-trace correlation from day one
3. **Manual business logic spans**: instrument checkout flows, payment processing, critical user paths that auto-instrumentation misses
4. **Custom SLI metrics**: add the specific service-level indicators that define "working" for this service
5. **Profiling** (if persistent latency you cannot explain with the above): continuous profiling with Pyroscope, Parca, or Datadog Profiling

## The Four Golden Signals

For any user-facing service, monitor these four signals before anything else. Alert on them before custom metrics.

| Signal | What to measure | Why it matters |
|--------|-----------------|----------------|
| Latency | P50, P95, P99, P99.9 response time | Slow is as bad as broken from the user's perspective |
| Traffic | Requests per second, by endpoint | Baseline for normalizing errors and capacity |
| Errors | 4xx and 5xx rate as a fraction of total requests | Direct measure of current user impact |
| Saturation | CPU, memory, connection pools, queue depth | Predicts degradation before users see it |

Alert on symptom thresholds, not on arbitrary numbers. The right threshold for P99 latency is "above your SLO," not "above 500ms."

## USE Method (Infrastructure Components)

For CPUs, disks, network interfaces, and database servers, use the USE method:

- **Utilization:** What fraction of available capacity is being used? (Aim for under 70% sustained)
- **Saturation:** How much work is queued or waiting? (Any nonzero queue is a warning sign)
- **Errors:** How many operations are failing at the hardware or OS level?

## RED Method (Service Request Handling)

For each service endpoint or operation, track:

- **Rate:** Requests per second (how much load is this endpoint handling?)
- **Errors:** Failed requests as a fraction of total (is it working?)
- **Duration:** Response time distribution (how fast is it?)

Apply RED per endpoint, not just per service. An elevated P99 on one endpoint can be masked by healthy averages across all endpoints.

## Correlation: The Real Power

The real value of observability is not any individual pillar but the ability to move between them during an investigation:

1. A Prometheus alert fires: error rate above 1% on the payment API
2. Open the Grafana dashboard: error spike started 14 minutes ago, correlates with a deployment annotation
3. Click a failing trace ID in Grafana Tempo: the trace shows a 4-second span on the database call
4. Jump from that span to the correlated Loki logs: the log shows a lock timeout on the `orders` table
5. Root cause identified: the new deployment introduced a query that holds a table lock too long

This workflow requires one thing: every log line and trace span must carry the same `trace_id`. Add it from day one.

**Correlation ID format (W3C Trace Context):**
```json
{
  "timestamp": "2025-01-15T14:32:11.234Z",
  "level": "error",
  "service": "payment-api",
  "version": "1.4.2",
  "trace_id": "0af7651916cd43dd8448eb211c80319c",
  "span_id": "b7ad6b7169203331",
  "request_id": "req-f83a91",
  "message": "lock timeout on orders table",
  "duration_ms": 4231,
  "error": "lock_timeout"
}
```

## Backend Selection Guide

| Need | Recommended OSS stack | Recommended SAAS |
|------|-----------------------|------------------|
| Metrics | Prometheus + Grafana | Datadog, New Relic |
| Logs | Loki + Grafana | Datadog Logs, Splunk |
| Traces | Tempo or Jaeger + Grafana | Datadog APM, Honeycomb |
| All three unified | Grafana LGTM stack (Loki, Grafana, Tempo, Mimir) | Datadog, Honeycomb |
| AWS-native | CloudWatch + X-Ray | Datadog with AWS integration |
| GCP-native | Google Cloud Monitoring + Cloud Trace | Datadog with GCP integration |

## Security Gotchas

- **Never log PII.** Names, email addresses, phone numbers, payment card numbers, SSNs, and health data must never appear in operational logs, even at debug level. Use opaque ID references instead.
- **Never log credentials.** Passwords, API keys, JWT tokens, session cookies, and database connection strings must be scrubbed before logs leave the application. Implement log sanitization middleware.
- **Trace data can contain request bodies.** Request bodies passed through spans may include sensitive fields. Configure the OTel Collector to redact or drop sensitive span attributes before exporting to third-party backends.
- **Metric label cardinality is a DoS vector.** If you use user-controlled input (URL parameters, user IDs) as a Prometheus label, a single malicious user can create millions of unique time series and crash your TSDB. Validate and bound all label values before emitting metrics.
- **Audit logs are not operational logs.** Who accessed what sensitive resource, who changed a configuration, and who escalated privileges must be stored in a separate, append-only, tamper-resistant log system with long retention. Do not commingle audit logs with application logs.
- **Scope observability data access.** Not everyone who can read metrics should be able to read trace request bodies or raw log lines. Apply RBAC to your observability backends.

## Reference Files

- [METRICS.md](METRICS.md): Naming conventions, PromQL patterns, histogram configuration, backend comparison
- [LOGS.md](LOGS.md): Structured logging format, log levels, sampling strategy, LogQL patterns
- [TRACES.md](TRACES.md): OTel setup, manual instrumentation, sampling strategy, trace backends
