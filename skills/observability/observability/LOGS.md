# Logs Reference

## Structured Logging Format

Every service must emit structured JSON logs. Free-text logs do not scale; they cannot be reliably parsed, queried, or aggregated across thousands of instances.

**Required fields on every log line:**
```json
{
  "timestamp": "2025-01-15T14:32:11.234Z",
  "level": "info",
  "service": "payment-api",
  "version": "1.4.2",
  "env": "production",
  "region": "us-east-1",
  "host": "payment-api-7d4f9-xyz",
  "trace_id": "0af7651916cd43dd8448eb211c80319c",
  "span_id": "b7ad6b7169203331",
  "request_id": "req-f83a91b2",
  "message": "payment processed",
  "duration_ms": 142,
  "status": "success",
  "order_id": "ord-99182"
}
```

**Optional contextual fields (add when relevant):**
```json
{
  "user_id": "usr-4412",
  "session_id": "sess-bb91",
  "http_method": "POST",
  "http_path": "/api/v1/payments",
  "http_status": 200,
  "error_code": null,
  "error_message": null
}
```

## Log Levels

Use levels consistently across all services. Operators tune alerting and retention by log level. Abusing INFO or DEBUG destroys signal.

| Level | When to use | Emitted in production? |
|-------|-------------|------------------------|
| ERROR | An operation failed in a way that requires investigation or human action | Yes |
| WARN | Unexpected but recoverable; something may need attention | Yes |
| INFO | A significant business event completed normally (not every request) | Yes (selectively) |
| DEBUG | Detailed diagnostic data for a specific code path | No (enable on demand per-service) |
| TRACE | Step-by-step execution trace | Never in production |

**What to log at each level:**

- ERROR: Unhandled exceptions, failed external calls, data integrity violations, security events
- WARN: Retries that eventually succeeded, rate limiting applied, deprecated code paths invoked, config falling back to defaults
- INFO: Service started, request completed for a key business workflow, scheduled job completed, config loaded
- DEBUG: Every request/response body, function entry/exit, loop iterations

**Do not log at INFO for every request.** At 1000 RPS that is 86 million log lines per day per service, most of it noise. Use sampling or restrict INFO-level request logging to business-critical endpoints.

## What Never to Log

These are compliance and security violations, not just best practices:

| Category | Examples | Risk |
|----------|----------|------|
| PII | Name, email, phone number, IP address (where regulated), date of birth | GDPR, CCPA violation |
| Payment data | Credit card numbers, CVV, expiry date, bank account numbers | PCI DSS violation |
| Health data | Medical records, diagnosis codes, medication | HIPAA violation |
| Credentials | Passwords, API keys, JWT tokens, OAuth tokens, session cookies | Credential exposure |
| Secrets | Database passwords, private keys, certificates | Infrastructure compromise |
| Government IDs | SSN, passport number, driver license | Identity theft risk |

Implement log scrubbing middleware in the application before any log is emitted. Use regex patterns to detect and redact credit card formats (Luhn-matching), email addresses, and known secret formats (AWS `AKIA...` key patterns, GitHub `ghp_...` tokens, etc.).

## Sampling Strategy

Logging 100% of requests at INFO or above for high-traffic services is expensive and noisy. Use a tiered sampling strategy:

| Event type | Sample rate |
|------------|-------------|
| ERROR logs | 100% always |
| WARN logs | 100% always |
| Requests above P99 latency | 100% |
| Successful requests, critical endpoints (payment, auth) | 100% |
| Successful requests, general endpoints | 1-10% |
| Health check / liveness probe requests | 0% (never log) |

Implement adaptive sampling: increase the sample rate automatically when the error rate rises above a threshold. This ensures you have full log density during incidents without the storage cost during normal operation.

## Correlation IDs

Every request crossing a service boundary must propagate a trace ID. Use the W3C Trace Context standard:

```
traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
```

In each service:
1. On an incoming request, extract the `traceparent` header and continue the trace
2. On a request with no `traceparent`, generate a new trace ID (this service is the trace root)
3. Inject `trace_id` and `span_id` into every log line emitted during the request lifecycle
4. Forward the `traceparent` header to all downstream HTTP and gRPC calls

