# Incident Communication

Clear, timely, and honest communication reduces confusion, rebuilds trust, and prevents the support team from being overwhelmed with inbound customer questions. The Communications Lead (CL) owns this entirely. If there is no CL, the IC takes it on.

## Status Page Updates

**Rule:** For SEV1 and SEV2, update the status page before you know the root cause. "We are investigating" is always better than silence.

Do not wait for the cause to be identified before acknowledging impact. Customers who see an issue and an active "investigating" status stay calmer than customers who see an outage and no acknowledgment.

**Status states (adapt to your tool's nomenclature):**

| State | When to use |
|-------|-------------|
| Investigating | Aware of impact; actively looking |
| Identified | We know the cause; working on a fix |
| Monitoring | Fix deployed; watching for recurrence |
| Resolved | Normal operation confirmed, SLO recovering |

**Status update template:**
```
[HH:MM UTC] [State change]

We are [investigating / aware of / currently experiencing] [plain-English description of the symptom].

Affected: [specific features or services]
Impact: [who and how many users are affected, if known]
Next update: [HH:MM UTC]
```

**What not to write on the status page:**
- Root cause hypotheses before you have evidence
- Internal technical terms (OOMKilled, pod crash-looping, connection pool exhaustion)
- An estimated fix time unless you are confident in the estimate
- Anything that reveals security-sensitive architecture details

---

## Internal Slack Cadence

| Severity | Update cadence |
|----------|----------------|
| SEV1 | Every 15 minutes |
| SEV2 | Every 30 minutes |
| SEV3 | Every 2 hours |

Even if there is nothing new to report, post an update. "No change, still investigating" is more reassuring than silence.

**Internal update template:**
```
[HH:MM UTC] Incident Update #[N]

Status: [Investigating / Identified / Monitoring / Resolved]
Impact: [current user impact description]

What we know:
- [bullet 1]
- [bullet 2]

Current action: [what the team is doing right now]
Next update: [HH:MM UTC]
```

---

## Stakeholder Communication

For SEV1 incidents, the CL notifies these groups in parallel within 30 minutes of mobilization:

1. **Engineering leadership:** Slack DM or a dedicated escalation channel
2. **Customer Success / Support:** Brief heads-up so they can field inbound customer questions intelligently. Include affected features, estimated user count, and current status.
3. **Sales (if enterprise customers are affected):** A brief note to prevent customer escalations landing cold
4. **Legal and Compliance:** Required if there is any possibility of a data breach or regulatory notification obligation

**Stakeholder update tone:**
- One paragraph, plain English
- Lead with impact, not with technical cause
- Do not speculate on root cause until you have evidence
- Provide a realistic estimate for resolution only when you have enough information to commit to one
- If you cannot give a resolution time, say "We will provide an update at [HH:MM]"

---

## Public Postmortem Summary

For any SEV1 incident with customer-visible impact, publish a public postmortem summary within 5 business days of resolution. This is a condensed version of the internal document written for a general technical audience.

The public summary should include:
- What happened in plain language
- Timeline of impact (when it started, when it was mitigated, when it fully resolved)
- Impact: duration, affected features, estimated percentage of users
- What we have done and are doing to prevent recurrence

The public summary must not include:
- Internal system architecture details
- Credentials or access paths
- Security-sensitive information about the attack vector or exploited vulnerability
- Any information that could expose the company to additional legal liability

---

## Security Incident Communication Rules

Security incidents require stricter communication controls than standard outages:

- Do not post attack vector details, exploited credentials, or affected data specifics in general Slack channels
- Use a private incident bridge with only the people who need the information to investigate and mitigate
- The security team and legal team determine what to communicate externally and when
- Customer notification timelines may be legally mandated: GDPR requires notification within 72 hours of discovering a personal data breach involving EU residents; CCPA, HIPAA, and PCI DSS have their own requirements
- Before publishing any public postmortem for a security incident, have legal review the draft
- After the incident, rotate any credentials that were discussed, referenced, or used during the response, even if they were not directly compromised
