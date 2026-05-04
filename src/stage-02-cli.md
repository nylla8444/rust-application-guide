# Stage 2: Command Line Apps

## Goal

Build command line tools that feel predictable, scriptable, testable, and easy to distribute.

## Prerequisites

- Ownership and `Result`.
- Basic filesystem operations.
- Basic Cargo usage.

## What you need to know

### CLI shape

A good CLI has a clear contract:

- commands and subcommands;
- flags and options;
- positional arguments;
- stdin, stdout, and stderr behavior;
- exit codes;
- machine-readable output when useful;
- useful `--help` text.

Use [clap](https://docs.rs/clap/latest/clap/) for argument parsing. It gives derive-based parsers, subcommands, help output, validation, and shell completion support.

### Error behavior

CLI errors should explain:

- what failed;
- which input or file caused it;
- what the user can do next when possible.

Use `anyhow::Context` in binaries to add human context around lower-level errors.

### Testing CLI tools

Test at two levels:

- pure logic in normal unit tests;
- binary behavior with integration tests.

Useful crates:

- [assert_cmd](https://docs.rs/assert_cmd/latest/assert_cmd/) for running binaries in tests;
- [predicates](https://docs.rs/predicates/latest/predicates/) for checking output;
- [assert_fs](https://docs.rs/assert_fs/latest/assert_fs/) for temporary files and directories;
- [insta](https://docs.rs/insta/latest/insta/) for snapshots when output is structured.

### Project layout

Keep parsing thin:

```text
main.rs -> parse CLI -> call app logic -> print result
lib.rs  -> validate, transform, read, write, compute
```

This makes the app testable without spawning a process for every case.

## Design decisions

- Should output default to human-readable or JSON?
- Should invalid input stop immediately or collect multiple diagnostics?
- Should the app read from stdin when no file is passed?
- Are subcommands clearer than many flags?
- Is the tool intended for people, scripts, or both?

## Common traps

- Printing errors to stdout instead of stderr.
- Panicking for normal user mistakes.
- Making tests depend on the user's real home directory.
- Parsing arguments manually after the CLI grows.
- Mixing output formatting with core logic.

## Build something useful: Personal finance CLI

Create a CLI named `moneylog` for quickly recording and reviewing personal transactions from the terminal. The name is literal: it logs money moving in or out.

### What it should do

- `moneylog add --date 2026-05-01 --amount 120.50 --category food --merchant "Cafe"` records an expense.
- `moneylog income --amount 2500 --source salary` records income.
- `moneylog list` prints recent transactions.
- `moneylog summary --month 2026-05` prints income, expenses, and balance.
- `moneylog export --json` prints machine-readable output.
- `moneylog path` shows where data is stored.

### Beginner-friendly V1

Support only `add`, `list`, and `summary` with JSON storage.

### Useful V2

Add income entries, categories, accounts, date filters, and JSON export.

### Shape of the app

Keep the command parser separate from the core logic:

```text
src/
  main.rs      # clap parser and process exit behavior
  cli.rs       # command and option definitions
  model.rs     # Transaction and Ledger
  storage.rs   # load/save ledger
  output.rs    # human and JSON rendering
```

Use `clap` for commands. Use `anyhow` in the binary. Use Serde for JSON storage.

### How to approach it

Start by making the domain work without CLI parsing: add transactions, calculate totals, and serialize the ledger. Then wrap it with commands. This keeps the compiler errors focused and makes tests easier.

For the first version, store all transactions in one user data file. Later, add accounts and import support.

For verification, support a global `--data-dir <path>` flag so tests can write to a temporary folder instead of your real finance data.

### Rust you practice

- Command enums with `clap`.
- Human output versus JSON output.
- Filesystem error context.
- Integration tests for CLI behavior.
- Keeping side effects at the edge.

### Done criteria

- All commands have useful `--help`.
- `--data-dir <path>` can redirect storage for tests.
- Normal user mistakes return nonzero exit codes without panics.
- JSON export can be piped into another tool.
- Tests do not write into your real home directory.

The acceptance test for this stage is collected in [Verification](verification.md).

## More Apps To Build

- A `json-pick` tool that extracts fields from JSON.
- A `rename-preview` tool that prints planned file renames without applying them by default.
- A `todo` CLI with `add`, `done`, `list`, and `export --json`.
- A `log-summarize` tool that reads stdin and outputs counts.

## References

- [clap documentation](https://docs.rs/clap/latest/clap/)
- [Command Line Applications in Rust](https://rust-cli.github.io/book/)
- [anyhow documentation](https://docs.rs/anyhow/latest/anyhow/)
- [assert_cmd documentation](https://docs.rs/assert_cmd/latest/assert_cmd/)
- [assert_fs documentation](https://docs.rs/assert_fs/latest/assert_fs/)
- [Cargo tests](https://doc.rust-lang.org/cargo/commands/cargo-test.html)
