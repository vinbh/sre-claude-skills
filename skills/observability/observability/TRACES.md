# Traces Reference

## Core Concepts

A **trace** is the complete journey of a single request through your distributed system. A trace is composed of **spans**, where each span represents one unit of work: an incoming HTTP call, a database query, a gRPC call to a downstream service, or a critical section of business logic.

Every span carries:
- `trace_id`: Shared by all spans in the same request journey
- `span_id`: Unique identifier for this span
- `parent_span_id`: Points to the parent span (absent on root spans)
- `start_time` and `end_time`: The wall-clock duration of this operation
- `status`: `OK`, `ERROR`, or `UNSET`
- `attributes`: Key-value metadata describing the operation (method, URL, DB statement, error type)
- `events`: Timestamped log-like records within the span (exceptions, retries, significant moments)

## OpenTelemetry Architecture

The OTel Collector is the correct abstraction. Your application exports to the collector. The collector routes, processes, and exports to your backends. You change backends by changing collector config, not application code.

```
Service A → OTel SDK
Service B → OTel SDK   → OTel Collector → Tempo (traces)
Service C → OTel SDK                    → Prometheus (metrics from spans)
                                         → Loki (logs with trace context)
```

**Collector config (otelcol-config.yaml):**
```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024
  memory_limiter:
    limit_mib: 512
    check_interval: 1s
  # Redact sensitive attributes before exporting to any backend
  attributes/redact:
    actions:
      - key: http.request.body
        action: delete
      - key: db.statement
        action: hash     # Keep for query type identification but not exact values
      - key: user.email
        action: delete
      - key: http.response.body
        action: delete

exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls:
      ca_file: /certs/ca.crt
  prometheusremotewrite:
    endpoint: http://mimir:9009/api/v1/push

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, attributes/redact, batch]
      exporters: [otlp/tempo]
```

## Auto-Instrumentation

For most languages, OTel auto-instrumentation covers HTTP servers and clients, gRPC, common database clients, and messaging systems with zero code changes.

**Python (FastAPI / Flask):**
```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install
OTEL_SERVICE_NAME=payment-api \
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317 \
opentelemetry-instrument python app.py
```

**Node.js:**
```javascript
// tracing.js - load before any other imports
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-grpc');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');

const sdk = new NodeSDK({
  serviceName: 'payment-api',
  traceExporter: new OTLPTraceExporter({
    url: 'http://otel-collector:4317',
  }),
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();
```

**Java (Spring Boot):**
```yaml
# In application.yaml
management:
  tracing:
    sampling:
      probability: 0.1  # 10% baseline sampling
otel:
  exporter:
    otlp:
      endpoint: http://otel-collector:4317
  service:
    name: payment-api
```

**Go:**
```go
import (
    "go.opentelemetry.io/otel"
    "go.opentelemetry.io/otel/exporters/otlp/otlptrace/otlptracegrpc"
    sdktrace "go.opentelemetry.io/otel/sdk/trace"
)

func initTracer() (*sdktrace.TracerProvider, error) {
    exporter, err := otlptracegrpc.New(ctx,
        otlptracegrpc.WithEndpoint("otel-collector:4317"),
        otlptracegrpc.WithTLSCredentials(creds),
    )
    tp := sdktrace.NewTracerProvider(
        sdktrace.WithBatcher(exporter),
        sdktrace.WithSampler(sdktrace.TraceIDRatioBased(0.1)),
    )
    otel.SetTracerProvider(tp)
    return tp, nil
}
```

## Manual Instrumentation

Auto-instrumentation covers infrastructure calls but misses business logic. Add manual spans for:
- Payment processing flows
- Order fulfillment steps
- Multi-step validation pipelines
- Batch processing jobs
- Any operation where "how long did this take?" and "what were the inputs?" matter for debugging

**Python example:**
```python
from opentelemetry import trace
from opentelemetry.trace import StatusCode

tracer = trace.get_tracer("payment-service")

def process_payment(order_id: str, amount_cents: int, currency: str) -> dict:
    with tracer.start_as_current_span("process_payment") as span:
        # Safe attributes: business identifiers, not PII or financial data
        span.set_attribute("order.id", order_id)
        span.set_attribute("payment.amount_cents", amount_cents)
        span.set_attribute("payment.currency", currency)
        # NEVER: span.set_attribute("payment.card_number", card_number)

        try:
            result = charge_stripe(amount_cents, currency)
            span.set_attribute("payment.status", "success")
            span.set_attribute("stripe.charge_id", result.id)
            return {"status": "ok", "charge_id": result.id}
        except StripeCardDeclined as e:
            span.set_attribute("payment.status", "declined")
            span.set_status(StatusCode.ERROR, "card_declined")
            raise
        except StripeError as e:
            span.record_exception(e)
            span.set_status(StatusCode.ERROR, str(e))
            raise
```

