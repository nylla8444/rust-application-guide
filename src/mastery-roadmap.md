# Mastery Roadmap

This roadmap is a self-check. It is not a race. Rust mastery comes from repeatedly designing, shipping, and revising programs under real constraints.

## Beginner: make small programs correctly

You should be able to:

- create and run Cargo projects;
- use `Result` instead of panics for expected failures;
- model simple data with structs and enums;
- read and write files;
- use `clap` for a basic CLI;
- write unit tests;
- read standard library docs.

Suggested projects:

- todo CLI;
- JSON formatter;
- simple expense tracker;
- simple expense tracker;

## Intermediate: structure applications

You should be able to:

- separate parsing, domain logic, storage, and presentation;
- design error types;
- use Serde for stable data formats;
- test binaries and libraries;
- use async networking with Tokio;
- build a small web API;
- persist data with SQLite or PostgreSQL;
- add tracing.

Suggested projects:

- SQLite-backed personal finance CLI;
- URL checker with concurrency limits;
- budget API with authentication;
- terminal finance dashboard.

## Advanced: own the architecture

You should be able to:

- choose sync, async, threads, or processes deliberately;
- model state transitions explicitly;
- design crate boundaries in a workspace;
- write integration tests around external systems;
- handle graceful shutdown;
- package and release binaries;
- profile before optimizing;
- evaluate dependencies critically.

Suggested projects:

- desktop finance app with local database and CSV import;
- web service with migrations, tracing, and CI;
- TUI that reviews transactions and category summaries;
- receipt parser used by a browser UI and native CLI.

## Expert: build for change

You should be able to:

- design public APIs with semver in mind;
- maintain compatibility while evolving data formats;
- isolate unsafe code behind safe abstractions;
- reason about performance from measurements;
- debug production issues from logs and traces;
- build cross-platform releases;
- mentor others through compiler errors and design tradeoffs.

Suggested projects:

- a reusable library with strong docs and sample usage;
- a production service with observability and deployment automation;
- a cross-platform desktop product;
- a high-performance data processing tool with benchmarks.

## Recurring review questions

Ask these after each project:

- What did I make impossible with types?
- Where did I clone because I was unsure?
- Which errors are useful and which are vague?
- Which tests catch real regressions?
- What part would be painful to change?
- What would happen if input size grew by 100x?
- What would a user need to diagnose a failure?
