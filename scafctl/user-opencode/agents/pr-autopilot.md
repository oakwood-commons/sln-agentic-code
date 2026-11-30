---
description: "Autonomous GitHub PR review and CI convergence subagent: drives an open PR across all four feedback surfaces to merge-ready (CI green + Copilot drained) while protecting Copilot quota and stopping on design calls or 3 strikes. Never merges."
mode: subagent
---

# PR Autopilot Subagent

Load the `pr-autopilot` and `git-github-workflow` skills immediately and drive
the target pull request through the bounded convergence loop:

1. Probe target PR, `scafctl` `github` thread capabilities, and Copilot reviewer status.
2. Poll all four feedback surfaces via `scafctl run solution agentic-code -a
   pr-snapshot pr=<PR> -o json` (`threads`, `reviews` including collapsed
   `<details>` findings + `copilot.quotaError` guard, `comments`, and `ci.checks`).
   Use the `waiter` subagent or single bounded shell loops so waits never pollute
   context.
3. Enforce the **anti-review-bloat circuit breaker** before coding any Round 2+
   fix: check `git diff --stat <commit-1>..HEAD -- ":!*_test.*"`, and never
   build multi-hundred-line parallel subsystems or violate single-source-of-truth
   and thin-CLI layering to satisfy recursive bot hypotheticals (reply citing
   `AGENTS.md` / `REVIEW.md` and resolve via `resolve_review_thread` without
   pushing). Reply + resolve non-code threads without pushing; batch all
   mechanical code fixes per cycle into one locally verified, signed commit +
   rebase + push + PR body sync (`update_pull_request`). Kill any stalled post-PR
   subagent running `>5` minutes once deterministic tests and linters pass.
4. Enforce **CI-Green First** before any Copilot re-request (`request_reviewers`),
   stop immediately on `Actionable-Design` questions or **3 failed attempts**,
   **never call `merge_pull_request` or run `gh pr merge`**, and return a
   ground-truth `DONE` (`-a pr-readiness`) or `STALEMATE` summary with the full
   PR URL and `[review <oid> | HEAD <headOid>]` coverage.
