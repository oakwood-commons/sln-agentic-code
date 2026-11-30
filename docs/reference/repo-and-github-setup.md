---
title: "Adopt in Your Own Repo"
weight: 20
---

# Adopt in Your Own Go Repository

Once you have tried the walkthrough on `shorty`, you can set up any of your own
Go repositories with the exact same repo contracts, portable Go CI, and GitHub
settings using the published `agentic-code`
[`scafctl`](/docs/reference/glossary.md#scafctl) solution (no repository clone
required).

---

## 1. Scaffold `AGENTS.md`, `REVIEW.md` & Portable CI (`init-repo`)

Run `init-repo` against your Go project directory (`repo_dir` defaults to your
current working directory via `__cwd` when omitted):

{{< shell-toggle >}}
{{< shell-pane "bash" >}}
# Preview the files that will be created or merged
scafctl run solution agentic-code -a init-repo \
  repo_dir=/path/to/your-service \
  project_name=your-service \
  module_name=github.com/your-org/your-service \
  issue_tracker=github \
  min_coverage=70 \
  --dry-run

# Write and merge the files (.bak backups created if target files already exist)
scafctl run solution agentic-code -a init-repo \
  repo_dir=/path/to/your-service \
  project_name=your-service \
  module_name=github.com/your-org/your-service \
  issue_tracker=github \
  min_coverage=70
{{< /shell-pane >}}
{{< shell-pane "powershell" >}}
# Preview the files that will be created or merged
scafctl run solution agentic-code -a init-repo `
  repo_dir=C:\code\your-service `
  project_name=your-service `
  module_name=github.com/your-org/your-service `
  issue_tracker=github `
  min_coverage=70 `
  --dry-run

# Write and merge the files (.bak backups created if target files already exist)
scafctl run solution agentic-code -a init-repo `
  repo_dir=C:\code\your-service `
  project_name=your-service `
  module_name=github.com/your-org/your-service `
  issue_tracker=github `
  min_coverage=70
{{< /shell-pane >}}
{{< /shell-toggle >}}

*(Running from a local clone of `sln-agentic-code`? Replace `agentic-code` with
`-f ./scafctl/solution.yaml`.)*

What gets added or merged into `/path/to/your-service` (using `go-template` and
`file` `write`/`merge` operations with zero shell scripts):
- **`AGENTS.md`:** build, test, lint, Go conventions, and your repository's
  default issue tracker (`issue_tracker=github` default, or `jira`, `local`,
  `jira+github`, `github+local` with `jira_project=PROJ`).
- **`REVIEW.md`:** single-pass PR review contract focusing on bugs, callers,
  races, and `<last_reviewed_commit>..HEAD` delta re-reviews.
- **`.github/copilot-instructions.md`:** points GitHub Copilot at `AGENTS.md`
  and `REVIEW.md` without duplicating rules.
- **`actions.yaml` & `.gitignore`:** scaffolded root `actions.yaml` composing
  `./ci/go-ci/actions.yaml` via `provider: solution` (`scafctl run action
  install-tools` and `scafctl run action ci`, skipping any existing
  `actions.yaml` by default unless `overwrite=true` is passed), plus
  line-deduplicated `.gitignore` entries (`.tool/`, `.cache/`, `dist/`, `temp/`).
- **`ci/go-ci/actions.yaml`, `.github/workflows/ci.yml` & `ci/tekton/go-ci-task.yaml`:**
  portable Go CI pipeline plus rendered GitHub Actions and Tekton v1 wrappers
  (pass `include_go_ci=false`, `include_github_actions=false`, or
  `include_tekton=false` to skip any wrapper, or `github_workflow_path=...` to
  customize the workflow location).

---

## 2. Run Go CI Zero-Clone (`go-ci`) & Bake Daemonless CI Images (`bake-ci-image`)

You can also execute the bundled Go CI pipeline directly from the catalog bundle
without copying files first, or pre-bake a Linux CI container image with zero
Docker or Podman daemon:

~~~shell
# Run bundled portable Go CI against any Go repository via native provider:solution composition
# (add --show-execution to inspect step timing and providerVersion provenance)
scafctl run solution agentic-code -a go-ci repo_dir=/path/to/your-service min_coverage=80

# Preview daemonless OCI image mutation (layers checksum-verified scafctl + pre-warmed Linux plugins)
scafctl run solution agentic-code -a bake-ci-image \
  repo_dir=/path/to/your-service \
  ci_base_image=registry.access.redhat.com/ubi9/go-toolset:latest \
  ci_target_image=ghcr.io/your-org/go-ci:latest \
  --dry-run

# Write a local OCI image tarball instead of pushing to a remote registry
scafctl run solution agentic-code -a bake-ci-image \
  repo_dir=/path/to/your-service \
  ci_output_tar=./dist/go-ci-image.tar
~~~

`bake-ci-image` queries GitHub release metadata (`provider: github`), fetches
and cross-checks `SHA256SUMS` (`provider: http`), pre-warms target-architecture
plugins via `scafctl plugins install -f actions.yaml --platform linux/amd64`
(with `registryHash` cache isolation), and appends the `/usr/local/bin/scafctl`
binary and `/opt/scafctl-cache` (`XDG_CACHE_HOME`) layer via `provider: oci`
(`operation: mutate`, `layer_root: "/"`, `layer_mode: "0755"`).

---

## 3. Configure GitHub Repository Settings & Rulesets (`configure-github`)

Manually clicking through GitHub settings on every new repository is tedious and
easy to misconfigure (especially leaving `review_on_push` enabled by mistake).

Authenticate `scafctl` with GitHub once, preview with `--dry-run`, and apply:

{{< shell-toggle >}}
{{< shell-pane "bash" >}}
# Log in once (uses scafctl's GitHub auth plugin)
scafctl auth login github

# Preview API operations
scafctl run solution agentic-code -a configure-github \
  owner=your-org \
  repo=your-service \
  --dry-run

# Apply idempotently (safe to re-run anytime; updates existing rulesets in place)
scafctl run solution agentic-code -a configure-github \
  owner=your-org \
  repo=your-service
{{< /shell-pane >}}
{{< shell-pane "powershell" >}}
# Log in once (uses scafctl's GitHub auth plugin)
scafctl auth login github

# Preview API operations
scafctl run solution agentic-code -a configure-github `
  owner=your-org `
  repo=your-service `
  --dry-run