## Sampling Strategies

Tracing 100% of requests in a high-traffic system is cost-prohibitive. Use a layered strategy.

| Strategy | Description | Best for |
|----------|-------------|---------|
| Head-based random | Sample X% of all traces at the root span | Low-traffic services, development |
| Tail-based | Decide after trace completes; always keep errors and slow traces | Production high-traffic services |
| Always-on | 100% of traces | Development and staging only |
| Adaptive | Increase rate automatically when error rate rises | Production default |

**Recommended production config (Grafana Tempo tail-based sampling):**
```yaml
# In tempo-config.yaml
compactor:
  ring:
    kvstore:
      store: memberlist

distributor:
  receivers:
    otlp:
      protocols:
        grpc:

overrides:
  defaults:
    ingestion:
      trace_idle_period: 10s
    compaction:
      block_retention: 336h  # 14 days

# Tail-based sampling: always keep errors and slow traces
query_frontend:
  search:
    duration_slo: 5s
    throughput_bytes_slo: 1.073741824e+09
```

For the application sampler:
```
Baseline: 10% of all traces
Always sample:
  - All traces with status=ERROR
  - All traces with duration > P95 threshold (e.g., 2 seconds)
  - All traces for high-value flows (payment, auth, checkout)
  - All traces during an active incident (raise rate to 100%)
```

## Trace Backends Comparison

| Backend | Best for | Sampling | Notes |
|---------|---------|----------|-------|
| Grafana Tempo | Cost-efficient, integrates with Loki/Mimir | Yes (tail-based) | Requires object storage |
| Jaeger (OSS) | Kubernetes-native, familiar UI | Limited (head-based only without plugin) | Excellent for getting started |
| Honeycomb | Teams new to tracing, excellent query UX | Yes (dynamic) | Proprietary; best-in-class UX |
| Datadog APM | Full platform integration with metrics/logs | Yes | Expensive at scale |
| AWS X-Ray | AWS-native (Lambda, ECS, API Gateway) | Yes | Limited outside AWS |
| Google Cloud Trace | GCP-native | Yes | Limited outside GCP |
| Zipkin | Legacy OSS | Limited | Declining adoption; prefer Jaeger or Tempo |

## TraceQL Patterns (Grafana Tempo)

**Find all failing traces for a service:**
```
{ .service.name = "payment-api" && status = error }
```

**Find slow traces:**
```
{ .service.name = "payment-api" && duration > 2s }
```

**Find traces by custom attribute:**
```
{ .order.id = "ord-99182" }
```

**Find high-latency DB calls within traces:**
```
{ .db.system = "postgresql" && duration > 500ms }
```

**Count error rate by span name:**
```
{ .service.name = "payment-api" && status = error } | rate()
```

**Compare latency between service versions:**
```
{ .service.name = "payment-api" && .service.version = "1.4.2" } | quantile_over_time(duration, 0.99) by (.service.version)
```

## Context Propagation Between Services

Every HTTP client call must forward the trace context header. With OTel auto-instrumentation this is automatic. When calling services without OTel, propagate manually:

```python
from opentelemetry.propagate import inject

headers = {}
inject(headers)  # Adds 'traceparent' and 'tracestate' headers
response = requests.post("https://external-service.com/api", headers=headers)
```

## Security Considerations for Traces

- Trace data can flow through Collector, backends, and query UIs operated by multiple teams. Treat it with the same care as logs.
- Always use TLS between the application and OTel Collector, and between the Collector and backends.
- Use the `attributes/redact` processor in the OTel Collector to strip PII, credentials, and request bodies before exporting to any third-party backend (Honeycomb, Datadog, etc.).
- Restrict access to trace backends. An engineer who can read metrics should not automatically be able to read trace request bodies, which may contain user data.
- Span attributes populated from user-controlled input (URL parameters, HTTP headers) can be used for injection attacks in trace query UIs. Sanitize or bound these values.
- Rotate TLS certificates for Collector endpoints on the same schedule as other service certificates.
