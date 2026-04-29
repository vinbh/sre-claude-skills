---
name: log-analysis
description: Systematic log investigation methodology for diagnosing production problems. Use when investigating an incident, tracing a user complaint, correlating errors across services, reconstructing a timeline, or trying to understand why something happened in production.
---

# Log Analysis

Log analysis is the art of finding the signal in the noise. Production systems generate millions of log lines per day. The goal is to extract the specific sequence of events that explains a user-visible problem.

**Core principle (from Google SRE):** Do not start with "log everything and grep." Start with a specific hypothesis about what happened, then query for the evidence that confirms or refutes it.

## Investigation Framework

### Step 1: Establish the time window

Before opening a log query tool, determine:
- **Start:** When did the first anomaly appear in metrics? (Not when the alert fired or when the user reported it; the actual first signal.)
- **End:** When did normal behavior resume? (Or "ongoing" if still active)

A focused 10-minute window is 100x more useful than a 24-hour dump. Expand the window only if the narrow window yields no signal.

### Step 2: Identify the blast radius

- Which services are showing elevated error rates in metrics?
- Is the error concentrated on one endpoint, one region, or one user cohort?
- Is it correlated with a specific host, pod, or database replica?

Answers to these questions let you add precise filters to your queries.

### Step 3: Find the first error

The first error is more diagnostic than the most common error. The most common error is often a downstream symptom of an upstream cause.

```logql
# Loki: first errors in the window, sorted ascending
{app="payment-api", env="production"} | json | level="error"
  | sort @timestamp asc
  | limit 50
```

Look at the oldest errors in the time window. What service, what endpoint, what error message?

### Step 4: Follow the trace ID

If you have distributed tracing, find a trace ID from one of the failing log lines. Then search across all services for that trace ID to see the full request journey.

```logql
# All log lines across all services for a specific trace
{env="production"} |= "trace_id=0af7651916cd43dd8448eb211c80319c"
  | json
  | sort @timestamp asc
```

This gives you the complete picture: where the request entered, which service calls were made, where the failure occurred, and what the error was.

### Step 5: Look for patterns

After finding individual failing events, quantify:
- How many errors per minute? Is the rate growing or stable?
- Is the same error code dominating, or are there multiple different errors?
- Is the error consistent across all pods, or isolated to one?

```logql
# Error rate over time, grouped by error type
sum by (error_code) (
  rate({app="payment-api"} | json | level="error" [1m])
)
```

### Step 6: Correlate with changes

Check whether any deployment, configuration change, or external event coincides with the start of the error window. Look at:
- Deployment annotations in Grafana (overlaid on log count graphs)
- Git commit history for the service
- Feature flag change history
- Third-party status pages for external dependencies

### Step 7: Reconstruct the timeline

Build a timeline of events from oldest to newest across all evidence sources:

| Time | Source | Event |
|------|--------|-------|
| HH:MM:SS | metrics | Error rate starts climbing |
| HH:MM:SS | deployment log | `payment-api` v1.4.3 deployed to pod group 2 |
| HH:MM:SS | app log | First `db lock timeout` error on `orders` table |
| HH:MM:SS | trace | 4.2s span on DB query in checkout flow |
| HH:MM:SS | metrics | Alert fires for >1% error rate |
| HH:MM:SS | app log | Error rate peaks at 12% |

This timeline is the artifact that drives both the immediate fix and the postmortem.

## Common Patterns and What They Mean

| Log pattern | Likely cause | Where to look next |
|------------|-------------|---------------------|
| `connection refused` to DB | DB down, or connection pool exhausted | DB metrics: active connections, connection pool depth |
| `timeout` to upstream service | Upstream slow or overloaded | Upstream service P99 latency, upstream error rate |
| `OOM killed` | Container hit memory limit | `container_memory_usage_bytes` vs limit |
| `certificate verify failed` | Expired or misconfigured TLS cert | `ssl_certificate_expiry_seconds` |
| `rate limit exceeded` | Too many calls to an external API | API call rate metrics, check API provider status page |
| `permission denied` | IAM change or wrong service account | IAM audit logs, recent permission changes |
| `disk full` or `no space left` | PV full | `kubelet_volume_stats_available_bytes` |
| `deadlock detected` | Concurrent transactions fighting for the same locks | DB slow query log, lock contention metrics |

## Query Patterns by Backend

See [QUERIES.md](QUERIES.md) for the full set of platform-specific queries.

**Quick reference: find errors fast**

Loki / LogQL:
```logql
{app="[service]", env="production"} | json | level="error" | line_format "{{.timestamp}} {{.message}} {{.error}}"
```

Elasticsearch / Kibana KQL:
```
service: "[service]" AND level: "error" AND @timestamp: [now-1h TO now]
```

CloudWatch Insights:
```sql
fields @timestamp, level, message, errorCode
| filter level = "error"
| sort @timestamp asc
| limit 200
```

Datadog:
```
service:[service] status:error @timestamp:[now-1h TO now]
```

Splunk SPL:
```
index=production source="[service]" level=error earliest=-1h | table _time, message, error_code | sort _time
```

## Security Gotchas

- Log queries may return results containing PII (user IDs, email addresses logged by mistake, IP addresses) or credentials. Handle query results with the same care as the underlying data. Do not paste raw log dumps into Slack or shared docs.
- If an investigation reveals logs were missing for a time window, do not assume a gap is benign. Missing logs can indicate log deletion (a sign of an attacker covering tracks) or a logging pipeline failure. Investigate the gap before concluding the system was clean.
- Access to production log backends should require authentication and produce its own audit trail. Unlogged log access is a security blind spot.
- When investigating a potential security incident, preserve log evidence before anything is rotated, deleted, or re-indexed. Take snapshots or exports before enabling any cleanup jobs.
- In multi-tenant systems, ensure your log queries are scoped to the correct tenant. Cross-tenant log visibility is a data breach waiting to happen.
- Avoid running exploratory queries with `limit` removed on systems that charge per-GB-scanned (CloudWatch Insights, BigQuery). A runaway query on 90 days of logs can create a large unexpected bill.