With OpenTelemetry auto-instrumentation, steps 1-4 are handled automatically for HTTP, gRPC, and most database clients.

## Log Collection Architecture

```
Application (JSON to stdout)
  └─ Fluent Bit / Promtail / Fluentd (node-level collector)
       └─ Log backend (Loki, Elasticsearch, CloudWatch, Datadog)
            └─ Grafana / Kibana / CloudWatch Insights (query and visualization)
```

Write logs to stdout. Never write to files directly in containerized workloads. The node-level collector picks them up, applies labels, and forwards to the backend.

## LogQL Patterns (Loki)

**Filter to errors in the last hour:**
```logql
{app="payment-api", env="production"} |= "level=error"
```

**Parse JSON and filter by field value:**
```logql
{app="payment-api"} | json | http_status >= 500 | line_format "{{.message}} - {{.error_message}}"
```

**Count error rate over time:**
```logql
sum(rate({app="payment-api"} | json | level="error" [5m])) by (service)
```

**Find all logs for a specific trace ID (cross-service correlation):**
```logql
{env="production"} |= "0af7651916cd43dd8448eb211c80319c"
```

**Slowest requests in the past 30 minutes:**
```logql
{app="payment-api"} | json | duration_ms > 2000 | sort duration_ms desc
```

**Error rate as a ratio from logs:**
```logql
sum(rate({app="payment-api"} | json | level="error" [5m]))
  /
sum(rate({app="payment-api"} [5m]))
```

## Elasticsearch / OpenSearch Patterns (Kibana KQL)

**Filter by service and level:**
```
service: "payment-api" AND level: "error"
```

**Find errors in a time range:**
```
service: "payment-api" AND level: "error" AND http_status >= 500
```

**Full-text search within messages:**
```
service: "payment-api" AND message: "lock timeout"
```

## CloudWatch Insights Patterns

**Count errors by endpoint:**
```sql
filter level = "error"
| stats count(*) as error_count by http_path
| sort error_count desc
| limit 20
```

**P99 latency by endpoint:**
```sql
filter level = "info"
| stats pct(duration_ms, 99) as p99_latency by http_path
| sort p99_latency desc
```

**Trace ID lookup:**
```sql
filter trace_id = "0af7651916cd43dd8448eb211c80319c"
| sort @timestamp asc
```

## Audit Logs

Audit logs are categorically different from operational logs and must be handled separately.

**Events that require audit logging:**
- Authentication: login, logout, and failed login attempts (with source IP)
- Authorization: access granted or denied to sensitive resources or APIs
- Sensitive data reads: who read which record and when
- Administrative actions: user created, role changed, permission elevated
- Secret access and rotation events
- Deployment and configuration change events
- Data export or bulk operations

**Audit log storage requirements:**
- Append-only: users and services must not be able to modify or delete their own audit trail
- Tamper-evident: use write-once storage (AWS CloudTrail, GCP Audit Logs, immutable S3 buckets with object lock)
- Separate from operational logs: do not mix with application stdout
- Minimum 90-day hot retention; 1-7 years cold retention depending on compliance requirements (SOC 2, PCI DSS, HIPAA have specific mandates)
- Alert on gaps: if audit log ingestion stops for more than 5 minutes, page someone

## Log Backend Comparison

| Backend | Best for | Query language | Cost model |
|---------|----------|----------------|-----------|
| Loki + Grafana | Kubernetes-native, low cost, label-based | LogQL | Storage-based |
| Elasticsearch + Kibana | Full-text search, rich aggregations | Lucene / KQL | Compute + storage |
| Splunk | Enterprise compliance, complex correlation, alerting | SPL | Per-GB ingest |
| CloudWatch Logs | AWS-native, zero setup for Lambda/ECS | CloudWatch Insights | Per-GB ingest + query |
| Google Cloud Logging | GCP-native | Log Explorer / SQL | Per-GB ingest |
| Datadog Logs | Unified with metrics and traces, excellent UX | Datadog Log Query | Per-GB ingest |
