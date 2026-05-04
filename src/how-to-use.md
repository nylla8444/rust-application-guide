# How To Use This Guide

Use this book as a map, not a recipe. For each stage, read the goal, check the prerequisites, then build a small app in that domain. The app should be small enough to finish, but real enough to force design decisions.

## The study loop

For each stage:

1. Read the chapter once without coding.
2. Write down the concepts you do not understand.
3. Read the linked references only for those concepts.
4. Build the main app described in the chapter.
5. Use the extra app ideas only after the main app works.
6. Refactor it after it works.
7. Add tests, docs, and release notes.
8. Write a short retrospective: what felt awkward, what the compiler forced you to clarify, and what you would change next time.

The refactor is where most Rust learning happens. First versions often fight the borrow checker because ownership has not been made explicit. A second version usually has clearer data flow, smaller types, and better boundaries.

## How to choose projects

Prefer projects with:

- real input and output;
- error cases;
- at least one external crate;
- tests that can run without special services;
- a user-facing interface, even if simple.

Avoid projects that are mostly wrappers around an API until you understand the application structure. Rust learning improves when you model state, errors, ownership, and boundaries yourself.

## What "build guide" means here

Each stage gives you one useful app to create. The guide tells you what the app should do, how to shape the modules, which crates to consider, and what decisions matter. It intentionally does not give a full file-by-file tutorial. You should still have to design names, model data, read compiler errors, and decide how your version should behave.

## Keep it beginner-friendly

Every main app has a small first version. Build that first, even if you can imagine a much larger product.

Use this rule:

- If the app takes more than a weekend before it does anything useful, the first version is too large.
- If the app does not solve a real annoyance, the idea is too artificial.
- If you cannot explain the core data types, pause and simplify the design.

The right first version should feel almost boring. The learning comes from making it correct, testable, and pleasant to use.

## When to move on

Move to the next stage when you can answer these questions without guessing:

- What owns the important data?
- Which functions borrow and which consume values?
- What are the error types?
- What parts are synchronous and what parts are asynchronous?
- What should be tested with unit tests, integration tests, or manual checks?
- Which dependencies are core to the design and which are convenience tools?

## How to read crate documentation

For every crate you adopt, check:

- the crate purpose and maintenance status;
- sample usage in the crate docs;
- feature flags;
- minimum supported Rust version if stated;
- dependency count and platform assumptions;
- whether the crate is best for applications, libraries, or both.

Use [docs.rs](https://docs.rs/) for API documentation and [crates.io](https://crates.io/) for metadata. Read the repository README when the docs are thin.
