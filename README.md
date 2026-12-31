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
| [pending-pod-triage](skills/pending-pod-triage/SKILL.md) | Diagnose a pod stuck in Pending that never starts: FailedScheduling events, insufficient CPU/memory requests, untolerated taints, affinity/topology constraints, unbound PVCs, and namespace quota. |
| [node-pressure-runbook](skills/node-pressure-runbook/SKILL.md) | Response runbook for DiskPressure, MemoryPressure and PIDPressure: what is filling the node, what is safe to clean, what to escalate. |
| [openshift-virt-migration-checklist](skills/openshift-virt-migration-checklist/SKILL.md) | VMware → OpenShift Virtualization migration checklist: discovery, networking, storage, cutover waves, rollback. |
| [etcd-health](skills/etcd-health/SKILL.md) | Health check for the etcd cluster behind the control plane: member health, leader, alarms, DB size vs quota, disk fsync. |
| [upgrade-readiness-check](skills/upgrade-readiness-check/SKILL.md) | Checks whether a cluster or a pile of manifests is ready to update from OpenShift 4.22 to 5.0. Drives the [openshift-5-readiness](https://github.com/tarakram408/openshift-5-readiness) tool when available. |
| [cert-expiry-check](skills/cert-expiry-check/SKILL.md) | Finds TLS certificates expired or expiring soon — cert-manager, routes/ingresses, TLS secrets, and what clients actually see — sorted by urgency with an owner for each renewal. |
| [helm-release-triage](skills/helm-release-triage/SKILL.md) | Diagnose failed or stuck Helm releases: pending states, hook failures, immutable fields, values drift, and safe rollback decisions. |
| [backup-restore-drill](skills/backup-restore-drill/SKILL.md) | Prove backups can actually be restored: inventory, isolated timed restore, data verification, and an honest RPO/RTO verdict. |
| [route-ingress-triage](skills/route-ingress-triage/SKILL.md) | Diagnose why a Route or Ingress is not serving: DNS, admission (`HostAlreadyClaimed`), empty endpoints, port and TLS-termination mismatches — layer by layer, outside in. |
| [incident-writeup](skills/incident-writeup/SKILL.md) | Turns an incident into a blameless postmortem: timeline, impact, root cause, and action items a human can actually act on. |

## Which skill do I need?

Start from the situation, not the tool:

| Situation | Start with |
|---|---|
| "Is the cluster OK?" — routine check, handover, or before a change | [cluster-health-check](skills/cluster-health-check/SKILL.md) |
| One workload keeps restarting, won't pull its image, or was OOMKilled | [pod-crash-triage](skills/pod-crash-triage/SKILL.md) |
| A pod sits in Pending with no node assigned, or a rollout stalls on unschedulable pods | [pending-pod-triage](skills/pending-pod-triage/SKILL.md) |
| A node reports DiskPressure, MemoryPressure, or PIDPressure, or pods are being evicted | [node-pressure-runbook](skills/node-pressure-runbook/SKILL.md) |
| The API is slow, writes time out, or you suspect the control plane itself | [etcd-health](skills/etcd-health/SKILL.md) |
| Planning the OpenShift 4.22 → 5.0 update | [upgrade-readiness-check](skills/upgrade-readiness-check/SKILL.md) |
| A certificate expired, or you want to know what expires next | [cert-expiry-check](skills/cert-expiry-check/SKILL.md) |
| A Helm install or upgrade failed, or a release is stuck in a pending state | [helm-release-triage](skills/helm-release-triage/SKILL.md) |
| You have backups but have never proved a restore works | [backup-restore-drill](skills/backup-restore-drill/SKILL.md) |
| Users cannot reach the app through its route/ingress hostname, or get a 503 | [route-ingress-triage](skills/route-ingress-triage/SKILL.md) |
| Moving VMs from VMware to OpenShift Virtualization | [openshift-virt-migration-checklist](skills/openshift-virt-migration-checklist/SKILL.md) |
| The incident is over and needs a postmortem | [incident-writeup](skills/incident-writeup/SKILL.md) |

When two skills seem to fit:

- **Broad vs. deep.** cluster-health-check is the wide sweep. When it flags
  one area — a crashing pod, a pressured node, a sick etcd — switch to that
  area's skill for the deep dive instead of re-running the sweep.
- **Helm vs. pod.** If the failure started with a `helm upgrade` or
  `helm install`, start with helm-release-triage even if the symptom is a
  crashing pod: the release record says what changed. If nothing was
  deployed recently, start with pod-crash-triage.
- **Before a big change, prove the way back.** Run backup-restore-drill
  before an upgrade or a migration wave, not after: upgrade-readiness-check
  and openshift-virt-migration-checklist both assume a restore path exists,
  and the drill is how you know it does.
- **Write it up while it is fresh.** incident-writeup works best fed with
  the evidence the other skills collected during the incident — timelines,
  command output, and verdicts — rather than reconstructed from memory days
  later.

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
