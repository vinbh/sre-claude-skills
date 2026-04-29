# Severity Definitions

Severity drives who gets paged, response SLAs, and communication cadence. Set it at the start of triage and update it immediately if the situation changes.

## SEV1 - Critical

**Condition:** Full service outage, data loss or corruption, active security breach, or any event with potential legal or regulatory consequences.

**Examples:**
- All users unable to log in or complete any core workflow
- Production database corrupted or data accidentally deleted
- Confirmed unauthorized access or active credential compromise
- Payment processing completely unavailable
- SLO breach that exhausted the monthly error budget within an hour
- PII or financial data exposed to unauthorized parties

**Response SLA:** Immediate page to primary on-call, secondary on-call, engineering manager, and product lead. IC must be assigned within 5 minutes. First status page update within 15 minutes.

**Update cadence:** Every 15 minutes in the incident channel until resolved.

**Who gets paged:** Primary on-call, secondary on-call, engineering manager, product lead. Security team if any security event is suspected. Legal and compliance if data breach is possible.

---

## SEV2 - High

**Condition:** Major feature broken, significant degradation affecting over 10% of users, or the SLO for a critical path is at imminent risk of being breached.

**Examples:**
- Search returning errors for 25% of queries
- API latency at 5x normal for a key user workflow
- Background job backlog growing with no sign of recovery
- A region partially degraded with traffic failing to failover automatically
- Authentication intermittently failing for a subset of users

**Response SLA:** Page primary on-call within 15 minutes of detection. IC assigned and first status update within 30 minutes.

**Update cadence:** Every 30 minutes.

**Who gets paged:** Primary on-call, engineering manager.

---

## SEV3 - Medium

**Condition:** Partial degradation with a workaround available. No data loss risk. A small percentage of users affected. SLO still within budget.

**Examples:**
- Non-critical feature broken, but users can complete core workflows via an alternative path
- Error rate below 5% on a secondary endpoint
- Slow query affecting one user cohort, not others
- A monitoring alert firing without directly impacting users

**Response SLA:** Acknowledge within 1 hour. Begin investigation within 2 hours.

**Update cadence:** Every 2 hours.

**Who gets paged:** Primary on-call only.

---

## SEV4 - Low

**Condition:** No current user-facing impact. Minor internal operational issue or a leading indicator that could become a problem.

**Examples:**
- Disk usage trending toward a threshold with no immediate risk
- A non-critical certificate expiring in 30 or more days
- A flaky CI test that does not block deployments
- An alert firing below the noise threshold

**Response SLA:** Create a ticket. Address next business day.

**Update cadence:** Not required.

**Who gets paged:** Nobody. Ticket in the queue.

---

## Escalation Rules

Escalate severity immediately if:
- User-reported impact is larger than your monitoring shows
- A SEV3 shows signs of worsening (metrics trending in the wrong direction over 30 minutes)
- Any evidence of data loss, corruption, or security compromise emerges
- The incident involves more services than initially thought

Downgrade severity when:
- Mitigation is complete and impact has dropped to a lower threshold
- Announce the downgrade in the incident channel with a one-line explanation

---

## Security Incidents

Security incidents run on a parallel track alongside the standard severity framework:

- Any confirmed or suspected unauthorized access, credential exposure, or data exfiltration is minimum SEV2
- Confirmed breach or confirmed data exfiltration is SEV1 regardless of whether users notice
- Notify the security team immediately; do not wait for technical confirmation before involving them
- Preserve all logs, access records, and forensic evidence before anything rolls over or auto-deletes
- Legal and compliance teams may have mandatory external notification timelines (GDPR requires notification within 72 hours of discovering a personal data breach)
- During a security incident, limit the blast radius of information sharing: use a private bridge with a need-to-know list, not the general incident channel
