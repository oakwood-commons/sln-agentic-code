---
title: "4. Let AI Self-Review Before the PR"
weight: 40
duration: "~4 MIN HANDS-ON"
goal: "Have fresh AI reviewers catch subtle bugs and missing docs on your branch automatically so you only inspect code once on the PR."
---

# Step 4: Let AI Self-Review Before the PR

## What Usually Goes Wrong

Committing to a feature branch is harmless, and you do **not** want to sit in an
editor manually reviewing code before every branch commit. What wastes everyone's
time is having the AI open a pull request the instant `go test` turns green:

1. **Self-review blindness:** If the *same* AI chat that just wrote the code
   checks its own work, its conversation history is already primed to defend the
   choices it just made.
2. **Forgotten supporting files:** Tests pass on the Go code, and then GitHub
   Copilot (or you, during PR review) has to point out that `expires_in` and
   `GET /links/{code}/stats` were never documented in `examples/go-app/README.md`,
   costing an avoidable CI and review round.

## What to Do Instead

Validating everything it possibly can before asking for your final review is **an
AI job, not yours**. Before opening any pull request, the AI runs three fast,
`$0` local layers over your branch:

### 1. Targeted `-race -shuffle=on` Package Tests (Safe Across Parallel Worktrees)

During inner-loop edits (especially when multiple parallel Git worktrees compile
and test on the same laptop), running the entire repository suite on every 5-line
change slows feedback. Run targeted race + randomized-order tests on touched
packages first, then run full `scafctl run action ci` once the slice settles:

~~~shell
go -C examples/go-app test -race -shuffle=on ./internal/shortener/...
~~~

`-shuffle=on` randomizes test execution order on every run so hidden order
dependencies fail immediately instead of flaking in CI:
- **Never mutate process-global state in tests:** avoid `os.Chdir`, raw
  `os.Setenv`, package-level globals, or hardcoded ports like `:8080` (which
  collide across shuffled subtests and concurrent worktrees).
