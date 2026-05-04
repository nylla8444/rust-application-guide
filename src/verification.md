# Verification

This chapter collects the checks for the personal finance tracker. Keep the stage chapters focused on what to build; use this chapter when you want to verify that your implementation passes the goal.

The tests below are contracts. They check behavior, not private design. If your internal names differ, either adapt the test or expose a small public wrapper with the same behavior.

Some later-stage tests name APIs that the chapter asks you to design. Treat those names as a suggested verification surface, not a command to copy the exact internals.

## Verification Map

| Stage | App | Test file |
|---|---|---|
| 1 | `ledger-core` | `ledger-core/tests/ledger_core.rs` |
| 2 | `moneylog` | `moneylog/tests/moneylog_cli.rs` |
| 3 | `statement-importer` | `statement-importer/tests/statement_importer.rs` |
| 4 | `moneylog-tui` | `moneylog-tui/tests/app_state.rs` |
| 5 | `ratewatch` | `ratewatch/tests/ratewatch_http.rs` |
| 6 | `budget-api` | `budget-api/tests/budget_api.rs` |
| 7 | persisted `budget-api` | `budget-api/tests/sqlite_repository.rs` |
| 8 | `moneylog-desktop` | `moneylog-desktop/tests/desktop_state.rs` |
| 9 | `budget-web` | `budget-web/tests/budget_web.spec.ts` |
| 10 | `spend-analyzer` | `spend-analyzer/tests/spend_analyzer.rs` |
| 11 | release-ready system | `scripts/verify-release.ps1` |

## Stage 1: `ledger-core`

Expected public API:

- `Money::parse("120.50") -> Result<Money, _>`
- `Money::from_cents(12050)`
- `Ledger::new()`
- `ledger.add_transaction(TransactionInput { ... })`
- `ledger.transactions()`
- `ledger.monthly_summary("2026-05")`
- `ledger.category_totals("2026-05")`

Create:

```text
ledger-core/
  tests/
    ledger_core.rs
```

```rust,ignore
use ledger_core::{Ledger, Money, TransactionInput};

#[test]
fn money_uses_minor_units_not_floats() {
    let parsed = Money::parse("120.50").expect("valid money");
    assert_eq!(parsed, Money::from_cents(12_050));

    assert!(Money::parse("12.345").is_err());
    assert!(Money::parse("not-money").is_err());
}

#[test]
fn adds_transactions_and_calculates_monthly_summary() {
    let mut ledger = Ledger::new();

    ledger
        .add_transaction(TransactionInput {
            date: "2026-05-01".parse().unwrap(),
            amount: Money::parse("-120.50").unwrap(),
            account: "cash".into(),
            category: "food".into(),
            merchant: "Cafe".into(),
            description: "Lunch".into(),
        })
        .unwrap();

    ledger
        .add_transaction(TransactionInput {
            date: "2026-05-03".parse().unwrap(),
            amount: Money::parse("2500.00").unwrap(),
            account: "bank".into(),
            category: "income".into(),
            merchant: "Employer".into(),
            description: "Salary".into(),
        })
        .unwrap();

    assert_eq!(ledger.transactions().len(), 2);

    let summary = ledger.monthly_summary("2026-05").unwrap();
    assert_eq!(summary.income, Money::parse("2500.00").unwrap());
    assert_eq!(summary.expenses, Money::parse("120.50").unwrap());
    assert_eq!(summary.balance, Money::parse("2379.50").unwrap());

    let categories = ledger.category_totals("2026-05").unwrap();
    assert_eq!(categories.get("food"), Some(&Money::parse("120.50").unwrap()));
}
```

Run:

```powershell
cargo test -p ledger-core
```

## Stage 2: `moneylog` CLI

Required command contract:

```text
moneylog --data-dir <path> add --date 2026-05-01 --amount 120.50 --category food --merchant Cafe
moneylog --data-dir <path> list
moneylog --data-dir <path> summary --month 2026-05
```

Add dependencies:

```powershell
cargo add --dev assert_cmd predicates tempfile
```

Create:

```text
moneylog/
  tests/
    moneylog_cli.rs
```

