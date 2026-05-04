# Stage 7: Databases And Persistence

## Goal

Persist application state safely and intentionally. Learn when to use files, SQLite, client-server SQL databases, embedded key-value stores, and migrations.

## Prerequisites

- Structured data and Serde.
- Error handling.
- Async basics for async database clients.
- Basic SQL.

## What you need to know

### Persistence choices

Choose storage based on access patterns:

- JSON or TOML files for simple human-editable configuration.
- SQLite for local structured application data.
- PostgreSQL or MySQL for networked multi-user services.
- Embedded key-value stores for local indexes and caches.
- Object storage for large blobs.

Do not start with a database just because the project feels serious. Start with the simplest storage that satisfies consistency, query, and durability needs.

### SQLx

[SQLx](https://docs.rs/sqlx/latest/sqlx/) is an async SQL toolkit with support for PostgreSQL, MySQL/MariaDB, and SQLite. It can check queries at compile time when configured with a database or offline metadata.

Learn:

- connection pools;
- transactions;
- migrations;
- query macros versus dynamic queries;
- mapping rows to domain types;
- database errors and constraint violations.

### Migrations

Migrations are part of the application contract. They should be reviewed, tested, and reversible where practical.

Keep migrations:

- small;
- ordered;
- committed with the code that needs them;
- tested on realistic data when the app matters.

### Domain boundaries

Avoid letting database row shape control the whole application. It is often worth separating:

- database row structs;
- domain structs;
- API request/response structs.

This costs a little mapping code but prevents persistence details from leaking everywhere.

## Design decisions

- Does the app need relational queries?
- Is local-first behavior required?
- How are migrations applied?
- How are backups handled?
- What consistency guarantees matter?
- Which data must be encrypted or redacted?

## Common traps

- Sharing one database connection instead of using a pool for services.
- Building SQL strings manually with user input.
- Ignoring transaction boundaries.
- Letting tests depend on a developer's personal database.
- Treating migration failures as an afterthought.

## Build something useful: Persist the budget API

Take `budget-api` from the web services stage and replace in-memory storage with SQLite first. Later, repeat the same design with PostgreSQL.

### What it should do

- Store transactions, categories, accounts, and budget metadata durably.
- Run migrations before the app starts or as a release command.
- Query transactions by month, category, and account.
- Enforce unique or normalized constraints where useful.
- Use database transactions when importing many rows together.

### Beginner-friendly V1

Persist transactions only in SQLite: create, list, get by ID, and monthly summary.

### Useful V2

Add categories, accounts, budgets, migrations, and transaction-covered imports.

### Shape of the app

```text
src/
  storage/
    mod.rs        # storage facade
    sqlite.rs     # SQLx implementation
  migrations/     # SQL migration files
```

You can use a trait if it helps testing, but do not create a large abstraction only to hide SQL. A concrete `BudgetRepository` with methods such as `create_transaction`, `list_transactions`, `monthly_summary`, and `delete_transaction` is enough for many apps.

### How to approach it

Design the schema from access patterns:

- listing transactions by date;
- filtering by month, category, and account;
- calculating monthly summaries;
- deleting or correcting a transaction.

Use migrations from the start. Avoid creating tables manually in a local database and then trying to remember what changed.

### Rust you practice

- Connection pools.
- SQL row mapping.
- Transactions.
- Constraint errors.
- Integration tests with a temporary SQLite database.

### Done criteria

- Restarting the service preserves data.
- Tests create isolated databases.
- Migrations are committed.
- Storage errors are mapped to API errors intentionally.
- SQL injection is not possible through month, category, account, or search input.

## More Apps To Build

- A SQLite-backed todo CLI with migrations.
- A web API with PostgreSQL and integration tests.
- A local cache with expiration and cleanup.
- A data importer that validates rows before committing a transaction.

## References

- [SQLx documentation](https://docs.rs/sqlx/latest/sqlx/)
- [SQLx CLI crate documentation](https://docs.rs/crate/sqlx-cli/latest)
- [SQLite documentation](https://www.sqlite.org/docs.html)
- [PostgreSQL documentation](https://www.postgresql.org/docs/)
- [SeaORM documentation](https://www.sea-ql.org/SeaORM/docs/index/)
- [Diesel documentation](https://diesel.rs/guides/)
