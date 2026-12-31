---
name: pending-pod-triage
description: Diagnose a Kubernetes/OpenShift pod stuck in Pending that never starts — FailedScheduling events, insufficient CPU/memory, untolerated taints, node affinity or topology constraints, unbound PersistentVolumeClaims, or namespace quota. Use when a pod sits Pending with no node assigned, or a rollout stalls because new pods will not schedule.
---

# Pending pod triage

A pod stuck in Pending has not failed to run — it has failed to be
placed. The scheduler already knows why, and it writes the reason into
the pod's events. This skill reads that reason properly instead of
guessing, then separates "the cluster is full" from "this pod is
asking for something no node can give".

## Ground rules

- Read-only. This skill never edits requests, taints, tolerations,
  affinity, quotas, or PVCs, and never deletes a pod to "retry".
  Fixes are proposed to a human with the exact change shown.
- The scheduler's event message is the primary evidence. Quote it;
  do not paraphrase it away.
- Distinguish requests from usage. Scheduling is decided by resource
  *requests* against node *allocatable*, not by how busy nodes look
  in `oc adm top`. A node at 20% CPU usage can still be full for
  scheduling if its requests are promised away.
- Plain English. Name the constraint that blocks placement, what
  proves it, and the smallest change that would unblock it.

## Step 1 — Read the scheduler's verdict

```bash
oc get pod <pod> -n <ns> -o wide        # NODE column empty = unscheduled
oc describe pod <pod> -n <ns>           # Events section at the bottom
oc get events -n <ns> --field-selector involvedObject.name=<pod> \
  --sort-by=.lastTimestamp
```

Look for `FailedScheduling`. The message counts how many nodes were
rejected for each reason, for example:

```
0/6 nodes are available: 2 Insufficient cpu, 3 node(s) had untolerated
taint {node-role.kubernetes.io/infra: }, 1 node(s) didn't match Pod's
node affinity/selector.
```

Every node must fail at least one test for the pod to stay Pending,
so read the whole breakdown: fixing the biggest reason may still
leave another one blocking the remaining nodes. If there is no
`FailedScheduling` event at all, the pod may be waiting on something
before scheduling — go to Step 5 (PVCs and quota) first.

Also note how long the pod has been Pending and whether sibling pods
from the same rollout scheduled fine. One Pending pod out of ten
usually means the last replica does not fit; all ten Pending usually
means a constraint no node satisfies.

## Step 2 — Insufficient cpu / memory: do the arithmetic

```bash
oc get pod <pod> -n <ns> -o yaml        # containers[].resources.requests
oc describe nodes | grep -A 8 "Allocated resources"
oc get nodes -o custom-columns=NAME:.metadata.name,\
CPU:.status.allocatable.cpu,MEM:.status.allocatable.memory
```

Add up the pod's requests across all containers (init containers
count at their peak, not added on top). Then compare against each
node's allocatable minus what is already promised there — the
"Allocated resources" section of `oc describe node` shows exactly
that, as requests and as a percentage.

Three different findings hide behind the same event:

- **One oversized pod.** The request is bigger than any single node's
  allocatable, so it can never schedule anywhere. The fix is a
  smaller request or a bigger node, and no amount of waiting helps.
- **Cluster genuinely full.** Every node is promised near 100% in
  requests. The fix is capacity, or reclaiming over-requested
  workloads — name the largest requesters as evidence.
- **Fragmentation.** The cluster has room in total but no single node
  has enough free at once. Say so explicitly; the options (rebalance,
  smaller replicas, more nodes) are a human decision.

Never recommend a new request value without the node's allocatable
and the current promised total beside it.

## Step 3 — Taints, selectors, affinity, topology

```bash
oc get nodes --show-labels
oc get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints
oc get pod <pod> -n <ns> -o yaml        # nodeSelector, affinity, tolerations
```

- **Untolerated taint.** The event names the taint key. Check whether
  the pod is *supposed* to run on those nodes (infra, storage, GPU)
  before proposing a toleration — tolerating your way onto a
  dedicated node pool is a policy change, not a typo fix.
