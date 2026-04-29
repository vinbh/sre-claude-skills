---
name: on-call
description: On-call practices covering runbook management, shift handoffs, alert quality reviews, toil tracking, escalation protocols, and on-call wellbeing. Use when setting up an on-call rotation, writing or reviewing runbooks, fighting alert fatigue, measuring toil, or handling a shift handoff.
---

# On-Call

On-call is a craft, not a punishment. The goal is to maintain fast and confident response to production issues while protecting the on-call engineer's capacity and wellbeing.

**Core principle:** Every repeat page that follows the same response pattern is a failure of automation or runbook quality. If a script can handle it, a human should not be paged for it.

## Runbook Anatomy

Every alert that pages a human must have a linked runbook. A runbook answers: "What do I do right now?" Not: "How does this system work?"

See [RUNBOOK-TEMPLATE.md](RUNBOOK-TEMPLATE.md) for the complete template.

Minimum required sections per runbook:
- What this alert means in plain English and what user impact it represents
- Immediate triage steps: specific commands to run and dashboards to open within the first 2 minutes
- Decision tree covering the most likely causes and their fixes
- Known false-positive conditions with explicit instructions to dismiss and close
- Escalation contacts: named individuals, not just team names
- Related alerts that commonly co-occur with this one

**Runbook health check:** If an on-call engineer who has never seen this alert before cannot diagnose and mitigate using the runbook alone, the runbook is not ready.

## Shift Handoff

Never transfer the on-call pager without a written handoff. Memory is not reliable at the end of a shift.

**Handoff template:**
```
On-Call Handoff: [date]
Outgoing: @name  |  Incoming: @name

Open incidents: [links or "none"]
Ongoing investigations: [brief summary of what is being looked at and why, or "none"]
Alerts to watch: [any alerts that fired but did not page, or metrics trending toward a threshold]
Deployments in the next 24 hours: [list or "none"]
Runbooks updated this shift: [links to any runbooks changed, or "none"]
Toil notes: [anything that paged multiple times and needs a remediation ticket filed]
```

Post in the on-call Slack channel. Do a brief verbal sync for anything complex.

## Alert Quality Review

Run this review after any shift with more than 10 pages, and at least once per month.

- [ ] Pull the past 30 days of page history from your alerting tool
- [ ] For each alert, answer: did the on-call take a meaningful action that could not be automated?
- [ ] Calculate the actionable rate: `meaningful-actions / total firings`. Target is 30-50%.
- [ ] Identify the top 5 alerts by firing frequency
- [ ] For each of the top 5, decide: automate the fix, raise the threshold, improve signal quality, or delete the alert

**Alert quality tiers:**

| Tier | Definition | Action |
|------|------------|--------|
| Actionable | Human took a meaningful action that cannot be scripted | Keep as-is |
| Automatable | Same response taken every time | Write a remediation script or auto-remediation rule |
| Informational | Nothing to do, or the issue resolved itself | Convert to a ticket or to a dashboard panel only |
| Noise | Threshold too sensitive or alert is simply wrong | Tune the threshold, add a `for` duration, or delete |

**Security gotcha:** Do not silence or delete security-relevant alerts (unusual auth patterns, credential access anomalies, certificate expiry, unexpected privilege escalations) because they are noisy. Fix the signal quality instead. A silenced security alert that masks a real breach is far worse than alert fatigue. Any proposed change to security alerts must be reviewed by the security team before being applied.

## Toil Measurement

Toil is repetitive, manual, operational work that scales linearly with traffic or time and provides no permanent value. SRE teams should target no more than 50% of their time on toil. Sustained higher toil means the team is burning rather than building.

**How to measure toil:**
1. Keep a shift log for one full week: record every task, its trigger, steps required, and time spent
2. Tag each task: engineering work (creates permanent value), toil (repetitive operations), or incident response
3. Calculate the toil percentage of total work hours
4. Sort toil items by `frequency * time_per_occurrence` to find the highest-value targets

**Toil elimination framework (in order of preference):**
1. Delete the work: is this task actually necessary?
2. Automate it: runbook becomes a script; script becomes an auto-remediation rule
3. Improve it: faster detection, clearer runbook, better tooling reduces the burden
4. Delegate it: move the responsibility to the team that owns the service

Target: reduce toil hours by at least 10% each quarter. Track the metric.

## Escalation Protocol

Escalation is the right call. Calling for backup is a sign of good judgment, not a sign of weakness.

Escalation triggers:
- You have been investigating for 30 minutes without meaningful progress on a SEV1
- The incident requires knowledge or access that you do not have
- You are being pulled in more than two simultaneous directions
- You are physically or cognitively impaired from prior pages

**How to escalate:**
1. Post in the incident channel: "Escalating to @name because [specific reason]" before you call them
2. Give a crisp handoff: current symptom, what you have tried, your top hypothesis
3. Remain available to provide context; do not disappear after escalating

**Escalation chain (customize for your org):**
- Primary on-call
- Secondary on-call
- Engineering manager
- VP Engineering
- C-suite for sustained SEV1 with revenue impact

## On-Call Wellbeing

On-call burnout is a retention risk and a reliability risk. A tired on-call makes worse decisions.

Minimum standards:
- An engineer paged more than twice between 22:00 and 08:00 local time should receive the equivalent time off or a night without on-call duties
- Escalation must never have social cost; if engineers feel penalized for escalating, the culture is broken
- More than 2 actionable pages per shift signals a system problem, not an on-call problem
- On-call compensation must be clearly defined, consistently applied, and reviewed annually

Rotation design:
- Minimum 4 engineers to avoid weekly rotation for any single person
- Secondary on-call is mandatory for SEV1-capable services
- New engineers shadow on-call for at least 2 shifts before taking primary
- Rotate primary and secondary roles so knowledge stays distributed
- Do not schedule the same person on primary during their week of a major deadline or release

## On-Call Security Practices

- Session-record all SSH access to production hosts during on-call. Use tools like Teleport, AWS SSM Session Manager, or GCP IAP with audit logging enabled.
- Never SSH directly to a production host without going through a bastion or zero-trust access proxy that creates an audit trail
- Break-glass access must require an explicit justification, produce an audit log entry, and be reviewed within 24 hours of use
- Do not paste credentials, tokens, or private keys into Slack, shared docs, or incident channels during an investigation
- After any incident where a credential was shared, accessed unexpectedly, or might have been exposed, rotate it before closing the incident
- If you are paged for an alert that looks like unauthorized access rather than a capacity issue, treat it as a security incident from the start and notify the security team immediately
