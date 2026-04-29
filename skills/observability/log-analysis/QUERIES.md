# Log Query Reference

Platform-specific query patterns for common SRE investigation tasks. Adapt the service names, field names, and time windows to your environment.

## Grafana Loki (LogQL)

Loki uses label-based indexing. Always filter by labels first, then by log content. Label filters are fast; content filters scan within the matching label set.

**Find all errors in the last hour:**
```logql
{app="payment-api", env="production"} | json | level="error"
```

**Find errors with a specific message substring:**
```logql
{app="payment-api", env="production"} |= "lock timeout" | json
```

**Exclude noisy false-positive errors:**
```logql
{app="payment-api", env="production"} | json | level="error"
  != "HealthCheck"
  != "ReadinessProbe"
```

**Find all logs for a specific trace ID (cross-service):**
```logql
{env="production"} |= "0af7651916cd43dd8448eb211c80319c" | json
  | sort @timestamp asc
```

**Find the slowest requests (above 2 seconds):**
```logql
{app="payment-api"} | json | duration_ms > 2000
  | sort duration_ms desc
  | limit 50
```

**Count errors by type over time (for dashboard panels):**
```logql
sum by (error_code) (
  rate({app="payment-api", env="production"} | json | level="error" [1m])
)
```

**Error rate as a ratio (for SLO measurement from logs):**
```logql
sum(rate({app="payment-api", env="production"} | json | level="error" [5m]))
  /
sum(rate({app="payment-api", env="production"} [5m]))
```

**Find the first occurrence of an error pattern:**
```logql
{app="payment-api", env="production"} |= "payment_declined"
  | json
  | first_over_time(level[24h])
```

**Extract a field and filter on it:**
```logql
{app="payment-api"} | json | order_id="ord-99182"
```

**Unique users affected by errors (cardinality check):**
```logql
count_over_time({app="payment-api"} | json | level="error" | user_id != "" [1h])
```

---

## Elasticsearch / OpenSearch (Kibana KQL)

Kibana Query Language (KQL) for Kibana Discover. Use with Lucene for advanced aggregations.

**Filter by service and level:**
```kql
service: "payment-api" AND level: "error"
```

**Filter by level and time (use Kibana time picker for the range):**
```kql
service: "payment-api" AND level: "error" AND http_status >= 500
```

**Find a specific trace ID:**
```kql
trace_id: "0af7651916cd43dd8448eb211c80319c"
```

**Find messages containing a specific substring:**
```kql
service: "payment-api" AND message: "lock timeout"
```

**Exclude specific messages:**
```kql
service: "payment-api" AND level: "error" AND NOT message: "health_check"
```

**Lucene aggregation for top error messages (in Dev Tools console):**
```json
GET payment-api-logs-*/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "level": "error" } },
        { "range": { "@timestamp": { "gte": "now-1h" } } }
      ]
    }
  },
  "aggs": {
    "top_errors": {
      "terms": {
        "field": "error_code.keyword",
        "size": 10
      }
    }
  },
  "size": 0
}
```

---

## CloudWatch Logs Insights

Always scope to specific log groups to avoid scanning unnecessary data and incurring unexpected costs.

**Find recent errors:**
```sql
fields @timestamp, level, message, errorCode, requestId
| filter level = "error"
| sort @timestamp desc
| limit 100
```

**Error count over time (for a time-series panel):**
```sql
filter level = "error"
| stats count(*) as error_count by bin(1m)
| sort @timestamp asc
```

**Find a specific trace or request ID:**
```sql
filter traceId = "0af7651916cd43dd8448eb211c80319c"
| sort @timestamp asc
```

**P99 latency from logs:**
```sql
filter level = "info"
| stats pct(durationMs, 99) as p99, count(*) as request_count by httpPath
| sort p99 desc
```

**Top 10 slowest requests:**
```sql
fields @timestamp, httpPath, durationMs, userId
| filter durationMs > 0
| sort durationMs desc
| limit 10
```

**Count distinct users affected by errors:**
```sql
filter level = "error"
| stats count_distinct(userId) as affected_users
```

**Lambda cold start analysis:**
```sql
filter @message like /Init Duration/
| parse @message "Init Duration: * ms" as initDuration
| stats avg(initDuration) as avg_cold_start, max(initDuration) as max_cold_start, count(*) as cold_starts
```

---

## Datadog Log Query

**Basic service error filter:**
```
service:payment-api status:error @timestamp:[now-1h TO now]
```

**Find by trace ID:**
```
service:payment-api @trace_id:0af7651916cd43dd8448eb211c80319c
```

**Top error messages facet query:**
```
service:payment-api status:error | top(@message)
```

**Slow request investigation:**
```
service:payment-api @duration_ms:>2000 status:info
```

**Cross-service trace correlation:**
```
@trace_id:0af7651916cd43dd8448eb211c80319c
```

---

## Splunk SPL

**Recent errors with key fields:**
```splunk
index=production source="payment-api" level=error earliest=-1h
| table _time, host, message, error_code, trace_id, user_id
| sort _time
```

**Error rate over time:**
```splunk
index=production source="payment-api" earliest=-1h
| bucket _time span=1m
| stats count(eval(level="error")) as errors, count(*) as total by _time
| eval error_rate = errors/total
| timechart span=1m values(error_rate) as error_rate
```

**Find a trace ID across all sources:**
```splunk
index=production "0af7651916cd43dd8448eb211c80319c"
| sort _time asc
| table _time, source, host, message
```

**Top errors by frequency:**
```splunk
index=production source="payment-api" level=error earliest=-24h
| stats count by error_code
| sort count desc
| head 10
```

---

## gcloud / Google Cloud Logging

**Using gcloud CLI to query Cloud Logging:**
```bash
gcloud logging read \
  'resource.type="k8s_container"
   labels."k8s-pod/app"="payment-api"
   severity>=ERROR
   timestamp>="2025-01-15T14:00:00Z"
   timestamp<="2025-01-15T14:30:00Z"' \
  --project=my-project \
  --format=json \
  | jq '.[] | {time: .timestamp, message: .jsonPayload.message, error: .jsonPayload.error}'
```

**Using Log Explorer query syntax:**
```
resource.type="k8s_container"
labels."k8s-pod/app"="payment-api"
severity>=ERROR
jsonPayload.trace_id="0af7651916cd43dd8448eb211c80319c"
```

---

## jq for JSON Log Files

For local log files or exported JSON logs:

**Find all errors:**
```bash
cat service.log | jq 'select(.level == "error")'
```

**Find slow requests:**
```bash
cat service.log | jq 'select(.duration_ms > 2000) | {time: .timestamp, path: .http_path, duration: .duration_ms}'
```

**Count errors by error code:**
```bash
cat service.log | jq -r 'select(.level == "error") | .error_code' | sort | uniq -c | sort -rn
```

**Find logs for a specific trace ID:**
```bash
grep "0af7651916cd43dd8448eb211c80319c" service.log | jq .
```

**Timeline of a single request:**
```bash
cat service.log | jq 'select(.request_id == "req-f83a91b2")' | jq -s 'sort_by(.timestamp)'
```
