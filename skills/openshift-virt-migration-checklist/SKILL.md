---
name: openshift-virt-migration-checklist
description: Plan or review a VMware to OpenShift Virtualization (KubeVirt) VM migration. Use when the user is migrating virtual machines from VMware/vSphere to OpenShift Virtualization, planning migration waves, or reviewing a migration plan or cutover.
---

# VMware → OpenShift Virtualization migration checklist

A field checklist for moving VMs from VMware to OpenShift Virtualization
with the Migration Toolkit for Virtualization (MTV/Forklift). Work through
it in order; every unchecked item is a question to answer before cutover,
not paperwork.

## 1. Discovery — know what you actually have

- Full VM inventory from vSphere: name, OS, vCPU/RAM, disks and sizes,
  power state. Export it; do not work from memory or screenshots.
- Flag the awkward ones early: VMs with RDM disks, shared disks, USB or
  serial passthrough, snapshots that must be preserved, and anything with
  a hardware dongle or MAC-bound license.
- Guest OS support: confirm each OS is supported as an OpenShift
  Virtualization guest, and note which need virtio drivers injected
  (Windows especially).
- Application map: who owns each VM, what talks to it, and what breaks if
  it is down for an hour. This decides the waves, not the VM list.

## 2. Target cluster readiness

- OpenShift Virtualization operator installed and healthy; cluster sized
  for the incoming load (CPU/memory overcommit policy agreed in writing).
- Storage class chosen and proven: the CSI backend must support the
  migration (RWX where live migration is wanted) and snapshot/clone for
  rollback. Test one real VM end to end before promising dates.
- Network design settled: which VMs keep their IPs (they rarely can),
  which VLANs map to which NetworkAttachmentDefinitions, and how DNS
  changes are handled at cutover.

## 3. Migration plan in MTV

- Provider connections (vSphere and OpenShift) validated.
- Storage and network maps explicit — no "default" mappings left to luck.
- Plan settings per wave: warm vs. cold migration chosen per workload
  (warm for big disks and short cutover windows; cold for simple,
  downtime-tolerant VMs).
- Pre-migration hooks for anything that must quiesce (databases,
  application services) — written and tested, not assumed.

## 4. Waves and cutover

- Pilot wave first: 3–5 friendly, low-risk VMs. Prove the whole path —
  migrate, validate, hand over — before scaling.
- Waves grouped by application, not by subnet or alphabet. Each wave has
  a named owner, a window, and a validation checklist: VM boots, app
  responds, monitoring sees it, backup picks it up.
- Cutover checklist per VM: final sync done, source VM powered state as
  planned, target VM console checked, application smoke test signed off.
- Freeze changes on source VMs once their wave starts.

## 5. Rollback — decided before you need it

- Source VMs are NOT deleted at cutover. Keep them powered off and intact
  for the agreed retention period (two weeks is a sane default).
- Rollback is: power the source VM back on, revert the DNS/network change.
  If rollback is more complicated than that, the plan is not ready.
- Name the point of no return per wave (for example, once users write new
  data to the migrated system) and who can call it.

## 6. Handover

- Day-2 ownership clear: who patches the guests now, how VMs are backed
  up (and a restore actually tested), monitoring and alerting wired to
  the same places as the rest of the platform.
- Runbook updated: start/stop, live migration, snapshot/restore, and the
  "VM won't boot" path (console access via virtctl).
- Migration report per wave: what moved, what was skipped and why, open
  issues with owners.

## How to use this skill

When reviewing an existing plan, go section by section and report each
item as **covered**, **missing**, or **unclear**, quoting the plan's own
words as evidence. When building a plan, produce the checklist with the
known answers filled in and the unknowns listed as questions for the
owners — never invent inventory numbers, dates, or owners.
