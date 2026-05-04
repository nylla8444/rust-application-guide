# Stage 3: Files, Config, And Data

## Goal

Handle real application input and output: files, directories, paths, configuration, JSON, TOML, CSV, and structured domain data.

## Prerequisites

- `Result`, `Option`, enums, and structs.
- CLI basics.
- Basic standard library collections.

## What you need to know

### Paths and files

Use `Path` and `PathBuf` instead of plain strings for filesystem paths.

Learn:

- `std::fs` for simple blocking file operations;
- `std::io::{Read, Write, BufRead, BufReader}`;
- `Path::exists`, `is_file`, and `is_dir`;
- platform differences in path encoding;
- temporary files in tests.

### Serialization

Serde is the standard Rust ecosystem tool for converting between Rust types and data formats.

Common crates:

- [serde](https://docs.rs/serde/latest/serde/) for traits and derives;
- [serde_json](https://docs.rs/serde_json/latest/serde_json/) for JSON;
- [toml](https://docs.rs/toml/latest/toml/) for TOML;
- [csv](https://docs.rs/csv/latest/csv/) for CSV.

### Configuration

Configuration usually has layers:

1. defaults;
2. config file;
3. environment variables;
4. CLI flags;
5. runtime overrides.

Make precedence explicit. Users should be able to predict which value wins.

### Validation

Parsing answers "is this valid syntax?" Validation answers "does this make sense for this app?"

Examples:

- path exists;
- timeout is nonzero;
- URL uses an expected scheme;
- config values are compatible with each other;
- data file has required fields.

Keep validation separate from deserialization when the rules are domain-specific.

## Design decisions

- Should config be required, discovered, or generated?
- Should the app preserve comments when editing config files?
- Is partial data acceptable?
- Do you need streaming for large files?
- Is the file format for humans, machines, or both?

## Common traps

- Using `unwrap` on file and parse operations.
- Treating every path as UTF-8 text.
- Loading a huge file into memory without checking size.
- Letting config precedence be accidental.
- Serializing internal types directly when a stable file format needs a separate type.

## Build something useful: Bank statement importer

Create a tool named `statement-importer` that reads bank, e-wallet, or credit card CSV exports and converts them into your finance tracker's transaction format.

### What it should do

- Read importer rules from a TOML config file.
- Accept an input CSV path and an output JSON path.
- Map bank-specific columns into your `Transaction` type.
- Validate dates, amounts, and required fields.
- Print a dry-run import summary by default.
- Write invalid rows and reasons to a rejection report.
- Write imported transactions only with an explicit `--apply` flag.

### Beginner-friendly V1

Read one known CSV format, validate rows, and print a dry-run summary. Do not write to the real ledger yet.

### Useful V2

Add TOML column mapping, rejection reports, duplicate detection, and `--apply`.

### Shape of the app

```text
src/
  main.rs
  config.rs      # deserialize and validate import rules
  parser.rs      # read CSV rows
  mapper.rs      # convert rows to transactions
  report.rs      # dry-run and rejection reports
```

Do not let the config struct become the whole domain model. Deserialize into `RawConfig`, then validate into `Config` with stronger column and rule types.

### How to approach it

Start with one CSV export format you actually have access to. Define exactly which column contains date, amount, merchant, description, and account.

Dry-run first. A finance importer should never modify your ledger until the user explicitly asks.

### Rust you practice

- `Path` and `PathBuf`.
- Serde for TOML and JSON reports.
- CSV parsing.
- Config precedence.
- Validation separate from parsing.
- Error reports with useful row numbers.

### Done criteria

- Dry-run is the default.
- `--apply` is required before writing imported transactions.
- Bad rows are reported, not ignored.
- A sample config and sample CSV are included.
- Tests use fixture CSV files, not your private bank exports.

## More Apps To Build

- A config loader with defaults, file overrides, and CLI overrides.
- A CSV cleaner that validates rows and reports bad line numbers.
- A JSON-to-TOML converter that preserves typed values.
- A file indexer that walks a directory and writes a summary database.

## References

- [std::fs](https://doc.rust-lang.org/std/fs/)
- [std::path](https://doc.rust-lang.org/std/path/)
- [std::io](https://doc.rust-lang.org/std/io/)
- [Serde documentation](https://serde.rs/)
- [serde crate documentation](https://docs.rs/serde/latest/serde/)
- [serde_json documentation](https://docs.rs/serde_json/latest/serde_json/)
- [toml crate documentation](https://docs.rs/toml/latest/toml/)
- [csv crate documentation](https://docs.rs/csv/latest/csv/)
- [directories crate documentation](https://docs.rs/directories/latest/directories/)
