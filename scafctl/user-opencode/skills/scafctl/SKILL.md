---
name: scafctl
description: "Use when authoring, editing, testing, packaging, or running scafctl Solution and actions.yaml files, or executing native git and github provider workflows via MCP."
---

# `scafctl` Solution, Action & Provider Workflows

Consult `scafctl mcp serve` tools (registered across harnesses with `scafctl mcp init`) rather than guessing schema fields, provider inputs, or CEL functions from memory.

## Two Solution Archetypes

1. **Repository task file (`actions.yaml`):**
   - Checked into a repo root and auto-discovered by `scafctl run action <name>` or `scafctl get solution . --usage` (custom task filenames can also be configured under `discovery.additionalFileNames`).
   - Compose reusable workflows in-process with `provider: solution` (`source`, `actions`, `inputs`) rather than shelling out to `scafctl run` subprocesses. Offline lint rules (`solution-input-missing`, `solution-input-unknown`, `solution-target-unknown`) verify child parameter keys and target actions statically.
2. **Published catalog solution (`solution.yaml` + `solution.lock`):**
   - Packaged via `scafctl package solution` and published to an OCI catalog with `scafctl catalog push <name@version> -c <catalog>` (following the `sln-<name>` repo convention).
   - Commit `solution.lock` alongside `solution.yaml` so `bundle.plugins` digests stay pinned across Linux, macOS, and Windows (`scafctl vendor update` refreshes locked plugin versions).
   - **Design a real default workflow (`explicit: false`):** `scafctl run solution <name>` (or `-s <name>`) executes all non-explicit actions out of the box with zero flags. Gate any optional inspection resolvers with `when:` so non-PR or non-admin actions never trigger unintended network or git queries.
   - **Mark secondary/admin actions `explicit: true`:** opt-in actions (such as `init-repo`, `go-ci`, `bake-ci-image`, `configure-github`, `pr-snapshot`, `pr-readiness`, or `docs-serve`) set `explicit: true` so callers invoke them selectively via `scafctl run solution <name> -a <action> key=value`.
   - **Keep bundled files under the solution directory:** static bundle discovery rejects `../` parent-directory paths (`path escapes bundle root`). Declare non-obvious globs under `bundle.include`.

## Native `git` & `github` Provider Execution (No Raw `gh api` Plumbing)

Authenticate once with `scafctl auth login github --scope repo --scope read:org` (inspect status via `scafctl auth status` or MCP `auth_status`). Prefer `scafctl` MCP `run_provider` (`provider: "github"` and `provider: "git"`, using `dry_run: true` to preview mutations and `expression` to filter large payloads) plus `scafctl run solution agentic-code -a pr-snapshot pr=<N>` / `-a pr-readiness pr=<N>` over raw `gh api` shell pipelines (`gh` remains an optional fallback via `install_gh=true`).

## Authoring & Verification Loop

1. **Schema, providers & context first:**
   - Call `explain_kind`, `get_provider_schema` (or CLI `scafctl get provider <name> -o json`), and `list_context_variables` (`_`, `__self`, `__cwd`, `__actions`, `__execution`) before writing resolvers or actions. Use `secrets_list` to inspect stored secret names for `{scrt: <name>}` ValueRefs without exposing plaintext values.
   - Set literal parameter defaults directly on `provider: parameter` via `inputs.default` (`prefer-parameter-default`); reserve multi-step `resolve.with` chains for dynamic fallbacks such as `(__cwd != "" ? __cwd : ".")`.
   - Prefer declarative `file` operations (`write`, `write-tree`, and `merge` with `json`, `yaml`, or `lines` formats) and `go-template` over ad-hoc shell scripts.
2. **Cross-platform `exec` actions (`mvdan/sh`) & plugins:**
   - Pass dynamic values through `args` or `env` rather than interpolating into `command` (`exec-command-injection`). On Windows, use `;` as `PATH` separator, append `.exe` to binary names, and strip trailing `\r`.
   - Manage and pre-warm cached plugin binaries (`registryHash`-isolated under `$XDG_CACHE_HOME/scafctl/plugins/`) with `scafctl plugins search`, `scafctl plugins install`, `scafctl plugins list`, and `scafctl plugins remove`.
   - Inspect runtime step metadata and `providerVersion` provenance with `--show-execution`, and render effective YAML or action graphs directly with `scafctl render` (`--effective`, `--action-graph`).
3. **Deterministic validation before finishing:**
   - `scafctl validate --strict -f <file>` (or `lint_solution` MCP tool) with zero errors or warnings.
   - Preview resolvers with `preview_resolvers` (passing `resolver` to debug a single resolver pipeline) and preview WhatIf plans with `dry_run_solution` (passing `actions` to scope targets and inspect nested child `provider: solution` plans).
   - `scafctl test -f <file>` (or `run_solution_tests` MCP tool), where every test case in `spec.testing.cases` carries `description` and `assertions` (or `snapshot`).
   - For catalog solutions (`bundle:` present), run `scafctl package solution -f <file> --dry-run` (or `package_solution` with `dry_run: true`) to verify bundle files and `solution.lock` completeness before committing.