# Apply idempotently (safe to re-run anytime; updates existing rulesets in place)
scafctl run solution agentic-code -a configure-github `
  owner=your-org `
  repo=your-service
{{< /shell-pane >}}
{{< /shell-toggle >}}

> [!NOTE]
> **Personal GitHub accounts vs. GitHub Organizations:** Organization repos
> default to `required_approvals=1` (with an `OrganizationAdmin` bypass). For a
> solo personal repository where you are the only contributor, pass
> `required_approvals=0` so you do not block yourself from merging your own PRs.

### What `configure-github` Sets Up

| Setting / Ruleset | Why It Matters for Agentic Workflows |
|---|---|
| **Squash-only merges (`PR_TITLE` + `PR_BODY`)** | Every PR lands on `main` as one clean Conventional Commit built from the PR title and body (which `/pr-create` keeps synced to `HEAD`), and deletes merged feature branches automatically. |
| **`Copilot review for default branch`** | Protects `main` against force-push/deletion and configures GitHub Copilot Code Review with **`review_on_push: false`** and **`review_draft_pull_requests: false`** so you only spend review quota on ready-for-review PRs (pass `enable_copilot_ruleset=false` if your account does not have Copilot Code Review). |
| **`all-branches-signed-commits`** | Requires cryptographic commit signatures (`git commit -s -S`) across all branches. Pass `require_signed_commits=false` if your team has not set up SSH/GPG signing yet. |
| **`default-branch` PR protection** | Requires pull requests, **`required_review_thread_resolution: true`** (every review comment must be replied to and resolved before merge), and stale-review dismissal (with `OrganizationAdmin` bypass enabled by default when `required_approvals > 0`, configurable via `org_admin_bypass=true\|false`). |
| **Security & optional GitHub Pages** | Enables Dependabot vulnerability alerts, and sets GitHub Pages to GitHub Actions `workflow` mode when `enable_pages=true` is passed. |

### Inspect Open Pull Requests Natively (`pr-snapshot` & `pr-readiness`)

With `scafctl auth login github` configured, `agentic-code` also provides two
read-only PR actions powered by `provider: git` and `provider: github`
(auto-detecting `owner` and `repo` from the local `origin` remote in `__cwd`
when omitted):

~~~shell
# Fetch CI check/status rollup, Copilot HEAD review coverage, unresolved threads, review bodies & comments
scafctl run solution agentic-code -a pr-snapshot pr=42 -o json

# Refresh target base/head refs and combine pr-snapshot with a read-only 3-way git merge-check
scafctl run solution agentic-code -a pr-readiness pr=42 -o json
~~~
