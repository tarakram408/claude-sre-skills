---
name: backup-restore-drill
description: Prove that Kubernetes or OpenShift backups can actually be restored, by running a timed restore drill into an isolated namespace or cluster and verifying the data. Use when asked whether backups work, before an upgrade or migration, after setting up Velero/OADP or etcd backups, or when a backup job reports success but nobody has tested a restore.
---

# Backup and restore drill

A backup job that reports success proves only that something was
written somewhere. It does not prove the data can be read back, that
the application starts on it, or that anyone can do it under pressure.
This skill treats "we have backups" as a claim to be tested: restore
into isolation, verify the data, time it, and write down what failed.

## Ground rules

- Never restore over production, and never restore into the original
  namespace "just to check". A drill target is a throwaway namespace
  or a separate cluster, named so nobody mistakes it for the real
  thing (for example `drill-<app>-<date>`).
- Read-only until the restore itself. Inventory, inspection, and
  dry-run commands run freely; the restore, and deleting the drill
  namespace afterwards, are proposed to a human with the exact
  target named, never run unasked.
- Never delete, expire, or overwrite a backup as part of a drill.
  Cleanup means removing what the drill created, nothing else.
- Never print secret values while verifying a restore. Check that a
  secret exists, has the expected keys, and is the expected age —
  not what is inside it.
- A drill that was not timed and not verified is an anecdote. Record
  the restore point used, the start and finish times, and what was
  checked.

## Step 1 — State what is being protected

Before touching a tool, write down the layers and the target for each.
"Backups" usually means several different things, and a drill that
covers one layer says nothing about the others:

- **Cluster state** — etcd and control-plane configuration. On
  OpenShift this is the etcd backup taken from a control-plane node,
  not an application backup tool.
- **Application objects** — deployments, services, routes/ingresses,
  configmaps, secrets, RBAC, and the custom resources operators own.
- **Persistent data** — PVC contents, whether copied file-by-file or
  captured as CSI snapshots.
- **Things outside the cluster** — external databases, object
  storage, DNS, image registries, and the encryption keys or
  credentials needed to read the backup itself.

For each layer, state the recovery point objective (how much data
loss is acceptable, in time) and the recovery time objective (how
long the restore may take). If nobody can state them, that is the
first finding — the drill then measures what the current setup
actually delivers.

## Step 2 — Inventory the backups that exist

Evidence first. For Velero or OADP (OpenShift API for Data
Protection, which uses the same Velero resources):

```bash
velero backup-location get          # is the storage location available?
velero schedule get                 # what runs, how often, retention
velero backup get                   # recent backups and their phase
velero backup describe <backup> --details   # warnings, errors, item counts
oc get backups.velero.io -n openshift-adp   # same, without the CLI
```

Read the results literally:

- **Phase Completed is not enough.** `PartiallyFailed` and a
  Completed backup with warnings both mean some items were skipped.
  Read the warnings; a skipped PVC or secret is the failure that
  matters later.
- **Check the age of the newest good backup** against the schedule.
  A nightly schedule whose last success is four days old is a broken
  backup system that still looks configured.
- **Check where the data lives.** A backup stored only on the same
  storage array, in the same cluster, or in the same failure domain
  as the original does not survive the incidents it exists for.
  CSI snapshots in particular often never leave the array.
- **Check retention against the failure you fear.** Daily backups
  kept for seven days do not help against corruption noticed on
  day ten.
- **Confirm the keys exist outside the backup.** Encrypted backups
  whose key lives only in the cluster being restored are decoration.

For etcd on OpenShift, check that a recent backup exists *off* the
control-plane node it was taken on, and note its age. An etcd backup
sitting on the node that dies is not a backup.

## Step 3 — Pick the restore point and isolate the target

Choose a specific backup by name and timestamp — not "the latest",
which changes under you — and say what data loss that choice implies
against the RPO from Step 1.

Prepare the target so the restored application cannot hurt anything:

- Restore into a new namespace (Velero namespace mapping) or a
  separate cluster. Confirm the target storage class exists there;
  a PVC restore into a cluster without its storage class hangs.
- Assume the restored app will try to reach production: external
  databases, message queues, SMTP, cron schedules, and webhooks.
  Isolate first — network policy, scaled-to-zero workloads, or
  credentials that point nowhere — and only then let it start.
- Routes and ingresses must not claim the production hostname.
  Check what hostname the restored route asks for before exposing it.
- Operators and CRDs the app depends on must exist in the target at
  a compatible version. Restoring custom resources into a cluster
  without their operator restores inert YAML, not an application.

## Step 4 — Restore, timed

Propose the exact command and wait for a human to approve it:

```bash
velero restore create drill-<app>-<date> \
  --from-backup <backup-name> \
  --namespace-mappings <source-ns>:drill-<app>-<date>
velero restore describe drill-<app>-<date> --details
```

Note the wall-clock start when the restore is created and the finish
when verification (Step 5) passes — that interval, not the restore
object's phase change, is the recovery time a real incident would
feel. Watch for the common stalls: PVCs pending on a missing storage
class or snapshot, pods in ImagePullBackOff because the image or
pull secret did not come across, and finalizers waiting on an
operator that is not installed.

## Step 5 — Verify like a skeptic

"Pods are Running" is the weakest possible check. Verify in layers:

1. **Objects:** counts of deployments, services, configmaps, and
   secrets in the drill namespace match the backup's item counts,
   and nothing the backup warned about is silently missing.
2. **Data:** PVCs are Bound and the data is actually there — a known
   file, a table row count, a record created just before the backup
   timestamp. For a database, run its own consistency check or a
   representative query; a restored volume with a corrupt database
   is a successful restore of useless data.
3. **Application:** the app answers a real request in isolation —
   a health endpoint that checks its dependencies, a login page that
   reads from the restored database — not just a listening port.
4. **Identity and access:** service accounts, RBAC, and secrets came
   across and work, without printing their values.
5. **Time:** the restored data is as old as the backup timestamp
   says. If the newest record is older than the RPO allows, the
   drill failed even though every command succeeded.

For virtual machines, add one check: was the disk captured
crash-consistent or application-consistent? A VM restored from a
crash-consistent snapshot may need filesystem repair or may lose
in-flight writes, and the drill is where that should be discovered.

## Step 6 — Clean up and write it up

Propose deleting only the drill namespace and the restore object,
after the report is written. Then record:

```
Drill: <app / layer> on <date>, run by <who>
Restore point: <backup name and timestamp> — data age at restore: <…>
Target: <drill namespace / cluster>
Recovery time measured: <start to verified>, target RTO: <…>
RPO met: <yes/no — evidence: newest record or file seen>

Verified: <objects / data / application / access, and how>
Failed or missing: <each gap, with the warning or error that showed it>
Not covered: <layers this drill says nothing about>

Fixes needed: <each with an owner>
Next drill due: <date, and what it should cover that this one did not>
```

Lead with the verdict a manager needs: if this had been a real loss,
would we be back, how much data would we have lost, and how long
would it have taken? A drill that finds a broken backup is a
success — it found it on a quiet day instead of during an incident.
Schedule the next drill before closing this one; backups rot quietly
as storage classes, operators, and credentials change around them.
