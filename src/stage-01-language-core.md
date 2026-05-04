# Stage 1: Language Core

## Goal

Build enough Rust fluency to design data flow deliberately. Application Rust becomes much easier when ownership, borrowing, enums, traits, and error handling are not mysterious.

## Prerequisites

- Stage 0 setup.
- Ability to create and run a Cargo project.
- Basic programming concepts: functions, variables, collections, and modules.

## What you need to know

### Ownership and borrowing

Ownership answers "who is responsible for this value?" Borrowing answers "who can temporarily use this value?" Most application architecture in Rust is clearer when you make those answers explicit.

Learn:

- moves and copies;
- immutable and mutable references;
- slices;
- lifetimes as relationships between references;
- when to clone intentionally;
- when to use owned types like `String`, `Vec<T>`, and `PathBuf`;
- when to accept borrowed types like `&str`, `&[T]`, and `&Path`.

### Data modeling

Rust applications benefit from precise types.

Use:

- `struct` for named data;
- `enum` for alternatives and state machines;
- `Option<T>` for absence;
- `Result<T, E>` for fallible operations;
- newtype wrappers when raw strings or integers are too vague;
- pattern matching to make cases explicit.

### Traits and generics

Traits let you write code against behavior rather than one concrete type. In applications, this helps with testability and boundaries.

Common traits to understand:

- `Debug`, `Clone`, `Copy`, `Default`, `PartialEq`, `Eq`;
- `From`, `TryFrom`, `Into`, `TryInto`;
- `Display` and `std::error::Error`;
- `Read`, `Write`, `AsyncRead`, `AsyncWrite`;
- `Iterator`;
- `Serialize` and `Deserialize` when using Serde.

### Error handling

For applications, prefer useful errors over clever errors.

Common pattern:

- use `anyhow` at binary/application boundaries where human-readable context matters;
- use `thiserror` in libraries or modules where callers need structured error variants;
- add context at the point where you know what the program was trying to do.

### Modules and crate layout

Small apps can start with `main.rs`. As soon as logic grows, split by responsibility:

```text
src/
  main.rs       # CLI or process entrypoint
  lib.rs        # reusable application logic
  config.rs
  error.rs
  model.rs
  storage.rs
```

Avoid splitting by "types", "utils", and "helpers" too early. Split by domain responsibility.

## Common traps

- Fighting the borrow checker because one function does too many jobs.
- Storing references in long-lived structs when owned values would be simpler.
- Using `String` where `&str` is enough for function input.
- Hiding all errors behind `String`.
- Adding `Arc<Mutex<T>>` before you actually need shared mutable state.
- Designing traits before you have two real implementations.

## Build something useful: Personal finance core

Create the core library for a personal finance tracker. This becomes a foundation you can reuse in later CLI, TUI, web, database, desktop, and Wasm stages.

### What it should do

- Create transactions with date, amount, account, category, merchant, and description.
- List transactions by date.
- Calculate income, expenses, and balance.
- Summarize spending by category.
- Save and load transactions as JSON.
- Return clear errors for invalid money data.

### Beginner-friendly V1

Only support add transaction, list transactions, monthly totals, and save/load JSON.

### Useful V2

Add categories, accounts, date filters, edit/delete operations, and monthly summaries.

### Shape of the app

Use a workspace:

```text
finance/
  Cargo.toml
  crates/
    ledger-core/    # models and rules
    moneylog-cli/   # optional tiny harness
```

The core crate should not know about terminal output. It should expose functions like `add_transaction`, `transactions_for_month`, `totals_by_category`, and `monthly_balance`.

### Types to design

- `TransactionId` as a newtype instead of passing raw strings everywhere.
- `Money` as a type that stores cents/minor units instead of floating-point values.
- `Transaction` as the main entity.
- `Category` and `AccountName` as validated newtypes.
- `Ledger` as the collection.
- `LedgerError` for invalid operations.

### Rust you practice

- Owned data versus borrowed input.
- `Option` for missing transaction lookup.
- `Result` for invalid changes.
- Enums for domain rules.
- Unit tests around pure functions.

### Done criteria

- You can add transactions, save them, reload them, and get the same result.
- Monthly totals and category summaries have tests.
- Invalid states are hard to represent or rejected clearly.
- The library can be used without the CLI.

## More Apps To Build

- Model a task list with `Task`, `TaskStatus`, and operations that return `Result`.
- Parse user input into typed commands using enums.
- Write a library crate with structured errors and a binary crate that prints friendly messages.
- Refactor a clone-heavy version into a borrowing version where it improves clarity.

## References

- [The Rust Book: ownership](https://doc.rust-lang.org/book/ch04-00-understanding-ownership.html)
- [The Rust Book: enums and pattern matching](https://doc.rust-lang.org/book/ch06-00-enums.html)
- [The Rust Book: error handling](https://doc.rust-lang.org/book/ch09-00-error-handling.html)
- [The Rust Book: generics, traits, and lifetimes](https://doc.rust-lang.org/book/ch10-00-generics.html)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rust API documentation](https://doc.rust-lang.org/std/)
- [anyhow documentation](https://docs.rs/anyhow/latest/anyhow/)
- [thiserror documentation](https://docs.rs/thiserror/latest/thiserror/)
