---
name: security-hardening
description: Comprehensive security hardening for production systems covering secrets management, IAM/RBAC, network security, supply chain integrity, and container security. Use when auditing a service's security posture, reviewing a new deployment for security gaps, responding to a security finding, or building security controls into a new service from the start.
---

# Security Hardening

Security is not a checklist you complete once. It is a continuous practice woven into every deployment, every code review, and every operational decision.

**Core principle:** Defense in depth. No single control is sufficient. Layer controls so that the failure or bypass of any one layer does not result in a full compromise.

## Security Domains

This skill covers five domains. See the reference files for deep dives.

1. [SECRETS.md](SECRETS.md): Secrets management, rotation, injection, and anti-patterns
2. [IAM.md](IAM.md): Identity and access management, RBAC, least privilege, and audit
3. [NETWORK.md](NETWORK.md): Zero trust networking, mTLS, network policies, and egress control
4. [SUPPLY-CHAIN.md](SUPPLY-CHAIN.md): SBOM, container signing, SLSA provenance, dependency management

## Hardening Audit Checklist

Use this as a starting point for any security audit. Mark each item pass, fail, or N/A with justification.

### Secrets

- [ ] No secrets are hardcoded in source code, Dockerfiles, Helm charts, or CI/CD configs
- [ ] Secrets are stored in a secrets manager (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, Azure Key Vault)
- [ ] Secrets are injected at runtime via environment variable injection or volume mounts from the secrets manager, not baked into images
- [ ] Secret scanning runs in CI on every PR and blocks merges on findings (GitLeaks, detect-secrets, GitHub Secret Scanning)
- [ ] Pre-commit hooks scan for secrets before they are ever committed
- [ ] All secrets have a defined rotation schedule; critical secrets rotate at least every 90 days
- [ ] Long-lived static credentials have been replaced with short-lived tokens or OIDC-based identity wherever possible
- [ ] Secret access creates an audit log entry (who, what, when)
- [ ] A revocation procedure exists and has been tested: if a secret is exposed, how fast can it be rotated?

### IAM and Access Control

- [ ] Every service has its own identity (service account, IAM role); no shared credentials between services
- [ ] All IAM roles and service accounts follow the principle of least privilege; no wildcard permissions
- [ ] Human access to production uses short-lived credentials (assumed roles, JIT access) rather than long-lived API keys
- [ ] Multi-factor authentication (MFA) is enforced for all human identities accessing production systems
- [ ] Privileged access (admin, database write, secrets read) requires a just-in-time grant with an explicit justification and auto-expiry
- [ ] All production access is session-recorded and audited (Teleport, AWS SSM Session Manager, GCP IAP)
- [ ] IAM permissions are reviewed quarterly; dormant accounts and unused roles are removed
- [ ] Break-glass accounts exist but require dual approval, create audit events, and are reviewed after every use
- [ ] RBAC in Kubernetes is configured with namespace-scoped roles; cluster-admin bindings are minimal and audited

### Network Security

- [ ] All service-to-service communication uses TLS (minimum TLS 1.2; prefer TLS 1.3)
- [ ] mTLS is enforced for service-to-service calls within the cluster (via Istio, Linkerd, or Cilium)
- [ ] Kubernetes NetworkPolicies restrict ingress and egress to only required sources and destinations
- [ ] No pods have unrestricted egress to the internet; external API calls go through an explicit proxy or a security group/firewall rule
- [ ] Services are not exposed directly via NodePort or LoadBalancer without a WAF or API gateway in front
- [ ] Sensitive internal APIs (admin APIs, management endpoints) are not exposed on the same port as public APIs
- [ ] Zero-trust principles applied: workloads are authenticated by identity, not by network location

### Container and Runtime Security

