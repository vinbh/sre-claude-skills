# Alert Examples

Production-ready alert rule configurations for common SRE scenarios. Customize thresholds to match your SLOs and traffic patterns.

## Latency Alerts

**API P99 latency above SLO threshold:**
```yaml
- alert: APIHighLatency
  expr: |
    histogram_quantile(
      0.99,
      sum by (le, service) (
        rate(http_request_duration_seconds_bucket{env="production"}[5m])
      )
    ) > 2.0
  for: 5m
  labels:
    severity: sev2
    team: platform
  annotations:
    summary: "{{ $labels.service }} P99 latency above 2 seconds"
    description: "P99 latency is {{ $value | humanizeDuration }} (threshold: 2s). This may breach the SLO if it continues."
    runbook_url: "https://wiki.internal/runbooks/high-latency"
    dashboard_url: "https://grafana.internal/d/api-overview"
```

**Long-tail latency (P99.9 spike, often user-invisible until scale):**
```yaml
- alert: APILongTailLatency
  expr: |
    histogram_quantile(
      0.999,
      sum by (le, service) (
        rate(http_request_duration_seconds_bucket{env="production"}[10m])
      )
    ) > 10.0
  for: 10m
  labels:
    severity: sev3
    team: platform
  annotations:
    summary: "{{ $labels.service }} P99.9 latency above 10 seconds"
    description: "P99.9 is {{ $value | humanizeDuration }}. Tail latency spike may indicate a resource leak or connection pool issue."
    runbook_url: "https://wiki.internal/runbooks/long-tail-latency"
```

## Error Rate Alerts

**Service error rate (raw ratio):**
```yaml
- alert: ServiceHighErrorRate
  expr: |
    (
      sum(rate(http_requests_total{status_code=~"5..", env="production"}[5m])) by (service)
        /
      sum(rate(http_requests_total{env="production"}[5m])) by (service)
    ) > 0.01
  for: 5m
  labels:
    severity: sev2
    team: "{{ $labels.service }}-team"
  annotations:
    summary: "{{ $labels.service }} error rate above 1%"
    description: "Error rate is {{ $value | humanizePercentage }} over the last 5 minutes."
    runbook_url: "https://wiki.internal/runbooks/{{ $labels.service }}-high-error-rate"
```

**Error rate spike on a specific critical endpoint:**
```yaml
- alert: CheckoutHighErrorRate
  expr: |
    (
      sum(rate(http_requests_total{endpoint="/api/v1/checkout", status_code=~"5..", env="production"}[5m]))
        /
      sum(rate(http_requests_total{endpoint="/api/v1/checkout", env="production"}[5m]))
    ) > 0.005
  for: 2m
  labels:
    severity: sev1
    team: payments
  annotations:
    summary: "Checkout endpoint error rate above 0.5%"
    description: "Error rate on /api/v1/checkout is {{ $value | humanizePercentage }}. Revenue-critical path."
    runbook_url: "https://wiki.internal/runbooks/checkout-errors"
```

## SLO Burn Rate Alerts (Multi-Window)

