# IAM and Access Control

Identity and access management is the foundation of production security. The most common breach path is not a sophisticated zero-day exploit; it is compromised, over-privileged credentials.

## Principle of Least Privilege

Every principal (user, service account, IAM role) should have exactly the permissions required to perform its documented function, and no more.

**What "least privilege" means in practice:**
- A read-only API service should have read-only database credentials
- A deployment pipeline should be able to deploy to its namespace but not to other namespaces
- A developer should be able to read production logs but not modify production infrastructure
- An alert routing webhook should be able to post to Slack but not read secrets

**What "least privilege" does not mean:**
- Constant permission requests that block engineering work (that is miscalibration, not security)
- A different IAM role for every individual function if those functions share the same trust boundary

## Kubernetes RBAC

### Role anatomy

```yaml
# Minimal role for a service that reads ConfigMaps and exposes metrics
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: payment-api
  namespace: production
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
    resourceNames: ["payment-api-config"]   # Limit to specific resources, not all configmaps

---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: payment-api
  namespace: production
subjects:
  - kind: ServiceAccount
    name: payment-api
    namespace: production
roleRef:
  kind: Role
  name: payment-api
  apiGroup: rbac.authorization.k8s.io
```

**Common over-privilege patterns to fix:**

| Problem | Risk | Fix |
|---------|------|-----|
| `ClusterRole` with `resources: ["*"]` | Full cluster read; credential theft exposes everything | Scope to specific resources and namespaces |
| `ClusterRoleBinding` for application service accounts | Cluster-wide permissions for a namespace-scoped service | Use `Role` + `RoleBinding` instead |
| `verbs: ["*"]` on any resource | Can delete, modify, and escalate | List specific verbs: `["get", "list", "watch"]` |
| `cluster-admin` binding for developers | Any developer account compromise is a full cluster compromise | Use scoped roles; break-glass for admin |
| Service account token auto-mounted and unused | Any code execution in the pod can use the token | Set `automountServiceAccountToken: false` on pods that do not use the API |

### Audit existing RBAC

```bash
# Find all cluster-admin bindings
kubectl get clusterrolebindings -o json | jq -r '.items[] | 
  select(.roleRef.name=="cluster-admin") | 
  .metadata.name + ": " + (.subjects // [] | map(.kind + "/" + .name) | join(", "))'

# Find roles with wildcard resources or verbs
kubectl get clusterroles -o json | jq -r '.items[] | 
  select(.rules[]? | (.resources[]? == "*") or (.verbs[]? == "*")) | 
  .metadata.name'

# Find service accounts with auto-mount enabled
kubectl get pods -n production -o json | jq -r '.items[] | 
  select(.spec.automountServiceAccountToken != false) | 
  .metadata.name'
```

## AWS IAM

### Role-based access for services

```json
// EC2/ECS/Lambda role: minimal permissions for a service that reads from S3 and writes to SQS
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::my-bucket",
        "arn:aws:s3:::my-bucket/payment-api/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": ["sqs:SendMessage"],
      "Resource": "arn:aws:sqs:us-east-1:123456789012:payment-events"
    }
  ]
}
```

### Developer access via IAM Identity Center (SSO)

```json
// Permission set for read-only production access
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "logs:DescribeLogGroups",
        "logs:DescribeLogStreams",
        "logs:GetLogEvents",
        "cloudwatch:GetMetricData",
        "cloudwatch:ListMetrics",
        "xray:GetTraceSummaries",
        "xray:GetTraceGraph"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Deny",
      "Action": [
        "iam:*",
        "organizations:*",
        "account:*"
      ],
      "Resource": "*"
    }
  ]
}
```

### GitHub Actions OIDC (no long-lived keys)

```json
// Trust policy for a GitHub Actions role
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:my-org/my-repo:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

This eliminates long-lived AWS credentials from GitHub entirely.

## Just-in-Time (JIT) Access

For human access to production: grant access when needed, auto-expire it when done.

**Pattern for production database access:**
```bash
# Engineer requests JIT access via Teleport or custom tooling
# The request creates an audit trail and notifies a reviewer

