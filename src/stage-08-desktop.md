# Stage 8: Desktop Apps

## Goal

Build desktop applications with Rust while understanding UI architecture, platform integration, packaging, updates, and boundaries between frontend and backend code.

## Prerequisites

- Application state modeling.
- Files and configuration.
- Async basics if the app talks to services.
- Basic UI concepts: events, state, rendering, and user workflows.

## What you need to know

### Desktop options

Rust desktop development has several viable paths:

- [Tauri](https://v2.tauri.app/) for apps with a web frontend and Rust backend.
- [egui](https://docs.rs/egui/latest/egui/) and [eframe](https://docs.rs/eframe/latest/eframe/) for immediate-mode native-style tools.
- [iced](https://iced.rs/) for Elm-inspired GUI architecture.

Pick based on the product:

- Use Tauri when you want HTML/CSS UI, web ecosystem components, and OS integration through Rust commands.
- Use egui when you want fast internal tools, inspectors, editors, visualizers, or apps where immediate-mode UI is a good fit.
- Use iced when you want a strongly typed retained application model with messages and update logic.

### Tauri architecture

A Tauri project usually has:

- frontend assets and UI code;
- a `src-tauri` Rust crate;
- command handlers exposed to the frontend;
- configuration in `tauri.conf.json`;
- capabilities and permissions;
- platform-specific packaging.

Treat the webview boundary like an API. Validate inputs, return typed results, and avoid exposing broad filesystem or shell access.

### Native GUI architecture

For egui or iced, model:

- application state;
- messages or commands;
- long-running tasks;
- view rendering;
- persistence;
- error display.

UI code changes often. Keep core logic in modules that do not depend on the GUI framework.

### Packaging

Desktop apps require more than a binary:

- icons;
- app metadata;
- code signing for some platforms;
- installers or bundles;
- auto-update strategy;
- crash and log collection;
- platform-specific filesystem locations.

## Design decisions

- Is the UI web-based, immediate-mode, or retained?
- What work happens on the UI thread?
- How do background tasks report progress?
- Which app data should persist, and where?
- What permissions does the app need?
- How will updates be distributed?

## Common traps

- Blocking the UI thread.
- Exposing powerful backend commands without validation.
- Mixing UI state with durable domain state.
- Ignoring platform conventions for config and data directories.
- Treating packaging as something to solve only at the end.

## Build something useful: Desktop finance review tool

Create a desktop app named `moneylog-desktop` that helps review spending visually without needing to run terminal commands.

### What it should do

- Show transactions in a sortable table.
- Show monthly income, expenses, and balance.
- Show category totals.
- Let the user import a CSV statement.
- Let the user edit category or merchant cleanup fields.
- Save changes back to the same ledger or database.

Use Tauri if you want an HTML/CSS interface. Use egui if you want a pure Rust desktop tool with fast iteration.

### Beginner-friendly V1

Load transactions and display a table plus monthly totals. No editing yet.

### Useful V2

Add CSV import, category editing, charts, and saved filters.

### Shape of the app

For Tauri:

```text
src-tauri/
  src/
    commands.rs    # frontend-callable commands
    ledger.rs      # load/save finance data
    model.rs
    commands.rs    # import, update, summarize
```

For egui:

```text
src/
  app.rs        # UI state
  ledger.rs
  model.rs
  actions.rs
  storage.rs
```

Keep finance operations in Rust domain modules. The UI should request summaries, display results, and validate changes before saving.

### How to approach it

Build the ledger loading and summary functions before connecting them to a UI. They should return structured data and clear errors. Then add editing only after the read-only dashboard is useful.

### Rust you practice

- Desktop UI state.
- Background work without blocking UI.
- Safe data editing.
- Separating preview from mutation.
- Persisting finance data.

### Done criteria

- The app can load hundreds or thousands of transactions without freezing permanently.
- Editing or importing requires confirmation.
- The same summary logic is testable without launching the UI.
- Errors are visible to the user without panics.

## More Apps To Build

- A desktop markdown note manager.
- A local SQLite database browser.
- A file renaming preview tool with undo.
- A Tauri app that uses a Rust command to process files selected in the frontend.
- An egui dashboard that visualizes live logs.

## References

- [Tauri documentation](https://v2.tauri.app/)
- [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/)
- [Tauri create project guide](https://v2.tauri.app/start/create-project/)
- [Tauri project structure](https://v2.tauri.app/start/project-structure/)
- [tauri crate documentation](https://docs.rs/tauri/latest/tauri/)
- [egui documentation](https://docs.rs/egui/latest/egui/)
- [egui repository](https://github.com/emilk/egui)
- [eframe documentation](https://docs.rs/eframe/latest/eframe/)
- [iced website](https://iced.rs/)
- [iced guide](https://book.iced.rs/)