```rust,ignore
use assert_cmd::Command;
use predicates::prelude::*;
use tempfile::TempDir;

fn moneylog_with_data_dir(data_dir: &TempDir) -> Command {
    let mut command = Command::cargo_bin("moneylog").expect("moneylog binary should build");
    command.arg("--data-dir").arg(data_dir.path());
    command
}

#[test]
fn records_lists_and_summarizes_an_expense() {
    let data_dir = TempDir::new().expect("temporary data directory");

    moneylog_with_data_dir(&data_dir)
        .args([
            "add",
            "--date",
            "2026-05-01",
            "--amount",
            "120.50",
            "--category",
            "food",
            "--merchant",
            "Cafe",
        ])
        .assert()
        .success();

    moneylog_with_data_dir(&data_dir)
        .arg("list")
        .assert()
        .success()
        .stdout(predicate::str::contains("Cafe"))
        .stdout(predicate::str::contains("food"))
        .stdout(predicate::str::contains("120.50"));

    moneylog_with_data_dir(&data_dir)
        .args(["summary", "--month", "2026-05"])
        .assert()
        .success()
        .stdout(predicate::str::contains("2026-05"))
        .stdout(predicate::str::contains("120.50"));
}

#[test]
fn rejects_invalid_amounts() {
    let data_dir = TempDir::new().expect("temporary data directory");

    moneylog_with_data_dir(&data_dir)
        .args([
            "add",
            "--date",
            "2026-05-01",
            "--amount",
            "not-money",
            "--category",
            "food",
            "--merchant",
            "Cafe",
        ])
        .assert()
        .failure()
        .stderr(predicate::str::contains("amount"));
}
```

Run:

```powershell
cargo test --test moneylog_cli
```

## Stage 3: `statement-importer`

Expected public API:

- `ImportConfig::default_for_bank_csv()`
- `import_dry_run(csv_text, &config) -> Result<ImportReport, _>`
- `ImportReport { accepted, rejected }`

Create:

```text
statement-importer/
  tests/
    statement_importer.rs
```

```rust,ignore
use statement_importer::{import_dry_run, ImportConfig};

const SAMPLE_BANK_CSV: &str = "\
date,description,amount
2026-05-01,Cafe,-120.50
2026-05-02,Salary,2500.00
";

const BAD_ROWS_CSV: &str = "\
date,description,amount
not-a-date,Cafe,-120.50
2026-05-02,Salary,not-money
";

#[test]
fn dry_run_imports_valid_rows_without_writing() {
    let config = ImportConfig::default_for_bank_csv();
    let report = import_dry_run(SAMPLE_BANK_CSV, &config).unwrap();

    assert_eq!(report.accepted.len(), 2);
    assert_eq!(report.rejected.len(), 0);
    assert_eq!(report.accepted[0].merchant, "Cafe");
}

#[test]
fn reports_bad_rows_with_row_numbers() {
    let config = ImportConfig::default_for_bank_csv();
    let report = import_dry_run(BAD_ROWS_CSV, &config).unwrap();

    assert_eq!(report.accepted.len(), 0);
    assert_eq!(report.rejected.len(), 2);
    assert_eq!(report.rejected[0].row_number, 2);
    assert!(report.rejected[0].reason.contains("date"));
    assert!(report.rejected[1].reason.contains("amount"));
}
```

Run:

```powershell
cargo test --test statement_importer
```

## Stage 4: `moneylog-tui`

Expected public API:

- `AppState::from_transactions(Vec<Transaction>)`
- `app.apply(Command::...)`
- `app.visible_transactions()`
- `app.monthly_summary()`
- `app.mode()`

Create:

```text
moneylog-tui/
  tests/
    app_state.rs
```

