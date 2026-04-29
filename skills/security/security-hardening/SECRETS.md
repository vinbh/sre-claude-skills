# Secrets Management

Credential abuse was the initial attack vector in 22% of breaches (Verizon DBIR 2025). Secrets management is the highest-return security investment for most engineering teams.

## The Golden Rules

1. **No secret ever touches version control.** Not encrypted. Not base64 encoded. Not in a private repo. Never.
2. **Short-lived tokens beat long-lived passwords.** A token that expires in 1 hour has a 1-hour blast radius. A password that never rotates has an infinite blast radius.
3. **Unique credentials per service.** A compromised service should not allow access to other services.
4. **Secrets must be rotatable.** If you cannot rotate a secret without downtime, you cannot respond to a breach.
5. **All secret access creates an audit log entry.** Who accessed what, and when.

## Secret Lifecycle

| Stage | Requirements |
|-------|-------------|
| Creation | Generated with at least 256 bits of randomness; minimum required privileges only; transmitted via secure channel |
| Storage | Encrypted at rest in a dedicated secrets manager; not in environment variable files or application config |
| Injection | Injected at runtime via secrets manager SDK, sidecar, or volume mount; never baked into container images |
| Rotation | Automated where possible; rotation schedule matches sensitivity level; application handles rotation without restart |
| Revocation | Immediate revocation capability tested and documented; revocation creates an audit log entry |
| Expiration | Short-lived tokens preferred; long-lived secrets have a mandatory expiry enforced by the secrets manager |

## Rotation Schedule