- **Node selector / required affinity.** Compare the pod's terms
  against actual node labels character by character. A label that
  was renamed, or a zone name from another cluster, matches zero
  nodes and fails silently forever.
- **Topology spread / anti-affinity.** `didn't match pod topology
  spread constraints` with `whenUnsatisfiable: DoNotSchedule` often
  means more replicas than zones or nodes. Count replicas against
  the topology domain before blaming capacity.
- **Preferred vs required.** Only `requiredDuringScheduling...`
  terms block placement. If the blocking term is required but was
  meant as a preference, that is the finding.

## Step 4 — Node health masquerading as scheduling

```bash
oc get nodes
oc describe node <node> | grep -A 12 Conditions
```

Nodes that are `NotReady`, cordoned (`SchedulingDisabled`), or under
pressure taints (`node.kubernetes.io/disk-pressure`,
`memory-pressure`, `pid-pressure`) reject pods too. If the event
counts shrink the cluster to fewer nodes than expected, check node
state before doing capacity arithmetic — the real problem may be a
sick node, in which case hand over to node-pressure-runbook or
cluster-health-check and say so.

## Step 5 — Waiting before scheduling: PVCs and quota

A pod can sit Pending with no `FailedScheduling` event because it is
blocked earlier:

```bash
oc get pvc -n <ns>                       # Bound, or Pending?
oc describe pvc <claim> -n <ns>          # provisioning events
oc get resourcequota -n <ns> -o yaml     # used vs hard limits
oc get limitrange -n <ns> -o yaml
```

- **Unbound PVC.** The pod cannot start until its claim binds. Read
  the claim's events: no StorageClass, a class that does not exist,
  `WaitForFirstConsumer` waiting on the pod's own placement, or a
  provisioner error. A claim bound in the wrong zone pins the pod to
  nodes in that zone — check `volume.kubernetes.io/selected-node`
  and the PV's node affinity before Step 2 arithmetic.
- **Quota.** If the namespace quota is exhausted, new pods are
  usually rejected at creation, not left Pending — but a rollout can
  stall with pods created and unschedulable against quota-scoped
  requests. Report used vs hard for cpu, memory, and pod count.
- **LimitRange defaults.** A container with no requests may have been
  given defaults by a LimitRange, so the pod is bigger than its YAML
  suggests. Check the *effective* requests on the pod object, not
  just the deployment.

## Step 6 — Common pitfalls

- **"Just delete it."** Deleting a Pending pod from a Deployment
  recreates an identical pod that fails identically. The constraint
  is in the spec or the cluster, not the pod.
- **Requests copied from limits.** A pod requesting its full limit
  (or a limit copied from a production sizing guide) can be
  unschedulable on a healthy cluster. Compare request, limit, and —
  if a previous replica ran — its real usage.
- **GPU and other extended resources.** `Insufficient
  nvidia.com/gpu` means no node advertises a free device; check the
  device plugin pods before assuming the hardware is absent.
- **Host ports and `hostNetwork`.** A `hostPort` already taken on
  every eligible node blocks placement with a port-conflict reason
  that is easy to misread as capacity.
- **Priority and preemption.** A low-priority pod may wait because
  higher-priority work keeps taking the room, and preemption only
  helps if the pod's priority class allows it. Check
  `priorityClassName` before calling the cluster full.
- **It scheduled eventually.** If the pod is now Running, still
  report how long it waited and which event cleared — a recurring
  wait at rollout time is a capacity warning, not a non-event.

## Step 7 — Write it up

```
Pod: <namespace>/<name>, Pending for <duration>, node: none
Scheduler said: <the FailedScheduling message, quoted>
Blocking constraint: <capacity / taint / affinity / PVC / quota / node health>
Evidence: <request vs allocatable figures, taint key, label mismatch,
           claim state — the numbers that prove it>
Smallest unblock: <the exact proposed change, for a human to apply>
What waiting does: <will never schedule as-is / will schedule when
                    <condition> — and how you know>
```

If several constraints block different nodes, list each with the
node count it accounts for; a fix that clears only one of them does
not unblock the pod, and the report should not imply it does.
