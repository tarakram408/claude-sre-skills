---
name: node-pressure-runbook
description: Respond to a Kubernetes/OpenShift node under DiskPressure, MemoryPressure, or PIDPressure. Use when a node reports pressure, pods are being evicted, or the user asks why a node is full, out of memory, or shedding workloads.
---

# Node pressure runbook

Work out what is consuming the node, what is safe to relieve now, and what
needs a human decision. Pressure conditions mean the kubelet is already
protecting the node — evictions may be in progress.

## Step 1 — Confirm the pressure and its blast radius

```bash
oc get node <node>
oc describe node <node>
```

Note which pressure is on, when it started (events), and which pods have
been evicted or are at risk. Check whether other nodes have headroom to
receive the workload — that decides how urgent this is.

## Step 2 — DiskPressure: find what is actually filling the disk

In order of usual guilt:

1. **Container images** — dead images accumulate silently:
   `oc debug node/<node>` then `chroot /host crictl images` (OpenShift) or
   check with your runtime's tooling.
2. **Logs** — container logs and journal growth on the node.
3. **EmptyDir / local volumes** — one pod writing local scratch can fill a
   node for everyone.
4. **Dead containers and exited pods** still holding space.

Report the top consumers with sizes. A percentage without the culprit is
not a diagnosis.

## Step 3 — MemoryPressure: separate greedy pods from a small node

- Compare each big pod's usage against its requests/limits
  (`oc adm top pods -A --sort-by=memory`). Pods with no limits are the usual
  suspects.
- Check whether the node is simply undersized for what is scheduled on it:
  allocated requests vs. capacity in `oc describe node`.

## Step 4 — PIDPressure: look for a fork-happy workload

A process-count exhaustion almost always traces to one workload spawning
without bound (leaking child processes, retry storms). Identify the pod
with the runaway process count before touching anything.

## Step 5 — Safe relief, in order

Safe without asking (read-only or obviously reversible):
- Report findings and sizes.
- Identify evicted/failed pods that are safe to delete so their objects
  stop holding references: propose the exact command, don't run it silently.

Needs the user's explicit go-ahead:
- Pruning images on the node.
- Cordoning or draining the node.
- Deleting any pod that is not already failed/evicted.

Never recommend draining a node until you have confirmed the remaining
nodes can hold its workload (Step 1).

## Step 6 — Write it up

```
Node: <name> — <Disk/Memory/PID>Pressure since <time>
Cause: <the consumer, with sizes/numbers>
At risk: <pods/workloads affected, evictions so far>
Safe now: <read-only findings and no-risk proposals>
Needs approval: <the relief action and its exact command>
Longer fix: <limits, log rotation, node size, alerting — pick what fits>
```
