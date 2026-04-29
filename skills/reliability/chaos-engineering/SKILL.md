---
name: chaos-engineering
description: Proactively test system resilience by injecting controlled failures. Phases: define steady state, hypothesize, plan with blast radius, execute in staging then production, observe, remediate. Use when planning a game day, setting up chaos experiments, testing failure scenarios before a launch, or improving system resilience.
---

# Chaos Engineering

Chaos engineering is the discipline of experimenting on a system to build confidence in its ability to withstand turbulent conditions in production. The goal is to find weaknesses before they find your users.

**Core principle:** If it hurts, do it more often, but do it safely. The first time a failure mode should happen in production is in a controlled experiment, not during a real incident.

## The Five Principles

1. **Build a hypothesis around steady state behavior.** Define what "working" looks like before you start breaking things.
2. **Vary real-world events.** Simulate realistic failures: instance crashes, network partitions, latency spikes, disk exhaustion.
3. **Run experiments in production.** Staging can never fully replicate production traffic patterns and dependencies. Move there after staging validation.
4. **Automate experiments continuously.** One-off game days catch one-off bugs. Continuous chaos finds regressions.
5. **Minimize blast radius.** Start with 1% of traffic, one instance, one AZ. Expand scope only after the hypothesis is validated at small scale.

## Experiment Lifecycle

### Phase 1: Define Steady State

Before injecting any failure, document what "healthy" looks like for the system under test:

- [ ] What are the SLI metrics that define healthy behavior? (e.g., error rate < 0.1%, P99 latency < 500ms)
- [ ] What is the expected recovery behavior? (Auto-healing, failover, circuit break)
- [ ] What is the minimum acceptable user experience during the experiment? (e.g., some degradation is acceptable; complete outage is not)
- [ ] Which dashboards will you monitor? (List the specific panels)
- [ ] What is the kill switch? (How do you stop the experiment immediately if things go wrong)

**Steady state template:**
```
Metric: http_error_rate{service="payment-api"}
Baseline value: 0.05% (measured over the past 7 days)
Acceptable during experiment: below 1%
Abort threshold: above 3% for more than 2 minutes
```

### Phase 2: Hypothesize

State a specific, falsifiable hypothesis before running the experiment:

> "If [component] fails, then [this behavior] will occur because [reason], and the system will [recover / degrade gracefully / cascade] within [time window]."

**Examples:**
- "If the payment-api loses connectivity to the auth service, then it will fall back to cached session tokens within 30 seconds, and user error rates will remain below 0.5%."
- "If one of the three database replicas is killed, then the connection pool will drain connections to that replica within 10 seconds and reroute traffic to the remaining two."
- "If we inject 500ms of latency on calls from the order service to the inventory service, then the order service's circuit breaker will open within 60 seconds and begin returning a cached response."

If you cannot state a specific expected behavior, you do not have enough system understanding to run this experiment safely. Spend time on observability first.

### Phase 3: Plan and Bound the Blast Radius

Define the scope of the experiment before you begin:

```
Experiment: [Name]
Target: [Specific service / component / node / AZ]
Failure type: [latency / error / resource exhaustion / network partition]
Scope: [N instances, X% of traffic, one AZ]
Duration: [10 minutes maximum for first run]
Environment: [staging / production-low-traffic]
Rollback mechanism: [specific command or button]
Abort conditions: [specific metric threshold and duration]
Observers: [who will be watching dashboards during the experiment]
Communication: [who knows this experiment is happening and when]
```

**Blast radius escalation path:**
1. Single instance in staging
2. Multiple instances in staging
3. Single instance in production (off-peak hours)
4. 5% of production traffic
5. One AZ in production
6. Multi-AZ (only after extensive single-AZ validation)

Never skip levels. Never run a new experiment type in production before validating it in staging.

### Phase 4: Execute

Pre-flight checklist before starting any experiment:
- [ ] Steady state documented and confirmed in current metrics
- [ ] All observers are at their dashboards
- [ ] Abort condition and kill switch are tested and ready
- [ ] A message has been posted in the relevant Slack channel notifying the team ("Chaos experiment starting at HH:MM: [description]")
- [ ] Incident channel is ready to open instantly if needed
- [ ] Change management ticket or scheduled maintenance window is open (if required by your organization)

During execution:
- One person runs the experiment
- One or more observers watch dashboards and the abort threshold
- The Scribe logs observations and timestamps
- If the abort threshold is hit, stop the experiment immediately: do not give it "a few more minutes to see if it recovers"

