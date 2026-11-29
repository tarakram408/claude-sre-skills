---
name: cluster-health-check
description: Run a full health check of a Kubernetes or OpenShift cluster and report findings in plain English. Use when the user asks for a cluster health check, a cluster status report, "is the cluster healthy", or before/after a change, upgrade, or migration wave.
---

# Cluster health check

Produce a short, trustworthy health report for a Kubernetes or OpenShift
cluster. The reader is a busy engineer: lead with the verdict, then the
evidence.

## Ground rules

- Read-only. This skill never changes anything on the cluster.
- Every claim in the report must come from output you actually saw in this
  session. If a check could not be run, say so — never fill the gap with an
  assumption.
- Plain English. Explain each finding as: what is wrong, why it matters,
  what to do next.

## Step 1 — Collect the raw state

If the `osdoctor` command is available (from the openshift-doctor tool),
prefer it — it produces consistent OK / WARN / FAIL findings:

```bash
osdoctor --live
```

Otherwise collect the inputs yourself:

```bash
oc get nodes -o yaml > /tmp/nodes.yaml          # kubectl works too
oc get pods -A -o yaml > /tmp/pods.yaml
oc get clusteroperators -o yaml > /tmp/co.yaml   # OpenShift only; skip if it errors
oc get deployments -A -o yaml > /tmp/deployments.yaml
```

If `osdoctor` is installed but the cluster is only reachable via saved
output, run it against the files instead:

```bash
osdoctor --nodes /tmp/nodes.yaml --pods /tmp/pods.yaml \
         --operators /tmp/co.yaml --deployments /tmp/deployments.yaml
```

## Step 2 — Check the four areas

1. **Nodes** — every node Ready; no DiskPressure, MemoryPressure, or
   PIDPressure. A NotReady node or any pressure condition is a finding.
2. **Pods** — flag Failed/Unknown phases, anything stuck not Running,
   CrashLoopBackOff, ImagePullBackOff / ErrImagePull, and containers with
   5+ restarts.
3. **Cluster operators** (OpenShift) — every operator Available and not
   Degraded. A degraded operator often explains several other symptoms;
   call that connection out.
4. **Deployments** — available replicas vs. desired. Zero available is a
   failure; partial is a warning. Ignore deployments scaled to zero on
   purpose.

## Step 3 — Write the report

Use exactly this shape:

```
Cluster health: HEALTHY / DEGRADED / UNHEALTHY  (one line, your verdict)

Failures (act now):
- <finding in plain English> — <the evidence, e.g. pod name and state>

Warnings (watch):
- <finding> — <evidence>

OK: <one line summarising what passed, with counts>

Could not check: <anything you had no access to, or "nothing">
```

Verdict guide: any failure → UNHEALTHY. Warnings only → DEGRADED.
Everything passing → HEALTHY.

## Step 4 — Offer the next step, don't take it

End by naming the single most valuable follow-up (for example, triaging the
worst pod with the pod-crash-triage skill). Do not start fixing anything
unless the user asks.
