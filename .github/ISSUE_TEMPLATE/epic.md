---
name: Epic
about: Umbrella tracking issue for a multi-issue body of work
title: "[epic] "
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

refinement (formerly "Groomer") flags an epic as oversize if it has no
linked child issues 14 days after creation — link children as they're
carved out, don't wait until the epic is "fully planned." List child issues
as `- [ ] #NNN — <text>` under "Child issues" below — intake auto-invokes
the native issue-graph linker (`scripts/link-graph.sh`) once this body
has 3 or more such lines, turning them into real GitHub sub-issues (parent
checkboxes auto-tick).

Use `Related: #N`, not `Closes: #N`, to reference sibling issues — "Closes"
syntax only auto-closes from a PR body; using it here mis-communicates
linkage and intake will flag it.

Portability: do not reference local paths (`~/`, `/home/`, `/tmp/`,
`.fleet/long-tail/`) in this body — link committed, in-repo docs instead.
-->

## Why

<!-- The outcome this epic delivers, and for whom. -->

## Scope (required)

<!-- What's in, what's explicitly out. Link the driving REQ/DEC if one exists. -->

## Acceptance criteria

- [ ]

## Environment

-

## Artifacts

<!-- Design doc, architecture note, roadmap link. -->

## Blast radius / Size

- Blast radius: `blast:local` / `blast:shared`
- Size: `size:l` (an epic is by definition multi-day; if it fits `size:s`/`size:m` it isn't an epic — use the feature template instead)

## Child issues

<!-- Update as children are carved out. refinement (formerly Groomer) flags this epic if still empty after 14 days. intake (formerly Scribe) auto-links native sub-issues once 3+ lines are present. -->

- [ ] #

## Links

-
