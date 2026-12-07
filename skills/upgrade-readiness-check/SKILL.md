---
name: upgrade-readiness-check
description: Check whether a cluster (or a pile of manifests) is ready to update from OpenShift 4.22 to 5.0. Use when the user asks if a cluster is ready for OpenShift 5, before planning an update, or when a 5.0 update is being considered and someone wants the blockers and warnings listed first.
---

# Upgrade readiness check

Answer one question in plain English: is this cluster ready for
OpenShift 5.0? The reader is planning an update, not debugging a
workload — lead with the verdict, then the blockers, then the warnings.
A cluster that is not ready is not a broken cluster; it is a cluster
with a to-do list.

OpenShift 5.0 (GA November 3, 2026, on Kubernetes 1.36) is an in-place
update from 4.22 — no reinstall. But one operator was *removed* in 5.0,
several APIs and resources were *deprecated*, and the node-OS move to
RHCOS 10 is a separate project that comes afterwards. This skill checks
the update, not the node move.

## Ground rules

- Read-only. This skill never starts an update, changes a channel, or
  edits a manifest. It reports what must change and lets a human decide.
- Every claim must come from output actually seen in this session. If a
  check could not be run, say so — never fill the gap with an assumption.
- Plain English. Explain each finding as: what is wrong, why it matters,
  what to do next.
- A BLOCKER means the update should not start. A WARN means it can
  start, but the item needs a decision: fix now or accept and schedule.

## Step 1 — Collect the evidence

If the `ocp5ready` command is available (from the openshift-5-readiness
tool), prefer it — it produces consistent BLOCKER / WARN / OK findings
and exits with code 1 when a BLOCKER is found:

```bash
ocp5ready --live
```

Against saved output instead (works offline, no cluster needed):

```bash
oc get nodes -o yaml > /tmp/nodes.yaml
oc get machineconfig -o yaml > /tmp/machineconfigs.yaml
oc get subscription -A -o yaml > /tmp/subscriptions.yaml
oc get deploymentconfig -A -o yaml > /tmp/manifests.yaml

ocp5ready --nodes /tmp/nodes.yaml --machineconfigs /tmp/machineconfigs.yaml \
          --subscriptions /tmp/subscriptions.yaml --manifests /tmp/manifests.yaml
```

Against a GitOps repo (recursively checks every `.yaml` / `.yml`):

```bash
ocp5ready --scan ./path/to/gitops-repo
```

If `ocp5ready` is not installed, collect the same inputs by hand and
check them against Step 2. The full checklist behind this skill lives
in the openshift-5-readiness repo's
[docs/upgrade-checklist.md](https://github.com/tarakram408/openshift-5-readiness/blob/main/docs/upgrade-checklist.md).

## Step 2 — Read the findings

What `ocp5ready` flags, and what each one means:

- **BLOCKER — Node Observability Operator still installed.** It was
  removed in 5.0. Uninstall it before updating, or the update can fail.
  This is the one item that must be cleared before anything else.
- **WARN — DeploymentConfig.** Deprecated in 5.0; migrate to a
  Deployment (apps/v1). Still works in 5.0, so this is a schedule-it
  item, not a stopper.
- **WARN — ImageContentSourcePolicy.** Deprecated in 5.0; switch to
  ImageDigestMirrorSet and ImageTagMirrorSet.
- **WARN — PolicyGenTemplate.** Deprecated in 5.0; move to
  PolicyGenerator resources.
- **WARN — ClusterExtension with spec.serviceAccount.** OLM v1 ignores
  that field in 5.0, so the extension may run with a different identity
  than expected. Remove the field and configure the service account the
  OLM v1 way.
- **WARN — Node with beta topology labels**
  (`failure-domain.beta.kubernetes.io/zone` or `/region`). Switch to
  `topology.kubernetes.io/zone` and `/region`.
- **WARN — Node on RHCOS 9.x.** Still works in 5.0 but deprecated and
  removed in 5.3. The move to RHCOS 10.2 is a separate project — do not
  treat a 9.x node as blocking the 5.0 update itself.
- **WARN — MachineConfig referencing the runC runtime.** runC is
  deprecated in 5.0 and a pool still on it cannot move to RHCOS 10.
  Switch the runtime to crun first.
- **WARN — oc-mirror v1 config file** (`ImageSetConfiguration` with
  apiVersion `mirror.openshift.io/v1alpha2`). Migrate the file to v2
  (`v2alpha1`, drop `storageConfig`) and run it with `oc mirror --v2`.

## Step 3 — Check what the tool cannot see

These are not detectable from YAML, so ask about them or check them
directly — a clean `ocp5ready` run does not mean they are done:

- **Etcd backup taken and verified.** A backup nobody has checked is a
  hope, not a backup. The cluster-health-check skill's etcd-health
  skill is the companion check here — run it before the update.
- **All cluster operators Available, none Degraded**
  (`oc get clusteroperators`), and all machine config pools Updated
  (`oc get machineconfigpools`).
- **Admin-ack gates.** Some updates need an administrator
  acknowledgement first (`oc get clusterversion` and the update path in
  the console show them). Acknowledge deliberately, not by reflex.
- **Optional operators** (logging, GitOps, service mesh,
  virtualization, third-party): each needs a version that supports 5.0,
  confirmed *before* the platform moves.
- **APIs the workloads use** against the 5.0 release notes
  (`oc get apirequestcounts` shows APIs scheduled for removal).
- **The update channel offers 5.0** — `stable-5.0` for production.
- **The maintenance window and the rollback reality** — an in-place
  update can be paused and, early on, backed out. Agree who makes that
  call and on what evidence before starting.

## Step 4 — The RHCOS 10 move is a second project

Do not fold it into the 5.0 verdict. Note it separately:

- RHCOS 9.x is deprecated in 5.0 and **removed in 5.3** — there is a
  deadline, but the date is the cluster owner's choice within that
  window.
- Before any node moves: switch runC → crun, move iptables workloads
  to nftables or eBPF (RHEL 10 does not ship iptables), and move
  Helm v3 → v4 (v3 is gone in 5.1).
- **All nodes move together** — mixing RHCOS 9.x and 10.2 is not
  supported. And there is **no rollback** from RHCOS 10 to 9.x: pilot
  on a non-production cluster first.

## Step 5 — Write the report

Use exactly this shape:

```
OpenShift 5.0 readiness: READY / NOT READY  (one line, your verdict)

Blockers (clear before updating):
- <finding in plain English> — <the evidence, e.g. subscription name>

Warnings (decide: fix now or schedule):
- <finding> — <evidence>

OK: <one line summarising what passed, with counts>

Could not check: <anything you had no access to, or "nothing">

After 5.0 — the RHCOS 10 project:
- <the RHCOS 10 items that apply, or "no node-OS action needed yet">
```

Verdict guide: any blocker → NOT READY. Warnings only → NOT READY
with a to-do list is wrong — warnings are decisions, so say READY
**with** the warnings listed, and name which ones the user chose to
schedule. Everything passing → READY.

End by naming the single most valuable follow-up: usually the
etcd-health skill before the update, or the cluster-health-check skill
right after it.
