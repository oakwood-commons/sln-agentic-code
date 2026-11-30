---
name: git-github-workflow
description: "Use when creating branches or worktrees, writing signed Conventional Commits, opening squash-merge PRs, syncing PR bodies, inspecting all four GitHub PR feedback surfaces via scafctl git/github workflows, and running bounded GitHub Copilot review loops with cost guards and circuit breakers."
---

# Git, GitHub PR & Copilot Review Loop Workflow

Authenticate once with `scafctl auth login github --scope repo --scope read:org`
(verify anytime with `scafctl auth status` or the `auth_status` MCP tool). Use
`scafctl` MCP `run_provider` (`provider: "github"` and `provider: "git"`) and
`scafctl run solution agentic-code -a pr-snapshot pr=<N>` as the primary typed
execution path so PR and review operations never depend on fragile shell quoting
or raw GraphQL scripts. *(Optional fallback: if `scafctl` MCP or catalog actions
are unavailable in a custom environment, `gh pr` commands may be used instead;
install `gh` via `install_gh=true` if needed.)*

## 1. Issues, Branching & Signed Commits

- **Issue tracking**: Pair with `create-issue` and the matching tracker skill
  (`github-issues` for GitHub Issues via `scafctl` `github` provider,
  `jira-issues` for Jira tickets via MCP, or `local-issues` for
  `temp/issues/<NNN>-<slug>.md`).
- **Repository remote & branch metadata**: Inspect origin `org`/`repo`, current
  branch, and 3-way diff stats without shell parsing via `run_provider`
  (`provider: "git"`, `inputs: { operation: "remote" | "branch" | "diff", path: "." }`).
- **Branch naming**: `<type>/<issue-id>-<slug>` (for example,
  `feat/42-repo-readiness`, `feat/PROJ-123-expiring-links`, or
  `feat/001-expiring-links`) or `<type>/<slug>` when no issue exists.
- **Isolated worktrees**: For parallel or disturbance-free work, create a
  sibling worktree (`git worktree add ../<repo>-worktrees/<slug> -b <branch>`)
  and start your coding session rooted inside that worktree so LSP and git state
  stay isolated. When working from a git-ignored local issue
  (`temp/issues/<NNN>-<slug>.md`), copy that file into
  `<worktree-path>/temp/issues/` after creating the worktree.
- **Conventional commits + signing**: Format subjects as
  `<type>(<optional-scope>): <summary>` and sign commits with DCO sign-off when
  supported (`git commit -s -S`). Never run `git commit --amend` on published
  commits.

## 2. Opening & Synchronizing Squash-Merge Pull Requests

Repositories configured with `squash_merge_commit_title=PR_TITLE` and
`squash_merge_commit_message=PR_BODY` build the permanent `main` commit from the
pull request title and body (discarding branch fixup commit messages):

1. Open ready-for-review pull requests (`draft: false` unless explicitly
   requested) via `scafctl` MCP `run_provider`:
   - `provider: "github"`
   - `inputs: { operation: "create_pull_request", owner: "<owner>", repo: "<repo>", title: "<type>(<scope>): <summary>", body: "<markdown>", head: "<branch>", base: "main", draft: false }`
2. Keep the PR title a valid Conventional Commit subject.
3. Whenever a new commit changes behavior, flags, or files on the branch, update
   the PR title and body in the same step via `run_provider`
   (`provider: "github"`, `inputs: { operation: "update_pull_request", owner: "<owner>", repo: "<repo>", number: <N>, title: "...", body: "..." }`)
   based on `git log <base>..HEAD` and `run_provider` (`provider: "git"`,
   `inputs: { operation: "diff", path: ".", base: "origin/<base>", head: "HEAD" }`).

## 3. Reading All Four GitHub PR Feedback Surfaces

Fetch all four PR feedback surfaces in one structured JSON snapshot (auto-detects
`owner` and `repo` from the local `origin` remote in `__cwd`, or accepts explicit
`owner=<org> repo=<name>` overrides):

