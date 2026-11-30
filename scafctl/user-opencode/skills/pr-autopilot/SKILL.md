---
name: pr-autopilot
description: "Autonomous GitHub PR review and CI convergence loop: polls all four PR feedback surfaces via scafctl pr-snapshot and github/git providers, batches mechanical fixes into one push + PR body sync, resolves nits without pushing, protects Copilot quota, and stops when merge-ready, blocked, or at 3 strikes. Never merges."
---

# PR Autopilot: Autonomous PR & Copilot Convergence Loop

Drive an open GitHub pull request to a clean, merge-ready state without wasting
GitHub Copilot review quota or spinning in endless fix loops. Composes with
`git-github-workflow` and `waiter`. Authenticate once with `scafctl auth login
github --scope repo --scope read:org` *(optional fallback: `gh pr` commands if
`scafctl` catalog/MCP tools are unavailable)*.

**Hard rule: NEVER call `merge_pull_request`, run `gh pr merge`, or dismiss
reviews.** Your only terminal outcomes are **Merge-Ready (`DONE`)**, **Pause for
Human Decision**, or **Stalemate (3-strike / safety cap)**.

## Phase 0: Target & Reviewer Probe

1. Resolve `<owner>/<repo>` (`run_provider` with `provider: "git"`,
   `inputs: { operation: "remote", path: "." }`) and `<PR>` (`run_provider` with
   `provider: "github"`, `inputs: { operation: "list_pull_requests", owner: "<owner>", repo: "<repo>", state: "open", head: "<branch>" }`
   when not supplied), then fetch the initial snapshot:
   ~~~bash
   scafctl run solution agentic-code -a pr-snapshot pr=<PR> -o json
   ~~~
2. Verify `scafctl` `github` thread reply/resolution (`reply_to_review_thread`
   and `resolve_review_thread`) is authenticated and available before starting.
3. Check `copilot.identified` and `isDraft` in the snapshot (or inspect recent
   repo PRs via `list_pull_requests` + `list_pr_reviews`). If the PR is a draft
   with no bot review, converge on CI and human threads only and report draft
   status at exit (never mark a draft PR ready unilaterally). If Copilot is
   active on the repo but unrequested on a ready PR, request once via
   `run_provider` (`provider: "github"`, `inputs: { operation: "request_reviewers", owner: "<owner>", repo: "<repo>", number: <PR>, reviewers: ["@copilot"] }`).
4. Default bounds: `base_interval = 60s`, `max_iterations = 60`, `max_runtime =
   2h` (or caller-supplied bounds such as `30` / `45m` inside a Herdr worker).

## Phase 1: Read All Four PR Surfaces (Every Cycle)

1. Check GitHub rate limits via `run_provider` (`provider: "github"`,
   `inputs: { operation: "api_call", endpoint: "/rate_limit" }`); back off
   cleanly if `< 15%` remaining.
2. Run `scafctl run solution agentic-code -a pr-snapshot pr=<PR> -o json` (which
   queries paginated `get_pull_request`, `list_check_runs`,
   `list_review_threads`, `list_pr_reviews`, `list_pr_comments`, and
   `list_issue_timeline` in parallel) and inspect all four surfaces:
   - **Inline review threads (`threads.items`):** `id` (`PRRT_...`),
     `isResolved`, `isOutdated`, `path`, `line`, and `comments`.
   - **Review bodies (`reviews` & `copilot.*`):** parse collapsed `<details>`
     findings (`Suppressed comments`, `Previously missed`, `needs a closer
     look`, `copilot.openBodyIssuesCount`) and `file:line` items in the latest
     valid `copilot-pull-request-reviewer` review. **Quota-error guard:** NEVER
     treat `copilot.quotaError == true` (`"unable to review"` or `"insufficient
     remaining quota"`) as a clean review; latch `rerequest_blocked = true` and
     surface it if Round 1 never ran.
   - **General PR comments (`comments`):** CI bots, policy checks, and
     maintainer notes.
   - **CI check runs (`ci.checks`):** track unchanged `pending` checks across
     cycles to detect stuck non-moving gates.

