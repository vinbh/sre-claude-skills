---
name: incident-response
description: Structured incident response lifecycle for production outages and degradations. Seven phases: detect, triage, mobilize, investigate, mitigate, resolve, postmortem. Use when an outage is reported, an alert fires, a performance regression appears, a security event is suspected, or the user asks for incident management guidance.
---

# Incident Response

A disciplined framework for production incidents. Follow phases in order. Skip a phase only with explicit justification stated in the incident channel.

**Core principle:** Stop the bleeding before finding the cause. Your first job is to reduce user impact, not prove what broke.

## Roles

Assign all three roles within the first 5 minutes of a SEV1 or SEV2:

- **Incident Commander (IC):** Owns the overall response. Makes calls. Delegates tasks. Does NOT personally debug.
- **Communications Lead (CL):** Owns status page updates, Slack summaries, and stakeholder emails on a defined cadence.
- **Scribe:** Documents a timestamped log of every decision, command run, and hypothesis tested in a shared doc (not in memory).

For SEV3 and below, one engineer can hold IC and Scribe. CL is optional.

## Phase 1: Detect

An alert fires, a customer reports a problem, or a team member notices an anomaly.

- [ ] Verify the signal is real, not a monitoring bug or a known false positive
- [ ] Identify what user-facing service or workflow is affected
- [ ] Check for correlated alerts firing in the same time window
- [ ] Note the exact time the symptom started (first anomaly in metrics, not when the alert fired)
- [ ] Check whether a deployment, config change, or infra event coincides with the start time

**Security gotcha:** If the signal looks like unusual login patterns, unexpected data access, traffic anomalies, or privilege changes rather than a capacity or availability problem, treat it as a potential security incident from the start. Notify the security team in parallel. Do not wait for technical confirmation before involving them.

## Phase 2: Triage

Classify severity before doing anything else. Severity drives who gets paged and what response SLAs apply.

See [SEVERITY.md](SEVERITY.md) for full definitions. Quick reference:

| Severity | Condition | Response SLA | Update Cadence |
|----------|-----------|--------------|----------------|
| SEV1 | Full outage, data loss, or active security breach | Page immediately | Every 15 min |
| SEV2 | Major feature broken, over 10% of users affected | 15 min to acknowledge | Every 30 min |
| SEV3 | Partial degradation, workaround available | 1 hour to acknowledge | Every 2 hours |
| SEV4 | No user impact, operational housekeeping | Next business day | As needed |

Triage questions:
- [ ] Can users complete their core workflows? (No means SEV1 or SEV2)
- [ ] Is data at risk of corruption or loss? (Yes means SEV1 immediately)
- [ ] What fraction of users are affected? (5% vs 25% vs 100%)
- [ ] Is the impact growing, stable, or recovering on its own?
- [ ] Is there any evidence of unauthorized access, credential exposure, or anomalous behavior?

## Phase 3: Mobilize

- [ ] Open an incident channel named `#inc-YYYY-MM-DD-short-description`
- [ ] Name the IC, CL, and Scribe explicitly in the channel topic
- [ ] Post the initial impact statement using the template below
- [ ] Page the subject matter experts (SMEs) for the affected system
- [ ] Open a status page update for customer-visible SEV1 and SEV2 (see [COMMUNICATION.md](COMMUNICATION.md))
- [ ] Start the shared incident doc and link it from the channel

**Initial impact statement:**
```
Incident opened: [timestamp UTC]
Severity: SEV[N]
IC: @name  |  CL: @name  |  Scribe: @name
Affected: [service or feature]
Symptom: [what users experience right now]
First anomaly: [timestamp of earliest signal]
Status: Investigating
```

**Security gotcha:** Do not share credentials, internal IP ranges, attack details, or system architecture in public or broad Slack channels during mobilization. Use a private incident bridge with a need-to-know participant list for anything sensitive. Premature disclosure of a security incident can tip off an attacker still active in the system.

## Phase 4: Investigate

**Stabilize before you diagnose.** If you can reduce user impact by rolling back, rerouting traffic, or toggling a feature flag, do that first. Investigate with more time pressure removed.

