# SRE Claude Skills

Agent skills for Site Reliability Engineering, built for practitioners who are on-call, building reliable systems, and fighting production fires. Not for vibe-coding a weekend project.

These skills encode the practices that experienced SRE teams use every day: blameless postmortems, SLO-based alerting, safe production debugging, supply chain security, chaos engineering, and the rest. Each skill is a disciplined framework you can invoke during real work, not a tutorial about what SRE theoretically is.

Security is not a separate concern. It is woven into every skill as concrete gotchas, not as an afterthought section at the bottom of a doc.

## Quickstart

Install via the skills CLI:

```bash
npx skills@latest add [your-org]/sre-claude-skills
```

Then invoke any skill in your agent:

```
/incident-response
/observability
/slo-management
/security-hardening
```

## Why These Skills Exist

### The Incident That Should Have Been 10 Minutes

You get paged. The service is down. You open the runbook and it says: "investigate the logs." No query. No threshold. No escalation contact. You spend 40 minutes figuring out what a senior engineer would have diagnosed in 10.

This is not a knowledge problem. It is a documentation problem. `/incident-response` and `/on-call` fix it by enforcing structured runbooks, defined severity levels, and explicit role assignments from the first minute of an incident.

### The SLO That Nobody Trusted

A team sets a 99.9% availability target. Monitoring shows them at 99.95%. Great. But alerts fire when CPU hits 80%, when pod restarts exceed 3, when disk is at 90%. Nobody knows whether the service is actually meeting the SLO. They are drowning in alerts that do not correspond to user impact.

This is an alerting design problem. `/slo-management` and `/alert-design` fix it by centering every alert on error budget burn rate, not on proxy metrics. If the SLO is not at risk, the alert should not fire.

### The Outage Nobody Saw Coming

Traffic was projected to grow 2x over the holidays. The team did not run a load test. At 1am on December 24, the database connection pool hit its limit and the service began dropping requests. The fix took 45 minutes because nobody had ever rehearsed it.

This is a capacity and readiness problem. `/capacity-planning` fixes it by forcing you to model demand, map it to resources, identify the bottleneck, and validate with a load test before the event. `/production-readiness` fixes it by running a checklist that would have caught the missing load test.

### The Security Finding That Was Actually a Breach

An engineer finds a secret in a GitHub commit from 3 months ago. Was it accessed? By whom? You do not know, because there are no audit logs for secret access. You rotate it, but you do not know what was compromised. The blast radius is undefined.

This is a secrets management and audit logging problem. `/security-hardening` fixes it by requiring audit logs for every secret access, short-lived credentials, and a tested revocation procedure. When a secret is exposed, you know exactly how to respond and what the blast radius is.

### The Production Debug That Made Things Worse

An engineer SSH's into a production database host to "just look at something." While investigating, they accidentally run a destructive query. The incident is now a data loss incident.

This is a production debugging safety problem. `/debug-production` fixes it by enforcing the read-before-write principle, session recording, and a pre-flight safety checklist before any production action.

---

## Reference

### Incident

Skills for managing production incidents and on-call operations.

- **[incident-response](./skills/incident/incident-response/SKILL.md)** - Structured seven-phase incident lifecycle with severity definitions, communication templates, and blameless postmortem guidance.
- **[on-call](./skills/incident/on-call/SKILL.md)** - On-call practices covering runbook management, shift handoffs, alert quality review, toil tracking, and engineer wellbeing.

### Observability

Skills for instrumenting, interpreting, and acting on telemetry signals.

- **[observability](./skills/observability/observability/SKILL.md)** - Three pillars (metrics, logs, traces) via OpenTelemetry. Four golden signals, USE and RED methods, and cross-pillar correlation.
- **[alert-design](./skills/observability/alert-design/SKILL.md)** - SLO burn rate alerting, symptom vs. cause alerting, alert severity levels, alert anti-patterns, and actionable rate targets.
- **[log-analysis](./skills/observability/log-analysis/SKILL.md)** - Systematic log investigation: time window, blast radius, first error, trace correlation, and platform-specific queries (Loki, Elasticsearch, CloudWatch, Datadog, Splunk).
- **[slo-management](./skills/observability/slo-management/SKILL.md)** - SLI definition, SLO target setting, error budget calculation, burn rate alerting, and error budget policies with release freeze rules.

### Reliability

Skills for building, testing, and maintaining reliable systems.

- **[debug-production](./skills/reliability/debug-production/SKILL.md)** - Safe production investigation: stabilize first, read-only investigation, hypothesis ranking, minimal-footprint changes, and a safe command reference.
- **[chaos-engineering](./skills/reliability/chaos-engineering/SKILL.md)** - Controlled failure injection: steady state definition, blast radius bounding, experiment lifecycle, failure type catalog, and game day planning.
- **[capacity-planning](./skills/reliability/capacity-planning/SKILL.md)** - Demand modeling, resource mapping, bottleneck identification, load testing methodology (k6, Locust, JMeter), and procurement lead times.
- **[toil-reduction](./skills/reliability/toil-reduction/SKILL.md)** - Toil measurement, the 50% rule, the elimination framework (delete, automate, improve, delegate), and automation patterns with examples.
- **[production-readiness](./skills/reliability/production-readiness/SKILL.md)** - Pre-launch checklist covering observability, alerting, deployments, capacity, failure handling, security, and on-call readiness.

### Security

Skills for hardening production systems and maintaining a strong security posture. Security is also woven into every other skill as "Security Gotchas" sections.

- **[security-hardening](./skills/security/security-hardening/SKILL.md)** - Holistic security audit covering secrets management, IAM/RBAC, network security (zero trust, mTLS, network policies), container security, and supply chain integrity (SBOM, cosign, SLSA).

---

## Skill Design Philosophy

**Security is not a layer. It is a material.**

Every skill in this repo has a "Security Gotchas" section because security problems are not separate from reliability problems. A secret exposed during an incident is a security incident. A missing audit log during a production debug session is a forensics gap. A container running as root in a chaos experiment can escalate. Security and reliability are the same discipline with different framings.

**Phases over checklists.**

The best skills in SRE work have entry and exit criteria, not just lists of things to do. Incident response does not begin with "do these 20 things"; it begins with "stop the bleeding, then diagnose." Chaos engineering does not begin with "inject a failure"; it begins with "prove you know what normal looks like."

**Tool-agnostic, tool-complete.**

These skills cover the full range of tools used in modern SRE work: Prometheus and Datadog, Loki and Elasticsearch, Tempo and Jaeger, AWS and GCP, Kubernetes on-prem and managed. They name specific tools and specific query patterns because "use your monitoring tool" is not actionable at 3am.

**Tested frameworks, not good vibes.**

The content draws from the Google SRE Book, the Google SRE Workbook, the DORA research program, the OWASP Cheat Sheet Series, and CNCF project documentation. Where a specific number or threshold is given, it comes from a source that has validated it on real systems at scale.
