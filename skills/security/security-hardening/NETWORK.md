# Network Security

Network security in cloud-native systems has shifted from perimeter defense (firewall at the edge) to zero-trust (verify every connection regardless of source). This shift is driven by the reality that lateral movement within a "trusted" network is the most common post-breach attack pattern.

## Zero Trust Principles

1. **Never trust, always verify.** Network location is not a security control. A compromised pod inside the cluster should not have implicit access to all other pods.
2. **Least privilege access.** A service that does not need to talk to the database should be blocked from doing so at the network level, not just at the application level.
3. **Assume breach.** Design the network so that a compromise of any one component limits what an attacker can do. Segment, segment, segment.
4. **Authenticate workloads, not just users.** Every service-to-service call should be authenticated by workload identity (mTLS), not by IP address.

## Kubernetes Network Policies

By default, all pods in a Kubernetes cluster can communicate with all other pods. This is the correct default for development but catastrophically insecure for production.

**Deny-all baseline policy (apply first, then add explicit allows):**
```yaml
# Deny all ingress and egress traffic in the namespace
# Apply this to all production namespaces; then add specific allow rules
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: production
spec:
  podSelector: {}     # Apply to all pods in the namespace
  policyTypes:
    - Ingress
    - Egress
```

**Allow ingress from the load balancer only:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-api-ingress
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: payment-api
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              name: ingress-nginx    # Only the ingress controller namespace
          podSelector:
            matchLabels:
              app.kubernetes.io/name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8080
```

**Allow egress to the database only:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-api-egress-db
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: payment-api
  policyTypes:
    - Egress
  egress:
    - to:
        - podSelector:
            matchLabels:
              app: postgresql
      ports:
        - protocol: TCP
          port: 5432
    # Allow DNS (required for all services)
    - to:
        - namespaceSelector: {}
      ports:
        - protocol: UDP
          port: 53
        - protocol: TCP
          port: 53
```

**Network policy for external API calls via an egress proxy:**
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-api-egress-external
  namespace: production
spec:
  podSelector:
    matchLabels:
      app: payment-api
  policyTypes:
    - Egress
  egress:
    # Only allow external calls through the egress proxy, not directly to the internet
    - to:
        - podSelector:
            matchLabels:
              app: squid-proxy
          namespaceSelector:
            matchLabels:
              name: platform
      ports:
        - protocol: TCP
          port: 3128
```

## mTLS with a Service Mesh

Mutual TLS (mTLS) provides cryptographic proof of workload identity on both sides of every service-to-service connection. This is the cornerstone of zero trust inside a cluster.

### Istio

```yaml
# Enforce mTLS for all services in the production namespace
apiVersion: security.istio.io/v1beta1
kind: PeerAuthentication
metadata:
  name: default
  namespace: production
spec:
  mtls:
    mode: STRICT    # STRICT = reject plaintext; PERMISSIVE = accept both (for migration)
```

```yaml
# AuthorizationPolicy: only allow the order-service to call payment-api
apiVersion: security.istio.io/v1beta1
kind: AuthorizationPolicy
metadata:
  name: payment-api-authz
  namespace: production
spec:
  selector:
    matchLabels:
      app: payment-api
  rules:
    - from:
        - source:
            principals:
              - "cluster.local/ns/production/sa/order-service"
      to:
        - operation:
            methods: ["POST"]
            paths: ["/api/v1/charge"]
    - from:
        - source:
            principals:
              - "cluster.local/ns/monitoring/sa/prometheus"
      to:
        - operation:
            methods: ["GET"]
            paths: ["/metrics"]
```

### Linkerd

```bash
# Linkerd: verify mTLS is active between two services
linkerd viz edges pod -n production

# Annotate a namespace for automatic mTLS proxy injection
kubectl annotate namespace production linkerd.io/inject=enabled
```

### Cilium (eBPF-based, no sidecar)

```yaml
# CiliumNetworkPolicy: L7-aware policy (HTTP method + path)
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: payment-api-l7
  namespace: production
spec:
  endpointSelector:
    matchLabels:
      app: payment-api
  ingress:
    - fromEndpoints:
        - matchLabels:
            app: order-service
      toPorts:
        - ports:
            - port: "8080"
              protocol: TCP
          rules:
            http:
              - method: "POST"
                path: "/api/v1/charge"