- [ ] Container images are built from minimal base images (distroless, Alpine, or a hardened base)
- [ ] Containers do not run as root (UID 0); a non-root user is specified in the Dockerfile
- [ ] Containers run with a read-only root filesystem where possible
- [ ] Container capabilities are dropped; `SYS_ADMIN`, `NET_ADMIN`, and `ALL` capabilities are never granted except with explicit justification
- [ ] `privileged: true` is never used in pod specs
- [ ] Host namespace sharing (`hostPID`, `hostNetwork`, `hostIPC`) is never used except in explicitly justified DaemonSets
- [ ] Container images are scanned for CVEs in CI (Trivy, Grype, Snyk, Docker Scout) and on a continuous basis in the registry
- [ ] No critical or high CVEs are left unaddressed without a documented risk acceptance
- [ ] Pod Security Standards are enforced at the namespace level (Baseline or Restricted profile)
- [ ] Kubernetes admission controllers enforce security policy (OPA Gatekeeper, Kyverno, or Kubernetes built-in PSA)

### Supply Chain

- [ ] Container images are signed using Sigstore/cosign and signatures are verified at deploy time
- [ ] A Software Bill of Materials (SBOM) is generated for every image and stored alongside the image
- [ ] SLSA provenance is generated for all build artifacts (minimum SLSA Level 2)
- [ ] Dependencies are pinned to exact versions in lockfiles (package-lock.json, go.sum, Pipfile.lock, etc.)
- [ ] Dependabot or Renovate automatically opens PRs for dependency updates
- [ ] Signed commits are enforced on the main branch
- [ ] The CI/CD pipeline itself is hardened: secrets are not available to fork PRs; build logs do not expose secrets; pipeline configs are version controlled

### Data Security

- [ ] Data at rest is encrypted (database encryption, S3 SSE or KMS, disk encryption)
- [ ] Data in transit is encrypted (TLS everywhere; no plaintext database connections across network boundaries)
- [ ] PII, financial data, and health data are identified and classified; access is restricted to services that need it
- [ ] A data retention policy is in effect; data that exceeds the retention period is deleted or anonymized
- [ ] Backup encryption: database and storage backups are encrypted and the encryption key is separate from the data

## Threat Model Quick Assessment

For any new service or significant change, answer these questions:

1. **What data does this service store or process?** Is any of it sensitive (PII, financial, health)?
2. **Who are the principals?** Which users, services, and administrators can call this service?
3. **What can go wrong if the service is compromised?** What is the blast radius?
4. **What are the trust boundaries?** Where does data cross a trust boundary (internet to internal, service to database)?
5. **What are the most likely attack vectors?** SQL injection? Credential theft? SSRF? Insecure deserialization?

For each trust boundary, ask: is this boundary authenticated? Is it authorized at the resource level? Is it audited?

## Security Incident Indicators

Watch for these signals; treat them as security incidents until proven otherwise:

| Signal | Possible cause |
|--------|---------------|
| Auth failures spike for a service account | Credential stuffing or compromised key |
| Sudden access to rarely-touched secrets | Lateral movement or insider threat |
| Unexpected egress traffic to an external IP | Data exfiltration or malware C2 |
| Admin actions outside business hours by a user account | Account compromise |
| Certificate validation failures | MITM attempt |
| Container running unexpected binaries or making kernel calls | Runtime compromise (cryptominer, shell) |
| IAM permission escalation not in any PR | Privilege escalation attack |
| Log gaps (missing audit logs for a time period) | Log deletion post-compromise |

## Security Review on Every Deployment

For every production deployment, include a security lens:

- Does this change grant any new permissions? (IAM, RBAC, network policy)
- Does this change touch any secrets or credentials?
- Does this change add new dependencies? Are they scanned and pinned?
- Does this change expose any new endpoints? Are they authenticated and authorized?
- Does this change process user-controlled input? Is it validated and sanitized?
- Does this change write user data anywhere new? Is that storage encrypted?

## Reference Files

- [SECRETS.md](SECRETS.md): Secrets management deep dive with tool configs and anti-pattern reference
- [IAM.md](IAM.md): IAM and RBAC patterns, least privilege, JIT access, and audit requirements
- [NETWORK.md](NETWORK.md): Zero trust, mTLS, NetworkPolicies, WAF, and egress control
- [SUPPLY-CHAIN.md](SUPPLY-CHAIN.md): SBOM generation, cosign signing, SLSA provenance, dependency pinning
