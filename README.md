# claude-sre-skills

Agent Skills for SRE and platform work on Kubernetes and OpenShift — written
from real production experience, not documentation summaries.

Each skill is a folder with a `SKILL.md` that an AI agent (Claude Code and
other Agent Skills-compatible tools) loads when the task matches. Every skill
follows the same discipline: **gather evidence first, explain in plain
English, never guess, and never change anything without saying what and why.**

## The skills

| Skill | What it does |
|---|---|
| [cluster-health-check](skills/cluster-health-check/SKILL.md) | Full cluster health report — nodes, pods, operators, deployments — as OK / WARN / FAIL in plain English. Drives the [openshift-doctor](https://github.com/tarakram408/openshift-doctor) tool when available. |
| [pod-crash-triage](skills/pod-crash-triage/SKILL.md) | Systematic diagnosis of CrashLoopBackOff, ImagePullBackOff, OOMKilled and restart loops: evidence order, likely causes, safe next steps. |
| [node-pressure-runbook](skills/node-pressure-runbook/SKILL.md) | Response runbook for DiskPressure, MemoryPressure and PIDPressure: what is filling the node, what is safe to clean, what to escalate. |
| [openshift-virt-migration-checklist](skills/openshift-virt-migration-checklist/SKILL.md) | VMware → OpenShift Virtualization migration checklist: discovery, networking, storage, cutover waves, rollback. |
| [etcd-health](skills/etcd-health/SKILL.md) | Health check for the etcd cluster behind the control plane: member health, leader, alarms, DB size vs quota, disk fsync. |
| [upgrade-readiness-check](skills/upgrade-readiness-check/SKILL.md) | Checks whether a cluster or a pile of manifests is ready to update from OpenShift 4.22 to 5.0. Drives the [openshift-5-readiness](https://github.com/tarakram408/openshift-5-readiness) tool when available. |
| [cert-expiry-check](skills/cert-expiry-check/SKILL.md) | Finds TLS certificates expired or expiring soon — cert-manager, routes/ingresses, TLS secrets, and what clients actually see — sorted by urgency with an owner for each renewal. |
| [helm-release-triage](skills/helm-release-triage/SKILL.md) | Diagnose failed or stuck Helm releases: pending states, hook failures, immutable fields, values drift, and safe rollback decisions. |
| [backup-restore-drill](skills/backup-restore-drill/SKILL.md) | Prove backups can actually be restored: inventory, isolated timed restore, data verification, and an honest RPO/RTO verdict. |
| [incident-writeup](skills/incident-writeup/SKILL.md) | Turns an incident into a blameless postmortem: timeline, impact, root cause, and action items a human can actually act on. |

## Install

Copy the skill folders you want into your agent's skills directory.

Claude Code (personal):

```bash
git clone https://github.com/tarakram408/claude-sre-skills.git
cp -r claude-sre-skills/skills/* ~/.claude/skills/
```

Claude Code (one project only):

```bash
cp -r claude-sre-skills/skills/* /path/to/your/project/.claude/skills/
```

Then ask your agent for the task in plain words — "run a cluster health
check", "this pod is in CrashLoopBackOff, triage it" — and the matching
skill loads automatically.

## Design principles

- **Evidence before opinion.** Every skill starts by collecting the actual
cluster state. A summary is not evidence.
- **Plain English out.** Findings are written for a tired human at 3 AM:
what is broken, how bad it is, what to do next.
- **Read-only by default.** Skills diagnose and recommend. Any change is
proposed explicitly, with the command shown, before it is run.
- **No invented facts.** If a value was not observed, the skill says so.

## License

MIT — see [LICENSE](LICENSE).
