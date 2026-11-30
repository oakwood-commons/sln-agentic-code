---
name: risk-scaled-effort
description: "Use when starting work to match investigation, model tier, testing, and review depth to actual task risk."
---

# Risk-Scaled Effort

Match effort to risk rather than turning trivial edits into heavyweight quests
or rushing high-risk changes.

## Classify First

- **Low risk** (typos, small doc clarifications, isolated renames): make the
  minimal accurate edit, run the targeted check, and finish.
- **Medium risk** (standard features, bug fixes, CI updates): inspect callers,
  agree on seams when non-obvious, write table-driven tests, and run `/finish-issue`.
- **High risk** (auth, secrets/redaction, concurrency, destructive state, public
  repo/ruleset mutations): gather concrete evidence first, use a stronger
  reasoning model for `/plan` and review, verify `--dry-run` / rollback paths,
  and get explicit user confirmation before state-changing actions.

## Avoid Waste & Review-Gate Bloat

- **Invoke `finish-issue` once, do not loop it**: scale the *depth* of the
  single parallel review pass to task risk, not the *number* of passes (looping
  creates new review surface every round), and run the gate rather than merely
  naming it in a summary.
- **Do not re-derive verified facts**: avoid re-reading unchanged files
  repeatedly in the same session, and pass already-verified empirical findings
  to reviewer/auditor subagents so they build on that work instead of repeating
  it.
- **Stop review-round bloat**: before Round 2+ fixes, inspect `git diff --stat
  <commit-1>..HEAD -- ":!*_test.*"`; never let a minor nit or recursive bot
  hypothetical trigger an unrequested cross-cutting refactor or duplicate a
  domain package inside thin CLI/handler code.
- Escalate to a stronger model after 2 failed attempts on the same check rather
  than spinning in retry loops.
