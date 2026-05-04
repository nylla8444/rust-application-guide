# Stage 0: Toolchain And Setup

## Goal

Set up a Rust environment that makes experimentation cheap and feedback fast.

You are ready to move on when you can create, build, test, format, lint, document, and run a Rust project without looking up the basic commands.

## Prerequisites

- Terminal basics.
- A code editor with Rust language support.
- Git basics.

## What you need to know

### Toolchain

Rust development normally starts with `rustup`, which manages the compiler, Cargo, components, and targets.

Core commands:

```powershell
rustup update
rustup component add rustfmt clippy
cargo new app-name
cargo check
cargo test
cargo run
cargo fmt
cargo clippy
cargo doc --open
```

### Cargo

Cargo is not only a package manager. It is the project layout convention, build tool, test runner, documentation runner, dependency resolver, feature manager, and release helper.

Learn these early:

- `Cargo.toml` package metadata;
- `[dependencies]`, `[dev-dependencies]`, and feature flags;
- `Cargo.lock` for applications;
- binary crates versus library crates;
- workspaces for multi-crate applications;
- profiles for debug and release builds.

### Editor support

Use [rust-analyzer](https://rust-analyzer.github.io/) through your editor. It gives inline compiler feedback, type hints, go-to-definition, and refactoring help. Treat it as part of the Rust toolchain, not an optional extra.

## Design habits to build now

- Run `cargo check` often.
- Commit working states before large refactors.
- Keep `main.rs` small once the app grows.
- Put reusable logic in `lib.rs` and keep CLI/UI code at the edges.
- Use `cargo fmt` instead of debating style.
- Read compiler errors slowly. They often describe the shape the program should have.

## Build something useful: Rust project doctor

Create a small CLI named `project-doctor` that checks whether your local Rust project is ready for development. This is useful every time you open a repo and want a quick answer to "what shape is this project in?"

### What it should do

- Print installed versions for `rustc`, `cargo`, `rustup`, `rustfmt`, `clippy`, and `mdbook` when available.
- Report whether the current directory is a Cargo project, mdBook project, Git repo, or plain folder.
- Run lightweight checks such as `cargo check`, `cargo fmt --check`, and `cargo clippy` only when the relevant project files exist.
- Print a short pass/fail summary that is useful before starting work.
- Suggest the next command to run when something is missing.

### Beginner-friendly V1

Only detect tools and project files. Do not run checks yet.

### Useful V2

Add optional checks behind flags:

- `project-doctor --quick`
- `project-doctor --full`
- `project-doctor --book`

### Shape of the app

Keep it synchronous and simple:

```text
src/
  main.rs      # parse args and print report
  checks.rs    # detect tools, files, and command status
  report.rs    # format human-readable output
```

Use `std::process::Command` to call tools. Do not panic when a tool is missing; represent that as a status.

### Rust you practice

- `Result` for fallible command execution.
- `Option` for tools that may not exist.
- Structs for report data.
- Enums for status: `Found`, `Missing`, `Passed`, `Failed`, `Skipped`.
- Separating command execution from output formatting.

### Done criteria

- Running `project-doctor` outside a project does not fail.
- Running it in this mdBook project detects `book.toml`.
- Missing tools are reported clearly.
- The code has at least unit tests for report formatting.

## More Apps To Build

- Create a `hello-config` binary that reads one argument and prints a formatted message.
- Create a workspace with two crates: a library and a binary using that library.
- Generate local docs for a library crate and open them.

## References

- [Install Rust](https://www.rust-lang.org/tools/install)
- [Rust Documentation](https://doc.rust-lang.org/)
- [The Cargo Book](https://doc.rust-lang.org/cargo/)
- [Cargo workspaces](https://doc.rust-lang.org/cargo/reference/workspaces.html)
- [Cargo features](https://doc.rust-lang.org/cargo/reference/features.html)
- [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)
- [rust-analyzer manual](https://rust-analyzer.github.io/manual.html)
- [mdBook documentation](https://rust-lang.github.io/mdBook/)
