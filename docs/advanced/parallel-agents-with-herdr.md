---
title: "Parallel Issues with Herdr"
weight: 10
---

# Scaling Up: Parallel Issues with Herdr, DAG Plans & Autonomous Copilot

Once Steps 1 through 5 click (scoping in words, proving behavior with
deterministic CI, and reading code once at PR time), watching **one** terminal
work through **one** issue at a time quickly becomes the bottleneck.

Running 4 to 6 issues in parallel without chaos comes down to a simple layout:
**you open one main Herdr window at the root of your repository**, and a
Coordinator session inside that window fans out read-only `research` subagents
to map exact `file:line` boundaries, then spins up **isolated worker worktrees
grouped together right underneath your repo in the left sidebar**, each covering
a non-overlapping slice that lands with `0` merge conflicts.

Five bundled pieces in `agentic-code` (`herdr`, `work-herd`, `pr-autopilot`,
`waiter`, and `last-look`) power that loop alongside `github-issues`,
`jira-issues`, and `local-issues`:

1. **One Main Repo Window + Grouped Workers (`herdr` skill):** You stay in one
   Herdr window rooted in your main checkout. Parallel worker worktrees nest
   directly underneath that parent repo in the sidebar (`working`, `blocked`,
   `done`, `idle`) with `--no-focus` so nothing steals your cursor or opens
   extra desktop windows.
