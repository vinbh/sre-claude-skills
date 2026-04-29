# Supply Chain Security

Software supply chain attacks have surged: SolarWinds, Log4Shell, XZ Utils, and hundreds of smaller npm and PyPI package compromises have demonstrated that the attack surface extends far beyond your own code. Supply chain security answers: "Can I prove that what I built is what was deployed, and that none of its components have been tampered with?"

## The Three Questions

1. **What is in my software?** (SBOM: Software Bill of Materials)
2. **How was it built, and was it tampered with?** (SLSA provenance)
3. **Did it come from who it claims to?** (Sigstore/cosign signing)

## SBOM: Software Bill of Materials

An SBOM is a machine-readable inventory of every component in a software artifact: first-party code, third-party libraries, transitive dependencies, and their versions, licenses, and known vulnerabilities.

**Generate an SBOM for a container image with Syft:**
```bash
# Install Syft
curl -sSfL https://raw.githubusercontent.com/anchore/syft/main/install.sh | sh -s -- -b /usr/local/bin

# Generate SBOM in SPDX format (the US government mandate format)
syft [image-name]:latest -o spdx-json > sbom.spdx.json

# Generate in CycloneDX format (OWASP standard, widely supported)
syft [image-name]:latest -o cyclonedx-json > sbom.cyclonedx.json
```

**Integrate SBOM generation into GitHub Actions:**
```yaml
- name: Generate SBOM
  uses: anchore/sbom-action@v0
  with:
    image: ghcr.io/my-org/payment-api:${{ github.sha }}
    format: spdx-json
    output-file: sbom.spdx.json

- name: Attach SBOM to release
  uses: actions/upload-artifact@v4
  with:
    name: sbom
    path: sbom.spdx.json
```

**Scan SBOM for known vulnerabilities with Grype:**
```bash
# Scan an image directly
grype [image-name]:latest --fail-on high

# Scan an existing SBOM file
grype sbom:sbom.spdx.json --fail-on critical
```

## Image Signing with Sigstore/cosign

Signing proves that a specific image was built and published by a specific identity, and that the image has not been tampered with since it was signed.

**Sign an image using keyless signing (OIDC-based, no long-lived private key):**
```bash
# In GitHub Actions (keyless signing via OIDC)
COSIGN_EXPERIMENTAL=1 cosign sign \
  --yes \
  ghcr.io/my-org/payment-api@${{ steps.build.outputs.digest }}
```

**Verify an image signature before deploying:**
```bash
# Verify that the image was signed by a specific GitHub Actions workflow
cosign verify \
  --certificate-identity "https://github.com/my-org/my-repo/.github/workflows/release.yaml@refs/heads/main" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  ghcr.io/my-org/payment-api:latest
```

**Enforce signature verification at deploy time with Kyverno:**
```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: require-signed-images
spec:
  validationFailureAction: Enforce
  background: false
  rules:
    - name: check-image-signature
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaces: [production]
      verifyImages:
        - imageReferences:
            - "ghcr.io/my-org/*"
          attestors:
            - count: 1
              entries:
                - keyless:
                    subject: "https://github.com/my-org/my-repo/.github/workflows/release.yaml@refs/heads/main"
                    issuer: "https://token.actions.githubusercontent.com"
```

With this policy in place, any unsigned image or image signed by an unexpected identity will be rejected at admission.

## SLSA Provenance

SLSA (Supply-chain Levels for Software Artifacts) defines build integrity levels. SLSA Level 2 is achievable by most teams within a day of work and provides meaningful protection against build tampering.

| Level | What it guarantees |
|-------|-------------------|
| SLSA 1 | Build is scripted; provenance is generated |
| SLSA 2 | Build is hosted; provenance is signed; no single person can tamper |
| SLSA 3 | Build is hardened; build environment is isolated; source is verified |
| SLSA 4 | Two-person review required; hermetic, reproducible builds |

**Generate SLSA provenance in GitHub Actions:**
```yaml
# .github/workflows/release.yaml
jobs:
  build:
    outputs:
      image-digest: ${{ steps.build.outputs.digest }}
    steps:
      - uses: actions/checkout@v4
      - name: Build and push image
        id: build
        uses: docker/build-push-action@v5
        with:
          push: true
          tags: ghcr.io/my-org/payment-api:${{ github.sha }}

  provenance:
    needs: build
    # Uses the SLSA GitHub generator (maintained by OpenSSF)
    uses: slsa-framework/slsa-github-generator/.github/workflows/generator_container_slsa3.yml@v1.10.0
    with:
      image: ghcr.io/my-org/payment-api
      digest: ${{ needs.build.outputs.image-digest }}
    secrets: inherit
```

