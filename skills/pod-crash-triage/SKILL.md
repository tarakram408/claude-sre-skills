---
name: pod-crash-triage
description: Diagnose a misbehaving Kubernetes/OpenShift pod — CrashLoopBackOff, ImagePullBackOff, ErrImagePull, OOMKilled, or repeated restarts. Use when the user names a pod that is crashing, restarting, or stuck, or asks "why is this pod failing".
---

# Pod crash triage

Find out why a pod is failing, in evidence order, and explain it in plain
English. Diagnose first; propose fixes only after the cause is supported by
something you actually saw.

## Step 1 — Identify the exact failure state

```bash
oc get pod <pod> -n <namespace>
oc describe pod <pod> -n <namespace>
```

From the describe output, note: the container's waiting/terminated reason,
the restart count, and the most recent events. The reason decides the path:

- **CrashLoopBackOff** → the app starts and dies. Go to Step 2.
- **ImagePullBackOff / ErrImagePull** → go to Step 3.
- **OOMKilled** (in last terminated state) → go to Step 4.
- **CreateContainerConfigError / missing secret or configmap** → name the
  missing object directly; check it exists in this namespace:
  `oc get secret,configmap -n <namespace>`.

## Step 2 — CrashLoopBackOff: read the logs, including the previous life

```bash
oc logs <pod> -n <namespace> --previous   # the crash that already happened
oc logs <pod> -n <namespace>              # current attempt, if it stays up briefly
```

The last lines before exit usually carry the cause: a stack trace, a failed
connection, a missing file, a bad config value. Quote the decisive line in
your report — do not paraphrase it away. Also check whether a recent change
lines up with the first failure:

```bash
oc rollout history deployment/<name> -n <namespace>
```

## Step 3 — Image pull failures: separate name, tag, and access

Check in this order:
1. The image reference in the pod spec — is the name/tag exactly right?
2. Does the registry need credentials, and does the pod's service account
   have an image pull secret? (`oc describe sa <sa> -n <namespace>`)
3. Is it a private or internal registry the node may not reach?

Say which of the three it is, with the event message as evidence.

## Step 4 — OOMKilled: compare limit, request, and real usage

```bash
oc get pod <pod> -n <namespace> -o yaml   # resources.limits / requests
oc adm top pod -n <namespace>            # actual usage, if metrics exist
```

Report the memory limit, what the container was using, and whether the fix
is a bigger limit, a leak hunt, or both. Do not recommend a new limit number
without the usage figure to justify it.

## Step 5 — Write it up

```
Pod: <namespace>/<name>
State: <reason> after <N> restarts
Most likely cause: <one sentence, plain English>
Evidence: <the log line, event, or value that proves it>
Fix: <the smallest change that addresses the cause>
Risk of the fix: <what could go wrong, or "none expected">
```

If the evidence does not pin down one cause, list the two most likely, and
name the one command or log that would separate them. Never present a guess
as a diagnosis.
