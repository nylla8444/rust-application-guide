# Stage 4: Terminal User Interfaces

## Goal

Build interactive terminal applications with state, input handling, rendering, and a clean event loop.

## Prerequisites

- CLI basics.
- Enums and state modeling.
- Error handling.
- Comfort separating application state from presentation.

## What you need to know

### TUI architecture

A TUI is usually a loop:

1. read input or tick event;
2. update application state;
3. render the current state;
4. repeat until exit.

The most important design choice is to keep state updates separate from drawing code. Rendering should display state, not secretly change it.

### Crates

Use [ratatui](https://docs.rs/ratatui/latest/ratatui/) for terminal UI widgets and layout. Use [crossterm](https://docs.rs/crossterm/latest/crossterm/) for terminal control and input events.

### State modeling

Use enums for modes:

```rust
enum Mode {
    Browsing,
    Editing,
    ConfirmQuit,
}
```

Use explicit commands for input:

```rust
enum Command {
    MoveUp,
    MoveDown,
    Open,
    Save,
    Quit,
}
```

This makes key bindings configurable and testable.

### Terminal constraints

Terminal apps must handle:

- small screen sizes;
- color limitations;
- alternate screen cleanup;
- raw mode cleanup after panic or error;
- keyboard differences across terminals;
- accessibility and readable contrast.

## Design decisions

- Is the app modal or modeless?
- Can every action be done with the keyboard?
- What state should persist after exit?
- How will long-running tasks report progress?
- Does the app need async tasks, threads, or only synchronous events?

## Common traps

- Updating state inside rendering functions.
- Forgetting to restore the terminal on error.
- Assuming the terminal is always large.
- Blocking input while doing slow work.
- Hard-coding key bindings throughout the code.

## Build something useful: Terminal finance dashboard

Create a TUI named `moneylog-tui` for reviewing your transactions and monthly spending from the terminal.

### What it should do

- Show monthly income, expenses, and balance.
- Show a transaction list.
- Filter by category, account, or month.
- Show category totals.
- Add a quick transaction.
- Reuse the same JSON storage as `moneylog`.

### Beginner-friendly V1

Read transactions from disk, show monthly totals, and display a selectable transaction list.

### Useful V2

Add category filters, account filters, quick add, edit, and delete.

### Shape of the app

```text
src/
  main.rs
  app.rs       # App state and update logic
  event.rs     # keyboard events to commands
  model.rs     # finance view state or re-export core types
  storage.rs   # load/save
  ui.rs        # ratatui rendering only
```

Rendering should be a pure view of state. Keyboard handling should turn terminal events into your own `Command` enum. The update function should apply commands to `App`.

### How to approach it

First make loading, monthly summaries, and filtering work in unit tests. Then add terminal rendering. This prevents terminal details from hiding domain mistakes.

Keep editing mode explicit. For example, `Mode::Normal`, `Mode::EditingTitle`, and `Mode::ConfirmDelete` are easier to reason about than scattered booleans.

### Rust you practice

- State machines with enums.
- Borrowing selected items safely.
- Separating event, update, and render.
- Terminal cleanup on errors.
- Persistence without mixing storage into UI.

### Done criteria

- The terminal returns to normal after exit.
- Small terminal sizes do not panic.
- Summary, filtering, and selection behavior are unit tested without launching the TUI.
- The app can be used entirely by keyboard.

## More Apps To Build

- A TUI todo board with filters and persisted JSON.
- A log viewer with search and pause/resume.
- A Git branch switcher that shells out to Git after confirmation.
- A local markdown note browser.

## References

- [ratatui documentation](https://docs.rs/ratatui/latest/ratatui/)
- [ratatui website](https://ratatui.rs/)
- [crossterm documentation](https://docs.rs/crossterm/latest/crossterm/)
- [std::process](https://doc.rust-lang.org/std/process/)
- [tracing documentation](https://docs.rs/tracing/latest/tracing/)
