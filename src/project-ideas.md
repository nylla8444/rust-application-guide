# Project Ideas

Use these app ideas to practice application design. Keep the first version small. Then improve structure, tests, and release quality.

## CLI

- `moneylog-lite`: record expenses and print a monthly summary.
- `json-diff-lite`: compare two JSON files and print changed paths.
- `env-check`: validate required environment variables for a project.
- `budget-check`: fail when category spending exceeds a configured limit.

## Files and data

- Bank CSV importer that writes rejected rows to a separate file.
- Category rules migrator from one TOML schema to another.
- Duplicate file finder using size and hash checks.
- Receipt folder ingester that extracts text files into transaction drafts.

## TUI

- Keyboard-driven monthly spending dashboard.
- Log viewer with search, pause, and filters.
- Local SQLite transaction browser.
- Process monitor using periodic refresh.

## Async and networking

- Concurrent site health checker.
- Download manager with retries and rate limits.
- TCP chat server.
- Webhook receiver that queues jobs.

## Web services

- Budget API with monthly summaries.
- URL shortener with click metrics.
- Transaction import API with token auth.
- Background job dashboard.

## Desktop

- Desktop expense review dashboard.
- Receipt import review tool.
- SQLite finance query workbench.
- Local API client for testing endpoints.

## Web app frontends

- Browser-based receipt parser.
- Shared transaction validation crate for frontend and backend.
- Image metadata inspector.
- Simulation or visualization module.

## Systems and performance

- Directory indexer with benchmarks.
- Parallel spending history analyzer.
- Binary file parser.
- Compression comparison tool.

## How to scale any app idea

Version 1:

- one user;
- one input format;
- local storage;
- clear errors;
- tests for core logic.

Version 2:

- config file;
- structured logging;
- integration tests;
- import/export;
- better error messages.

Version 3:

- concurrency;
- persistence migrations;
- packaging;
- CI;
- documented architecture.