```

## TLS Configuration

Enforce modern TLS standards on all endpoints:

```nginx
# Nginx: TLS hardening
ssl_protocols TLSv1.2 TLSv1.3;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305;
ssl_prefer_server_ciphers off;
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:10m;
ssl_session_tickets off;
ssl_stapling on;
ssl_stapling_verify on;

# HSTS: force HTTPS for 1 year, including subdomains
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
```

**Certificate management with cert-manager (Kubernetes):**
```yaml
# Issue a certificate from Let's Encrypt for an HTTPS endpoint
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: payment-api-tls
  namespace: production
spec:
  secretName: payment-api-tls-secret
  duration: 2160h    # 90 days
  renewBefore: 360h  # Renew 15 days before expiry
  dnsNames:
    - api.payments.example.com
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

## Ingress Security

```yaml
# Kubernetes Ingress with security headers and WAF annotations
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: payment-api
  namespace: production
  annotations:
    # TLS termination
    kubernetes.io/ingress.class: "nginx"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
    
    # Rate limiting
    nginx.ingress.kubernetes.io/limit-rps: "100"
    nginx.ingress.kubernetes.io/limit-connections: "20"
    
    # Security headers
    nginx.ingress.kubernetes.io/configuration-snippet: |
      add_header X-Frame-Options "DENY" always;
      add_header X-Content-Type-Options "nosniff" always;
      add_header X-XSS-Protection "1; mode=block" always;
      add_header Referrer-Policy "strict-origin-when-cross-origin" always;
      add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
spec:
  tls:
    - hosts:
        - api.payments.example.com
      secretName: payment-api-tls-secret
  rules:
    - host: api.payments.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: payment-api
                port:
                  number: 8080
```

## Egress Control

Uncontrolled egress is a data exfiltration vector. Every service should only be able to call the external destinations it needs.

**AWS: VPC endpoint for S3 (prevents S3 traffic from leaving AWS network):**
```bash
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxx \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids rtb-xxxxx
```

**GCP: VPC Service Controls (prevent data exfiltration from GCP services):**
```bash
# Define a perimeter around sensitive GCP services
gcloud access-context-manager perimeters create payment-perimeter \
  --policy=[policy-name] \
  --resources=projects/[project-number] \
  --restricted-services=storage.googleapis.com,bigquery.googleapis.com
```

**Kubernetes: HTTP egress proxy for external API calls:**
```yaml
# Squid proxy deployment
# Services only allowed to reach external APIs via the proxy
# All proxy traffic is logged with the originating pod identity
env:
  - name: HTTP_PROXY
    value: "http://squid-proxy.platform.svc.cluster.local:3128"
  - name: HTTPS_PROXY
    value: "http://squid-proxy.platform.svc.cluster.local:3128"
  - name: NO_PROXY
    value: "10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,.cluster.local"
```

## Security Gotchas

- **NetworkPolicies are enforced by the CNI plugin.** If your CNI does not support NetworkPolicy (some older versions of Flannel do not), the policies exist in etcd but are not enforced. Verify enforcement with `kubectl exec` and `nc` tests.
- **Istio PERMISSIVE mode is not secure.** It accepts both plaintext and mTLS. Use PERMISSIVE only during a migration to STRICT, and set a firm deadline for completing the migration.
- **NodePort services bypass NetworkPolicies.** If a service is exposed via NodePort, traffic reaches the pod directly through the node's network interface, bypassing any NetworkPolicy that applies to the pod. Use `Ingress` or `LoadBalancer` with a proper ingress controller.
- **DNS-based egress restrictions are weaker than IP-based restrictions.** An attacker who controls a compromised pod can bypass DNS-based restrictions by directly using IP addresses. Use both DNS and CIDR-based egress controls for defense in depth.
- **mTLS inside the cluster does not protect against a compromised pod.** If an attacker has code execution inside a pod, they have the pod's TLS private key and service account identity. mTLS prevents network eavesdropping and impersonation, not compromise of the pod itself.
- **Ingress rate limits can be bypassed if the real IP is not forwarded correctly.** Ensure `X-Forwarded-For` or `PROXY protocol` is configured correctly so rate limits are applied per-client IP, not per load balancer IP.
