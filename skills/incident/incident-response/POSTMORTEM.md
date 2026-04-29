# Blameless Postmortem

A postmortem is a learning opportunity, not a blame session. The goal is to understand what the system and process allowed to go wrong, so we can make it harder for the same thing to happen again.

**Mandatory for:** SEV1 incidents, SEV2 incidents with customer impact, any incident that consumed over 20% of the monthly error budget, and any security incident.

**Deadline:** Published within 5 business days of resolution.

---

## Postmortem Template

```markdown
# Postmortem: [Short Title]

**Date of incident:** YYYY-MM-DD
**Severity:** SEV[N]
**Duration of user impact:** [X hours Y minutes]
**Authored by:** [names]
**Reviewed by:** [names]
**Status:** Draft / In Review / Final

---

## Impact

- **Users affected:** [percentage or estimated count]
- **Duration:** [HH:MM from first symptom to full resolution]
- **Features affected:** [list]
- **Error budget consumed:** [X% of the 30-day SLO window]
- **Revenue or SLA impact:** [if applicable]

---

## Timeline

All times in UTC.

| Time | Event |
|------|-------|
| HH:MM | Alert fired or user report received |
| HH:MM | IC assigned; incident channel opened |
| HH:MM | [key investigation finding] |
| HH:MM | [mitigation action taken and observed effect] |
| HH:MM | User impact resolved |
| HH:MM | Incident closed |

---

## Root Cause

[A single sentence stating the root cause. Avoid "human error" as a terminal root cause.
Instead, ask: what system, process, or tooling allowed the error to occur or go undetected?]

---

## Contributing Factors

- [Factor 1: e.g., the alert threshold was set on a percentage without a minimum volume floor, so it fired on low-traffic noise]
- [Factor 2: e.g., the deployment pipeline did not run a smoke test against the staging environment]
- [Factor 3: e.g., the runbook for this alert had not been updated since the service was rearchitected]

---

## What Went Well

- [Thing that helped reduce impact or speed up response]
- [Thing that worked as designed]
- [Team behavior or process step that was effective]

---

## What Went Wrong

- [Thing that slowed detection or response]
- [Tool or process that failed or was missing]
- [Communication gap that cost time]

---

## Action Items

| Action | Owner | Priority | Due Date |
|--------|-------|----------|----------|
| [Specific, measurable action] | @name | P0 / P1 / P2 | YYYY-MM-DD |

---

## Lessons Learned

[Two to four sentences capturing the key insight for this team and any other teams that might encounter similar systems or failure modes.]
```

---

## Facilitation Guide

### Who attends

- The IC from the incident
- The Scribe from the incident
- Engineers who were actively debugging
- Engineering manager
- Optional: Product manager, customer success lead (for major customer-impact incidents)

### Who does not attend

- People who will make others feel blamed simply by being in the room
- Large audiences who were not directly involved (send them the published doc)

### How to run it

1. **Share the draft document 24 hours before the meeting.** Attendees should arrive having read it.
2. **Timeline walk-through (10 minutes).** The Scribe reads the timeline. Attendees add corrections and missing events.
3. **Root cause and contributing factors (15 minutes).** Apply Five Whys to each contributing factor. Stop when you reach a system or process boundary, not a person.
4. **Action items (15 minutes).** Every contributing factor must map to at least one action item. Action items without named owners die.
5. **Lessons learned (5 minutes).** What would you tell another team to save them from this same incident?

### Five Whys anti-patterns

- Stopping at "human error" instead of asking what system allowed the error to occur
- Stopping at a person's name instead of asking what process failed to catch it
- Going in circles to the same root cause without widening scope
- Writing action items that cannot be verified as complete

---

## Action Item Quality

Good action items are specific, measurable, owned, and time-bounded.

**Good:**
- "Add a connection pool exhaustion alert to the auth-db Prometheus rules (owner: @elena, due: 2025-02-01)"
- "Update the payment-api rollback runbook to include the specific `kubectl rollout undo` command (owner: @marco, due: 2025-01-24)"

**Bad:**
- "Be more careful next time"
- "Improve monitoring" (which service? which signal? what threshold?)
- "The team should review the runbooks" (which team member? which runbooks?)
- "Invest in better tooling" (what tool? what outcome?)

Track all action items in your issue tracker. Review completion at the next weekly team meeting. Any P0 item not completed within its due date should be escalated to the engineering manager.

---

## Postmortem Archive

Store all postmortems in a shared, searchable location (Confluence, Notion, GitHub wiki, etc.). Before investigating a new incident, search the archive for similar failure modes. Patterns across postmortems reveal systemic problems that individual incident reviews miss.

Quarterly, review the archive for:
- Recurring contributing factors (same class of problem appearing multiple times)
- Action items that were completed but did not prevent recurrence (the fix was incomplete)
- Services that account for a disproportionate share of incidents
