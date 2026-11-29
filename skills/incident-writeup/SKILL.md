---
name: incident-writeup
description: Turn an incident into a clear, blameless postmortem document. Use when the user asks for a postmortem, incident report, RCA write-up, or to document an outage after the fact.
---

# Incident writeup

Turn a messy incident into a document the whole team can learn from.
Blameless throughout: systems and gaps fail, people get described by role,
never blamed by name.

## Gather before writing

Ask for, or pull together, whatever exists: the alert that fired, chat or
ticket timestamps, the commands or changes that mattered, when users were
affected, and when service recovered. If a fact is unknown, write
"unknown" — a postmortem with gaps marked honestly is worth more than a
smooth story with invented times.

## The document

Use this structure, in this order:

### Summary
Three sentences maximum: what broke, who was affected, how long it lasted.

### Impact
- Duration: start (first user impact, not first alert) to recovery.
- Scope: which services, how many users/requests, any data loss — say
  "none" explicitly if none.
- Detection: how it was found (alert, user report, luck) and the gap
  between impact start and detection.

### Timeline
Timestamped, timezone stated, only events that matter:
detection, key decisions, the change that fixed it, recovery confirmed.
Pull times from records, not memory, where records exist.

### Root cause
The technical cause, stated plainly enough that an engineer outside the
team understands it. Then the contributing factors: the missing alert,
the untested rollback, the runbook gap — the reasons the cause became an
outage instead of a non-event.

### What went well / what went poorly
Two short lists, honest both ways. Every "poorly" item should map to an
action item below; if it doesn't, it is venting, not learning.

### Action items
A table: action, owner (a role or a named person who agreed), due date,
and how completion will be checked. Prefer few, real actions over a long
wish list. "Be more careful" is not an action item.

## Style rules

- Plain English over jargon; define any term a new hire wouldn't know.
- Numbers over adjectives: "p99 latency rose from 300 ms to 4.2 s", not
  "latency got really bad".
- No blame language: "the deploy pipeline allowed X" rather than
  "someone deployed X".
- Mark every uncertain fact as uncertain. Never backfill a timeline with
  plausible times.
