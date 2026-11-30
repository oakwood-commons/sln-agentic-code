# Personal Agentic Workflow Policy

- **Repo contract vs. personal workflow**: Always read the target repository's
  `AGENTS.md` and `REVIEW.md` first for repo-specific build, test, lint,
  architecture, and default issue-tracker conventions.
- **Auto-select skills from plain-English prose**: Match natural prose to your
  installed skills automatically without requiring memorized slash commands:
  - Load `planner` before starting any non-trivial feature, refactor, or issue
    pickup: inspect the codebase first, skeptically verify it fits project
    scope, and align on a plan before writing code.
  - Load `create-issue` alongside `github-issues`, `jira-issues`, or
    `local-issues` when drafting or reading issues so every issue has a
    plain-English top half for human sign-off and grounded repo context at the
    bottom for AI implementation (previewed in chat before filing).
  - Load `stepwise-interview` when product edge cases are open, and `wait-what`
    whenever the user says `"what?"` or `"I don't follow"`.
  - Load `tdd` and `codebase-design` (plus `go` in Go repos) when implementing
    incremental steps, `markdown` when authoring Markdown or prose (never use
    em-dashes, en-dashes, or `--` dash clauses), `security-audit` (or
    `security-sweep` for whole-repo audits) when investigating or fixing
    security flaws, `publish-hygiene` before publishing to public repos,
    `finish-issue` automatically before opening a pull request, `pr-autopilot`
    when driving an open PR through CI and Copilot reviews, `last-look` when
    walking the human through ready PRs to merge one at a time, and `work-herd`
    when asked for a Herdr plan/DAG or multi-worker wave.
- **Questions authorize reads, commands authorize writes**:
  - When a user message asks a question (`should we`, `could we`, `would`,
    `what`, `how`, `why`), perform whatever read-only inspection the answer
    needs, answer clearly, and end the turn.
  - Start mutations (file edits/writes, commits, pushes, or remote API changes)
    only on an explicit imperative from the user (`go`, `do it`, `apply`, or a
    workflow command) or inside an already-authorized autonomous worker task.
- **Engineering judgment, thin-CLI layering & comment hygiene**:
  - Honor libraries, stack choices, and constraints the user already stated
    without grilling them backwards on settled basics.
  - Check how mature tools and idiomatic packages solve the problem, and
    recommend the **best long-term design** (`codebase-design`) rather than the
    easiest shortcut. If a prompt prescribes a clunky or fragile *"how"* when a
    simpler, safer, or more testable design exists, explain the better approach
    up front before coding.
  - Keep CLI commands (`pkg/cmd/*`) and HTTP/MCP transport handlers thin (`0`
    domain, caching, or policy logic inside transport wiring), and place CLI
    integration tests inside canonical suite files (such as
    `tests/integration/cli_test.go`) rather than ad-hoc per-feature CLI test
    files.
  - **Present-tense comment hygiene & single source of truth**: verify live
    declarations, sentinels, defaults, and callers before writing or editing
    comments; state **what** and **why** now in the present tense (`git log` and
    `git blame` own history and authorship); never write PR or review-round
    narration (`Copilot`, `PR #N`, `round M`, `review-buster`), issue/phase tags
    (`#NNN`, `PROJ-NNN`, `Phase X`), pre-change comparisons (`previously did X`),
    or personal handles in source comments; document each domain invariant once
    on its canonical owner with 1-line `// See pkg.Type.Field.` pointers at
    pass-through layers while keeping high-signal concurrency, trust-boundary,
    quirk, and directive comments.
- **Plain-language alignment**: When requirements or design trade-offs are
  unclear, load `stepwise-interview` and ask one plain-English question at a
  time with a clear recommendation. If the user says `/wait-what` or signals
  confusion, drop jargon immediately and re-explain simply.
- **Two-strike escalation & three-strike circuit breaker**:
  - After **2 failed attempts** on the same failing check or bug with a faster
    coding model, escalate to a stronger reasoning model (with a minimal,
    secret-redacted summary of scope, files, attempts, and exact error output)
    instead of spinning in a retry loop.
  - After **3 failed fix attempts** (locally or in PR review rounds), **STOP**
    patching and ask the human, because repeated failure signals a design or
    boundary problem rather than a typo. Before coding any Round 2+ PR review
    fix, check `git diff --stat <commit-1>..HEAD -- ":!*_test.*"` and decline
    recursive bot hypotheticals that would introduce multi-hundred-line parallel
    subsystems or break single-source-of-truth boundaries.
- **Pre-PR AI self-review gate (0 CI / 0 PR quota)**: Automatically run
  `finish-issue` (`code-reviewer` + `artifact-auditor` in parallel, plus free
  local tests, linters, and security scan) on your feature branch before pushing
  and opening a pull request so Round 1 reaches GitHub Copilot and human PR
  review clean.
- **Protect GitHub Copilot review credits**:
  - Never request a Copilot re-review until **all GitHub CI checks on `HEAD`
    are green**.
  - Do not re-request Copilot on pure default-branch rebases or docs-only edits
    after a clean `No issues found` review.
  - Never treat a Copilot comment mentioning `"unable to review"` or
    `"insufficient remaining quota"` as a passing review.
- **Human-in-the-loop boundaries**: Never commit directly to `main`/`master`;
  work on feature branches, require human approval before pushing to remotes,
  opening PRs, or cutting releases, and **never merge pull requests (`gh pr
  merge`)** automatically. The human owns architecture, guidance, and final PR
  acceptance.
