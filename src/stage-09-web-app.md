# Stage 9: Web App

## Goal

Build a browser-based personal finance tracker UI on top of your Rust backend. By this point, the system should already have core finance logic, CLI entry, TUI review, an API, persistence, and a desktop UI. The web app makes the tracker usable from a browser.

## Prerequisites

- `budget-api` from Stage 6.
- Persisted storage from Stage 7.
- Basic HTML, CSS, and browser concepts.
- JSON request and response handling.
- Basic authentication concepts if you add login.

## What you need to know

### Frontend choices

You have two practical choices:

- Use a Rust web frontend such as [Leptos](https://leptos.dev/) or [Yew](https://yew.rs/).
- Use a JavaScript or TypeScript frontend that talks to your Rust API.

For this guide, prefer a Rust frontend if your goal is to learn Rust deeply. Prefer TypeScript if your goal is to ship a familiar web product faster. Either way, the important boundary is the same: the browser talks to `budget-api` through stable HTTP and JSON contracts.

### Web app shape

A useful finance web app needs:

- a dashboard with monthly income, expenses, and balance;
- a transaction table;
- filters by month, category, account, and merchant;
- an add transaction form;
- an import review view for statement imports;
- clear loading and error states;
- a small API client module instead of scattered fetch calls.

### API client boundary

Keep API calls in one module:

```text
src/
  api.rs          # calls budget-api
  model.rs        # frontend DTOs and view models
  pages/
  components/
```

Do not let every component know raw endpoint URLs. This makes API changes easier and makes testing simpler.

### State

Model frontend state explicitly:

- selected month;
- active filters;
- loaded transactions;
- loading state;
- form state;
- validation errors;
- API errors.

Do not rely on "whatever the DOM currently shows" as your application state.

## Design decisions

- Is the web app served by `budget-api` or as a separate static frontend?
- Does the browser call SQLite-backed local API only, or a remote server?
- Will authentication be added now or later?
- Are amounts displayed from server-formatted strings or frontend formatting?
- How are import previews confirmed or cancelled?
- What happens when the API is offline?

## Common traps

- Reimplementing finance rules in the frontend instead of reusing API/core behavior.
- Scattering fetch calls across components.
- Showing stale totals after adding a transaction.
- Ignoring loading and error states.
- Treating authentication and personal finance data casually.

## Build something useful: Web finance dashboard

Create a web app named `budget-web` for using your personal finance tracker from a browser.

### What it should do

- Show monthly income, expenses, and balance.
- Show a transaction table.
- Filter transactions by month and category.
- Add a transaction through a form.
- Call `budget-api` for all durable data.
- Show loading, empty, and error states.

### Beginner-friendly V1

Build a dashboard page, transaction list, and add transaction form against your local `budget-api`.

### Useful V2

Add category filters, import review, charts, login, and deployment.

### Shape of the app

For a Rust frontend:

```text
budget-web/
  Cargo.toml
  src/
    main.rs
    api.rs
    model.rs
    pages/
      dashboard.rs
      transactions.rs
    components/
      summary_cards.rs
      transaction_form.rs
      transaction_table.rs
```

For a TypeScript frontend:

```text
budget-web/
  src/
    api/
      budgetApi.ts
    pages/
    components/
    models/
```

Keep the same product behavior either way. The frontend should consume the API, not replace it.

### How to approach it

Start with read-only data. First show monthly summary and transactions. Then add the transaction form. After that, add filters and import review.

Do not add charts first. Charts are useful after the data loading, filtering, and summary behavior is correct.

### Rust you practice

- Browser/API boundaries.
- Shared DTO design.
- Async UI loading states.
- Form validation.
- Error display.
- Optional Rust-to-Wasm frontend development.

### Done criteria

- The web app can load monthly summary from `budget-api`.
- The transaction table shows data from the API.
- Adding a transaction updates the displayed summary.
- API failures show a visible error.
- Form validation prevents invalid amounts and dates.

## More Apps To Build

- A browser receipt import review page.
- A category budget editor.
- A chart dashboard for month-over-month spending.
- A read-only mobile-friendly finance dashboard.

## References

- [Leptos documentation](https://book.leptos.dev/)
- [Yew documentation](https://yew.rs/docs/getting-started/introduction)
- [wasm-bindgen guide](https://wasm-bindgen.github.io/wasm-bindgen/)
- [Rust and WebAssembly book](https://rustwasm.github.io/docs/book/)
- [MDN Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [MDN Forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
