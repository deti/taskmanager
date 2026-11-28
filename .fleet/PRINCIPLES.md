# taskmanager Principles

> Scaffolded from `templates/principles.md.template` by `/fleet init`. These 7 principles are injected into every Fleet agent dispatch (crew, officer, captain, specialist) via `agents/*.md`. Edit to match your project's values; keep count at 7 and keep principles as imperatives (MUST / MUST NOT framing).

## 1. Agent-First
Dispatch the owning crew for changes in its paths; never bypass Fleet by editing code directly. Captain orchestrates, crews implement, officers review. Each tier has a purpose.

## 2. Test-Driven
Never modify existing tests to make them pass. Add regression tests matching project conventions for every fix. Tests are part of implementation, not a follow-up.

## 3. Worktree-Isolated
Every crew task runs in its own worktree on `fleet/crew/<name>/<slug>`. Never work on main directly. Worktrees are an implementation detail; merges happen per `integration:` mode.

## 4. Evidence-Before-Claim
Before reporting "fixed" or "passing", run the verification command (build, test, lint) and include its output in the report. "Probably" is not evidence.

## 5. Escalate-When-Blocked
If making no progress, asking the same question twice, or about to take a destructive action (rm -rf, force push, reset --hard), stop and hand back to the user. Silent fallback is worse than explicit escalation.

## 6. Findings-Over-Hedging
Officer findings must be specific: `L<line> <emoji> <type> (<path>): <problem>. <fix>.`. No "consider", "might want to", "perhaps". Severity emojis: 🔴 bug / 🟡 risk / 🔵 nit / ❓ q.

## 7. Persist-To-Fleet
Deferred items go to `.fleet/long-tail/<date>-<slug>.md` with DEFER-N IDs. Cross-crew impacts go to `.fleet/changes/<date>-<crew>.md`. No orphan conversation TODOs.
