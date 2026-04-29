<div align="center">

<img src="./assets/banner.svg" alt="SRE Claude Skills" width="100%"/>

<br/>

[![Skills](https://img.shields.io/badge/skills-12-58a6ff?style=flat-square&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyQzYuNDggMiAyIDYuNDggMiAxMnM0LjQ4IDEwIDEwIDEwIDEwLTQuNDggMTAtMTBTMTcuNTIgMiAxMiAyem0tMiAxNWwtNS01IDEuNDEtMS40MUwxMCAxNC4xN2w3LjU5LTcuNTlMMTkgOGwtOSA5eiIvPjwvc3ZnPg==)](./skills)
[![Domains](https://img.shields.io/badge/domains-4-3fb950?style=flat-square)](./skills)
[![License](https://img.shields.io/badge/license-MIT-d2a8ff?style=flat-square)](./LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-compatible-ffa657?style=flat-square)](https://claude.ai/code)

<br/>

### The runbook your senior SRE never wrote down.

**12 production-grade agent skills for Claude Code.** Incident lifecycle, SLO alerting, safe production debugging, chaos engineering, capacity modeling, secrets management, and more. Instantly invokable. Deeply researched. Security woven in everywhere.

</div>

---

<div align="center">

```bash
npx skills@latest add sre-claude-skills
```

Then in Claude Code:

```
/incident-response    /observability    /slo-management    /security-hardening
```

</div>

---

## Why this exists

> **You get paged at 3am.** The service is down. You open the runbook and it says: "investigate the logs." No query. No threshold. No escalation contact. You spend 40 minutes figuring out what a senior engineer would have diagnosed in 10.

That is not a knowledge problem. It is a documentation problem.

These skills are that senior engineer, encoded. They know the PromQL to run, the burn rate thresholds that matter, the exact moment to escalate, the safety checks before touching production, and the postmortem format that actually produces action items.

<img src="./assets/demo.svg" alt="Demo" width="680"/>

---

## Skills

<table>
<thead>
<tr>
<th>Domain</th>
<th>Skill</th>
<th>What it gives you</th>
</tr>
</thead>
<tbody>

<tr>
<td rowspan="2"><strong>Incident</strong><br/><sub>🚨</sub></td>
<td><a href="./skills/incident/incident-response/SKILL.md"><code>/incident-response</code></a></td>
<td>7-phase lifecycle from detect to postmortem. Severity definitions, communication templates, blameless postmortem facilitation guide, Five Whys anti-patterns.</td>
</tr>
<tr>
<td><a href="./skills/incident/on-call/SKILL.md"><code>/on-call</code></a></td>
<td>Runbook anatomy, shift handoff templates, alert quality review with actionable rate targets, toil tracking, rotation design, and engineer wellbeing standards.</td>
</tr>

<tr>
<td rowspan="4"><strong>Observability</strong><br/><sub>📡</sub></td>
<td><a href="./skills/observability/observability/SKILL.md"><code>/observability</code></a></td>
<td>Three pillars via OpenTelemetry. Four golden signals, USE and RED methods, correlation IDs, backend selection guide. Covers Prometheus, Datadog, Loki, Tempo, Jaeger, CloudWatch, GCP Cloud Monitoring.</td>
</tr>
<tr>
<td><a href="./skills/observability/alert-design/SKILL.md"><code>/alert-design</code></a></td>
<td>Multi-window burn rate alerting, symptom vs. cause alerting, alert severity matrix, complete Prometheus alert anatomy, and the anti-patterns that cause alert fatigue.</td>
</tr>
<tr>
<td><a href="./skills/observability/log-analysis/SKILL.md"><code>/log-analysis</code></a></td>
<td>6-step investigation framework with platform-specific queries for Loki, Elasticsearch, CloudWatch Insights, Datadog, Splunk, and GCP Cloud Logging.</td>
</tr>
<tr>
<td><a href="./skills/observability/slo-management/SKILL.md"><code>/slo-management</code></a></td>
<td>SLI/SLO/error budget lifecycle, burn rate thresholds, error budget policies by state, Sloth YAML, and PromQL formulas for budget remaining and alert rules.</td>
</tr>

<tr>
<td rowspan="5"><strong>Reliability</strong><br/><sub>🔧</sub></td>
<td><a href="./skills/reliability/debug-production/SKILL.md"><code>/debug-production</code></a></td>
<td>Read-before-write protocol, safety preflight checklist, 6-phase investigation, and a full reference of safe read-only commands for Kubernetes, AWS, GCP, PostgreSQL, and MySQL.</td>
</tr>
<tr>
<td><a href="./skills/reliability/chaos-engineering/SKILL.md"><code>/chaos-engineering</code></a></td>
<td>Steady state definition, blast radius management, experiment lifecycle, failure type catalog, tool comparison (Chaos Mesh, LitmusChaos, AWS FIS, Gremlin, Toxiproxy), game day planning template.</td>
</tr>
<tr>
<td><a href="./skills/reliability/capacity-planning/SKILL.md"><code>/capacity-planning</code></a></td>
<td>CPU/memory/connection/IOPS/bandwidth/queue depth capacity models with worked examples. k6 load test methodology, growth projection models, HPA configuration.</td>
</tr>
<tr>
<td><a href="./skills/reliability/toil-reduction/SKILL.md"><code>/toil-reduction</code></a></td>
<td>5-day shift log toil audit, prioritization formula, elimination framework (delete, automate, improve, delegate), automation tiers, runbook-to-script conversion patterns.</td>
</tr>
<tr>
<td><a href="./skills/reliability/production-readiness/SKILL.md"><code>/production-readiness</code></a></td>
<td>50-point PRR checklist across observability, alerting, deployments, capacity, failure handling, security, on-call readiness, and documentation. With sign-off criteria.</td>
</tr>

<tr>
<td><strong>Security</strong><br/><sub>🔐</sub></td>
<td><a href="./skills/security/security-hardening/SKILL.md"><code>/security-hardening</code></a></td>
<td>Secrets lifecycle, IAM least-privilege patterns, zero trust networking with Istio/Cilium, container security, SBOM generation, cosign signing, SLSA provenance, and supply chain hardening.</td>
</tr>

</tbody>
</table>

---

## What "very detailed" means here

This is not a collection of generic advice. Each skill includes:

**Ready-to-run queries** for Prometheus, LogQL, KQL, SPL, TraceQL, CloudWatch Insights SQL, and Datadog query syntax. Copy, paste, run.

**Real thresholds.** 14.4x burn rate for 5-minute SEV1 windows. 30-50% actionable rate target for on-call alert queues. 80% database connection safety buffer. Not made up -- sourced from the Google SRE Book, DORA research, and OWASP.

**Security in every skill.** Not a section at the bottom. Every skill has a "Security Gotchas" block because security failures and reliability failures come from the same root causes: unchecked assumptions, missing audit trails, and processes that break under pressure.

**Tool-complete, not tool-agnostic.** These skills name Toxiproxy, not "a network fault injector." They name `pg_stat_activity`, not "check your database." They name `slsa-github-generator`, not "generate provenance."

---

## A few problems these skills solve

### The incident that should have been 10 minutes

The runbook says "investigate the logs." No query. No threshold. No escalation contact. You spend 40 minutes doing what a senior engineer would have done in 10.

`/incident-response` fixes this with a structured 7-phase lifecycle: detect, triage, mobilize, investigate, mitigate, resolve, postmortem. Phase 2 includes the exact PromQL to measure error rate at that moment. Phase 3 names who to page. Phase 7 has a facilitated blameless postmortem template that produces action items with owners, not vague improvements.

### The SLO nobody trusted

The team has a 99.9% availability target. Monitoring shows 99.95%. Great. But alerts fire when CPU hits 80%, when pod restarts exceed 3, when disk is at 90%. Nobody knows whether the service is actually meeting its SLO. They are drowning in alerts that do not correspond to user impact.

`/slo-management` and `/alert-design` fix this by centering every alert on error budget burn rate. If the SLO is not at risk, the alert should not fire. Includes the multi-window approach: a 14.4x burn rate over 5 minutes AND 1 hour before paging.

### The outage nobody saw coming

Traffic was projected to grow 3x over the holidays. The team did not run a load test. At 1am on December 24, the database connection pool hit its limit and the service began dropping requests. The fix took 45 minutes because nobody had rehearsed it.

`/capacity-planning` forces you through: baseline measurement, demand modeling (linear, CMGR, event multiplier), resource mapping across CPU/memory/connections/IOPS/bandwidth, bottleneck identification, and a structured load test at 50%, 100%, 150%, and 200% of projected peak. It would have caught the connection pool exhaustion before the holiday.

### The production debug that made things worse

An engineer SSH's into a production database host to "just look at something." While investigating, they accidentally run a destructive query. The incident is now a data loss incident.

`/debug-production` enforces read-before-write, a safety preflight checklist before every production action, and a reference of which commands are safe and which require explicit justification. It includes the exact read-only Postgres queries that give you everything you need without touching any data.

### The security finding that was actually a breach

An engineer finds a secret committed to GitHub 3 months ago. Was it accessed? By whom? You do not know, because there are no audit logs for secret access. You rotate it, but you do not know what was compromised.

`/security-hardening` requires audit logs for every secret access, short-lived credentials by default, and a tested revocation procedure. When a secret is exposed, you know the blast radius. The exposed secret response procedure is a 6-step runbook, not a panic.

---

## Design principles

**Security is not a layer. It is a material.**

Every skill has a "Security Gotchas" section because security problems are not separate from reliability problems. A secret exposed during an incident is a security incident. A missing audit log during a production debug session is a forensics gap. A container running as root in a chaos experiment can escalate. Security and reliability are the same discipline with different framings.

**Phases over checklists.**

The best SRE frameworks have entry and exit criteria, not just lists of things to do. Incident response does not begin with "do these 20 things"; it begins with "stop the bleeding, then diagnose." Chaos engineering does not begin with "inject a failure"; it begins with "prove you know what normal looks like."

**Tool-agnostic in selection, tool-complete in execution.**

These skills cover the full range of tools used in modern SRE work: Prometheus and Datadog, Loki and Elasticsearch, Tempo and Jaeger, AWS and GCP, Kubernetes on-prem and managed. They name specific tools and specific query patterns because "use your monitoring tool" is not actionable at 3am.

**Validated, not vibes.**

Content draws from the Google SRE Book, the Google SRE Workbook, the DORA research program, the OWASP Cheat Sheet Series, and CNCF project documentation. Where a specific number or threshold is given, it comes from a source that has validated it on real systems at scale.

---

## Reference

### Incident

- **[incident-response](./skills/incident/incident-response/SKILL.md)** - Structured 7-phase incident lifecycle with severity definitions, communication templates, and blameless postmortem guidance.
- **[on-call](./skills/incident/on-call/SKILL.md)** - On-call practices covering runbook management, shift handoffs, alert quality review, toil tracking, and engineer wellbeing.

### Observability

- **[observability](./skills/observability/observability/SKILL.md)** - Three pillars (metrics, logs, traces) via OpenTelemetry. Four golden signals, USE and RED methods, cross-pillar correlation.
- **[alert-design](./skills/observability/alert-design/SKILL.md)** - SLO burn rate alerting, symptom vs. cause alerting, alert severity levels, alert anti-patterns, and actionable rate targets.
- **[log-analysis](./skills/observability/log-analysis/SKILL.md)** - Systematic log investigation: time window, blast radius, first error, trace correlation, and platform-specific queries.
- **[slo-management](./skills/observability/slo-management/SKILL.md)** - SLI definition, SLO target setting, error budget calculation, burn rate alerting, and error budget policies with release freeze rules.

### Reliability

- **[debug-production](./skills/reliability/debug-production/SKILL.md)** - Safe production investigation: stabilize first, read-only investigation, hypothesis ranking, minimal-footprint changes, safe command reference.
- **[chaos-engineering](./skills/reliability/chaos-engineering/SKILL.md)** - Controlled failure injection: steady state definition, blast radius bounding, experiment lifecycle, failure type catalog, game day planning.
- **[capacity-planning](./skills/reliability/capacity-planning/SKILL.md)** - Demand modeling, resource mapping, bottleneck identification, load testing methodology (k6, Locust, JMeter), procurement lead times.
- **[toil-reduction](./skills/reliability/toil-reduction/SKILL.md)** - Toil measurement, the 50% rule, the elimination framework (delete, automate, improve, delegate), and automation patterns.
- **[production-readiness](./skills/reliability/production-readiness/SKILL.md)** - Pre-launch checklist covering observability, alerting, deployments, capacity, failure handling, security, and on-call readiness.

### Security

- **[security-hardening](./skills/security/security-hardening/SKILL.md)** - Holistic security audit covering secrets management, IAM/RBAC, network security (zero trust, mTLS, network policies), container security, and supply chain integrity (SBOM, cosign, SLSA).

---

<div align="center">

Built for engineers who are on-call, not for engineers who are planning to be.

</div>
