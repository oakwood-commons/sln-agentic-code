---
title: "Portable Go CI & scafctl MCP"
weight: 30
---

# Portable Go CI & `scafctl` MCP Reference

How [`oakwood-commons/scafctl`](https://github.com/oakwood-commons/scafctl)
(v0.49.0+) powers a single-source Go CI workflow across local terminals, GitHub
Actions, and Tekton, daemonless CI image builds and keyless OIDC signing with
official `oci` and `cosign` plugins, and live AI schema validation via
`scafctl mcp serve`.

---

## 1. One Go CI Definition, Three Environments

Instead of maintaining separate bash scripts inside `.github/workflows/`, Tekton
`Task` YAML, and a local `Makefile`,
[`ci/go-ci/actions.yaml`](https://github.com/oakwood-commons/sln-agentic-code/blob/main/ci/go-ci/actions.yaml)
defines the entire Go action [DAG](/docs/reference/glossary.md#dag) once behind
simple `-r key=value` parameters:

<div class="bp-flow" role="region" aria-label="One portable scafctl Go CI file used across three environments">
  <div class="bp-flow-row cols-3-plain">
    <div class="bp-flow-node">
      <span class="bp-flow-step">ENV 01 // LAPTOP</span>
      <span class="bp-flow-title">Local Terminal</span>
      <span class="bp-flow-desc"><code>scafctl run action ci -f ci/go-ci/actions.yaml</code></span>
    </div>
    <div class="bp-flow-node">
      <span class="bp-flow-step">ENV 02 // GITHUB</span>
      <span class="bp-flow-title">GitHub Actions</span>
      <span class="bp-flow-desc"><code>ci/github-actions/ci.yml</code></span>
    </div>
    <div class="bp-flow-node">
      <span class="bp-flow-step">ENV 03 // KUBERNETES</span>
      <span class="bp-flow-title">Tekton v1 Pipeline</span>
      <span class="bp-flow-desc"><code>ci/tekton/go-ci-{task,pipeline}.yaml</code></span>
    </div>
  </div>
  <div class="bp-flow-arrow-v" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg><span class="bp-flow-cond">All three invoke the same DAG</span><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg></div>
  <div class="bp-flow-node is-box">
    <span class="bp-flow-step" style="text-align:center;">SINGLE SOURCE // ci/go-ci/actions.yaml</span>
    <div class="bp-flow-node is-center">
      <span class="bp-flow-step">SETUP</span>
      <span class="bp-flow-title"><code>install-tools</code></span>
      <span class="bp-flow-desc">Detects OS/arch (Linux, macOS, Windows) and ensures Go 1.26+, <code>golangci-lint</code> &amp; <code>gosec</code>.</span>
    </div>
    <div class="bp-flow-arrow-v" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg><span class="bp-flow-cond">Parallel deterministic gates</span><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg></div>
    <div class="bp-flow-pills">
      <span>fmt-check (gofmt)</span>
      <span>vet (go vet)</span>
      <span>lint (golangci-lint)</span>
      <span>gosec (security)</span>
      <span>test (-race + coverage)</span>
    </div>
    <div class="bp-flow-arrow-v" aria-hidden="true"><svg viewBox="0 0 24 24" fill="none" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 5v14M6 13l6 6 6-6"/></svg></div>
    <div class="bp-flow-node is-center is-mint">
      <span class="bp-flow-step">FINAL ARTIFACT</span>
      <span class="bp-flow-title"><code>build</code> (<code>go build -trimpath</code>)</span>
      <span class="bp-flow-desc">Compiles only when every lint, security, race, and coverage check passes.</span>
    </div>
  </div>
</div>

### Supported Parameters (`-r key=value`)

| Parameter | Default | Description |
|---|---|---|
| `workdir` | `"."` | Go module directory to test and build |
| `tools_bin` | `"<cwd>/.tool/bin"` | Directory where missing CI tools (`go`, `golangci-lint`, `gosec`) are installed (relative overrides normalize to absolute paths) |
| `build_pkg` | `"./..."` | Package pattern passed to `go build` |
| `output_bin` | `""` | Optional binary output path (`go build -o`) |
| `min_coverage` | `70` | Minimum total statement coverage (`0` disables threshold) |
| `go_version` | `"1.26.11"` | Pinned Go version installed into `tools_bin/go-sdk` if Go 1.26+ is missing |
| `golangci_lint_version` | `"2.15.0"` | Pinned `golangci-lint` version installed into `tools_bin` if missing |
| `gosec_version` | `"2.30.0"` | Pinned `gosec` security scanner version installed into `tools_bin` if missing |
| `race` | `true` | Run `go test -race` when a C compiler and supported OS/arch are present |
| `run_lint` | `true` | Run pinned `golangci-lint` |
| `run_gosec` | `true` | Run pinned `gosec` security scanner |

### Copy-Paste Adapters

{{< tabs >}}
{{< tab "Local CLI" >}}

~~~shell
# Run full Go CI (with -a action shorthand and positional key=value parameters)
scafctl run action -a ci -f ./ci/go-ci/actions.yaml workdir=examples/go-app

# Run only lint and test during inner-loop coding
scafctl run action -a lint -a test -f ./ci/go-ci/actions.yaml workdir=examples/go-app

# Visualize the parallel action dependency graph directly
scafctl render --action-graph -f ./ci/go-ci/actions.yaml

# Validate schema/lint rules and run sandboxed functional tests
scafctl validate -f ./ci/go-ci/actions.yaml
scafctl test -f ./ci/go-ci/actions.yaml
~~~

{{< /tab >}}
{{< tab "GitHub Actions" >}}

Copy [`ci/github-actions/ci.yml`](https://github.com/oakwood-commons/sln-agentic-code/blob/main/ci/github-actions/ci.yml)
to `.github/workflows/ci.yml` in your Go repository:

~~~yaml
- name: Run portable Go CI via scafctl
  run: |
    scafctl run action ci -f ./ci/go-ci/actions.yaml \
      -r workdir=. \
      -r build_pkg=./... \
      -r min_coverage=70
~~~

{{< /tab >}}
{{< tab "Tekton" >}}

Apply [`ci/tekton/go-ci-task.yaml`](https://github.com/oakwood-commons/sln-agentic-code/blob/main/ci/tekton/go-ci-task.yaml)
and [`ci/tekton/go-ci-pipeline.yaml`](https://github.com/oakwood-commons/sln-agentic-code/blob/main/ci/tekton/go-ci-pipeline.yaml):

~~~shell
kubectl apply -f ci/tekton/go-ci-task.yaml
kubectl apply -f ci/tekton/go-ci-pipeline.yaml
~~~

{{< /tab >}}
{{< /tabs >}}

> [!NOTE]
> **Splitting large pipelines with `compose:` & custom filenames:** When a
> `scafctl` solution outgrows a single file, add `compose: [resolvers.yaml,
> actions.yaml, tests.yaml]` and inspect the merged document via `scafctl render
> --effective -o yaml`. Teams standardizing on extra task filenames alongside
> `solution.yaml` and `actions.yaml` can also register
> `discovery.additionalFileNames` in `scafctl` config for automatic directory
> discovery.

### Scaffolding `actions.yaml`, GitHub Actions & Tekton Wrappers

Adding portable CI to a brand-new repository takes two steps:

1. **Scaffold a valid `actions.yaml` (or drop in `go-ci`):**
   - For a Go service, run `scafctl run solution agentic-code -a init-repo
     repo_dir=/path/to/repo`, which writes `AGENTS.md`, `REVIEW.md`,
     `.github/copilot-instructions.md`, and `ci/go-ci/actions.yaml` in one step.
   - For a custom polyglot or release workflow, generate a schema-valid starter
     file via `scafctl new solution` (or ask your AI harness to call the
     `scaffold_solution` MCP tool):
     ~~~shell
     scafctl new solution repo-ci \
       -d "Portable build, test, and lint workflow" \
       --features parameters,resolvers,actions,tests \
       --providers exec,metadata \
       --output-file actions.yaml
     ~~~
2. **Keep GitHub Actions & Tekton as thin 10-line wrappers:** Both
   `.github/workflows/ci.yml` and your Tekton v1 `Task` (`ci/tekton/go-ci-task.yaml`)
   simply check out the repo, ensure `scafctl` is on `PATH` (either cached or
   pre-baked into your runner image), and execute `scafctl run action -a ci` for
   a root `actions.yaml` (or `scafctl run action -a ci -f ./ci/go-ci/actions.yaml`
   when using `init-repo`'s `ci/go-ci/actions.yaml` path without a root
   forwarding `actions.yaml`). Every linter upgrade, coverage threshold, or new
   security gate takes effect locally, on GitHub, and in Kubernetes on the same
   commit.

---

## 2. Daemonless CI Images (`provider: oci`) & Keyless Signing (`provider: cosign`)

Downloading Go, `golangci-lint`, `gosec`, and `scafctl` at the start of every
ephemeral Tekton pod wastes minutes, while running Docker-in-Docker (`dind`) or
privileged build containers inside Kubernetes creates cluster security risks.
`scafctl` solves both with two official catalog plugins (`oci` and `cosign`)
requiring **zero Docker daemon, zero external `cosign` CLI, and zero shell
scripts**.

### Baking Pre-Warm CI Images (`provider: oci`, `-a bake-ci-image`)

Add an explicit Linux staging step (`stage-linux-ci-tools`, which downloads the
pinned `linux/amd64` release binaries into `./.tool/linux-amd64/` regardless of
whether the caller's host OS is macOS, Windows, or Linux) paired with an opt-in
`explicit: true` action (`bake-ci-image`) using `provider: oci` (powered by
embedded `go-containerregistry`). Operations include `mutate`, `append`, `copy`,
`index`, `push-artifact`, `tag`, `digest`, `manifest`, and `validate`:

~~~yaml
      stage-linux-ci-tools:
        displayName: Stage Linux amd64 CI Binaries
        description: Download pinned linux/amd64 scafctl, golangci-lint, and gosec binaries for container baking
        explicit: true
        provider: exec
        inputs:
          env:
            SCAFCTL_VER: "0.49.0"
            LINT_VER:
              rslvr: golangci_lint_version
            GOSEC_VER:
              rslvr: gosec_version
          command: |
            set -e
            OUT="./.tool/linux-amd64"
            mkdir -p "$OUT"
            TMP_DIR="$(mktemp -d)"
            trap 'rm -rf "$TMP_DIR"' EXIT
            curl -fsSL "https://github.com/oakwood-commons/scafctl/releases/download/v${SCAFCTL_VER}/scafctl_${SCAFCTL_VER}_Linux_x86_64.tar.gz" -o "${TMP_DIR}/scafctl.tar.gz"
            tar -xzf "${TMP_DIR}/scafctl.tar.gz" -C "$TMP_DIR"
            cp "${TMP_DIR}/scafctl" "${OUT}/scafctl"
            curl -fsSL "https://github.com/golangci/golangci-lint/releases/download/v${LINT_VER}/golangci-lint-${LINT_VER}-linux-amd64.tar.gz" -o "${TMP_DIR}/lint.tar.gz"
            tar -xzf "${TMP_DIR}/lint.tar.gz" -C "$TMP_DIR"
            cp "${TMP_DIR}/golangci-lint-${LINT_VER}-linux-amd64/golangci-lint" "${OUT}/golangci-lint"
            curl -fsSL "https://github.com/securego/gosec/releases/download/v${GOSEC_VER}/gosec_${GOSEC_VER}_linux_amd64.tar.gz" -o "${TMP_DIR}/gosec.tar.gz"
            tar -xzf "${TMP_DIR}/gosec.tar.gz" -C "$TMP_DIR"
            cp "${TMP_DIR}/gosec" "${OUT}/gosec"
            chmod 0755 "${OUT}/scafctl" "${OUT}/golangci-lint" "${OUT}/gosec"

      bake-ci-image:
        displayName: Bake Daemonless CI Runner Image
        description: Layer pinned linux/amd64 scafctl, golangci-lint, and gosec binaries onto a base image without Docker
        explicit: true
        provider: oci
        dependsOn:
          - stage-linux-ci-tools
        inputs:
          operation: mutate
          ref: registry.access.redhat.com/ubi9/go-toolset:latest
          dst:
            expr: "_.ci_image_repo + ':' + _.ci_image_tag"
          platform: linux/amd64
          layer_root: /usr/local/bin
          layer_mode: "0755"
          layers:
            - ./.tool/linux-amd64/scafctl
            - ./.tool/linux-amd64/golangci-lint
            - ./.tool/linux-amd64/gosec
          env:
            GOWORK: "off"
          labels:
            org.opencontainers.image.title: go-ci-runner
~~~

Build and push the runner image from any laptop or unprivileged CI pod:

~~~shell
scafctl run action -a bake-ci-image ci_image_repo=ghcr.io/your-org/go-ci-runner ci_image_tag=v1.0.0
~~~

Point your Tekton `Task` parameter `go-image` at that digest-pinned image and
every `TaskRun` starts `scafctl run action -a ci` instantaneously with zero
network tool downloads.

### Keyless OIDC Artifact & Blob Signing (`provider: cosign`)

Pair `provider: oci` (or `scafctl package solution`) with the official `cosign`
plugin (`provider: cosign`, powered by embedded Sigstore, Fulcio, and Rekor
libraries) to sign OCI artifacts and sign/verify standalone release blobs
declaratively:

- **Supported operations:** `sign` for OCI images and catalog artifacts by
  immutable `@sha256:...` digest (storing signatures as OCI 1.1 referrers with
  optional Rekor transparency-log entries), plus `sign-blob` and `verify-blob`
  for standalone binaries, checksums, archives, and SBOMs.
- **Keyless OIDC by default:** When `key` is omitted (`keyless: true`) alongside
  explicit `fulcio_url` and `rekor_url` endpoints, `cosign` uses ambient
  workload identity tokens in GitHub Actions or Kubernetes (or sources an OIDC
  token from a configured `scafctl` auth handler via `oidc_handler`).
- **Generic `<binaryName>` registry config auto-discovery:** Both `oci` and
  `cosign` automatically discover registry credentials stored under the invoking
  `<binaryName>` config path (`ProviderConfig.BinaryName`, reading `scafctl
  catalog login` credentials alongside standard container registry keychains), so
  custom-named or embedded `scafctl` distributions authenticate to private OCI
  registries without wrapper scripts.

~~~yaml
      sign-ci-image:
        displayName: Sign Baked CI Image via Keyless OIDC
        explicit: true
        provider: cosign
        dependsOn:
          - bake-ci-image
        inputs:
          operation: sign
          keyless: true
          fulcio_url: https://fulcio.sigstore.dev
          rekor_url: https://rekor.sigstore.dev
          ref:
            expr: "_.ci_image_repo + '@' + __actions['bake-ci-image'].results.digest"
~~~

---

## 3. `scafctl` v0.49.0 Workflow, Security & CLI Highlights

`scafctl` v0.49.0 adds capabilities that tighten multi-solution composition,
config management, CI diagnostics, API sandboxing, and CLI ergonomics:

| Capability | What It Does |
|---|---|
| **Nested `provider: solution` `--dry-run`** | Composing child solutions (`provider: solution` with selective `actions` or `resolvers`) propagates `--dry-run` (`WhatIf`) recursively into child workflows so you can preview full multi-solution plans safely before mutating anything. |
| **Offline child-solution lint rules** | `scafctl lint` and `scafctl validate` inspect local and catalog child solutions statically inside an `os.Root` boundary (with linear-time cycle protection across `A -> B -> A` child graphs), catching `solution-input-missing`, `solution-input-unknown`, `solution-target-unknown`, and `solution-source-unresolved` (alongside `invalid-provider-input-type` and `resolver-cycle`) before runtime. |
| **Declarative `file` `operation: merge`** | `provider: file` supports `operation: merge` (`format: json` or `yaml`, plus line-deduplicated text merges with `backup: true`), deep-merging keys like MCP servers or harness rules into existing config files without brittle regex or manual unmarshal steps. |
| **Redacted buffered `stdout`/`stderr` on failure** | Quiet actions keep CI logs clean while green, and if an action fails, `scafctl` automatically surfaces its buffered `stdout` and `stderr` with known secret values redacted so failures are diagnosable on the first run. |
| **`scafctl serve` API sandboxing defaults** | Running `scafctl serve` enforces defense-in-depth defaults (`apiServer.sandbox` and `apiServer.plugins`): `exec` provider calls are **denied by default**, filesystem access is jailed to the workspace directory via Go's kernel-backed `os.Root` handle, external bundle plugins are disabled by default (`allowExternal: false`), and preloaded official plugins stay pinned in the pool across idle sweeps. |
| **`--show-execution` `providerVersion` provenance** | Passing `--show-execution` records the exact `providerVersion` alongside phase timing and dependency metadata inside `__execution` output for auditable CI and release logs. |
| **Streamlined v0.49.0 CLI commands** | Inspect the current directory's solution with `scafctl get solution .`, render action or dependency graphs directly via `scafctl render` (`--effective`, `--action-graph`), inspect auth plugins via `scafctl get auth-handler` and `scafctl auth token list`, search remote/local OCI catalogs with `scafctl catalog search`, and manage plugins from one command group (`scafctl plugins` and `scafctl plugins search`). |

---

## 4. Wiring `scafctl mcp serve` for AI Authoring

When AI agents write YAML from memory, people say they "hallucinate" fields,
when really they just lack schema [context](/docs/reference/glossary.md#context)
and a [deterministic](/docs/reference/glossary.md#deterministic) validator to
test their drafts against. `scafctl` solves both with its built-in Model Context
Protocol ([MCP](/docs/reference/glossary.md#mcp)) server (`scafctl mcp serve`),
already configured by `agentic-code` in both OpenCode (`opencode.jsonc`) and
Antigravity (`~/.gemini/config/mcp_config.json`) (or generated in any project via
`scafctl mcp init`):

{{< tabs >}}
{{< tab "OpenCode (opencode.jsonc)" >}}

~~~json
{
  "mcp": {
    "servers": {
      "scafctl": {
        "type": "local",
        "command": ["scafctl", "mcp", "serve"]
      }
    }
  }
}
~~~

{{< /tab >}}
{{< tab "Antigravity / Claude / Cursor (mcpServers)" >}}

~~~json
{
  "mcpServers": {
    "scafctl": {
      "command": "scafctl",
      "args": ["mcp", "serve"]
    }
  }
}
~~~

*(Strict JSON format used in `~/.gemini/config/mcp_config.json`,
`.cursor/mcp.json`, and `claude_desktop_config.json`; `.vscode/mcp.json` uses the
same `"command"` + `"args"` fields under top-level `"servers"`.)*

{{< /tab >}}
{{< /tabs >}}

### Most Useful `scafctl` MCP Tools (v0.49.0)

| When You Ask the AI To... | MCP Tool It Calls |
|---|---|
| Generate a guaranteed-valid starter `actions.yaml` or `solution.yaml` | `scaffold_solution` |
| Check valid fields on `solution`, `resolver`, `workflow`, or `action` | `explain_kind` / `get_solution_schema` |
| Inspect exact inputs/outputs of `oci`, `cosign`, `file`, `solution`, `exec`, or `github` | `get_provider_schema` / `list_official_providers` |
| Discover stored secret names/types for `{scrt: <name>}` refs without decrypting values | `secrets_list` |
| Check active auth handlers and cached OAuth/OIDC tokens | `list_auth_handlers` / `auth_list_tokens` |
| Search local and remote OCI catalogs for reusable solutions or plugins | `catalog_search` / `catalog_list_plugins` |
| Test a CEL expression or Go template before saving | `evaluate_cel` / `validate_expression` |
| Lint a solution (including offline `solution-*` child-solution checks) | `lint_solution` / `explain_lint_rule` |
| Debug a full resolver chain or isolate one resolver (`resolver` param) | `preview_resolvers` |
| WhatIf dry-run a full workflow or targeted `-a` subset (`actions` param, nested child dry-run) | `dry_run_solution` / `preview_action` |
| Package a bundle or run `spec.testing.cases` in isolated temp sandboxes | `package_solution` / `run_solution_tests` |

---

## 5. Connecting Jira User Stories via MCP {#jira-mcp}

If your team tracks work in **Jira**, connect Atlassian's official OAuth 2.1 MCP
server alongside `scafctl` in OpenCode (`~/.config/opencode/opencode.jsonc`; for
Antigravity `agy`, add the remote server entry under `"mcpServers"` in
`~/.gemini/config/mcp_config.json`):

~~~jsonc
{
  "mcp": {
    "servers": {
      "scafctl": {
        "type": "local",
        "command": ["scafctl", "mcp", "serve"]
      },
      "atlassian": {
        "type": "remote",
        "url": "https://mcp.atlassian.com/v2/mcp"
      }
    }
  }
}
~~~

Once authenticated via your browser (`opencode mcp auth atlassian` if not
prompted automatically), the `create-issue`, `jira-issues`, `planner`, and
`work-herd` skills work with Jira tickets in plain English:
- **Creating a Jira ticket:** *"Create a Jira ticket in PROJ for optional
  expiring promo links..."*
- **Skeptical triage & planning:** *"Have a look at PROJ-123 and come up with a
  detailed plan to implement it."*
- **Parallel Herdr sprint planning:** *"Look at my open Jira tickets in PROJ for
  the current sprint and come up with a Herdr plan."*
