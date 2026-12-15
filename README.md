This is the archive for BAML v0, a DSL to make getting structured outputs easy.

Code has been preserved here, as are release workflows. Release tags are duplicated here but the monorepo `BoundaryML/baml` remains authoritative as the distribution channel for release artifacts, since e.g. the golang bridge is directly referenced by the monorepo.

Future updates to BAML v0 will be published from this repo, although we'll need to update release automation for the following artifacts:

- **Python package (`baml-py`)**: PyPI OIDC Trusted Publisher needs to point from `BoundaryML/baml@canary` to `BoundaryML/baml0@main` (`release.yml`, `release` environment).
- **TypeScript / Node.js packages (`@boundaryml/baml` + 8 platform packages)**: npm OIDC Trusted Publishing needs to point from `BoundaryML/baml` to `BoundaryML/baml0` (`release.yml`, `release` environment) for all 9 packages.
- **Rust crates (`baml`, `baml-cli`, `baml-macros`, `baml-sys`)**: configure `CARGO_REGISTRY_TOKEN` in the `release` environment on `BoundaryML/baml0`.
- **Go module (`github.com/boundaryml/baml`) and GitHub Release binaries (`baml-cli`, `libbaml_cffi`, `playground-dist`)**: `create-release-tag` and `publish-to-github` currently use `GITHUB_TOKEN`, which only writes to `BoundaryML/baml0`. They need a cross-repo token with `contents: write` on `BoundaryML/baml` to publish `<VERSION>` / `v<VERSION>` tags and release assets to the monorepo (which Go, Rust `baml-sys`, VS Code, JetBrains, Zed, and `playground-server` download from).
- **VS Code & Open VSX extensions (`Boundary.baml-extension`)**: configure `VSCODE_PAT` and `OVSX_PAT` in the `release` environment on `BoundaryML/baml0`.
- **JetBrains plugin (`com.boundaryml.jetbrains_ext`)**: configure `SAM_INTELLIJ_PLATFORM_PUBLISH_TOKEN` in the `release` environment on `BoundaryML/baml0`.
- **Zed extension (`baml`)**: configure `SAM_BAML_ZED_GITHUB_TOKEN` as a repository secret on `BoundaryML/baml0` (used by `sync-zed-repository` in `primary.yml` and `publish-zed-release.reusable.yaml`).

In addition, before cutting a release from `BoundaryML/baml0`, GitHub Actions, the `release` environment, and Blacksmith runners (or GitHub-hosted equivalents) need to be enabled, and remaining `canary` branch checks in the workflows/actions (`release.yml`, `primary.yml`, `setup-java`, `setup-mise`, `publish-zed-release.reusable.yaml`, etc.) need to be updated to `main`.
