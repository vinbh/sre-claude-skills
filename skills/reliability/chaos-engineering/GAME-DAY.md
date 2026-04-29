# Game Day Planning and Execution

A game day is a structured resilience exercise where a team deliberately triggers failures to test detection, response, and recovery capabilities. Unlike automated chaos experiments, game days also exercise the human systems: alert routing, runbooks, escalation paths, and team coordination.

## When to Run a Game Day

- Before a major product launch or traffic spike event
- After a significant architecture change (new database, new service, new cloud region)
- After a major incident, to verify the postmortem fixes actually work
- Quarterly as a regular reliability practice
- When onboarding new engineers to the on-call rotation

---

## Game Day Roles

| Role | Responsibility |
|------|----------------|
| Facilitator | Plans the scenarios, controls timing, does not respond to alerts (to test the team) |
| On-call team (targets) | Responds as if the failures are real; exercises runbooks and escalation |
| Observer(s) | Watches dashboards, records findings, does not help with response |
| Safety officer | Holds the abort authority; stops the game day if real user impact exceeds the defined threshold |

---

## Planning Template

Complete this template at least 3 business days before the game day:

```markdown
# Game Day: [Name and Date]

**Date:** YYYY-MM-DD HH:MM UTC
**Duration:** [2-4 hours]
**Facilitator:** @name
**Safety officer:** @name
**On-call participants:** @name, @name
**Observers:** @name

---

## Goals

[What do you want to learn from this game day? Examples:]
- Verify that the circuit breaker between payment-api and auth-service opens within 60 seconds of auth-service failure
- Measure the actual MTTR for a database replica failure
- Test whether the new on-call rotation members can use the DB runbook without help

---

## Abort Conditions (Safety Officer Authority)

Stop all experiments immediately if:
- Production user error rate exceeds [threshold] for more than [duration]
- A real, unrelated incident begins during the game day
- Any participant requests a stop for safety reasons (no questions asked)

---

## Scenarios

### Scenario 1: [Name]

**Hypothesis:** [Specific falsifiable hypothesis]
**Target:** [service, component, or host]
**Failure type:** [instance kill / latency / partition / resource exhaustion]
**Blast radius:** [N pods / X% of traffic / one AZ]
**Injection tool:** [kubectl delete pod / AWS FIS / Toxiproxy / Chaos Mesh]
**Injection command:**
```
[exact command or AWS FIS experiment template ARN]
```
**Steady state metrics to watch:**
- [Grafana panel URL and expected values]
- [Alert to expect within N minutes]
**Expected behavior:** [what should happen]
**Recovery check:** [how to verify recovery is complete]
**Rollback:** [exact command if needed]

---

### Scenario 2: [Name]

[Same structure as Scenario 1]

---

### Scenario 3: [Name] (Production only if Scenarios 1 and 2 succeeded in staging)

[Same structure as Scenario 1]

---

## Pre-Game Day Checklist

Complete all items before the game day begins:

- [ ] Scenarios are defined and reviewed by the safety officer
- [ ] All injection commands are tested in a lower environment
- [ ] On-call participants are briefed on the goal but NOT on which scenarios will run or when (to simulate real response)
- [ ] A maintenance window or change ticket is open if required by your organization
- [ ] Affected teams (customer success, sales) are notified that a game day is happening and given a time window
- [ ] Steady state metrics are captured and confirmed normal in the 30 minutes before start
- [ ] Abort condition thresholds are set and the safety officer understands their authority
- [ ] All dashboards and runbooks are accessible to participants
- [ ] The post-game day report template is ready

---

## Execution Log Template

Use this during the game day:

| Time (UTC) | Event |
|------------|-------|
| HH:MM | Game day started; steady state confirmed |
| HH:MM | Scenario 1 injected: [description] |
| HH:MM | Alert fired: [alert name] |
| HH:MM | On-call acknowledged: [who] |
| HH:MM | On-call action: [what they did] |
| HH:MM | Recovery confirmed |
| HH:MM | Scenario 2 injected... |
| HH:MM | Game day ended |

---

## Post-Game Day Report Template

```markdown
# Game Day Report: [Name]

**Date:** YYYY-MM-DD
**Participants:** [names]
**Duration:** [actual]

---

## Scenario Results

| Scenario | Hypothesis result | Detection time | Recovery time | Gaps found |
|----------|------------------|----------------|---------------|------------|
| [Scenario 1] | Confirmed / Falsified | Xm Ys | Xm Ys | [list] |

---

## What We Learned

- [Finding 1]: [specific observation and its reliability or security implication]
- [Finding 2]: ...

---

## Runbook Quality

- [Runbook A]: [What worked well] / [What was missing or unclear]

---

## Alert Quality

- [Alert that fired correctly]: Fired in [N] seconds, clear description
- [Alert that should have fired but did not]: [gap]
- [Alert that fired unnecessarily]: [noise]

---

## Action Items

| Action | Owner | Priority | Due |
|--------|-------|----------|-----|
| [Fix runbook gap] | @name | P1 | YYYY-MM-DD |
| [Add missing alert] | @name | P2 | YYYY-MM-DD |
| [Fix circuit breaker timeout] | @name | P0 | YYYY-MM-DD |
```