- **Keep every test self-contained:** use `t.TempDir()`, `t.Setenv()`,
  injectable options (like `shorty`'s clock function), and `httptest.NewServer`
  or ephemeral `127.0.0.1:0` listeners.

### 2. Disposable Live Binary, HTTP & MCP Smoke Scripts in `./temp/`

In-memory unit tests prove handler logic, while exercising the **compiled
binary** catches CLI flag wiring, startup defaults, HTTP routing, and stdio
framing bugs that unit tests never touch:

- **Write throwaway smoke scripts inside git-ignored `./temp/`** (for example,
  `node ./temp/smoke.mjs`):
  - **CLI & HTTP servers (`shorty`):** spawn the built binary on an ephemeral
    port, `POST /links` with `expires_in=1`, verify `302 Found` and `/stats`,
    wait for expiry, and assert `410 Gone` plus `expired=true` (passing isolated
    `XDG_DATA_HOME` / `XDG_CACHE_HOME` temp paths whenever testing state-writing
    CLIs).
  - **MCP stdio servers (`scafctl mcp serve`):** pipe JSON-RPC `initialize`,
    `tools/list`, and a real `tools/call` request over `stdin`/`stdout` to prove
    framing and schemas work cleanly without stray log lines corrupting stdout.
- **Why `./temp/` inside the workspace beats `/tmp/`:** strict-workspace
  harnesses like Antigravity (`agy`) pause with `"outside workspace"` permission
  dialogs whenever file tools read or write `/tmp/...`. Keeping scratch runners
  in git-ignored `./temp/` runs with zero prompts, stays out of `git status`,
  and gets removed cleanly (`rm -rf ./temp/smoke.mjs`) before committing.

### 3. Parallel `code-reviewer` + `artifact-auditor` (`/finish-issue`) Gate

Your standing `workflow-policy.md` instructs your harness to automatically run
the **`finish-issue` pre-PR gate** whenever it wraps up an issue to open a pull
request (and you can also trigger it anytime in plain English or via
`/finish-issue`). It freezes `git diff`, runs static security checks (`gosec` on
touched packages), and dispatches **two fresh, read-only
[subagents](/docs/reference/glossary.md#subagent) in parallel** in a single turn
(scaling to focused parallel `code-reviewer` lenses on large `>800`-line or
security-sensitive diffs):

<div class="bp-flow" role="region" aria-label="AI-driven finish-issue pre-PR self-review flow">
  <div class="bp-flow-node is-center">
    <span class="bp-flow-step">01 // BRANCH CHANGES</span>
    <span class="bp-flow-title">Targeted <code>-race -shuffle=on</code>, Live Smoke &amp; <code>gosec</code></span>
    <span class="bp-flow-desc">Verifies touched packages, live <code>./temp/</code> binary/HTTP/MCP smoke checks, <code>golangci-lint</code>, and <code>gosec</code> locally (<code>$0</code> CPU).</span>
  </div>
  <div class="bp-flow-arrow-v" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg><span class="bp-flow-cond">Dispatched in parallel over one frozen diff (fresh read-only contexts)</span><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg></div>
  <div class="bp-flow-row cols-2">
    <div class="bp-flow-node">
      <span class="bp-flow-step">02A // CODE-REVIEWER</span>
      <span class="bp-flow-title">Adversarial Code &amp; Boundary Review</span>
      <span class="bp-flow-desc">Checks bugs, data races, callers outside the diff, thin CLI/endpoint placement, and <code>REVIEW.md</code> rules.</span>
    </div>
    <div class="bp-flow-node">
      <span class="bp-flow-step">02B // ARTIFACT-AUDITOR</span>
      <span class="bp-flow-title">Tests &amp; Supporting Files Audit</span>
      <span class="bp-flow-desc">Checks canonical <code>cli_test.go</code> / handler integration tests, CLI <code>--help</code> flags, examples, and <code>README.md</code> updates.</span>
    </div>
  </div>
  <div class="bp-flow-arrow-v" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg><span class="bp-flow-cond">AI merges both lists and fixes confirmed gaps in one pass</span><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg></div>
  <div class="bp-flow-node is-center is-mint">
    <span class="bp-flow-step">03 // READY FOR PR</span>
    <span class="bp-flow-title">One Combined Fix Pass + Final CI</span>
    <span class="bp-flow-desc">Pauses only if an architectural trade-off needs your call, saving CI runs, Copilot quota, and your review time.</span>
  </div>
</div>

Two boundary checks inside that parallel pass save the most downstream PR churn:
- **Thin CLI and HTTP endpoint placement (`code-reviewer`):** business logic,
  input validation, and state transitions belong inside domain packages
  (`internal/shortener`), keeping `cmd/shorty/main.go` and thin transport
  adapters free of inline parsers or duplicated domain rules.
- **Canonical integration test placement (`artifact-auditor`):** new flags,
  subcommands, and HTTP endpoints belong in the package's canonical integration
  test suite (such as `cli_test.go` for command wiring or `shortener_test.go`
  for HTTP routes) alongside `README.md` and `--help` updates, rather than
  scattering standalone `*_issue_test.go` files across the tree.

Because neither subagent wrote the code and both are read-only (`edit: deny`),
the AI catches its own blind spots in **one combined pass** (avoiding sequential
review loops where Round 1's fixes become Round 2's new review surface). You
still have not opened a code editor or read a line of Go locally; the AI only
interrupts you here if one of its reviewers surfaces a genuine **design or API
decision** that belongs to a human.

---

## Walk Through It

{{< steps >}}

1. **Watch the AI audit its own work (`finish-issue`)**

    On your own repo or fork, telling your harness *"wrap this up on a feature
    branch and open a PR"* runs `finish-issue` automatically before pushing.
    Because this walkthrough practices locally on `shorty` without opening a PR
    yet, trigger that pre-PR self-review directly:

    ~~~text
    Run the pre-PR finish-issue check on the shorty changes and fix anything mechanical.
    ~~~

    **What you should see:** The AI runs `go test -race -shuffle=on` on touched
    packages, runs a quick disposable smoke check in `./temp/` against the built
    `shorty` binary, runs `gosec`, and dispatches `code-reviewer` and
    `artifact-auditor` in parallel over the frozen diff:
    - **`artifact-auditor`** flags `examples/go-app/README.md` as **Missing
      update** because `POST /links` now accepts `expires_in` and
      `GET /links/{code}/stats` is undocumented, and confirms integration tests
      live in canonical `shortener_test.go` and `cmd/shorty/main_test.go` files.
    - **`code-reviewer`** checks edge cases against
      [`REVIEW.md`](https://github.com/oakwood-commons/sln-agentic-code/blob/main/REVIEW.md)
      (such as rejecting negative `expires_in` values or large integer overflows,
      returning `404` on `/stats` for unknown codes, and keeping expiration
      logic inside `internal/shortener` rather than `cmd/shorty/main.go`).

2. **Let the AI fix confirmed gaps, remove the smoke script, & verify full CI**

    The AI fixes the mechanical findings and missing `README.md` docs in **one
    pass** (pausing only if something requires a real product or API decision
    from you), removes the disposable `./temp/smoke.mjs` script (preserving
    `./temp/issues/`), and re-runs the repository verification suite:

    ~~~shell
    scafctl run action ci
    ~~~

    **What you should see:** Go CI, `scafctl` solution tests, and the docs build
    all finish green, with both implementation *and* docs ready for a clean pull
    request.

{{< /steps >}}

> [!TIP]
> **Branch commits stay frictionless; publishing stays gated:** Committing on a
> feature branch cannot hurt `main`, so `opencode.jsonc` lets the AI stage and
> commit on feature branches freely (while blocking `git commit --amend`),
> prompts before pushing or opening a PR (`git push`, `gh pr create`), and
> strictly blocks merging (`gh pr merge`: `deny`).

Next, **Step 5** opens the pull request, pairs with GitHub Copilot Code Review
without burning quota, and brings you in once at the end for **final architectural
and code sign-off**.
