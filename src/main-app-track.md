# Main App Track

The main app in this guide is a **personal finance tracker system**. You will build it in small versions across the stages: first as a core library, then a CLI, importer, TUI, web API, database-backed service, desktop app, web app, analyzer, and release-ready system.

## Final Product Vision

By the end, you should have one finance system with several interfaces over the same domain:

- `ledger-core` owns the finance rules and data model.
- `moneylog` gives you quick terminal entry and summaries.
- `moneylog-tui` gives you an interactive terminal review dashboard.
- `moneylog-desktop` gives you a local desktop review and import workflow.
- `budget-api` gives the system an HTTP backend.
- `budget-web` gives you the browser-based personal finance tracker.

The goal is not to build unrelated demos. Each stage should make the same tracker more useful, more durable, or easier to operate.

| Stage | Main app | Everyday value | Beginner-friendly V1 |
|---|---|---|---|
| 0 | `project-doctor` | Check project/tooling health before work | Detect tools and project files |
| 1 | `ledger-core` | Reusable finance engine | Add/list transactions, totals |
| 2 | `moneylog` | Track spending from the terminal | `add`, `list`, `summary` |
| 3 | `statement-importer` | Import bank or wallet CSV exports | Dry-run CSV validation |
| 4 | `moneylog-tui` | Review spending in the terminal | Monthly summary and transaction list |
| 5 | `ratewatch` | Fetch exchange rates or price data | Fetch one source and print result |
| 6 | `budget-api` | Access transactions and budgets over HTTP | Transactions create/list/summary |
| 7 | persisted `budget-api` | Keep finance data durable | SQLite transaction storage |
| 8 | `moneylog-desktop` | Review spending visually | Transaction table and monthly totals |
| 9 | `budget-web` | Use the tracker in a browser | Dashboard, transaction list, and add form |
| 10 | `spend-analyzer` | Analyze spending history quickly | Monthly totals by category |
| 11 | release-ready system | Share the tracker with another developer | Help, version, README, checks |

## How the app grows

- `ledger-core` teaches modeling and ownership with money data.
- `moneylog` turns the core into a real CLI.
- `statement-importer` brings in real-world CSV data.
- `moneylog-tui` gives the same data a terminal UI.
- `budget-api` exposes transactions and budgets over HTTP.
- the database stage persists the API.
- `moneylog-desktop` gives the same domain a desktop review UI.
- `budget-web` turns the API into a browser-based finance tracker.
- `spend-analyzer` teaches performance with larger transaction history.

Build the V1 first. Only add V2/V3 features after the app already works and you have tests around the core behavior.
