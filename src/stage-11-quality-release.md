# Stage 11: Quality, Packaging, And Release

## Goal

Move from "it works on my machine" to repeatable quality: tests, documentation, CI, packaging, versioning, observability, and release discipline.

## Prerequisites

- At least one working Rust application.
- Cargo basics.
- Git basics.
- Familiarity with your target platform.

## What you need to know

### Testing layers

Use the cheapest test that proves the behavior:

- unit tests for pure logic;
- integration tests for public behavior;
- CLI tests for process behavior;
- database tests for persistence contracts;
- property tests for broad input spaces;
- snapshot tests for stable formatted output;
- manual exploratory tests for UI and platform behavior.

### Documentation

Documentation is part of application quality:

- README for users and contributors;
- `--help` output for CLIs;
- sample configuration files;
- generated API docs for libraries;
- changelog for releases;
- architecture notes for future maintainers.

Rustdoc can run sample code as documentation tests, which helps keep docs honest.

### Linting and formatting

Use:

```powershell
cargo fmt --check
cargo clippy --workspace --all-targets --all-features
cargo test --workspace --all-features
```

Treat warnings seriously in application code. The compiler and Clippy are part of your review process.

### Packaging

Packaging depends on the app type:

- CLI: release binaries, shell completions, man pages, package managers.
- Web service: container image, systemd unit, deployment config.
- Desktop: installers, icons, signing, updater.
- Library: crates.io metadata, docs.rs docs, semver discipline.

### Observability

Production applications need signals:

- logs;
- structured traces;
- metrics;
- health checks;
- crash reports;
- useful error messages.

Build these before the app is painful to debug.

## Design decisions

- What platforms are supported?
- What is the minimum supported Rust version?
- What commands must pass before release?
- How are releases versioned?
- How can users diagnose failures?
- How can you reproduce a reported bug?

## Common traps

- Relying only on manual testing.
- Publishing without checking package contents.
- Changing config formats without migration notes.
- Logging secrets.
- Treating warnings as harmless background noise.
- Shipping binaries, APIs, or web builds with no version or release notes.

## Build something useful: Release-ready finance system

Take the personal finance tracker system and make it something another developer could run: CLI, TUI, desktop app, API, database migrations, and web app.

### What it should do

- Provide `--help` and `--version` for CLI tools.
- Include a README with install, usage, sample commands, and troubleshooting.
- Run Rust checks, API tests, and web tests in CI.
- Package release binaries for CLI/TUI tools and the desktop app.
- Build the web app for deployment.
- Generate a changelog or release notes.
- Include sample input files where useful.

### Beginner-friendly V1

Add `--help`, `--version`, README usage commands, and a local check command list for the Rust workspace.

### Useful V2

Add CI, integration tests, web build checks, release notes, packaged binaries, and deployment notes.

### Shape of the project

```text
.
  README.md
  CHANGELOG.md
  Cargo.toml
  crates/
  apps/
  src/
  tests/
  budget-web/
  .github/workflows/
```

If the app is a workspace, make sure CI runs checks across the workspace. If it has a web app, run its tests and production build too. If it uses test fixtures, keep them small and deterministic.

### How to approach it

Pretend the user is not you. Remove assumptions about your machine, paths, environment variables, current directory, local database, and running ports. Then write the docs and tests that would let someone else understand failures.

Use release tooling only after basic quality gates are reliable. A fancy release pipeline for an untested app does not help.

### Rust you practice

- Integration testing.
- Documentation discipline.
- Cargo package metadata.
- Web build and deployment checks.
- CI commands.
- Release artifacts and versioning.

### Done criteria

- A fresh clone can run the documented checks.
- `cargo package` succeeds for publishable crates.
- the web app builds for production.
- Release notes explain user-visible changes.
- CI catches formatting, lint, and test failures.
- CLI binaries report their version.

## More Apps To Build

- Add CI checks to an existing app.
- Add `--version`, `--help`, and shell completions to a CLI.
- Create a release checklist for a desktop app.
- Add structured tracing to a web service.
- Write integration tests that use temporary directories and isolated databases.

## References

- [Cargo test command](https://doc.rust-lang.org/cargo/commands/cargo-test.html)
- [Cargo package command](https://doc.rust-lang.org/cargo/commands/cargo-package.html)
- [Cargo publish command](https://doc.rust-lang.org/cargo/commands/cargo-publish.html)
- [rustdoc documentation tests](https://doc.rust-lang.org/rustdoc/write-documentation/documentation-tests.html)
- [Clippy documentation](https://doc.rust-lang.org/clippy/)
- [GitHub Actions: building and testing Rust](https://docs.github.com/en/actions/tutorials/build-and-test-code/rust)
- [tracing documentation](https://docs.rs/tracing/latest/tracing/)
- [dist documentation](https://axodotdev.github.io/cargo-dist/book/introduction.html)