**Verify provenance before deploying:**
```bash
slsa-verifier verify-image \
  ghcr.io/my-org/payment-api@sha256:[digest] \
  --source-uri github.com/my-org/my-repo \
  --source-branch main
```

## Dependency Management

### Pin dependencies to exact versions

```bash
# Python: use exact versions in requirements.txt, not ranges
# Wrong:
requests>=2.28.0
# Right:
requests==2.31.0

# Generate a lockfile from requirements.txt
pip-compile requirements.in --generate-hashes
```

```json
// Node.js: always commit package-lock.json
// Use npm ci (not npm install) in CI to enforce the lockfile
{
  "dependencies": {
    "express": "4.18.2"  // Exact version, not ^4.18.2
  }
}
```

```go
// Go: go.sum provides cryptographic verification of all dependencies
// Never delete go.sum; always commit it
go mod tidy
go mod verify    // Verify all deps against go.sum
```

### Automated dependency updates

```yaml
# Dependabot configuration (.github/dependabot.yml)
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 5
    groups:
      security-updates:
        applies-to: security-updates
        patterns: ["*"]
    ignore:
      - dependency-name: "*"
        update-types: ["version-update:semver-major"]   # Major versions require manual review

  - package-ecosystem: "docker"
    directory: "/"
    schedule:
      interval: "weekly"
```

### Audit for known vulnerabilities

```bash
# Node.js
npm audit --audit-level=high

# Python
pip install safety
safety check -r requirements.txt

# Go
go install golang.org/x/vuln/cmd/govulncheck@latest
govulncheck ./...

# Rust
cargo audit

# Java (Maven)
mvn org.owasp:dependency-check-maven:check -DfailBuildOnCVSS=7

# Container images (in CI)
trivy image --exit-code 1 --severity HIGH,CRITICAL [image-name]:latest
```

## CI/CD Pipeline Hardening

The CI/CD pipeline is a high-value target. A compromised pipeline can inject malicious code into every deployment.

**GitHub Actions hardening:**

```yaml
# Use pinned SHA versions for third-party actions, not tags
# Tags can be moved to point to different commits; SHAs cannot
uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683  # v4.2.2 pinned
# NOT:
uses: actions/checkout@v4   # v4 tag can be moved

# Pin permissions to the minimum required for each job
permissions:
  contents: read
  packages: write
  id-token: write    # Only for jobs that need OIDC

# Set explicit environment for production deployments
environment:
  name: production
  url: https://api.payments.example.com
```

**Secrets in CI:**
- Use OIDC federation (GitHub Actions to AWS, GCP, Azure) instead of long-lived API keys
- Never echo or log secrets in CI; use `::add-mask::` or the equivalent
- Limit which workflows can access environment secrets (use GitHub Environments with protection rules)
- Fork PRs must never have access to production secrets

## Signed Commits

Signed commits prove that a commit was made by a specific developer's verified key. They prevent commit impersonation.

```bash
# Configure commit signing with SSH key (simpler than GPG for most teams)
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true

# Or with GPG
gpg --gen-key
git config --global user.signingkey [key-fingerprint]
git config --global commit.gpgsign true

# Verify a signed commit
git log --show-signature -1
```

**Enforce signed commits on the main branch (GitHub):**
- Repository Settings → Branches → Branch protection rules → "Require signed commits"

## Security Gotchas

- **SBOM generation must happen at build time, not after the fact.** An SBOM generated from an already-pulled image may not accurately reflect what was built if the image layers have been modified.
- **cosign signatures are stored in the same registry as the image.** If the registry is compromised, attackers can replace both the image and its signature. Supplement registry signing with a separate transparency log (Rekor, which is part of Sigstore's public infrastructure).
- **Dependabot and Renovate PRs can introduce supply chain attacks.** An attacker can compromise a dependency package to include malicious code in a legitimate-looking version bump. Always require human review of dependency PRs; never auto-merge dependency updates without running tests.
- **Typosquatting.** A package named `requets` or `express-js` may be a malicious package waiting for an accidental import. Audit all dependency names for typosquatting before the first `npm install` or `pip install`.
- **Private packages and package registries.** If your organization uses a private npm or PyPI registry, ensure it is not configured to fall through to the public registry. Dependency confusion attacks exploit this fallthrough to inject malicious public packages when a private package name matches.
- **`curl | bash` patterns in Dockerfiles and CI.** Downloading and executing scripts from the internet during a build is a supply chain risk. The URL could serve a different script after the fact. Pin to a content-addressed download (SHA256 checksum verification) or vendor the script.