# Teleport example: request elevated database access
tsh db connect --db-name=production-postgres --role=readonly \
  --request-reason="Investigating incident INC-2025-0112" \
  --request-reviewers=@security-team

# Access is granted for 2 hours, then automatically revoked
# All SQL queries are logged to the session recording
```

**JIT access requirements:**
- Justification required (linked to an incident or change ticket)
- Approval workflow for sensitive systems
- Auto-expiry (maximum 8 hours; 2 hours for admin access)
- Session recording for all terminal or database access
- Automatic notification to a security Slack channel when break-glass is invoked

## Audit Requirements

Every access control decision that matters must be logged:

| Event type | Required log fields |
|-----------|---------------------|
| Successful authentication | principal, method (password/OIDC/cert), source IP, timestamp |
| Failed authentication | principal, method, source IP, reason, timestamp |
| Authorization decision (deny) | principal, resource, action, policy that denied, timestamp |
| Privilege escalation | principal, target role, justification, approver, timestamp |
| Break-glass access | principal, resource, justification, ticket, timestamp |
| IAM policy change | who changed it, old value, new value, timestamp |
| Service account key creation | principal, key ID, expiry, timestamp |

**Audit log storage requirements:**
- Minimum 90-day hot retention; 1-7 years cold (per compliance requirement)
- Write-once storage (AWS CloudTrail with S3 Object Lock, GCP Audit Logs with log buckets)
- Alert on gaps in audit log ingestion (more than 5 minutes without events from a normally-active account)
- Alert on unusual patterns: authentication outside business hours, access to rarely-touched resources, access from new IP ranges

## Access Review

Run a quarterly access review:

1. **Export all active credentials and roles:** IAM users and their last-used dates, service account keys, GitHub team memberships, production SSH keys
2. **Identify dormant accounts:** Any human account inactive for more than 90 days
3. **Identify over-privileged accounts:** Compare permissions to what the account has actually used (AWS IAM Access Analyzer, GCP IAM Recommender)
4. **Revoke or downscope:** Dormant accounts are deactivated; over-privileged accounts are downscoped to observed usage
5. **Document exceptions:** Any account that remains over-privileged with a documented justification and a review date

## GCP IAM

```bash
# Audit: find service accounts with owner or editor role
gcloud projects get-iam-policy [project-id] --format=json | \
  jq -r '.bindings[] | select(.role=="roles/owner" or .role=="roles/editor") | 
  .role + ": " + (.members | join(", "))'

# Audit: find service account keys older than 90 days
gcloud iam service-accounts list --format="value(email)" | while read SA; do
  gcloud iam service-accounts keys list --iam-account="$SA" \
    --format="value(name,validAfterTime)" 2>/dev/null | \
    awk -v sa="$SA" '{print sa " " $0}'
done

# Assign least-privilege role (read-only Cloud SQL)
gcloud projects add-iam-policy-binding [project-id] \
  --member="serviceAccount:payment-api@[project-id].iam.gserviceaccount.com" \
  --role="roles/cloudsql.client"
```

## Security Gotchas

- **AWS IAM Access Analyzer findings are often ignored.** Schedule a weekly review of Access Analyzer findings as a mandatory operational task. Unaddressed findings that are then exploited are far worse than the toil of reviewing them.
- **Kubernetes service account tokens are JWTs.** They can be decoded by anyone who obtains them. Do not log pods' service account token values.
- **`kubectl exec` bypasses RBAC in subtle ways.** A user with `exec` permission can escalate privileges to the container's service account and to whatever secrets are mounted in the pod. Treat `exec` access as equivalent to root access to all secrets mounted in that pod.
- **OIDC provider misconfiguration is a critical vulnerability.** If the trust policy for an OIDC-based role (GitHub Actions, Kubernetes workload identity) is too broad, anyone with access to the trusted identity provider can assume the role. Always scope trust policies to specific repositories, branches, or namespaces.
- **Audit logs must be shipped out-of-band.** If an attacker compromises a system and can modify its own audit logs, the logs are forensically worthless. Ship audit logs immediately to an external, append-only system that the compromised system cannot write to after the fact.
