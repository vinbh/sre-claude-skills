# Safe Production Commands Reference

Commands that are safe to run in production during an investigation. "Safe" means read-only, no side effects on running services, and produces an audit log via the platform's session recording.

All commands should be run through an audited access proxy (Teleport, AWS SSM, GCP IAP) rather than via direct SSH.

---

## Kubernetes

### Read Service State

```bash
# List pods with status
kubectl get pods -n [namespace]
kubectl get pods -n [namespace] -l app=[service] -o wide

# Describe a pod (shows events, resource limits, container status)
kubectl describe pod [pod-name] -n [namespace]

# Get all recent events for a namespace
kubectl get events -n [namespace] --sort-by='.lastTimestamp'

# Read a pod's logs (no side effects)
kubectl logs [pod-name] -n [namespace] --tail=200
kubectl logs [pod-name] -n [namespace] -c [container-name] --previous  # previous container

# Stream logs (for real-time observation)
kubectl logs -f [pod-name] -n [namespace]

# Deployment state
kubectl get deployments -n [namespace]
kubectl rollout history deployment/[service] -n [namespace]
kubectl rollout status deployment/[service] -n [namespace]

# ConfigMaps and Secrets (values may be sensitive; treat with care)
kubectl get configmap [name] -n [namespace] -o yaml
kubectl get secret [name] -n [namespace] -o yaml  # base64 encoded; decode only what you need

# HPA state
kubectl get hpa -n [namespace]
kubectl describe hpa [hpa-name] -n [namespace]

# PersistentVolume status
kubectl get pv
kubectl get pvc -n [namespace]
kubectl describe pvc [pvc-name] -n [namespace]

# Network policies (to check if traffic is being blocked)
kubectl get networkpolicies -n [namespace] -o yaml

# Service endpoints (check if the service is routing to the right pods)
kubectl get endpoints [service-name] -n [namespace]
```

### Read Resource Utilization

```bash
# Current CPU and memory usage per pod
kubectl top pods -n [namespace]
kubectl top pods -n [namespace] --sort-by=memory

# Current CPU and memory usage per node
kubectl top nodes
kubectl top nodes --sort-by=cpu

# Resource limits and requests
kubectl get pods -n [namespace] -o json | jq '.items[] | {name: .metadata.name, limits: .spec.containers[].resources.limits, requests: .spec.containers[].resources.requests}'
```

### Read Cluster-Level State

```bash
# Node status
kubectl get nodes -o wide
kubectl describe node [node-name]

# Cluster resource quotas
kubectl describe resourcequota -n [namespace]
kubectl get limitrange -n [namespace] -o yaml

# Pod disruption budgets
kubectl get pdb -n [namespace]
```

---

## AWS (Safe Read-Only)

```bash
# Check EC2 instance health
aws ec2 describe-instances --filters "Name=tag:Name,Values=[service-name]" --query 'Reservations[*].Instances[*].{ID:InstanceId,State:State.Name,Type:InstanceType}'

# Check ELB/ALB target health
aws elbv2 describe-target-health --target-group-arn [target-group-arn]

# Check RDS instance status
aws rds describe-db-instances --db-instance-identifier [db-identifier] --query 'DBInstances[*].{Status:DBInstanceStatus,Engine:Engine,Class:DBInstanceClass}'

# Check CloudWatch metrics (15 minutes of errors)
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name HTTPCode_Target_5XX_Count \
  --dimensions Name=LoadBalancer,Value=[alb-name] \
  --start-time $(date -u -d '15 minutes ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 60 \
  --statistics Sum

# Check ECS service status
aws ecs describe-services --cluster [cluster-name] --services [service-name]

# Check SQS queue depth
aws sqs get-queue-attributes \
  --queue-url [queue-url] \
  --attribute-names ApproximateNumberOfMessages,ApproximateNumberOfMessagesNotVisible

# Recent CloudTrail events for a user or role (audit trail)
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=Username,AttributeValue=[username] \
  --start-time $(date -u -d '1 hour ago' +%Y-%m-%dT%H:%M:%S)
```

---

## GCP (Safe Read-Only)

