# Changelog

## Unreleased

- Native artifact publishing is now immutable and version-aware: the plan
  skips addons whose sidecar already pins every target for the current
  version, existing release assets are reused instead of rebuilt or
  overwritten, sidecar-only pushes no longer re-trigger the build workflow,
  and a scheduled `Verify native artifacts` workflow checks every published
  asset against its sidecar.
- Refreshed the Windows SHA-256 digests to match the assets currently
  published by the previous workflow runs.

## 2026-12-09 — Native prebuilt artifacts

- Added `xfetch-artifacts.json` to every native effect. Each repository owns
  its native artifact workflow and `scripts/native-artifacts.sh`: it builds
  Linux x86_64/aarch64, macOS x86_64/aarch64 and Windows x86_64, publishes one
  `native-<name>-v<version>` release per effect, and pins each target URL +
  SHA-256 in the sidecar.
- Platform builds are independent: one failed or cancelled target no longer
  fails the whole run, and finalize publishes the targets that succeeded.
- Sidecar updates target `main` through the `native-artifacts/sidecars` bot
  pull request because `main` is protected.
- Updated `serde` to 1.0.230 after the 1.0.229 release was yanked.


- aarch64 macOS artifacts are cross-compiled on the Intel macOS runner, so the
  workflow no longer depends on the constrained macOS arm64 hosted runner
  pool. Sidecar PR creation retries transient GitHub API errors and preserves
  previously published targets for the same version when a run is partial.

## 2026-12-03 — SDK 0.3.2

- Updated the workspace SDK to `xfetch-effect-api` 0.3.2; Rust effects answer
  admin `describe` requests automatically.
- `wasm-python-pulse` 0.2.1 now answers admin `describe` requests.
- Expanded `.gitignore` for Python/build residue and documented the
  dev-branch PR workflow.

## 2026-11-06 — SDK 0.3.1 migration

- Updated the workspace to `xfetch-effect-api` 0.3.1.
- SDK dependencies now resolve from crates.io; the temporary git branch is no
  longer required.
- The JSON protocol remains version 1 and the WIT remains
  `xfetch:runtime@0.1.0`.
- Effect code, manifests and catalog versions are unchanged.

## 2026-11-06 — CI and wasm validation

- Added a `Tests` workflow: fmt, clippy, workspace tests and catalog
  verification on pull requests and on main after merge. It does not build or
  publish release artifacts.
- Validated `wasm-matrix` and `wasm-python-pulse` with their native wasm
  toolchains and runtime checks against xfetch 1.0.3.

## 2026-11-06 — SDK 0.3.0 migration

- Updated the workspace to `xfetch-effect-api` 0.3.0.
- The JSON protocol remains version 1 and the WIT remains
  `xfetch:runtime@0.1.0`.
- Effect code, manifests and catalog versions are unchanged; this is a
  dependency alignment with the core 0.3.0 SDK.

## 2026-11-03 — v1.0.2

Release train v1.0.2 (catalog schema 1, catalog_version 1.0.2).

### Dependency updates

- Updated the workspace lockfile with semver-compatible patches: `serde_json` 1.0.154, `syn` 3.0.9 and `unicode-ident` 1.0.27.
- Updated the security-audit workflow to `actions/checkout` 7.0.1 and the pinned `dtolnay/rust-toolchain` commit.
- No effect code or manifests changed; crate versions remain 0.2.0. The catalog index is unchanged.

### Addon catalog index

- Added root `index.json`, a machine-readable catalog of the four installable effects (`decrypt`, `glitch`, `wasm-matrix`, `wasm-python-pulse`), consumed by `xfetch effects search`.
- Native Rust effects publish their Cargo version and description; wasm guests publish the metadata from their adjacent `xfetch-effect.json`, with `guest_runtime` set to `core` or `component`.
- Added `scripts/generate_catalog.py`, a standard-library-only deterministic generator with `--check` support for CI and local verification.
- No effect code or manifests changed. Crate versions remain 0.2.0.

## 2026-10-24 — Dependency security automation

- Added `.github/workflows/security-audit.yml`: runs `cargo audit` 0.22.2 with `--deny warnings` on push, pull request and a weekly schedule, with actions pinned by commit SHA and no persisted checkout credentials.
- Added weekly Dependabot updates for Cargo dependencies and GitHub Actions (`open-pull-requests-limit: 5`, minor/patch grouped).
- No effect code or assets changed. The current lockfile audits clean (16 crates, 0 vulnerabilities, 0 warnings).

## 2026-09-12 — WebAssembly effects

- Added `wasm-matrix` (Rust core module): deterministic Matrix-style glyph reveal that settles on the original lines with ANSI sequences intact.
- Added `wasm-python-pulse` (Python component): line-by-line reveal with a block-gradient cursor, built with `componentize-py`.
- Added `scripts/ci-wasm.sh` for local builds of both examples.


## 2026-08-19

- Initial release: `decrypt` and `glitch` effects, plus the shared `xfetch-effects-lib` (ANSI-safe tokenizer + reveal helpers) that both effects build on.
