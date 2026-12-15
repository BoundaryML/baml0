# GitHub Actions - Setup Actions

This directory contains modular setup actions for BAML v0 (`engine/`) workflows. Each action is focused on setting up a specific technology stack, allowing for better composability and caching strategies.

## Available Actions

### engine-setup-node
Sets up Node.js with pnpm for engine workflows.

```yaml
- name: Setup Engine Node.js
  uses: ./.github/actions/engine-setup-node
  with:
    node-version: '22.23.4'          # Optional
    pnpm-version: '9.12.0'           # Optional
    install-dependencies: 'true'     # Optional, default: 'true'
    frozen-lockfile: 'true'          # Optional, default: 'true'
    enable-turbo-cache: 'true'       # Optional, default: 'true'
    turbo-cache-path: '.turbo'       # Optional, default: '.turbo'
```

### engine-setup-rust
Sets up the engine Rust toolchain with caching and optional WASM support (calls `setup-mise` and `setup-protoc`).

```yaml
- name: Setup Engine Rust
  uses: ./.github/actions/engine-setup-rust
  with:
    toolchain: '1.98.0'                          # Optional, default: '1.98.0'
    enable-wasm: 'false'                         # Optional, default: 'false'
    targets: 'x86_64-pc-windows-msvc'           # Optional, space-separated targets
    workspace: 'engine'                         # Optional, default: 'engine'
```

### engine-setup-ruby
Sets up Ruby for engine workflows.

```yaml
- name: Setup Engine Ruby
  uses: ./.github/actions/engine-setup-ruby
  with:
    ruby-version: '3.4'                          # Optional, default: '3.4'
```

### setup-python
Sets up Python with optional uv package manager.

```yaml
- name: Setup Python
  uses: ./.github/actions/setup-python
  with:
    python-version: '3.13'          # Optional, default: '3.13'
    use-uv: 'false'                 # Optional, default: 'false'
    cache: 'true'                   # Optional, default: 'true'
```

### setup-go
Sets up Go with optional `protoc-gen-go` and `goimports`.

```yaml
- name: Setup Go
  uses: ./.github/actions/setup-go
  with:
    go-version: '1.26.10'           # Optional
    install-protoc-gen-go: 'true'   # Optional
    cache: 'true'                   # Optional, default: 'true'
```

### setup-java
Sets up Java 23 with Gradle caching for JetBrains plugin builds.

### setup-mise
Installs `mise` and pinned tools from `mise.toml` (used by `engine-setup-rust` for `wasm-pack`).

### setup-protoc
Installs a pinned `protoc` binary with SHA-256 verification (used by `engine-setup-rust` and `test-rust-sdk.yml`).

### setup-tools
Sets up common development tools and frees disk space on CI runners.