```bash
# List GKE node pools and status
gcloud container node-pools list --cluster=[cluster-name] --region=[region]

# Check Cloud SQL instance status
gcloud sql instances describe [instance-name]

# Check Cloud Run service status
gcloud run services describe [service-name] --region=[region]

# Check recent Cloud Logging errors
gcloud logging read \
  'resource.type="k8s_container" AND severity>=ERROR AND timestamp>="[YYYY-MM-DDTHH:MM:SSZ]"' \
  --project=[project-id] \
  --format=json \
  | jq '.[] | {time: .timestamp, msg: .jsonPayload.message}'

# Check Pub/Sub subscription backlog
gcloud pubsub subscriptions describe [subscription-name]
```

---

## Linux / System (on a debug pod or jump host, not on the service pod itself)

```bash
# Check network connectivity to a service
curl -sv http://[service-host]:[port]/health 2>&1

# DNS resolution check
nslookup [service-name].[namespace].svc.cluster.local
dig [service-name].[namespace].svc.cluster.local

# Check if a TCP port is open
nc -zv [host] [port]

# HTTP response timing
curl -o /dev/null -s -w "dns:%{time_namelookup} connect:%{time_connect} firstbyte:%{time_starttransfer} total:%{time_total}\n" http://[service-host]:[port]/

# Check memory and CPU on the host (if debugging a node directly)
free -h
uptime
top -bn1 | head -20

# Check disk space
df -h

# Check open file descriptors (may indicate leak)
cat /proc/sys/fs/file-nr
```

---

## Database (Read-Only Connections)

Always connect using a read-only database user during investigations. Never use a write-capable account "just to check something."

### PostgreSQL

```sql
-- Active connections and states
SELECT state, count(*), max(now() - query_start) AS longest_query
FROM pg_stat_activity
WHERE datname = current_database()
GROUP BY state;

-- Blocking queries
SELECT blocked.pid, blocking.pid AS blocking_pid,
       blocked.query AS blocked_query,
       blocking.query AS blocking_query
FROM pg_catalog.pg_locks AS blocked_locks
JOIN pg_catalog.pg_locks AS blocking_locks
  ON blocking_locks.locktype = blocked_locks.locktype
  AND blocking_locks.relation IS NOT DISTINCT FROM blocked_locks.relation
  AND NOT blocked_locks.granted
JOIN pg_stat_activity AS blocked ON blocked.pid = blocked_locks.pid
JOIN pg_stat_activity AS blocking ON blocking.pid = blocking_locks.pid;

-- Slowest queries (requires pg_stat_statements extension)
SELECT query, calls, total_exec_time / calls AS avg_ms,
       stddev_exec_time AS stddev_ms, rows
FROM pg_stat_statements
ORDER BY avg_ms DESC
LIMIT 20;

-- Table sizes
SELECT relname AS table, pg_size_pretty(pg_total_relation_size(relid)) AS size
FROM pg_stat_user_tables
ORDER BY pg_total_relation_size(relid) DESC;

-- Index usage (identify unused indexes)
SELECT relname, indexrelname, idx_scan, idx_tup_read, idx_tup_fetch
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

### MySQL / Aurora MySQL

```sql
-- Active queries
SHOW PROCESSLIST;

-- InnoDB lock status
SHOW ENGINE INNODB STATUS\G

-- Slow query log (if enabled)
SHOW VARIABLES LIKE 'slow_query_log%';
SELECT * FROM mysql.slow_log ORDER BY start_time DESC LIMIT 20;

-- Table sizes
SELECT table_name, table_rows,
       ROUND(data_length / 1024 / 1024, 2) AS data_mb,
       ROUND(index_length / 1024 / 1024, 2) AS index_mb
FROM information_schema.tables
WHERE table_schema = DATABASE()
ORDER BY data_length + index_length DESC;
```

---

## Commands That Require Explicit Justification Before Running

These commands have side effects or modify state. They are not inherently wrong to run, but they must be preceded by a stated justification in the incident channel:

- `kubectl rollout restart deployment/[service]` (triggers pod restarts, brief disruption)
- `kubectl scale deployment/[service] --replicas=[n]` (changes resource allocation)
- `kubectl rollout undo deployment/[service]` (rollback, may revert a fix)
- `kubectl exec -it [pod] -- /bin/sh` (enters a running container; modifies process state)
- `kubectl delete pod [pod-name]` (forces a pod restart)
- Any `kubectl apply`, `kubectl patch`, or `kubectl edit` (modifies cluster state)
- Any `aws` or `gcloud` command that is not a `describe`, `get`, `list`, or `read` operation
- Any database write, update, or delete, even in a "safe" transaction
