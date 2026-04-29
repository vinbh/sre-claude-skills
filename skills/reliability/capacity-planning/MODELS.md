# Capacity Models Reference

## CPU Capacity Model

```
# Variables
current_peak_rps       = max RPS observed in the past 30 days
rps_per_pod_at_70_cpu  = current_peak_rps / current_pod_count  (at 70% CPU utilization)
projected_peak_rps     = current_peak_rps * growth_multiplier

# Required pod count
required_pods = ceil(projected_peak_rps / rps_per_pod_at_70_cpu)

# With headroom
pods_with_headroom = ceil(required_pods * 1.3)

# Cost check
cost_delta = (pods_with_headroom - current_pod_count) * cost_per_pod_month
```

**Example:**
```
current_peak_rps       = 1,200 RPS
current_pod_count      = 8 pods
rps_per_pod_at_70_cpu  = 1,200 / 8 = 150 RPS per pod
projected_peak_rps     = 1,200 * 3 (holiday 3x multiplier) = 3,600 RPS
required_pods          = ceil(3,600 / 150) = 24 pods
pods_with_headroom     = ceil(24 * 1.3) = 32 pods
pods_to_add            = 32 - 8 = 24 additional pods
```

## Memory Capacity Model

```
# Variables
pod_baseline_memory_mb     = memory used by the pod before serving any traffic
memory_per_request_kb      = incremental memory per in-flight request
p99_latency_seconds        = time the average request holds memory
in_flight_requests_per_pod = rps_per_pod * p99_latency_seconds

# Memory per pod
memory_per_pod_mb = pod_baseline_memory_mb + (in_flight_requests_per_pod * memory_per_request_kb / 1024)

# Total cluster memory for this service
total_service_memory_gb = (pods_with_headroom * (memory_per_pod_mb + memory_limit_buffer_mb)) / 1024
```

**Example:**
```
pod_baseline_memory_mb     = 512 MB
memory_per_request_kb      = 50 KB (response caching + session state)
rps_per_pod                = 150 RPS
p99_latency_seconds        = 0.2 s
in_flight_requests_per_pod = 150 * 0.2 = 30 requests
memory_per_request_mb      = (30 * 50 KB) / 1024 = 1.5 MB
memory_per_pod_mb          = 512 + 1.5 = ~514 MB
set_limit_to               = 768 MB (50% buffer above baseline for spikes)
```

## Database Connection Model

```
# Variables
max_pods                   = maximum pod count at full scale-out
connections_per_pod        = connection pool size per pod (application config)
db_max_connections         = maximum connections the DB engine allows (set in DB config)
safe_connection_limit      = db_max_connections * 0.8  (20% buffer for system connections)

# Required connection capacity
required_connections = max_pods * connections_per_pod

# Check
if required_connections > safe_connection_limit:
    options:
    1. Add a connection pooler (PgBouncer, pgpool): effective multiplies safe limit by 10-50x
    2. Upgrade DB instance class (more RAM = more connections)
    3. Reduce connections_per_pod in application config
    4. Read-replica for read-only queries
```

**Example:**
```
max_pods                   = 32
connections_per_pod        = 20 (typical Django/Rails default)
required_connections       = 32 * 20 = 640 connections
db_max_connections         = 500 (db.t3.medium RDS instance)
safe_connection_limit      = 500 * 0.8 = 400

640 > 400 → Connection exhaustion at full scale!

Fix options:
1. Add PgBouncer: pool_size=200, server_pool_size=400 → 32 pods share 200 pooled connections
2. Upgrade to db.r6g.xlarge: max_connections = 700 → safe limit = 560 (still not enough)
3. Use PgBouncer + db.r6g.xlarge: 700 * 0.8 = 560 connections, PgBouncer multiplexes 32 * 20 = 640 app connections to 200 server connections
```

## Disk I/O Model

```
# Variables
write_ops_per_request      = average writes to disk per request (DB writes + logging)
read_ops_per_request       = average reads from disk per request (DB reads + cache misses)
peak_rps                   = projected peak RPS

# Required IOPS
required_iops = peak_rps * (write_ops_per_request + read_ops_per_request)

# AWS gp3 baseline: 3,000 IOPS; max provisioned: 16,000 IOPS
# AWS io2: up to 64,000 IOPS; use for databases above 16,000 IOPS
# Read-through cache (Redis, Memcached) reduces read_ops_per_request
```

## Network Bandwidth Model

```
# Variables
avg_request_size_kb        = average payload size per request
avg_response_size_kb       = average response payload size
peak_rps                   = projected peak RPS

# Required bandwidth
required_mbps = (peak_rps * (avg_request_size_kb + avg_response_size_kb)) / 1024

# AWS instance network limits by class:
# t3.medium:   Up to 5 Gbps (burst)
# m6i.xlarge:  Up to 12.5 Gbps
# c6gn.xlarge: Up to 25 Gbps (network-optimized)
```

## Queue Depth Model

For message-queue-based systems:

```
# Variables
producer_rps               = messages produced per second
consumer_throughput_rps    = messages consumed per second per consumer
acceptable_lag_seconds     = maximum acceptable processing delay

# Required consumers
required_consumers = ceil(producer_rps / consumer_throughput_rps)

# Maximum queue depth at any point
max_queue_depth = producer_rps * acceptable_lag_seconds

# Alert threshold: page when queue depth exceeds
alert_threshold = max_queue_depth * 0.8
```

**Example (Kafka):**
```
producer_rps               = 10,000 messages/second
consumer_throughput_rps    = 2,000 messages/second per partition
acceptable_lag_seconds     = 30 seconds

required_partitions        = ceil(10,000 / 2,000) = 5 partitions
max_queue_depth            = 10,000 * 30 = 300,000 messages
alert_threshold            = 300,000 * 0.8 = 240,000 messages
```

## Growth Projection Models

### Linear growth

```
projected_rps = current_rps + (growth_rate_per_month * months_ahead)

# Example: 1,000 RPS current, 100 RPS/month growth, project 6 months ahead
projected_rps = 1,000 + (100 * 6) = 1,600 RPS
```

### Compound monthly growth rate (CMGR)

```
projected_rps = current_rps * (1 + monthly_growth_rate)^months_ahead

# Example: 1,000 RPS current, 8% monthly growth, project 6 months ahead
projected_rps = 1,000 * (1.08)^6 = 1,587 RPS
```

### Event multiplier (launch, holiday)

```
event_peak_rps = baseline_rps * event_multiplier

# Typical multipliers (calibrate from historical data):
# Product launch:    2x - 10x at peak, stabilizes at 1.5x - 3x above pre-launch
# Holiday traffic:   3x - 5x for e-commerce; 1.5x - 2x for B2B SaaS
# Marketing campaign: depends on expected reach; start with 2x and adjust
# Month-end billing: 3x - 8x for billing/payments services
```

## Autoscaler Configuration

Kubernetes HPA configuration based on the capacity model:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: payment-api
  namespace: production
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: payment-api
  # minReplicas: enough to handle baseline traffic with headroom
  minReplicas: 8
  # maxReplicas: based on capacity model; set a hard limit to prevent runaway scaling
  maxReplicas: 40
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          # Scale at 60% utilization to have headroom before new pods are ready
          averageUtilization: 60
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 75
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
        # Scale up fast: allow doubling pods in 60 seconds during a spike
        - type: Percent
          value: 100
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300   # Wait 5 minutes before scaling down
      policies:
        # Scale down conservatively: remove at most 10% of pods per minute
        - type: Percent
          value: 10
          periodSeconds: 60
```
