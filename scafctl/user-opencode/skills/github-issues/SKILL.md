---
name: github-issues
description: "Use when creating, viewing, listing, or filtering GitHub Issues via scafctl's github provider (for create-issue, planner, git-github-workflow, or work-herd Herdr plans)."
---

# GitHub Issues (`github-issues`)

Use `scafctl`'s official `github` provider via MCP `run_provider` (after
authenticating once with `scafctl auth login github --scope repo --scope
read:org`) to create, read, and shortlist GitHub Issues cleanly across planning
(`planner`), issue authoring (`create-issue`), branch naming
(`git-github-workflow`), and parallel Herdr orchestration (`work-herd`) without
shell quoting hazards.

Resolve `org` and `repo` from the local checkout via `run_provider`
(`provider: "git"`, `inputs: { operation: "remote", path: "." }`) when not
explicitly provided.

## 1. Creating an Issue (After `create-issue` Draft Approval)

Always draft the issue with `create-issue` first and wait for explicit human
sign-off before calling `create_issue`. Pass structured JSON inputs directly to
`scafctl` MCP `run_provider` (preview first with `dry_run: true` if helpful):

~~~json
{
  "provider": "github",
  "capability": "action",
  "inputs": {
    "operation": "create_issue",
    "owner": "<owner>",
    "repo": "<repo>",
    "title": "feat(shortener): add optional link expiration",
    "body": "<approved markdown body>",
    "labels": ["enhancement"]
  }
}
~~~

Discover existing repository labels or milestones first with `operation:
"list_labels"` or `operation: "list_milestones"`.

## 2. Reading & Shortlisting Issues (For `planner` and `work-herd`)

- **Single issue pickup:** Call `run_provider` with `provider: "github"` and
  `inputs: { operation: "get_issue", owner: "<owner>", repo: "<repo>", number: <N> }`
  (plus `operation: "list_issue_comments"` when discussion context matters).
- **Scoped shortlist for Herdr (`work-herd`):** Never pull hundreds of open
  issues at random. Filter server-side by `labels`, `milestone`, `assignee`, and
  `per_page`:
  ~~~json
  {
    "provider": "github",
    "inputs": {
      "operation": "list_issues",
      "owner": "<owner>",
      "repo": "<repo>",
      "state": "open",
      "labels": ["sprint-next"],
      "sort": "updated",
      "direction": "desc",
      "per_page": 20
    }
  }
  ~~~

## 3. Branch, CLI & Fallback Conventions

- **Branch name:** `<type>/<N>-<slug>` (for example, `feat/42-expiring-links`).
- **Pull request footer:** Include `Closes #<N>` (or `Refs #<N>` for partial
  work) in the commit and PR body so merging the PR updates the issue
  automatically.
- **CLI & optional `gh` fallback:** Outside MCP, run `scafctl run provider
  github operation=get_issue owner=<owner> repo=<repo> number=<N> -o json` (or,
  if `gh` is installed via `install_gh=true`, `gh issue view <N> --comments` and
  `gh issue create --body-file temp/issue-draft.md`).