## Phase 2: Classify Every Item Before Acting

| Category | Meaning | Action |
|---|---|---|
| **Nit / Question / Already addressed / Disagree / Outdated** | Non-blocking wording, answered question, or stale note | **Auto:** `reply_to_review_thread` + `resolve_review_thread` via `scafctl` `github` provider (**no push**) |
| **Actionable-Mechanical** | Bounded bug, missing nil/error check, missing test, security scanner fix | **Auto:** fix locally, batch into **one** verified commit + push + PR body sync |
| **Actionable-Design / Ambiguous** | Public API shape, breaking change, repo/policy setting, or 2+ valid designs | **STOP & Ask Human** (after handling routine nits/mechanicals in this fetch) |

**Anti-review-bloat circuit breaker (Round 2+):** Before coding any Round 2+
review fix, run `git diff --stat <commit-1>..HEAD -- ":!*_test.*"` to inspect
cumulative production LOC added since the initial implementation commit. Never
build multi-hundred-line parallel subsystems (custom parsers, canonicalizers, or
duplicate validation helpers) or violate single-source-of-truth and thin-CLI
layering (`pkg/cmd/*` and HTTP/MCP handlers stay thin wiring) to satisfy
recursive bot hypotheticals; reply citing `AGENTS.md` / `REVIEW.md` and resolve
the thread via `resolve_review_thread` without pushing.

**3-strike & stalled-subagent circuit breaker:** Stop and escalate to the human
(or suggest `/review-buster`) if the same finding/check fails after **3** fix
attempts or a fix introduces more errors than it resolves. If a post-PR review
or helper subagent stalls for **>5 minutes** after deterministic tests and
linters already passed, terminate it rather than hanging the convergence loop.
Security scanner findings are always actionable (never dismissed as nits).

## Phase 3: Batch Push & Copilot Credit Gate (`review_on_push: false`)

1. Apply all `Actionable-Mechanical` fixes in the cycle first, run the repo's
   build/race-test/lint/`gosec` checks + local `code-reviewer` check on the
   fix, sign-commit **once** (`git commit -s -S`), `git fetch && git rebase`
   onto default branch, push **once**, sync the PR title/body via
   `update_pull_request` (`git-github-workflow`), and call
   `reply_to_review_thread` + `resolve_review_thread` on fixed threads.
2. **Never request Copilot immediately on `git push`:**
   - Wait (via the `waiter` subagent or one bounded shell poll without
     per-minute context spam) until **100% of required CI checks on `HEAD`
     finish green** (`ci.allPassing == true`) so broken builds spend zero
     Copilot credits.
   - **Pure rebase / lockfile / docs-only delta after `No issues found`:** Do
     **not** re-request Copilot; record `minor_delta_verified_head = HEAD`.
   - **Code fix addressing prior findings:** Once CI is 100% green, request one
     Copilot re-review via `run_provider` (`provider: "github"`,
     `inputs: { operation: "request_reviewers", owner: "<owner>", repo: "<repo>", number: <PR>, reviewers: ["@copilot"] }`)
     so Copilot verifies `<last_reviewed_oid>..HEAD` per `REVIEW.md` and clears
     `Changes recommended`.

## Phase 4: Drain Check & Terminal Report

Before declaring **Merge-Ready (`DONE`)**, run `scafctl run solution
agentic-code -a pr-readiness pr=<PR> -o json` and confirm:
- Required CI checks on `HEAD` are finished and green (`ci.allPassing == true`).
- `threads.unresolvedCount == 0` and `copilot.openBodyIssuesCount == 0`.
- `copilot.inFlight == false` (no in-flight `review_requested` or
  `copilot_work_started` after the latest `reviewed` event), `mergeClean ==
  true`, and `copilot.cleanOnHead == true` (or covers the prior round + locally
  verified rebase/minor delta).

Emit a concise terminal summary with the full PR URL, per-finding dispositions
(`<id> -> fixed <sha> | declined | answered`), CI status, and verbatim
`copilot.coverageStatement` (`[review <oid> | HEAD <headOid>]`), and let the
human review and click Merge.
