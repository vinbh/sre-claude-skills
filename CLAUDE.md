Skills are organized into domain buckets under `skills/`:

- `incident/` - Incident response lifecycle, on-call practices, and runbook management
- `observability/` - Metrics, logs, traces, alerting design, and SLO management
- `reliability/` - Production debugging, chaos engineering, capacity planning, toil reduction, and production readiness
- `security/` - Security hardening covering secrets management, IAM, network security, and supply chain

Security considerations are woven throughout every skill as "Security Gotchas" sections. The `security/` bucket covers system-wide security topics in depth.

Every skill must have a reference in the top-level `README.md` and an entry in `.claude-plugin/plugin.json`.

Each bucket folder has a `README.md` listing every skill in the bucket with a one-line description, with the skill name linked to its `SKILL.md`.
