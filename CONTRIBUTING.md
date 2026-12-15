# BAML v0 Archive & Release Notes

This is the archive for BAML v0, a DSL to make getting structured outputs easy.

Code has been preserved here, as are release workflows. Release tags are duplicated here, but the monorepo [BoundaryML/baml](https://github.com/BoundaryML/baml) remains authoritative as the distribution channel for release artifacts, since e.g. the Go bridge is directly referenced by the monorepo.

## Release Automation Checklist

Future updates to BAML v0 will be published from this repo, although release automation needs to be updated for the following artifacts:

- **Python package (`baml-py`)**: PyPI OIDC Trusted Publisher needs to point from `BoundaryML/baml@canary` to `BoundaryML/baml0@main` (`release.yml`, `release` environment).
- **TypeScript / Node.js packages (`@boundaryml/baml` + 8 platform packages)**: npm OIDC Trusted Publishing needs to point from `BoundaryML/baml` to `BoundaryML/baml0` (`release.yml`, `release` environment) for all 9 packages.
- **Rust crates (`baml`, `baml-cli`, `baml-macros`, `baml-sys`)**: configure `CARGO_REGISTRY_TOKEN` in the `release` environment on `BoundaryML/baml0`.
- **Go module (`github.com/boundaryml/baml`) and GitHub Release binaries (`baml-cli`, `libbaml_cffi`, `playground-dist`)**: `create-release-tag` and `publish-to-github` currently use `GITHUB_TOKEN`, which only writes to `BoundaryML/baml0`. They need a cross-repo token with `contents: write` on `BoundaryML/baml` to publish `<VERSION>` / `v<VERSION>` tags and release assets to the monorepo (which Go, Rust `baml-sys`, VS Code, JetBrains, Zed, and `playground-server` download from).
- **VS Code & Open VSX extensions (`Boundary.baml-extension`)**: configure `VSCODE_PAT` and `OVSX_PAT` in the `release` environment on `BoundaryML/baml0`.
- **JetBrains plugin (`com.boundaryml.jetbrains_ext`)**: configure `SAM_INTELLIJ_PLATFORM_PUBLISH_TOKEN` in the `release` environment on `BoundaryML/baml0`.
- **Zed extension (`baml`)**: configure `SAM_BAML_ZED_GITHUB_TOKEN` as a repository secret on `BoundaryML/baml0` (used by `sync-zed-repository` in `primary.yml` and `publish-zed-release.reusable.yaml`).

In addition, before cutting a release from `BoundaryML/baml0`, GitHub Actions, the `release` environment, and Blacksmith runners (or GitHub-hosted equivalents) need to be enabled, and remaining `canary` branch checks in the workflows/actions (`release.yml`, `primary.yml`, `setup-java`, `setup-mise`, `publish-zed-release.reusable.yaml`, etc.) need to be updated to `main`.

## `BoundaryML/baml` Repository & Release Dependencies

For **user source code**, the **Go module/CLI** is the **only** v0 surface whose repo path (`github.com/boundaryml/baml`) is baked directly into user code, `go.mod`, and Dockerfiles.

However, **five other shipped v0 components** have a hard live runtime dependency on **`BoundaryML/baml` GitHub Releases** (`releases/download` or `/releases/tags`). Those don't require *user code* edits to point future releases at `baml0`, **but** existing/un-upgraded installs (and cross-version IDE syncing) will break unless historical—and in some cases new—v0 release assets remain on `BoundaryML/baml`.

### 1. Hard dependency in user code (cannot move to `baml0` without user edits)

- **Go bridge & Go CLI (`github.com/boundaryml/baml`)**
  - **Module path:** [go.mod](./go.mod#L1) declares `module github.com/boundaryml/baml`. Every user's `go.mod` has `require github.com/boundaryml/baml v0.xxx.x`.
  - **Generated & user imports:** [runtime.go.j2](./engine/generators/languages/go/src/_templates/runtime.go.j2#L5-L20) (and the other Go templates under `engine/generators/languages/go/`) import `github.com/boundaryml/baml/engine/language_client_go/pkg` (and `pkg/cffi`). User code also imports that path directly for `ClientRegistry`, `TypeBuilder`, `Collector`, `OnTick`, media types, etc.
  - **CLI installs & Dockerfiles:** Users install the CLI via `go install github.com/boundaryml/baml/baml-cli@<ver>` ([baml-cli/main.go](./baml-cli/main.go#L6), [baml/main.go](./baml/main.go#L6)).
  - **Runtime FFI download:** [lib_common.go](./engine/language_client_go/baml_go/lib_common.go#L36) & [#L476-L477](./engine/language_client_go/baml_go/lib_common.go#L476-L477) hardcode `githubRepo = "boundaryml/baml"` to fetch `libbaml_cffi` + `.sha256` from `https://github.com/boundaryml/baml/releases/download/<version>/...` during `init()`.
  - **Impact:** Unlike v1 (which mirrors Go to `github.com/boundaryml/baml-go`), publishing new v0 Go releases under `github.com/boundaryml/baml0` requires every Go user to update `go.mod`, rewrite direct imports, update `go install` commands/Dockerfiles, and regenerate `baml_client`. (You could only avoid user edits by keeping `v0.x.y` tags—or a minimal Go mirror tag—on `BoundaryML/baml`, or using a vanity domain, which still requires a one-time user update.)

### 2. Hard live dependency on `BoundaryML/baml` GitHub Releases (no user *code* edit needed for new releases, but breaks shipped installs / version-sync if releases disappear or move)

| Component | Hardcoded URL / Repo | What it fetches at runtime | Migration caveat |
|---|---|---|---|
| **Rust v0 SDK (`baml-sys` on crates.io)** | [loader.rs](./languages/rust/baml-sys/src/loader.rs#L23), [download.rs](./languages/rust/baml-sys/src/download.rs#L25) (`boundaryml/baml`) | `https://github.com/boundaryml/baml/releases/download/<version>/<libbaml_cffi>` (+ `.sha256`) on first run | New crates.io versions can switch `GITHUB_REPO` to `boundaryml/baml0` transparently (crate name `baml`/`baml-sys` doesn't change). **All already-published versions** still require their `libbaml_cffi` assets on `BoundaryML/baml`. |
| **VS Code / Cursor v0 extension** | [constants.ts](./typescript/apps/vscode-ext/src/plugins/language-server-client/cli-downloader/constants.ts#L1), [download.ts](./typescript/apps/vscode-ext/src/plugins/language-server-client/cli-downloader/download.ts#L32-L33) | `https://github.com/BoundaryML/baml/releases/download/<gen_version>/baml-cli-...` | **Cross-version trap:** `syncExtensionToGeneratorVersion` makes *already-installed* extensions fetch whatever version is in `generators.baml` from `BoundaryML/baml`. If a user bumps `generators.baml` to a `baml0`-only release before updating the extension, download fails (and vice versa: a `baml0`-only updated extension breaks older pinned `generators.baml` versions unless it falls back to `BoundaryML/baml` or old releases are mirrored). |
| **JetBrains v0 plugin** | [DownloadConfig.kt](./jetbrains/src/main/kotlin/com/boundaryml/jetbrains_ext/cli_downloader/DownloadConfig.kt#L7), [CliDownloader.kt](./jetbrains/src/main/kotlin/com/boundaryml/jetbrains_ext/cli_downloader/CliDownloader.kt#L78-L79) | `https://github.com/BoundaryML/baml/releases/download/<gen_version>/baml-cli-...` | Same generator-version-sync caveat as VS Code. |
| **Zed v0 extension** | [engine/zed/src/lib.rs](./engine/zed/src/lib.rs#L24-L71) (`GITHUB_REPO = "BoundaryML/baml"`) | `github_release_by_tag_name("BoundaryML/baml", EXTENSION_VERSION)` → `baml-cli-<version>-<target>` | New Zed extension versions can switch to `BoundaryML/baml0` (no user code change); existing Zed installs stay pinned to their matching tag on `BoundaryML/baml`. |
| **v0 Playground Server** (embedded in `baml-cli` / LSP) | [engine/playground-server/src/server.rs](./engine/playground-server/src/server.rs#L79), [#L118](./engine/playground-server/src/server.rs#L118) (`GITHUB_REPO = "BoundaryML/baml"`) | `https://api.github.com/repos/BoundaryML/baml/releases/tags/<version>` → `playground-dist-<version>.tar.gz` | New `baml-cli` releases can switch to `BoundaryML/baml0`; already-shipped `baml-cli` binaries require their `playground-dist-<version>.tar.gz` on `BoundaryML/baml`. |

### 3. Verified **no** live repo dependency (cleanly publishable from `baml0`)

- **Python (`baml-py` on PyPI)**: Native wheels are self-contained (`maturin`); no runtime GitHub fetch.
- **TypeScript / Node (`@boundaryml/baml`, `@boundaryml/baml-<platform>`, `@boundaryml/baml-nextjs-plugin` on npm)**: Prebuilt NAPI binaries ship as npm optional dependencies; no runtime GitHub fetch.
- **Ruby (`baml` gem)**: `BoundaryML/baml` only appears in `spec.homepage` metadata (and Ruby publishing is already commented out in [release.yml](./.github/workflows/release.yml#L382-L410)).
- **OpenAPI / REST (`baml-cli serve`)**: Only returns a cosmetic `documentation_url` string pointing to `engine/baml-runtime/src/cli/serve/error.rs` on GitHub ([error.rs](./engine/baml-runtime/src/cli/serve/error.rs#L152)).

### Practical takeaway

- **Only Go** forces user-code changes if moved off `github.com/boundaryml/baml`.
- For everything else (Rust `baml-sys`, VS Code, JetBrains, Zed, Playground Server), migrating future builds/releases to `BoundaryML/baml0` requires **no user code changes** as long as:
  1. Existing historical `0.x.y` GitHub Releases stay up on `BoundaryML/baml` (do not delete them), and
  2. For VS Code & JetBrains, either the updated extensions fall back from `baml0` → `baml` for older pinned versions (or `baml0` also mirrors `baml-cli-*` releases back to `BoundaryML/baml` so un-upgraded extensions don't 404 when a user bumps `generators.baml`).

---

# Contributing to BAML

Thanks for your interest in contributing to BAML! We appreciate all the help we
can get in making it the best way to build any AI agents or applications.

Please join our [Discord](https://discord.gg/BTNBeXGuaS) and introduce yourself
in the `#contributing` channel. Let us know what you're interested in working
on, and we can help you get started.

# AI Usage

We welcome and encourage contributors to use AI to support BAML development.
However, be warned that due to excessive spam on our repo, robot-generated
**drive-by pull requests will be rejected**.

Please remember that BAML is maintained by humans and is used in production
for a wide range of critical use cases. We expect our contributors to be
thoughtful about their work and engage with us, either in our Discord or on
the issue or pull request.

# Getting Started

See [README-DEV.md](./README-DEV.md) for environment setup (via
[mise](https://mise.jdx.dev/) and `./scripts/setup-dev.sh`), the development
workflow, and how to run tests. In short:

```bash
curl https://mise.run | sh   # install mise
./scripts/setup-dev.sh       # install Rust and everything else
```

Rust changes go in the `engine/` workspace — run `cargo test --lib`
there before submitting, and format with:

```bash
cargo fmt -- --config imports_granularity="Crate" --config group_imports="StdExternalCrate"
```