### Investigation sequence

1. **Check the four golden signals first:**
   - Latency: Are response times elevated? Compare P50 vs P99 vs P99.9.
   - Errors: What is the error rate? Which endpoints? Which HTTP/gRPC codes?
   - Traffic: Is there an unexpected drop or spike in requests per second?
   - Saturation: Are CPU, memory, connections, or queue depth near their limits?

2. **Correlate with recent changes:**
   - Deployments in the past 24 hours
   - Config changes (Helm values, Terraform applies, feature flag flips)
   - Infrastructure events (autoscaling, node replacements, certificate renewals)
   - External dependency changes (third-party API SLA, DNS TTL, CDN config)

3. **Follow a failing request end to end:**
   - Pick a specific failing trace ID from your tracing backend
   - Walk through each service span and find where latency accumulates or errors originate
   - Determine whether it is the same service every time or nondeterministic

4. **Check downstream dependencies:**
   - Database query latency and connection pool saturation
   - Cache hit rate drop
   - External API error rate or timeout rate
   - Message queue depth growing without drain

5. **Generate 3 to 5 ranked hypotheses before testing any of them:**
   - Format: "If X is the cause, then Y will confirm it and Z will get worse"
   - Post the ranked list in the incident channel; domain experts often re-rank instantly
   - Do not block on a response; proceed with your ranking if others are unavailable

**Security gotcha:** While investigating, preserve log evidence. If a security incident is suspected, take snapshots of logs, access records, and audit trails before they roll over or auto-delete. Do not modify, delete, or rotate anything that could be forensic evidence. Coordinate log preservation with your security team.

## Phase 5: Mitigate

The goal is to stop or reduce user impact fast, even without knowing the root cause.

Mitigation options in rough order of safety and speed:

1. **Rollback** the last deployment: fastest path if a recent deploy is suspected
2. **Feature flag off** the broken feature path
3. **Traffic reroute** to a healthy region, AZ, or instance group
4. **Scale up or out** to buy time under load pressure
5. **Rate limit or shed load** to protect healthy components from cascading failure
6. **Disable a non-critical dependency** that is causing cascade failures
7. **Degraded mode**: serve cached or stale data, disable writes temporarily

For each mitigation action:
- [ ] State clearly in the incident channel what you are about to do and why
- [ ] Confirm there is a rollback plan for the mitigation itself before executing it
- [ ] Make one change at a time and observe the effect before the next change
- [ ] Scribe logs the action, timestamp, expected effect, and observed effect

**Security gotcha:** Avoid granting broad emergency access ("break glass") unless strictly necessary. Log every break-glass access with the justification, accessor identity, and timestamp. Revoke break-glass access immediately after the incident. Any credentials discussed or shared during the incident should be rotated post-resolution, even if only shared with trusted team members.

## Phase 6: Resolve

Resolution criteria:
- [ ] All SEV1 and SEV2 symptoms are gone
- [ ] Error rates, latency, and saturation have returned to pre-incident baselines
- [ ] The root cause is understood, or a time-boxed investigation is scheduled for the next business day
- [ ] No known recurrence risk in the next 24 hours

Closing actions:
- [ ] Post a resolution notice in the incident channel and update the status page
- [ ] Remove or document any temporary mitigations that carry their own risk
- [ ] Schedule the postmortem within 5 business days for SEV1 and SEV2
- [ ] File a brief incident summary ticket with impact, timeline, root cause hypothesis, and next steps

## Phase 7: Postmortem

See [POSTMORTEM.md](POSTMORTEM.md) for the full process and template.

Core rules:
- Blameless: focus on system and process failures, not individuals
- Required for SEV1 and for any incident consuming over 20% of the monthly error budget
- Every action item must have a named owner and a due date; orphaned action items get closed
- Published to the broader team within 5 business days

## Metrics to Track Over Time

- MTTA (Mean Time to Acknowledge): alert fired to IC assigned
- MTTR (Mean Time to Resolve): detection to resolution
- Incident frequency by severity, week over week
- Error budget consumed per incident
- Action item completion rate from postmortems (target: 80% within 30 days)
