---
name: Bug report
about: Something is broken
title: "[bug] "
assignees: []
---

<!--
intake (issue-tracker crew, intake mode — formerly "Scribe") checks this
body against the Definition-of-Ready bar on every `gh issue create` and
posts the result as a comment (`<!-- dor: passed v3 -->` /
`<!-- dor: needs-info v3 -->`) rather than embedding a checklist in the body
itself — keeps the body itself clean and machine-readable state out of
prose. Fill in the sections below; intake checks title clarity, why,
acceptance criteria, and evidence.

To skip the intake gate entirely, prefix the title with `[nogate]`.

Portability: do not reference local paths (`~/`, `/home/`, `/tmp/`,
`.fleet/long-tail/`) in this body — link committed, in-repo docs instead.
-->

## Why

<!-- Who hits this, how often, and what it costs them. -->

## Repro (required)

1.
2.
3.

**Expected:**

**Actual:**

## Acceptance criteria

- [ ]

## Environment

-

## Artifacts

<!-- Paste a screenshot, log excerpt, or stack trace. -->

## Blast radius / Size

- Blast radius: `blast:local` / `blast:shared`
- Size: `size:s` / `size:m` / `size:l`

## Links

-