**Complete multi-window burn rate alerting for a 99.9% availability SLO:**
```yaml
groups:
  - name: slo-payment-api
    rules:

    # Ticket: slow burn (budget will be exhausted in about 30 days at this rate)
    - alert: PaymentAPISLOBurnRateSlow
      expr: |
        (
          sum(rate(http_requests_total{service="payment-api", status_code=~"5..", env="production"}[6h]))
            /
          sum(rate(http_requests_total{service="payment-api", env="production"}[6h]))
        ) > (1 * 0.001)
        AND
        (
          sum(rate(http_requests_total{service="payment-api", status_code=~"5..", env="production"}[3d]))
            /
          sum(rate(http_requests_total{service="payment-api", env="production"}[3d]))
        ) > (1 * 0.001)
      for: 0m
      labels:
        severity: sev3
        team: payments
        slo: payment-api-availability
      annotations:
        summary: "Payment API SLO slow burn: error budget being consumed"
        description: "Current burn rate is approximately 1x. Error budget may be exhausted by end of window if this continues."
        runbook_url: "https://wiki.internal/runbooks/slo-burn-rate"
        dashboard_url: "https://grafana.internal/d/payment-api-slo"

    # Page: fast burn (budget will be exhausted within 5 days)
    - alert: PaymentAPISLOBurnRateFast
      expr: |
        (
          sum(rate(http_requests_total{service="payment-api", status_code=~"5..", env="production"}[1h]))
            /
          sum(rate(http_requests_total{service="payment-api", env="production"}[1h]))
        ) > (6 * 0.001)
        AND
        (
          sum(rate(http_requests_total{service="payment-api", status_code=~"5..", env="production"}[30m]))
            /
          sum(rate(http_requests_total{service="payment-api", env="production"}[30m]))
        ) > (6 * 0.001)
      for: 0m
      labels:
        severity: sev2
        team: payments
        slo: payment-api-availability
      annotations:
        summary: "Payment API SLO fast burn: error budget burning at 6x rate"
        description: "Error budget will be exhausted in approximately 5 days at this rate. Immediate investigation required."
        runbook_url: "https://wiki.internal/runbooks/slo-burn-rate"

    # Page immediately: critical burn (budget will be exhausted within 2 hours)
    - alert: PaymentAPISLOBurnRateCritical
      expr: |
        (
          sum(rate(http_requests_total{service="payment-api", status_code=~"5..", env="production"}[5m]))
            /
          sum(rate(http_requests_total{service="payment-api", env="production"}[5m]))
        ) > (14.4 * 0.001)
        AND
        (
          sum(rate(http_requests_total{service="payment-api", status_code=~"5..", env="production"}[1h]))
            /
          sum(rate(http_requests_total{service="payment-api", env="production"}[1h]))
        ) > (14.4 * 0.001)
      for: 0m
      labels:
        severity: sev1
        team: payments
        slo: payment-api-availability
      annotations:
        summary: "Payment API SLO critical burn: budget exhausted within 2 hours"
        description: "Error rate is {{ $value | humanizePercentage }}. At this rate, the monthly error budget will be exhausted in 2 hours. Immediate response required."
        runbook_url: "https://wiki.internal/runbooks/slo-burn-rate"
```

## Saturation Alerts

**CPU throttling (pods being throttled, causing latency spikes):**
```yaml
- alert: PodCPUThrottling
  expr: |
    rate(container_cpu_throttled_seconds_total{env="production", container!=""}[5m])
      /
    rate(container_cpu_usage_seconds_total{env="production", container!=""}[5m])
    > 0.25
  for: 10m
  labels:
    severity: sev3
    team: platform
  annotations:
    summary: "Pod {{ $labels.pod }} CPU throttling above 25%"
    description: "Container {{ $labels.container }} in {{ $labels.pod }} is being CPU-throttled {{ $value | humanizePercentage }} of the time. This causes latency spikes."
    runbook_url: "https://wiki.internal/runbooks/cpu-throttling"
```

**Memory usage approaching limit:**
```yaml
- alert: PodMemoryPressure
  expr: |
    container_memory_usage_bytes{env="production", container!=""}
      /
    container_spec_memory_limit_bytes{env="production", container!=""}
    > 0.85
  for: 5m
  labels:
    severity: sev2
    team: platform
  annotations:
    summary: "Pod {{ $labels.pod }} memory usage above 85% of limit"
    description: "Container {{ $labels.container }} is at {{ $value | humanizePercentage }} of its memory limit. OOMKill risk."
    runbook_url: "https://wiki.internal/runbooks/memory-pressure"
```