```rust,ignore
use ledger_core::{Money, Transaction};
use moneylog_tui::{AppState, Command, Mode};

fn sample_transactions() -> Vec<Transaction> {
    vec![
        Transaction::expense("2026-05-01", Money::parse("120.50").unwrap(), "food", "Cafe"),
        Transaction::expense("2026-05-03", Money::parse("40.00").unwrap(), "transport", "Train"),
    ]
}

#[test]
fn builds_monthly_summary_without_launching_terminal() {
    let app = AppState::from_transactions(sample_transactions());
    let summary = app.monthly_summary();

    assert_eq!(summary.expenses, Money::parse("160.50").unwrap());
}

#[test]
fn filters_by_category_and_keeps_selection_valid() {
    let mut app = AppState::from_transactions(sample_transactions());

    app.apply(Command::FilterCategory("food".into()));

    assert_eq!(app.visible_transactions().len(), 1);
    assert_eq!(app.visible_transactions()[0].merchant, "Cafe");

    app.apply(Command::MoveSelectionDown);
    assert_eq!(app.selected_index(), Some(0));
}

#[test]
fn edit_mode_is_explicit() {
    let mut app = AppState::from_transactions(sample_transactions());
    app.apply(Command::StartEditSelected);

    assert_eq!(app.mode(), Mode::EditingTransaction);
}
```

Run:

```powershell
cargo test -p moneylog-tui
```

## Stage 5: `ratewatch`

Expected public API:

- `fetch_rate(&client, url, "USD", "PHP").await`
- `Rate { base, quote, value }`

Add dependencies:

```powershell
cargo add --dev wiremock
```

Create:

```text
ratewatch/
  tests/
    ratewatch_http.rs
```

```rust,ignore
use ratewatch::fetch_rate;
use reqwest::Client;
use wiremock::matchers::{method, path};
use wiremock::{Mock, MockServer, ResponseTemplate};

#[tokio::test]
async fn fetches_and_parses_exchange_rate() {
    let server = MockServer::start().await;

    Mock::given(method("GET"))
        .and(path("/rates/usd-php"))
        .respond_with(ResponseTemplate::new(200).set_body_json(serde_json::json!({
            "base": "USD",
            "quote": "PHP",
            "rate": 56.25
        })))
        .mount(&server)
        .await;

    let url = format!("{}/rates/usd-php", server.uri());
    let rate = fetch_rate(&Client::new(), &url, "USD", "PHP").await.unwrap();

    assert_eq!(rate.base, "USD");
    assert_eq!(rate.quote, "PHP");
    assert_eq!(rate.value.to_string(), "56.25");
}

#[tokio::test]
async fn malformed_response_is_an_error() {
    let server = MockServer::start().await;

    Mock::given(method("GET"))
        .and(path("/bad"))
        .respond_with(ResponseTemplate::new(200).set_body_string("not json"))
        .mount(&server)
        .await;

    let url = format!("{}/bad", server.uri());
    let error = fetch_rate(&Client::new(), &url, "USD", "PHP").await.unwrap_err();

    assert!(error.to_string().to_lowercase().contains("json"));
}
```

Run:

```powershell
cargo test -p ratewatch
```

## Stage 6: `budget-api`

Expected public API:

- `build_router(AppState::new_in_memory()) -> Router`
- JSON API for `/transactions` and `/summary/monthly`

Create:

```text
budget-api/
  tests/
    budget_api.rs
```

```rust,ignore
use axum::body::Body;
use axum::http::{Method, Request, StatusCode};
use budget_api::{build_router, AppState};
use http_body_util::BodyExt;
use serde_json::json;
use tower::ServiceExt;

#[tokio::test]
async fn creates_transaction_and_returns_monthly_summary() {
    let app = build_router(AppState::new_in_memory());

    let response = app
        .clone()
        .oneshot(
            Request::builder()
                .method(Method::POST)
                .uri("/transactions")
                .header("content-type", "application/json")
                .body(Body::from(
                    json!({
                        "date": "2026-05-01",
                        "amount": -120.50,
                        "category": "food",
                        "merchant": "Cafe"
                    })
                    .to_string(),
                ))
                .unwrap(),
        )
        .await
        .unwrap();

    assert_eq!(response.status(), StatusCode::CREATED);

    let response = app
        .oneshot(
            Request::builder()
                .uri("/summary/monthly?month=2026-05")
                .body(Body::empty())
                .unwrap(),
        )
        .await
        .unwrap();

    assert_eq!(response.status(), StatusCode::OK);

    let body = response.into_body().collect().await.unwrap().to_bytes();
    let json: serde_json::Value = serde_json::from_slice(&body).unwrap();
    assert_eq!(json["month"], "2026-05");
    assert_eq!(json["expenses"], "120.50");
}

#[tokio::test]
async fn invalid_transaction_returns_bad_request() {
    let app = build_router(AppState::new_in_memory());

    let response = app
        .oneshot(
            Request::builder()
                .method(Method::POST)
                .uri("/transactions")
                .header("content-type", "application/json")
                .body(Body::from(r#"{"date":"bad","amount":"bad"}"#))
                .unwrap(),
        )
        .await
        .unwrap();

    assert_eq!(response.status(), StatusCode::BAD_REQUEST);
}
```