| Secret type | Maximum lifetime | Rotation trigger |
|------------|------------------|------------------|
| CI/CD tokens | 90 days | Scheduled + on compromise |
| Service-to-service API keys | 90 days | Scheduled + on compromise |
| Database passwords | 90 days | Scheduled + on compromise |
| SSH host keys | 1 year | On compromise or host rebuild |
| TLS certificates | Per CA (Let's Encrypt: 90 days; internal CA: 1 year) | Automated; alert at 30 days before expiry |
| Root/admin credentials | 180 days | Scheduled + immediately after any admin access |
| Cloud provider long-lived keys | Delete and replace with OIDC/roles | Immediately |

## Secrets Managers by Platform

### AWS Secrets Manager

```python
# Retrieve a secret at runtime (Python)
import boto3
import json

def get_secret(secret_name: str, region: str = "us-east-1") -> dict:
    client = boto3.client("secretsmanager", region_name=region)
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response["SecretString"])

# Usage
db_config = get_secret("production/payment-api/database")
db_password = db_config["password"]
```

**Automatic rotation with Lambda:**
```python
# Lambda handler for automatic RDS password rotation
def lambda_handler(event, context):
    arn = event['SecretId']
    step = event['Step']
    
    if step == "createSecret":
        create_new_password(arn)
    elif step == "setSecret":
        set_password_on_db(arn)
    elif step == "testSecret":
        test_new_password(arn)
    elif step == "finishSecret":
        finalize_rotation(arn)
```

### HashiCorp Vault

```bash
# AppRole authentication (for service authentication)
# 1. Authenticate and get a token
VAULT_TOKEN=$(curl -s \
  --request POST \
  --data '{"role_id":"[role-id]","secret_id":"[secret-id]"}' \
  https://vault.internal:8200/v1/auth/approle/login \
  | jq -r '.auth.client_token')

# 2. Read a secret
curl -s \
  --header "X-Vault-Token: $VAULT_TOKEN" \
  https://vault.internal:8200/v1/secret/data/payment-api/db

# Dynamic database credentials (rotate automatically per-session)
# Vault generates a unique username/password for each request
vault read database/creds/payment-api-role
```

**Kubernetes integration with Vault Agent:**
```yaml
# Pod annotation for Vault Agent Injector
# The agent sidecar handles authentication and secret injection
metadata:
  annotations:
    vault.hashicorp.com/agent-inject: "true"
    vault.hashicorp.com/agent-inject-secret-db-config: "secret/data/payment-api/database"
    vault.hashicorp.com/agent-inject-template-db-config: |
      {{- with secret "secret/data/payment-api/database" -}}
      DB_HOST={{ .Data.data.host }}
      DB_PASSWORD={{ .Data.data.password }}
      {{- end -}}
    vault.hashicorp.com/role: "payment-api"
```

### Kubernetes External Secrets Operator

```yaml
# ExternalSecret: sync from AWS Secrets Manager to a Kubernetes Secret
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: payment-api-db-credentials
  namespace: production
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: SecretStore
  target:
    name: payment-api-db-credentials
    creationPolicy: Owner
  data:
    - secretKey: DB_PASSWORD
      remoteRef:
        key: production/payment-api/database
        property: password
    - secretKey: DB_HOST
      remoteRef:
        key: production/payment-api/database
        property: host
```

### GCP Secret Manager

```python
from google.cloud import secretmanager

def get_secret(project_id: str, secret_id: str, version: str = "latest") -> str:
    client = secretmanager.SecretManagerServiceClient()
    name = f"projects/{project_id}/secrets/{secret_id}/versions/{version}"
    response = client.access_secret_version(request={"name": name})
    return response.payload.data.decode("UTF-8")
```

## CI/CD Pipeline Secrets

```yaml
# GitHub Actions: correct pattern
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write    # Required for OIDC token
      contents: read
    steps:
      # Use OIDC to authenticate to AWS, not long-lived keys
      - name: Configure AWS credentials via OIDC
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/github-actions-deploy
          aws-region: us-east-1

      # Retrieve secret from Secrets Manager at deploy time
      - name: Get deployment secret
        run: |
          SECRET=$(aws secretsmanager get-secret-value \
            --secret-id production/deploy/token \
            --query SecretString --output text)
          echo "::add-mask::$SECRET"   # Mask from logs
          echo "DEPLOY_TOKEN=$SECRET" >> $GITHUB_ENV
```

**Never do this:**
```yaml
# WRONG: hardcoded secret or unmasked secret in env
env:
  DB_PASSWORD: "my-actual-password"    # Hardcoded: catastrophic
  API_KEY: ${{ secrets.API_KEY }}      # OK, but mask it if you echo it
steps:
  - run: echo "Password is $DB_PASSWORD"   # Never log secrets
```

## Secret Detection in CI

```yaml
# .github/workflows/secret-scan.yaml
name: Secret Scanning
on: [push, pull_request]

jobs:
  gitleaks:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # Full history for thorough scanning
      - uses: gitleaks/gitleaks-action@v2
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

```bash
# Pre-commit hook with detect-secrets
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.4.0
    hooks:
      - id: detect-secrets
        args: ['--baseline', '.secrets.baseline']
```

## Anti-Patterns Reference

| Anti-pattern | Risk | Correct approach |
|-------------|------|-----------------|
| Secret in git repo (any branch, any repo) | Permanent exposure via git history | Delete, rotate immediately, rewrite history with `git filter-repo` |
| Secret in environment variable file (`.env`) committed to git | Same as above | Add `.env` to `.gitignore`; use secrets manager |
| Secret in Docker image layer | Anyone who pulls the image has the secret | Build secrets with `--secret` flag (BuildKit); verify with `docker history` |
| Shared database password across services | One breach exposes all services | Unique credentials per service |
| No rotation policy | Long exposure window after a breach | Mandatory rotation schedule in secrets manager |
| Secret in logs (printed to stdout) | Log access = secret access | Implement log scrubbing; never log secrets |
| Secret in process environment (`/proc/pid/environ`) | Root on the host can read it | Use volume-mounted files (which can be set permissions `0400`) |
| Secret in Kubernetes Secret without encryption at rest | Etcd read access = secret access | Enable etcd encryption at rest; use external secrets instead |
| Secret passed via URL query parameter | URL logs, browser history, proxy logs | Pass via request body or Authorization header |
| Secret in Base64 in a ConfigMap | Base64 is encoding, not encryption | Use Kubernetes Secrets with RBAC restrictions, or External Secrets |

## What to Do When a Secret Is Exposed

1. **Revoke immediately.** Do not wait to assess impact. Rotate the credential the moment you know it is exposed.
2. **Rotate.** Generate a new credential through your automated rotation process. Test that the new credential works.
3. **Remove from history.** If the secret was committed to git, use `git filter-repo` (not `git filter-branch`) to rewrite history. Force-push all branches. All clones of the repo must be re-cloned.
4. **Assess the blast radius.** Review the audit log for the secret: when was it first exposed? Who or what accessed it? What actions were taken using it?
5. **File an incident.** A exposed secret is a security incident. Follow the incident response process. Notify the security team.
6. **Postmortem.** How did the secret get exposed? What control failed? Add scanning, rotation, or process improvements to prevent recurrence.