~~~bash
scafctl run solution agentic-code -a pr-snapshot pr=<N> -o json
# Evaluate snapshot + read-only 3-way local git merge-check against origin/<baseRefName>:
scafctl run solution agentic-code -a pr-readiness pr=<N> -o json
~~~

You can also query individual surfaces directly through `scafctl` MCP
`run_provider` (`provider: "github"`):

1. **Inline review threads (`operation: "list_review_threads"`, `number: <N>`):**
   paginated GraphQL threads returning `id` (`PRRT_...`), `isResolved`,
   `isOutdated`, `path`, `line`, and `comments`.
2. **Review bodies (`operation: "list_pr_reviews"`, `number: <N>`):**
   Copilot often places summary remarks or collapsed `<details>` findings in the
   top-level review body with zero inline threads.
3. **General PR comments (`operation: "list_pr_comments"`, `number: <N>`):**
   bot reports, coverage gates, and maintainer notes.
4. **CI check runs & timeline (`operation: "list_check_runs"` with `ref: "<headRefOid>"`, plus `operation: "list_issue_timeline"` with `number: <N>`):**
   required build, test, and security statuses on `HEAD`, plus Copilot
   `review_requested` and `copilot_work_started` events.

## 4. Reply & Resolve Are a Pair

When addressing or politely declining an inline review thread, reply inside that
thread AND resolve it in the same pass via `scafctl` MCP `run_provider`
(`provider: "github"`), except when promising a code fix that has not been
pushed yet:

1. `inputs: { operation: "reply_to_review_thread", thread_id: "PRRT_...", body: "<evidence or commit SHA>" }`
2. `inputs: { operation: "resolve_review_thread", thread_id: "PRRT_..." }`

Re-run `-a pr-snapshot pr=<N>` (or `list_review_threads` with
`unresolved_only: true`) to confirm `unresolvedCount == 0`. Resolving a nit or
decline thread does **not** push a commit or spend another review round.

## 5. GitHub Copilot Review Cost Guardrails & Circuit Breakers

Repeatedly triggering AI PR reviews on every push burns GitHub Copilot premium
request quota fast and creates noisy review churn. Enforce these guardrails:

1. **Repo ruleset (`review_on_push: false`):** Configure Copilot to review
   ready-for-review PRs once on open (`review_draft_pull_requests: false`),
   never automatically on every push.
2. **Local `/finish-issue` Before PR Open (0 PR quota):** Catch bugs, missing
   tests, and `gosec` issues locally before Round 1 ever runs.
3. **CI-Green First:** **NEVER** request a Copilot re-review immediately after
   `git push`. Wait until 100% of GitHub CI checks on `HEAD` finish green so
   broken builds spend zero Copilot credits.
4. **Smart Post-Round-1 Re-Review Gate:**
   - **Pure rebase or docs-only delta after `No issues found`:** Do **not**
     re-request Copilot (0 Copilot review credits).
   - **Code fix addressing prior Copilot findings:** Batch all mechanical fixes
     into **one** locally reviewed commit + PR body sync, wait for green CI, and
     then request a Copilot re-review via `run_provider`
     (`provider: "github"`, `inputs: { operation: "request_reviewers", owner: "<owner>", repo: "<repo>", number: <N>, reviewers: ["@copilot"] }`)
     so Copilot verifies `<last_reviewed_sha>..HEAD` per `REVIEW.md` and clears
     `Changes recommended`.
5. **Quota-Error Guard:** If `copilot.quotaError == true` (review body contains
   `"unable to review"` or `"insufficient remaining quota"`), treat it as an
   unreviewed blocker and notify the human rather than treating it as `No issues
   found`.
6. **Three-Round Circuit Breaker & Human Stops:**
   - **Design questions (`Actionable-Design`):** Stop immediately and ask the
     human whenever a comment raises an API, scope, or architecture choice.
   - **Max 3 fix rounds (`STALEMATE`):** If a PR still has unresolved findings
     or failing checks after 3 fix rounds, **STOP** looping and surface it to
     the human (or run `/review-buster` for a root-cause reset).
   - **Never auto-merge:** Never call `merge_pull_request` or run `gh pr merge`
     without explicit human instruction.