Run:

```powershell
cargo test -p budget-api
```

## Stage 7: persisted `budget-api`

Expected public API:

- `SqliteRepository::connect(database_url).await`
- `repo.run_migrations().await`
- `repo.create_transaction(input).await`
- `repo.monthly_summary("2026-05").await`

Create:

```text
budget-api/
  tests/
    sqlite_repository.rs
```

```rust,ignore
use budget_api::storage::{SqliteRepository, TransactionInput};
use tempfile::TempDir;

#[tokio::test]
async fn sqlite_repository_persists_transactions() {
    let temp = TempDir::new().unwrap();
    let database_url = format!("sqlite://{}", temp.path().join("budget.db").display());

    let repo = SqliteRepository::connect(&database_url).await.unwrap();
    repo.run_migrations().await.unwrap();

    repo.create_transaction(TransactionInput {
        date: "2026-05-01".parse().unwrap(),
        amount: "-120.50".parse().unwrap(),
        category: "food".into(),
        merchant: "Cafe".into(),
    })
    .await
    .unwrap();

    drop(repo);

    let repo = SqliteRepository::connect(&database_url).await.unwrap();
    let summary = repo.monthly_summary("2026-05").await.unwrap();

    assert_eq!(summary.expenses.to_string(), "120.50");
}

#[tokio::test]
async fn sqlite_repository_rejects_invalid_category_filters() {
    let temp = TempDir::new().unwrap();
    let database_url = format!("sqlite://{}", temp.path().join("budget.db").display());

    let repo = SqliteRepository::connect(&database_url).await.unwrap();
    repo.run_migrations().await.unwrap();

    let result = repo
        .transactions_by_category("food'; DROP TABLE transactions; --")
        .await;

    assert!(result.is_err() || result.unwrap().is_empty());
}
```

Run:

```powershell
cargo test -p budget-api --features sqlite
```

## Stage 8: `moneylog-desktop`

Expected public API:

- `DesktopState::from_transactions(...)`
- `state.sort_by(SortColumn::Amount)`
- `state.preview_import(...)`
- `state.confirm_import()`
- `state.visible_error()`

Create:

```text
moneylog-desktop/
  tests/
    desktop_state.rs
```

```rust,ignore
use ledger_core::{Money, Transaction};
use moneylog_desktop::{DesktopState, ImportPreview, SortColumn};

#[test]
fn desktop_state_sorts_transactions_without_gui() {
    let transactions = vec![
        Transaction::expense("2026-05-01", Money::parse("120.50").unwrap(), "food", "Cafe"),
        Transaction::expense("2026-05-02", Money::parse("20.00").unwrap(), "transport", "Bus"),
    ];

    let mut state = DesktopState::from_transactions(transactions);
    state.sort_by(SortColumn::Amount);

    assert_eq!(state.visible_transactions()[0].merchant, "Bus");
}

#[test]
fn import_preview_does_not_write_until_confirmed() {
    let mut state = DesktopState::empty();
    let preview = ImportPreview::from_rows(vec![("2026-05-01", "Cafe", "-120.50")]);

    state.preview_import(preview).unwrap();
    assert_eq!(state.transactions().len(), 0);

    state.confirm_import().unwrap();
    assert_eq!(state.transactions().len(), 1);
}

#[test]
fn invalid_edit_becomes_visible_error() {
    let mut state = DesktopState::empty();
    let result = state.edit_amount("not-money");

    assert!(result.is_err());
    assert!(state.visible_error().unwrap().contains("amount"));
}
```

Run:

```powershell
cargo test -p moneylog-desktop
```

## Stage 9: `budget-web`

Expected browser behavior:

- the dashboard loads monthly summary from `budget-api`;
- the transaction table renders API data;
- adding a transaction calls the API and refreshes the summary;
- API failures are visible to the user;
- invalid form input is rejected before submit.

If you use Playwright, create:

```text
budget-web/
  tests/
    budget_web.spec.ts
```

Install test dependencies in the web app:

```powershell
npm install --save-dev @playwright/test
npx playwright install
```

```ts
import { expect, test } from "@playwright/test";

test.beforeEach(async ({ page }) => {
  await page.route("**/summary/monthly?month=2026-05", async (route) => {
    await route.fulfill({
      contentType: "application/json",
      body: JSON.stringify({
        month: "2026-05",
        income: "2500.00",
        expenses: "120.50",
        balance: "2379.50",
      }),
    });
  });

  await page.route("**/transactions?month=2026-05", async (route) => {
    await route.fulfill({
      contentType: "application/json",
      body: JSON.stringify([
        {
          id: "tx_1",
          date: "2026-05-01",
          amount: "-120.50",
          category: "food",
          merchant: "Cafe",
        },
      ]),
    });
  });
});

test("shows monthly summary and transactions", async ({ page }) => {
  await page.goto("/");

  await expect(page.getByText("2026-05")).toBeVisible();
  await expect(page.getByText("2500.00")).toBeVisible();
  await expect(page.getByText("120.50")).toBeVisible();
  await expect(page.getByText("Cafe")).toBeVisible();
  await expect(page.getByText("food")).toBeVisible();
});

test("rejects invalid amount before submit", async ({ page }) => {
  await page.goto("/");

  await page.getByLabel("Date").fill("2026-05-02");
  await page.getByLabel("Amount").fill("not-money");
  await page.getByLabel("Category").fill("food");
  await page.getByLabel("Merchant").fill("Cafe");
  await page.getByRole("button", { name: "Add transaction" }).click();

  await expect(page.getByText(/amount/i)).toBeVisible();
});
```

Run:

```powershell
npx playwright test
```

## Stage 10: `spend-analyzer`

Expected public API:

- `analyze_transactions(csv_text) -> AnalysisReport`
- report contains monthly totals, top merchants, and invalid row count

Create:

```text
spend-analyzer/
  tests/
    spend_analyzer.rs
```

```rust,ignore
use spend_analyzer::analyze_transactions;

const TRANSACTIONS: &str = "\
date,merchant,category,amount
2026-05-01,Cafe,food,-120.50
2026-05-02,Train,transport,-40.00
2026-05-03,Employer,income,2500.00
bad-date,Unknown,food,-10.00
";

#[test]
fn analyzes_monthly_totals_and_invalid_rows() {
    let report = analyze_transactions(TRANSACTIONS).unwrap();

    let may = report.month("2026-05").unwrap();
    assert_eq!(may.income.to_string(), "2500.00");
    assert_eq!(may.expenses.to_string(), "160.50");
    assert_eq!(may.category_total("food").unwrap().to_string(), "120.50");
    assert_eq!(report.invalid_rows, 1);
}

#[test]
fn top_merchants_are_deterministic() {
    let report = analyze_transactions(TRANSACTIONS).unwrap();
    let top = report.top_merchants(2);

    assert_eq!(top[0].merchant, "Cafe");
    assert_eq!(top[0].amount.to_string(), "120.50");
}
```

Run:

```powershell
cargo test -p spend-analyzer
cargo bench -p spend-analyzer
```

## Stage 11: release-ready system

Create:

```text
scripts/
  verify-release.ps1
```

```powershell
$ErrorActionPreference = "Stop"

cargo fmt --check
cargo clippy --workspace --all-targets --all-features
cargo test --workspace --all-features

$help = cargo run -p moneylog -- --help
if ($help -notmatch "Usage") {
    throw "moneylog --help did not print usage information"
}

$version = cargo run -p moneylog -- --version
if ($version -notmatch "\d+\.\d+\.\d+") {
    throw "moneylog --version did not print a semantic version"
}

if (Test-Path "budget-web/package.json") {
    npm --prefix budget-web install
    npm --prefix budget-web test
    npm --prefix budget-web run build
}

Write-Host "Release verification passed."
```

Run:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/verify-release.ps1
```
