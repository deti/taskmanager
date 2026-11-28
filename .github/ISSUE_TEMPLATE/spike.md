---
name: Spike
about: Time-boxed investigation that ends in a decision, not code
title: "[spike] "
assignees: []
---

<!--
intake (issue-tracker crew, intake mode — formerly "Scribe") checks this
body against the Definition-of-Ready bar on every `gh issue create` and
posts the result as a comment (`<!-- dor: passed v3 -->` /
`<!-- dor: needs-info v3 -->`) rather than embedding a checklist in the body
itself. Fill in the sections below; intake checks title clarity, why,
acceptance criteria, and evidence.

To skip the intake gate entirely, prefix the title with `[nogate]`.

A spike is TIME-BOXED (<= 4 hours) and MUST end in a deliverable — a
decision doc or a REQ draft, never open-ended code.

Portability: do not reference local paths (`~/`, `/home/`, `/tmp/`,
`.fleet/long-tail/`) in this body — link committed, in-repo docs instead.
-->

## Why

<!-- What decision is blocked until this question is answered. -->

## Question(s) to answer (required)

1.

## Time box (required, <= 4h)

**Time box:** ___ hours (max 4)

## Deliverable (required)

<!-- Must be a decision doc or REQ draft — name it. -->

- [ ] Decision doc: `DEC-___`
- [ ] REQ draft: `REQ-___`

## Environment

-

## Artifacts

<!-- Prior art, related discussion, benchmark data. -->

## Blast radius / Size

- Blast radius: `blast:local` / `blast:shared`
- Size: `size:s` (a spike that needs `size:m`/`size:l` is not a spike — split it)

## Links

-