### Phase 5: Observe and Record

During and immediately after the experiment:

- [ ] Did the system behave as hypothesized?
- [ ] How long did it take to detect the failure? (Detection latency)
- [ ] How long did it take to recover? (Recovery latency)
- [ ] Did any alerts fire? Were they the right alerts?
- [ ] Did any unexpected behavior emerge?
- [ ] Did the kill switch work as expected?
- [ ] What is the user-visible impact duration (if any)?

### Phase 6: Remediate and Re-run

For every hypothesis that was falsified (behavior was worse than expected):
- [ ] File a ticket with the specific weakness found and the expected behavior
- [ ] Implement a fix (circuit breaker, timeout, retry with jitter, rate limit, graceful degradation)
- [ ] Re-run the same experiment to confirm the fix works under chaos conditions
- [ ] Document the finding in the team knowledge base

For hypotheses that were confirmed (system behaved as expected):
- [ ] Document the confirmed resilience as a known strength
- [ ] Consider expanding scope (more traffic, more AZs) in the next run
- [ ] Add the experiment to the continuous chaos test suite

## Common Failure Types

| Failure type | What it tests | Tools |
|-------------|---------------|-------|
| Instance / pod kill | Auto-healing, replica availability | Chaos Monkey, Litmus, `kubectl delete pod` |
| Latency injection | Circuit breakers, timeouts, retry budgets | Toxiproxy, Istio fault injection, AWS FIS |
| Packet loss / network partition | Split-brain, consensus protocols, failover | Toxiproxy, tc (traffic control), AWS FIS |
| CPU / memory stress | Resource saturation, OOM handling, throttling | Stress-ng, Litmus, AWS FIS |
| Disk I/O stress | Database behavior under disk pressure | Stress-ng, Litmus |
| DNS failure | Service discovery fallback, caching | Block DNS at network level, Litmus |
| AZ / region failure | Multi-AZ redundancy, failover time | AWS FIS, GCP fault injection |
| Dependency timeout | Timeout handling, fallback responses | Toxiproxy, Istio, AWS FIS |
| Certificate expiry simulation | Certificate renewal automation | Not-yet-expired cert rejection in test |
| Clock skew | JWT validation, distributed lock behavior | Systemd time override in test env |

## Chaos Tools

| Tool | Best for | Platform |
|------|---------|---------|
| Chaos Monkey (Netflix OSS) | Random instance termination | AWS, Spinnaker |
| AWS Fault Injection Simulator (FIS) | AWS-native: EC2, ECS, RDS, EKS faults | AWS |
| Chaos Mesh | Kubernetes-native; broad fault types | Kubernetes |
| LitmusChaos | Kubernetes-native; CNCF project | Kubernetes |
| Gremlin | Enterprise chaos platform; broad tooling | Any |
| Toxiproxy | Network proxy with configurable latency/errors | Any (good for local and staging) |
| Steadybit | Reliability hub with automated experiments | Kubernetes, Docker |
| Istio fault injection | Service mesh level latency and error injection | Istio service mesh |

## Game Day Planning

A game day is a structured exercise where a team deliberately triggers failures and practices their response. It is the highest-value chaos engineering activity for building on-call confidence.

See [GAME-DAY.md](GAME-DAY.md) for the complete game day planning and execution template.

Minimum viable game day:
- Duration: 2 to 4 hours
- Scope: 2 to 3 pre-defined scenarios in staging, and 1 in production if staging went well
- Participants: the on-call team, an observer, and a facilitator
- Outcome: a written report of what was found and what will be fixed

## Security Gotchas

- Chaos experiments must go through change management for any production execution. Unannounced production chaos is an outage, not an experiment.
- Some chaos tools require broad permissions (ability to kill EC2 instances, modify security groups, inject faults at the network level). Follow the principle of least privilege: scope chaos tool permissions to only the resources included in the experiment plan.
- Do not run chaos experiments while your on-call team is depleted (holiday coverage, team offsite, overlapping incidents). Chaos requires a full response team standing by.
- Chaos experiments that test authentication or authorization systems (e.g., "what happens if the auth service goes down?") can expose session handling weaknesses. Treat findings as security vulnerabilities in addition to reliability gaps.
- Log every chaos experiment run, including who initiated it, what was injected, the scope, and the outcome. This creates an audit trail that explains metric anomalies in post-incident reviews.
- Never run chaos experiments on databases that do not have tested, recent backups. Data corruption is the worst possible chaos experiment outcome.
