---
name: etcd-health
description: Check the health of the etcd cluster backing a Kubernetes or OpenShift control plane. Use when etcd is suspected (API slowness, control-plane errors, "etcd" in an alert), when a member is down or flapping, or before an upgrade or control-plane change.
---

# etcd health check

etcd is the cluster's memory: every object, every status update, every
lease lives there. When etcd is sick, the API server is slow or
unresponsive and everything built on top of it degrades. This skill checks
whether etcd itself is healthy before anyone blames the workloads.

## Ground rules

- Read-only. This skill never restarts, defragments, or reconfigures etcd.
  Defrag, member removal, and restores are proposed to a human, never run
  by the skill.
- Every claim must come from output actually seen in this session. If a
  check could not be run, say so — never fill the gap with an assumption.
- Plain English. Explain each finding as: what is wrong, why it matters,
  what to do next.

## Step 1 — Are the etcd members up?

On OpenShift, etcd runs as static pods in `openshift-etcd`. On plain
Kubernetes it is usually in `kube-system` with the label `component=etcd`.

```bash
oc get pods -n openshift-etcd
oc get co etcd
```

Expect three running members (one per control-plane node) and the `etcd`
cluster operator Available. A member pod in CrashLoopBackOff or a
missing member is a FAIL — stop here and report it; nothing below is
trustworthy until membership is restored.

## Step 2 — Member health, leader, and alarms

Run `etcdctl` from inside an etcd pod (OpenShift ships `etcdctl` in the
etcd image). Pick any healthy member pod and run:

```bash
oc rsh -n openshift-etcd <etcd-pod>
etcdctl endpoint health --cluster
etcdctl endpoint status --cluster -w table
etcdctl alarm list
```

What to read from the output:

- **Health:** every member must report `is healthy`. One unhealthy
  member means the cluster is running on quorum with no margin — a second
  failure takes the API down.
- **Leader:** exactly one member is the leader. Frequent leader changes
  (check `leader changes seen` in the status output or the member's logs)
  point at slow disk or network between control-plane nodes.
- **Alarms:** any alarm is a FAIL. `NOSPACE` means the database hit its
  quota; `CORRUPT` means data corruption. Both need a human and, for
  `CORRUPT`, a restore from backup — say so plainly.
- **DB size vs quota:** the default quota is 2 GiB. Above ~1.5 GiB, flag
  it as a WARN: the database needs compaction and a defrag soon, before
  it hits the quota and etcd starts rejecting writes.

## Step 3 — Is the disk keeping up?

etcd is only as fast as its disk's fsync. Slow fsync is the most common
cause of leader elections and API timeouts.

```bash
oc get pods -n openshift-etcd -o wide   # which node each member runs on
```

Then check the two numbers that matter, from the member's metrics or
`oc adm must-gather` output if available:

- **WAL fsync duration** (`etcd_disk_wal_fsync_duration_seconds`): p99
  should stay under ~10 ms. Sustained values above that mean the disk
  is too slow for etcd — this is a storage problem, not an etcd problem.
- **Backend commit duration** (`etcd_disk_backend_commit_duration_seconds`):
  same idea for the database writes. High values plus a growing DB size
  usually mean a workload is churning objects (check for a controller in
  a hot loop).

If metrics are not available, say so and fall back to the evidence in
Step 2 (leader changes, slow `etcdctl` responses) — do not invent numbers.

## Step 4 — What changed recently?

Before concluding, check whether something recent explains the symptoms:

- Control-plane node reboots or replacements (a member rejoining can
  trigger a snapshot transfer and slow the cluster for a while).
- A recent upgrade or etcd backup/restore.
- A workload change that writes heavily to the API (new operator,
  controller spamming status updates) — correlate with DB size growth.

## Step 5 — Write it up

```
etcd: <HEALTHY / DEGRADED / DOWN>
Members: <3/3 healthy, leader <name>> (or which member is down)
Alarms: <none / NOSPACE / CORRUPT>
DB size: <size> of <quota> — <room / needs defrag soon / at quota>
Disk: <fsync p99, or "metrics not available">
Likely cause: <what the evidence points to>
Safe now: <read-only findings>
Needs approval: <defrag / member removal / restore — with the exact command proposed>
```

If etcd is DOWN or an alarm is raised, say so in the first line. A
cluster with a sick etcd is not a cluster with a workload problem — it
is a cluster one failure from losing its API.
