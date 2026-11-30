---
title: "5. Open a Clean PR & Bound Copilot"
weight: 50
duration: "~4 MIN READ + TRY"
goal: "Pair your local harness with GitHub Copilot Code Review while protecting your review quota and preventing endless loops."
---

# Step 5: Open a Clean PR & Bound GitHub Copilot

## What Usually Goes Wrong

Using an independent external AI reviewer like **GitHub Copilot Code Review** on
pull requests is a great second pair of eyes until three defaults bite you:

1. **Noisy style nitpicks:** Without repo instructions, Copilot leaves subjective
   `"Consider renaming..."` comments and re-audits untouched files on every push.
2. **Surprise quota burn:** Each Copilot PR review uses premium request quota on
   your GitHub plan. If a repo enables automatic review on every `git push` and
   an agent pushes 6 WIP commits while fixing CI, **one PR burns 6 paid
   reviews**, mostly on broken code.
3. **Piecemeal review loops:** Fixing one comment triggers another round that
   spots one more comment in the same file, spinning for 5+ rounds.

## What to Do Instead

Even after Step 4's local review passes clean, **GitHub Copilot Code Review
almost always spots new edge cases worth knowing about** because it runs a
separate review pipeline in a true **cold-room context** (seeing only your final
PR diff and `REVIEW.md` on GitHub, with zero shared blind spots from your local
session or authoring model family; see
[The 5-Role Model Roster](/docs/reference/customize-and-credits.md#model-roster)).

Local `finish-issue` clears the noisy first ~80% of bugs and missing docs before
spending any CI runs or PR review quota, so Copilot can spend 100% of its Round
1 attention on the subtle remaining 20%, paired with **repo review files**,
**credit-saving triggers**, and **hard circuit breakers**:

<div class="bp-flow" role="region" aria-label="Bounded GitHub PR and Copilot review workflow">
  <div class="bp-flow-row cols-3">
    <div class="bp-flow-node">
      <span class="bp-flow-step">01 // LOCAL GATE</span>
      <span class="bp-flow-title"><code>finish-issue</code> Passes</span>
      <span class="bp-flow-desc">Clears ~80% of bugs &amp; missing docs locally (0 PR review quota used).</span>
    </div>
    <div class="bp-flow-arrow-h" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></div>
    <div class="bp-flow-node">
      <span class="bp-flow-step">02 // OPEN PR</span>
      <span class="bp-flow-title"><code>/pr-create</code></span>
      <span class="bp-flow-desc">Opens ready-for-review PR and triggers Round 1 Copilot review once.</span>
    </div>
    <div class="bp-flow-arrow-h" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></div>
    <div class="bp-flow-node">
      <span class="bp-flow-step">03 // CI FIRST</span>
      <span class="bp-flow-title">Wait for 100% Green CI</span>
      <span class="bp-flow-desc">Never re-request Copilot on broken builds.</span>
    </div>
  </div>
  <div class="bp-flow-arrow-v" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg></div>
  <div class="bp-flow-node is-center">
    <span class="bp-flow-step">04 // INSPECT ALL 4 PR SURFACES</span>
    <span class="bp-flow-title"><code>/pr-review</code> or <code>/pr-autopilot</code></span>
    <span class="bp-flow-desc">Reads paginated GraphQL <code>reviewThreads</code>, collapsed <code>&lt;details&gt;</code> review bodies, general PR comments, and CI checks.</span>
  </div>
  <div class="bp-flow-arrow-v" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg><span class="bp-flow-cond">Branch on review state &amp; bloat check</span><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg></div>
  <div class="bp-flow-row cols-2">
    <div class="bp-flow-node is-amber">
      <span class="bp-flow-step">CIRCUIT BREAKER // BLOAT, 3+ ROUNDS, OR DESIGN CALL</span>
      <span class="bp-flow-title">Decline Bloat or Ask Human</span>
      <span class="bp-flow-desc">Reject speculative bloat via GraphQL reply, pause on API trade-offs, or run <code>/review-buster</code> after 3 rounds.</span>
    </div>
    <div class="bp-flow-node is-mint">
      <span class="bp-flow-step">MERGE READY // CLEAN + CI GREEN</span>
      <span class="bp-flow-title"><code>/last-look</code> &amp; Human Clicks Merge</span>
      <span class="bp-flow-desc">~15-second plain-English brief (1 PR per turn) + 1 to 2 core files to skim before clicking Merge.</span>
    </div>
  </div>
</div>

---

## How the Pieces Work Together

### 1. Give Copilot a Repo Rulebook (`REVIEW.md`)

Check two files at the root of this repository:
- **[`.github/copilot-instructions.md`](https://github.com/oakwood-commons/sln-agentic-code/blob/main/.github/copilot-instructions.md):**
  GitHub Copilot reads this file automatically and follows its pointer straight
  to `REVIEW.md`.
- **[`REVIEW.md`](https://github.com/oakwood-commons/sln-agentic-code/blob/main/REVIEW.md):**
  Tells Copilot to skip style nits already handled by `gofmt`/`golangci-lint`,
  check callers outside the diff, report an entire class of bug at once, and
  **on re-reviews, inspect only what changed since its last review
  (`<last_reviewed_commit>..HEAD`)**.

### 2. Protect Your GitHub Copilot Quota (`CI-Green First`)

> [!WARNING]
> **Turn off `review_on_push`!** In GitHub Repository Settings -> Rules ->
> Rulesets (or automatically via the `scafctl` `configure-github` action), set
> **`review_on_push: false`** and **`review_draft_pull_requests: false`**.

With those two settings in place, follow three credit-gating rules:
1. **One automatic Round 1 on PR open:** Opening a ready-for-review PR triggers
   Copilot's `Balanced` review once automatically (never double-request manually
   on `gh pr create`). Because you ran `/finish-issue` locally in Step 4, Round 1
   often comes back `No issues found` on the first pass.
2. **CI-Green First (never re-request on `git push`):** Whenever you push a fix
   commit, **wait until 100% of GitHub Actions CI checks finish green on `HEAD`
   first** (and run a fast local `code-reviewer` check on the fix before pushing).
   Broken builds spend `0` Copilot credits.
3. **Skip re-reviews on `0`-code deltas after `No issues found`:** Once Copilot's
   latest review reports `No issues found`, do **not** re-request Copilot after a
   pure `main` rebase, lockfile sync, or docs/PR-body edit (`0` production code
   LOC). Request a re-review only after green CI on code commits that fix prior
   open findings, so Copilot verifies `<last_reviewed_commit>..HEAD` and clears
   GitHub's `Changes recommended` banner.

### 3. Read Collapsed `<details>` Review Bodies Alongside Inline Threads

Checking only GitHub's inline comment count misses real bugs. External AI
reviewers split feedback across **four distinct PR surfaces**:
1. **Inline GraphQL `reviewThreads`:** cursor-paginated line comments with
   `isResolved` state (REST review endpoints truncate past page 1 unless
   paginated).
2. **Top-level `reviews[].body` Markdown (including `<details>` blocks):** GitHub
   Copilot routinely tucks real `file:line` findings inside collapsed `<details>`
   dropdowns (*"Suppressed comments"*, *"Previously missed"*, or *"Comments
   outside diff"*) that carry **no inline thread ID**.
3. **General PR issue comments:** security scanner summaries, license bots, and
   maintainer notes.
4. **CI check runs on `headRefOid`:** proving every required gate passed on the
   exact commit under review (`[review <oid> | HEAD <oid>]`).

Both `/pr-review` and `/pr-autopilot` inspect all four surfaces on every pass so
hidden `<details>` items are never overlooked.

### 4. Enforce the Anti-Review-Bloat Circuit Breaker & `/last-look`

> [!CAUTION]
> **Never let an AI loop on a pull request unattended without an exit condition,
> and never let bot hypotheticals bloat clean production code.**

Left unchecked in Round 2+, an agent eager to please an AI reviewer will happily
write 300 lines of defensive wrappers, custom CLI parsers, or duplicate helpers
just to silence a speculative `"What if..."` nitpick. The `/pr-create`,
`/pr-review`, `/pr-autopilot`, `/review-buster`, and `/last-look` commands
enforce five non-negotiable stops:

| Safeguard | Rule |
|---|---|
| **Anti-Review-Bloat Circuit Breaker** | Before coding any Round 2+ review fix, inspect production LOC growth since Commit 1 (`git diff --stat <commit-1>..HEAD -- ':!*_test.*'`). Never build multi-hundred-line custom parsers in thin CLI/handler files or duplicate an existing domain package (`AGENTS.md` single source of truth) to satisfy recursive bot hypotheticals: autonomous `/pr-autopilot` replies in-thread citing `AGENTS.md` / `REVIEW.md` and resolves via GraphQL without pushing, while interactive `/pr-review` drafts that decline justification and waits for your approval before posting or resolving. |
| **Design trade-offs** | If a review comment questions an API shape, flag name, or behavior choice with two reasonable answers, **stop immediately and ask the human**. |
| **3-round circuit breaker** | Cap PR fix loops at **3 rounds maximum**. If Round 3 still raises new comments, stop or run `/review-buster`, which reads the *entire* review history with a different model family, diagnoses the shared root cause, and waits for your approval on one comprehensive plan. |
| **Quota-error check** | Never treat a Copilot comment saying `"unable to review"` or `"insufficient remaining quota"` as a clean pass. |
| **~15-second `/last-look` (1 PR per turn, human clicks Merge)** | `gh pr merge` is set to `"deny"` in `opencode.jsonc`. Once a PR is green and drained, ask *"walk me through this PR to merge"* (or run `/last-look`): the AI checks live CI, prod vs. test LOC, Commit 1 vs. `HEAD` review bloat, and a read-only `git merge-tree --write-tree` conflict check under the hood, then presents **strictly one PR per turn** as a ~15-second plain-English deskside brief (problem & fix, size & compatibility, 1 to 2 core files to skim, and a standalone `**Readiness**:` recommendation: **Merge as-is**, **Trim `<X>` first**, or **Hold**) before you click **Merge**. |

---

## Try the Commands on Your Own Fork

When working in your own repository or fork:

~~~text
# 1. Create a <type>/<issue#>-<slug> branch, open a PR, or keep the PR body synced
/pr-create feat: add optional link expiration and click stats to shorty

# 2a. One-shot interactive review: inspect all 4 PR feedback surfaces (including <details>) and choose what to do
/pr-review

# 2b. Hands-off convergence loop: wait for green CI before re-review, guard against review bloat,
#     batch mechanical fixes, resolve nits, and stop when merge-ready, on a design call, or after 3 strikes
/pr-autopilot

# 3. If an external reviewer ever nitpicks one line per round, diagnose the root cause
/review-buster

# 4. ~15-second plain-English merge walkthrough (strictly 1 PR per turn: problem & fix, prod/test size,
#    bloat check, 1 to 2 core files to skim, live git merge-tree check, and standalone Readiness verdict)
/last-look
~~~

*(Need to pause mid-task and pick up tomorrow in a fresh window? Run `/handoff`
to write a secret-redacted summary note into `./temp/` or `/tmp/opencode/`.)*
