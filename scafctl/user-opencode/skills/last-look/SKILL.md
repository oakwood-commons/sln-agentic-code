---
name: last-look
description: "Friendly human merge-decision walkthrough for ready PRs: verifies live CI, review coverage, commit history, and 3-way base-branch mergeability under the hood, then presents strictly one PR per turn as a ~15-second plain-English card before waiting for the human's call."
---

# Last Look: One-at-a-Time Human Merge Walkthrough

Walk the human owner through ready pull requests **one at a time** like a
trusted teammate leaning over their desk, so they can understand what they are
shipping and make a confident merge, trim, or hold call in ~15 seconds without
scrolling dozens of test files. Complements `pr-review` (line-level defect
hunting) by serving the final human ownership decision after `pr-autopilot` or
local review converges.

## Rules of Engagement

- **One PR per turn.** Even when 5 PRs are ready, present a 1-line queue header
  (`### 1 of 5: ...`), brief **only the current PR**, and stop for the human's
  response (`merged`, `next`, `trim <X>`, `retrigger`, `skip`, `hold`).
- **Deskside plain English (~15-second read).** Override terse or compressed
  shorthand for the card. Explain what was broken or missing before and what
  works now from a user's, operator's, or caller's perspective in simple,
  everyday words. Keep commit SHAs, internal struct/function/symbol names,
  protocol/RFC numbers, HTTP status codes, and individual CI job names out of
  the card unless one of them is broken and needs human action.
- **Never merge.** `gh pr merge` is forbidden; the human clicks Merge in the
  GitHub UI.

## Step 1: Verify Live Ground Truth Silently

Run all engineering checks under the hood before writing the card; only surface
specific plumbing in the card when a check fails or needs human eyes:

1. **PR & review state**: Fetch live CI checks, unresolved GraphQL thread count,
   review coverage on `headRefOid` (including collapsed `<details>` review
   bodies), `PR_TITLE` / `PR_BODY`, `baseRefName`, and `headRefName` (`gh pr
   view`, `gh pr checks`, and `gh api graphql`), then fetch both refs (`git
   fetch origin <base> <headRefName>`) and set `<pr_head>` to
   `origin/<headRefName>` (or `<headRefOid>` for fork PRs via `git fetch origin
   pull/<num>/head`) so commands work whether run inside a feature branch or
   from a `main` Coordinator checkout. Confirm `PR_TITLE` and `PR_BODY` still
   match `HEAD` for squash-merge repositories.
2. **Code vs. test size & review history**: Run `git log --stat --oneline
   origin/<base>..<pr_head>` and `git diff --numstat origin/<base>...<pr_head>`.
   Separate real **production LOC** from **test/doc LOC**, and compare Commit 1
   to `HEAD` to see whether review rounds fixed real bugs, added removable
   over-engineered clutter, or declined any reviewer threads.
3. **Fresh base-branch conflict check**: Run a read-only 3-way merge check
   (`git merge-tree --write-tree <pr_head> origin/<base>`) to catch physical
   conflicts and semantic collisions with recent `<base>` commits before the
   human clicks Merge. Note any file overlap with sibling open PRs in the queue.

Completion criterion: every status, size, and conflict claim in the card is
backed by live command output on current `HEAD`.

## Step 2: Present the Single-PR Card

Render one short, friendly card (include `Heads-up` only when there is a real
caveat, deferred piece, or breaking change to call out):

~~~markdown
### <k> of <N>: [<owner>/<repo>#<num>](<url>) | <short, plain-English title>

- **Problem & fix**:
  1 to 3 everyday sentences on what problem users hit before and what works now.
- **Size & compatibility**:
  Rough real-code vs. test/doc line count, and whether existing commands,
  configs, or callers keep working the same way (call out any `!` breaking
  change, new flag, or public surface plainly, and flag missing `!` on breaking
  titles).
- **How it came together**:
  1 to 2 plain sentences on the journey: clean first pass, real edge cases
  caught in review, any declined reviewer suggestions, or any over-engineered
  clutter worth trimming.
- **Heads-up**: *(Omit when empty)*
  Any deferred follow-up PR, known limitation, or behavior shift worth knowing
  before clicking Merge.
- **Files to skim**:
  - [file.go](file:///abs/path/to/file.go) (5 to 8 words on what lives here; 1 to 2 core files max)

**Readiness**: **Merge as-is** (or **Trim <X> first** / **Hold**): one short plain phrase confirming CI, review on current code, squash-commit description match, and conflict-free merge (only spell out details if something is red or stuck).

Ready to merge `#<num>`, trim anything, or skip to next?
~~~

Stop calling tools and end the turn.

## Step 3: Between Merges (`"merged"` / `"next"`)

When the human reports `"merged"`:

1. Confirm `state == MERGED` on GitHub (`gh pr view <num> --json state`).
2. If a local or Herdr linked worktree exists for the merged branch, verify it
   has no uncommitted changes, close/remove it cleanly, and fast-forward the
   local `<base>` checkout (`git fetch origin <base> && git merge --ff-only
   origin/<base>`).
3. Re-run Step 1 (especially `git merge-tree --write-tree <next_pr_head>
   origin/<base>`) on the **next** PR against the newly updated `<base>`, then
   present the next card.