**Database connection pool saturation:**
```yaml
- alert: DBConnectionPoolSaturation
  expr: |
    db_pool_connections_waiting{env="production"}
      /
    db_pool_connections_max{env="production"}
    > 0.5
  for: 2m
  labels:
    severity: sev2
    team: "{{ $labels.service }}-team"
  annotations:
    summary: "{{ $labels.service }} DB connection pool over 50% waiting"
    description: "{{ $value | humanizePercentage }} of max connections are in a waiting state. Service requests will queue or timeout."
    runbook_url: "https://wiki.internal/runbooks/db-connection-pool"
```

## Certificate Expiry Alerts

```yaml
- alert: CertificateExpirySoon
  expr: |
    (ssl_certificate_expiry_seconds - time()) / 86400 < 30
  for: 1h
  labels:
    severity: sev3
    team: platform
  annotations:
    summary: "Certificate for {{ $labels.domain }} expires in {{ $value | humanizeDuration }}"
    description: "The TLS certificate for {{ $labels.domain }} will expire in {{ printf \"%.0f\" $value }} days. Renew before expiry to avoid user-facing errors."
    runbook_url: "https://wiki.internal/runbooks/certificate-renewal"

- alert: CertificateExpiryImminent
  expr: |
    (ssl_certificate_expiry_seconds - time()) / 86400 < 7
  for: 1h
  labels:
    severity: sev1
    team: platform
  annotations:
    summary: "URGENT: Certificate for {{ $labels.domain }} expires in {{ printf \"%.0f\" $value }} days"
    description: "Certificate expires in under 7 days. Users will see security warnings and connection failures if not renewed immediately."
    runbook_url: "https://wiki.internal/runbooks/certificate-renewal"
```

## Queue Depth Alerts

**Message queue growing uncontrolled:**
```yaml
- alert: MessageQueueDepthHigh
  expr: |
    message_queue_depth_messages{env="production"} > 10000
  for: 10m
  labels:
    severity: sev2
    team: "{{ $labels.service }}-team"
  annotations:
    summary: "Queue {{ $labels.queue_name }} depth above 10,000 messages"
    description: "Queue depth is {{ $value }} messages. If consumers are not draining, this indicates a consumer failure or a write spike."
    runbook_url: "https://wiki.internal/runbooks/queue-depth"
```

**Queue consumer lag (Kafka):**
```yaml
- alert: KafkaConsumerLagHigh
  expr: |
    kafka_consumergroup_lag{env="production"} > 50000
  for: 5m
  labels:
    severity: sev2
  annotations:
    summary: "Kafka consumer group {{ $labels.consumergroup }} lag above 50,000"
    description: "Consumer group {{ $labels.consumergroup }} on topic {{ $labels.topic }} has a lag of {{ $value }} messages. Processing is falling behind production rate."
    runbook_url: "https://wiki.internal/runbooks/kafka-consumer-lag"
```

## Kubernetes-Specific Alerts

**Deployment rollout stalled:**
```yaml
- alert: DeploymentRolloutStalled
  expr: |
    kube_deployment_status_condition{condition="Progressing", status="false", env="production"} == 1
  for: 10m
  labels:
    severity: sev2
    team: platform
  annotations:
    summary: "Deployment {{ $labels.deployment }} rollout stalled in {{ $labels.namespace }}"
    description: "The deployment has not progressed in 10 minutes. Likely cause: failing readiness probes, image pull errors, or resource constraints."
    runbook_url: "https://wiki.internal/runbooks/deployment-stalled"
```

**PersistentVolume nearly full:**
```yaml
- alert: PersistentVolumeFull
  expr: |
    (
      kubelet_volume_stats_available_bytes{env="production"}
        /
      kubelet_volume_stats_capacity_bytes{env="production"}
    ) < 0.10
  for: 5m
  labels:
    severity: sev1
    team: platform
  annotations:
    summary: "PersistentVolume {{ $labels.persistentvolumeclaim }} is 90% full"
    description: "Only {{ $value | humanizePercentage }} of capacity remains. At full, writes will fail and the service will likely crash."
    runbook_url: "https://wiki.internal/runbooks/pv-full"
```