2. **Pre-Wave `file:line` Audits & DAG Planning (`work-herd` skill):**
   Dispatches parallel read-only `research` subagents over shortlisted GitHub
   issues, Jira tickets, or local issues to verify exact `file:line` touch maps,
   partitions hotspot files into a conflict-free **issue [DAG](/docs/reference/glossary.md#dag)**
   before spawning workers, inspects panes and production LOC at monitor ticks,
   and refills open slots as you merge PRs.
3. **Autonomous Copilot Convergence (`pr-autopilot` + `waiter`):** Each worker
   drives its own PR through GitHub Actions CI and GitHub Copilot reviews to
   merge-ready without human babysitting, enforcing the Anti-Review-Bloat
   Circuit Breaker and never running `gh pr merge`.
4. **Coordinator Smoke Verification & ~15-Second Merge Walkthrough (`last-look` skill):**
   Before presenting a ready PR, the coordinator verifies live GitHub ground
   truth and runs a quick live binary/HTTP/MCP smoke check, then `/last-look`
   briefs **strictly one PR per turn** in ~15 seconds of everyday English and
   re-checks the next PR against updated `main` after each merge.

~~~text
Herdr Window (Left Sidebar)
`-- my-service                  [Coordinator: root checkout on main]
    |-- #101 expiring-links     [working]   feat/101-expiring-links (worktree)
    |-- #102 portable-go-ci     [working]   feat/102-portable-go-ci (worktree)
    `-- #103 powershell-tabs    [done]      feat/103-powershell-tabs (worktree)
~~~

<div class="bp-flow" role="region" aria-label="Herdr DAG planning, parallel worktrees, pr-autopilot, and 3-interrupt workflow">
  <div class="bp-flow-node is-center">
    <span class="bp-flow-step">01 // MAIN REPO WINDOW (COORDINATOR + PARALLEL research SUBAGENTS)</span>
    <span class="bp-flow-title">Pre-Wave <code>file:line</code> Audit -&gt; <code>temp/plans/&lt;repo&gt;-herd.md</code></span>
    <span class="bp-flow-desc">Fans out read-only <code>research</code> subagents across shortlisted issues to map exact <code>file:line</code> seams and partition hotspot files for <code>0</code> merge conflicts.</span>
  </div>
  <div class="bp-flow-arrow-v" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg><span class="bp-flow-cond">Spins up zero-prompt child worktrees under the repo (--no-focus)</span><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg></div>
  <div class="bp-flow-row cols-3-plain">
    <div class="bp-flow-node">
      <span class="bp-flow-step">WORKER 01 // READY</span>
      <span class="bp-flow-title">Worktree <code>#101</code></span>
      <span class="bp-flow-desc">Plan -&gt; TDD -&gt; <code>finish-issue</code> -&gt; PR -&gt; <strong><code>pr-autopilot</code></strong></span>
    </div>
    <div class="bp-flow-node">
      <span class="bp-flow-step">WORKER 02 // READY</span>
      <span class="bp-flow-title">Worktree <code>#102</code></span>
      <span class="bp-flow-desc">Plan -&gt; TDD -&gt; <code>finish-issue</code> -&gt; PR -&gt; <strong><code>pr-autopilot</code></strong></span>
    </div>
    <div class="bp-flow-node">
      <span class="bp-flow-step">QUEUED IN DAG</span>
      <span class="bp-flow-title"><code>#104</code> (Blocked on <code>#101</code>)</span>
      <span class="bp-flow-desc">Auto-fills Worker 01's slot once you merge <code>#101</code>.</span>
    </div>
  </div>
  <div class="bp-flow-arrow-v" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg><span class="bp-flow-cond">Coordinator verifies live PR ground truth first</span><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg></div>
  <div class="bp-flow-row cols-3-plain">
    <div class="bp-flow-node is-mint">
      <span class="bp-flow-step">INTERRUPT 01 // DONE</span>
      <span class="bp-flow-title"><code>/last-look</code> Merge Queue</span>
      <span class="bp-flow-desc">Walks you through ready PRs 1 at a time, cleans worktrees on merge, and refills the DAG slot.</span>
    </div>
    <div class="bp-flow-node">
      <span class="bp-flow-step">INTERRUPT 02 // BLOCKED</span>
      <span class="bp-flow-title">Design or Approval Call</span>
      <span class="bp-flow-desc">Sidebar highlights <code>blocked</code> when a worker hits an API or scope choice.</span>
    </div>
    <div class="bp-flow-node is-amber">
      <span class="bp-flow-step">INTERRUPT 03 // STALEMATE</span>
      <span class="bp-flow-title">3-Strike Circuit Breaker</span>
      <span class="bp-flow-desc">Stops after 3 failed attempts instead of burning tokens or Copilot quota.</span>
    </div>
  </div>
</div>

---

## 1. One-Time Herdr Integration Setup

Herdr ships its own version-matched CLI skill inside the `herdr` binary (paired
with the `work-herd` orchestration skill):

~~~shell
# Install Herdr state-tracking hooks for OpenCode (also supports antigravity-cli, claude, codex, copilot)
herdr integration install opencode
herdr integration status

# Inspect Herdr's built-in CLI mechanics guide
herdr --skill
~~~

> [!NOTE]
> **Built-in safety gate (`HERDR_ENV=1`):** Every pane inside Herdr sets
> `HERDR_ENV=1`. Both `herdr --skill` and `work-herd` verify `HERDR_ENV=1`
> before running session commands so an external terminal never mutates your
> workspace by mistake.

---

## 2. Pre-Wave Code-Level Audits & Conflict-Free DAG Plans

Real repositories often have hundreds of open tickets, and ticket titles rarely
list every shared file an implementation will touch. Spawning 5 or 6 workers from
issue descriptions alone almost guarantees two branches will edit the same CLI
registration table, `actions.yaml`, or shared test helper, turning green PRs into
 cascading rebase conflicts as soon as the first PR merges.

Give your **Coordinator** session inside Herdr a **focus filter** (next-sprint
priorities, a subsystem you care about, a GitHub label or milestone, or your
open Jira sprint tickets) so `github-issues` or `jira-issues` shortlists the
right candidates first and `work-herd` runs a **Pre-Wave Code-Level Audit**:

~~~text
Give me a shortlist of GitHub issues to tackle in the next sprint (or issues related to CLI output and error handling), audit their file:line touch points, and come up with a Herdr plan once I confirm the list.
~~~

*(Tracking stories in Jira or already know the exact tickets? Point at them
directly:)*

~~~text
Look at my open Jira tickets in PROJ for the current sprint (or GitHub issues #101 through #106), run a pre-wave file:line audit, and come up with a Herdr plan.
~~~

### How the Pre-Wave `file:line` Audit Prevents Collisions

Once the shortlist is confirmed, the coordinator fans out **parallel read-only
`research` (or `explore`) subagents** (one per candidate ticket, running on your
fast Slot 3 / `flash` exploration model so your main coordinator context stays
lean). Each read-only subagent inspects the live codebase and returns:
- Whether the issue is still reproducible on `origin/main` (catching stale
  tickets before provisioning a worktree).
- Exact **`file:line` touch ranges**: target structs/functions, CLI flag tables,
  HTTP route registrations, `scafctl` action files, and canonical `*_test.go`
  files.

From those empirical `file:line` maps, `work-herd` writes a disposable,
git-ignored plan (`temp/plans/<repo>-herd.md`) and partitions hotspot files using
three tactics so **5 to 6 concurrent workers land with `0` merge conflicts**:

1. **Logical dependency edges:** `#104` needs the new `Store` option introduced
   by `#101`, so `#104` queues in Wave 2 behind `#101`.
2. **Hotspot serialization or single-owner assignment:** if both `#101` and
   `#105` edit `internal/shortener/shortener.go:42-98` or a shared root command
   table, `work-herd` either adds a DAG edge (`#101 -> #105`) or assigns the
   shared registration edit to one ticket.
3. **Explicit `STRICT PARALLEL FILE BOUNDARIES`:** when splitting a broad docs,
   refactor, or test sweep across concurrent workers in the same wave, each
   worker's prompt lists the exact files it owns exclusively (`DO NOT edit any
   other file in the repository`), guaranteeing zero overlap across branches.

~~~text
Wave 1 (5 concurrent workers, verified 0 file:line overlap):
  - #101 (internal/shortener/*)              --> unblocks #104, #105
  - #102 (ci/go-ci/actions.yaml)             --> independent
  - #103 (docs/walkthrough/01..03)           --> explicit file slice A
  - #106 (docs/walkthrough/04..05, advanced) --> explicit file slice B
  - #107 (examples/go-app/cmd/shorty/log.go) --> independent

Wave 2 (Queued in DAG, auto-refills slots as Wave 1 PRs merge):
  - #104 (cmd/shorty flags)                  [blocked on #101: uses new Store option]
  - #105 (internal/shortener stats export)   [blocked on #101: hotspot shortener.go]
~~~

Once the DAG looks right, tell the coordinator: *"Looks good, kick off Wave 1."*

---

## 3. Zero-Prompt Worker Provisioning, Pane Inspection & Mid-Turn Steering

Unattended parallel waves stall quickly if a brand-new worktree blocks on a
`"Trust this workspace?"` modal or a shell-approval dialog while `herdr` still
reports `working`. Provision workers with zero-prompt flags, inspect visible
pane lines on every poll tick, and steer drifting workers mid-turn.

### Zero-Prompt Launch Flags (`OpenCode` & `Antigravity / agy`)

Create each isolated worktree nested under the parent repo workspace with
`--no-focus`, then launch the worker matching your harness:

~~~shell
# 1. Create an isolated worktree nested under the parent repo workspace (never narrow split panes)
herdr worktree create --workspace "$PARENT_WS" \
  --branch feat/101-expiring-links \
  --base main \
  --path /path/to/worktrees/my-service/feat-101-expiring-links \
  --label "#101 expiring-links" \
  --no-focus

# 2a. OpenCode worker (uses ~/.config/opencode/opencode.jsonc branch permissions)
herdr agent start worker-101 --kind opencode --pane "$PANE_ID"

# 2b. Antigravity (agy) worker: pass session-scoped trustedWorkspaces + shared --add-dir paths
#     so brand-new worktrees and nested skill references read without "outside workspace" prompts
herdr agent start worker-101 --kind agy --pane "$PANE_ID" -- \
  --add-dir "$HOME/.local/bin" \
  --add-dir "$HOME/go/pkg/mod" \
  --add-dir "$HOME/.gemini/config" \
  --settings '{"trustedWorkspaces":["/path/to/worktrees/my-service/feat-101-expiring-links"]}'
~~~

Inside strict-workspace harnesses like `agy`, workers also keep execution
prompt-free by starting every shell command segment (`&&`, `;`, `||`, `|`) with
an allowlisted binary (`git`, `go`, `gosec`, `scafctl`, `node`, `jq`, `rg`),
avoiding `bash -c`, `$(...)`, `>` redirects, or `/tmp/...` file-tool writes, and
placing disposable smoke scripts inside git-ignored `./temp/` (`node
./temp/smoke.mjs`).

### Every-Tick Dialog Checks (`herdr pane read`) & Mid-Turn Injection (`alt+m`)

Event-driven waits (`herdr agent wait <worker> --until done --until blocked
--until idle --timeout 600000`) avoid per-minute polling noise, and at every
wakeup or monitor checkpoint the coordinator runs two fast health checks across
active panes:

~~~shell
# Inspect the bottom 22 visible lines of each worker pane (even when status == "working")
herdr pane read "$PANE_ID" --lines 22

# Check production LOC vs. test LOC on active worker worktrees
git -C /path/to/worktrees/my-service/feat-101-expiring-links diff --stat origin/main...HEAD
~~~

- **Catch hidden TUI dialogs immediately:** Inspecting the bottom 22 lines
  catches shell permission prompts (`Allow once`, `Allow always`, `Do you want
  to allow`) and workspace-boundary prompts (`Reason: outside workspace`, `Allow
  creation of this file?`) that leave `agent_status` stuck on `"working"`.
- **Mid-turn circuit-breaker injection (`alt+m`):** If pane output or `git diff
  --stat` shows a worker drifting into an unowned file or building 300 lines of
  Round 3+ review bloat to appease recursive bot hypotheticals, steer it
  immediately without killing its worktree session:
  ~~~shell
  # Trigger mid-turn message steering in the worker TUI (or send a trim directive)
  herdr agent send-keys worker-101 alt+m
  herdr agent prompt worker-101 "STOP coding custom CLI parsers: reply citing AGENTS.md thin-CLI boundary and resolve the thread."
  ~~~

---

## 4. Why Autonomous Copilot (`pr-autopilot` + `waiter`) Makes This Work

If five workers stopped the moment they ran `gh pr create`, you would still spend
the afternoon manually babysitting CI runs and GitHub Copilot comments across
five tabs. Instead, each worker's template (`work-herd/worker-prompt.md`)
automatically hands its new PR to **`pr-autopilot`**:

- **Zero context-window poll spam (`waiter` subagent):** Waiting 4 minutes for CI
  or Copilot runs inside a cheap 1-line `waiter` subagent (Slot 3 utility model)
  rather than dumping per-minute status JSON into the worker's context.
- **Reads all 4 PR surfaces:** Checks paginated GraphQL `reviewThreads`,
  collapsed `<details>` findings inside Copilot's review body, general PR
  comments, and CI check runs, while guarding against Copilot `"insufficient
  remaining quota"` comments posing as clean reviews.
- **Protects Copilot quota & blocks review bloat (`review_on_push: false`):**
  Checks `git diff --stat <commit-1>..HEAD -- ':!*_test.*'` before coding Round
  2+ fixes, replies and resolves nits or speculative bloat via GraphQL *without*
  pushing, batches mechanical code fixes into **one** verified push + PR body
  sync, and waits for **100% green CI** before requesting a Copilot delta
  re-review.
- **Confirms review drain before reporting `DONE`:** Checks the GitHub issue
  timeline to prove no trailing `review_requested` or `copilot_work_started`
  event is still running.

---

## 5. Coordinator Live Smoke Verification & ~15-Second `/last-look`

Across real multi-agent waves, workers remain unreliable narrators about their
own completion state (missing a page-2 thread, overlooking a `<details>` note,
or verifying unit tests without running the compiled binary). Before notifying
you that a PR is merge-ready, the `work-herd` coordinator runs **three
independent checks**:

1. **GitHub PR ground truth:** Confirms current `headRefOid`, 100% green CI, `0`
   unresolved GraphQL `reviewThreads`, `0` unaddressed `<details>` review-body
   findings, and a drained Copilot review timeline (`[review <oid> | HEAD
   <oid>]`).
2. **Post-review bloat check:** Inspects `git log --oneline` and `git diff
   --stat origin/main...HEAD` across the worker worktree; if Round 3+ churn
   spiked production LOC, the coordinator sends a trim directive before bothering
   you.
3. **Coordinator live binary / HTTP / MCP smoke check:** Whenever a PR changes
   CLI flags, HTTP endpoints, or MCP tools, the coordinator executes a quick
   disposable smoke check inside the worker's worktree (`./temp/smoke.mjs`,
   verifying `--help`, real HTTP responses, or MCP stdio `initialize` +
   `tools/call` framing, then removing `./temp/smoke.mjs` and its smoke output
   while leaving `./temp/issues/` and `./temp/plans/` intact) so subtle runtime
   wiring bugs are caught before human review.

When several PRs finish around the same time, reviewing five diffs back-to-back
causes review fatigue. Ask your coordinator:

~~~text
Walk me through the ready PRs to merge.
~~~

*(Or run `/last-look`.)* The `last-look` skill steps through your merge queue
**strictly one PR per turn** as a ~15-second plain-English deskside read:

1. **Presents one ~15-second plain-English card:** Summarizes the problem & fix
   in everyday user/operator language (no commit hashes or symbol soup), shows
   prod vs. test LOC and compatibility impact, notes Commit 1 vs. `HEAD` review
   history, links the **1 to 2 core files** worth skimming on GitHub, verifies
   live CI + read-only 3-way mergeability (`git merge-tree --write-tree
   <pr_head> origin/main`), and ends with a standalone `**Readiness**:` verdict
   (**Merge as-is**, **Trim `<X>` first**, or **Hold**).
2. **Waits for your call on that single PR:** Reply `merged` once you click
   Merge on GitHub (or `trim <X>`, `hold`, or `next`).
3. **Cleans up & re-checks the next PR against updated `main`:** Confirming
   `MERGED` on GitHub, it removes the merged worktree cleanly, fast-forwards
   local `main`, provisions any newly unblocked Wave 2 ticket in your Herdr DAG,
   and re-runs `git merge-tree --write-tree` on the **next** ready PR against
   the freshly updated `main` before presenting its brief.
