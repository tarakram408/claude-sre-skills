---
name: helm-release-triage
description: Diagnose a Helm release that is failed, stuck in a pending state, or behaving differently from what its values say. Use when helm install or upgrade fails, a release is pending-install, pending-upgrade, or pending-rollback, hooks fail, or a rollback is being considered on Kubernetes or OpenShift.
---

# Helm release triage

A Helm release is a record of what Helm *tried* to do, stored in the
cluster — not proof of what is actually running. This skill separates
three things that are often confused: the release record, the rendered
manifests, and the live objects, then says which one is wrong.

## Ground rules

- Read-only by default. This skill never runs `helm upgrade`,
  `helm rollback`, `helm uninstall`, or deletes release secrets.
  Recovery commands are proposed to a human, with the exact revision
  named, never run unasked.
- Never print full values or manifests without checking for secrets
  first. `helm get values --all` and `helm get manifest` can contain
  passwords and tokens rendered from values.
- Every claim must come from output actually seen in this session.
  "The chart probably sets X" is not evidence — render it and look.
- Plain English. Explain each finding as: what state the release is
  in, what that means for the running workload, and what to do next.

## Step 1 — Establish the release state

```bash
helm list -A                     # every release, its namespace and status
helm status <release> -n <ns>    # status, last deployed time, notes
helm history <release> -n <ns>   # every revision: chart, app version, status
```

Read the status literally:

- **deployed** — the last operation completed. The workload may still
  be broken; that is a Kubernetes problem, not a Helm one.
- **failed** — the last install or upgrade failed. A previous revision
  may still be serving, or nothing may be. History says which.
- **pending-install / pending-upgrade / pending-rollback** — an
  operation started and never finished: the client was killed, the
  connection dropped, or a `--wait` is still running somewhere. Helm
  refuses most new operations on a pending release.
- **superseded** — an older revision replaced by a newer one. Normal;
  these are the rollback targets.
- **uninstalling** — an uninstall started and did not finish, usually
  a finalizer or a hook holding it.

Note the chart version and app version separately. "We upgraded" often
means the chart changed but the app image did not, or the reverse.

## Step 2 — Find why the last operation failed

```bash
helm history <release> -n <ns>          # the DESCRIPTION column names the error
helm get hooks <release> -n <ns>        # hook manifests, if hooks are involved
```

Match the error to its usual cause:

- **Hook failure** (`pre-install`, `pre-upgrade`, `post-upgrade`, or a
  `test` hook): the hook Job or Pod failed or timed out. Find it in
  the release namespace and read its logs before anything else — the
  hook's own error is the real error. Check its
  `helm.sh/hook-delete-policy`: without `before-hook-creation`, a
  leftover hook resource can make the *next* run fail with
  "already exists".
- **Immutable field** ("field is immutable", common on a Deployment's
  selector or a Service's clusterIP): the new chart renders a change
  Kubernetes will not accept in place. No retry fixes this; the object
  must be deleted and recreated, which is a human decision with
  downtime attached.
- **Ownership / adoption errors** ("exists and cannot be imported",
  missing `meta.helm.sh/release-name` labels or the
  `app.kubernetes.io/managed-by: Helm` label): an object with the same
  name exists but Helm does not own it. Decide who owns it before
  labelling anything.
- **Timeout with `--wait`**: Helm gave up waiting for readiness. The
  manifests were applied; the workload never became ready. Triage the
  pods (CrashLoopBackOff, ImagePullBackOff, unbound PVC) — Helm is
  the messenger here.
- **CRD surprises**: Helm installs CRDs from a chart's `crds/`
  directory on first install only. It never upgrades or deletes them.
  A chart upgrade that needs a newer CRD will fail or misbehave until
  a human applies the CRD separately.

## Step 3 — Compare record, render, and reality

When the release says deployed but behaviour does not match the values:

```bash
helm get values <release> -n <ns>          # user-supplied values only
helm get values <release> -n <ns> --all    # computed values (check for secrets)
helm get manifest <release> -n <ns>        # what Helm last applied
```

Then check the live object (`oc get deployment <name> -n <ns> -o yaml`)
against the manifest. Differences mean one of:

- **Drift:** someone edited the live object by hand. The next upgrade
  will overwrite it — say so before proposing one.
- **Stale render:** the values changed but no upgrade ran. The release
  record is old, not wrong.
- **A different manager owns it:** Argo CD, an operator, or another
  release is reconciling the same object and winning.

To preview what an upgrade *would* change without applying it, render
locally and compare, or use a server-side dry run:

```bash
helm template <release> <chart> -n <ns> -f values.yaml
helm upgrade <release> <chart> -n <ns> -f values.yaml --dry-run=server
```

## Step 4 — Stuck pending releases

A release stuck in a pending state blocks upgrades and rollbacks.
First confirm no Helm operation is genuinely still running (another
terminal, a CI job). If none is, the standard recovery is a rollback
to the last good revision, which Helm allows from some pending
states; if Helm still refuses, the release record itself is wedged.

The release record lives in secrets named
`sh.helm.release.v1.<release>.v<revision>` (type `helm.sh/release.v1`)
in the release namespace. Deleting the pending revision's secret is
the last-resort fix found in many runbooks — it is also editing
Helm's bookkeeping by hand. Propose it only with the exact secret
name, the revision it removes, and a note that the workload itself is
untouched by it. Never propose deleting all revisions: that erases
the rollback history.

## Step 5 — Before recommending a rollback

- Name the exact target: `helm rollback <release> <revision> -n <ns>`,
  chosen from `helm history`, not "the previous version" from memory.
- A rollback re-applies the old manifests. It does not undo database
  migrations, CRD changes, or anything a hook did outside Kubernetes.
  If the failed upgrade ran a migration, say so plainly.
- Rollback runs the chart's hooks for the target revision; a hook that
  failed on the way up can fail again on the way down.
- `--atomic` on future upgrades rolls back automatically on failure
  and implies `--wait`. It prevents the half-applied state, at the
  cost of hiding the failed state you might want to inspect.

## Step 6 — Write it up

```
Release: <name> in <namespace> — chart <chart version>, app <app version>
Status: <deployed / failed / pending-…> since <time>, revision <n>
History: <last good revision and when; what the failed revision changed>

What is actually running: <matches the manifest / drifted: how / never applied>
Cause: <hook failure / immutable field / timeout waiting for readiness / …>
Evidence: <the error line, hook pod, or object that proves it>

Recommended next step: <exact command, or "human decision needed: …">
Risk: <downtime, data, or bookkeeping risk of that step>
```

Lead with whether users are affected right now — a failed upgrade with
the old revision still serving is a different incident from a failed
install with nothing running. End with the single next command a human
should consider, and what it will not undo.
