# Introduction

This book is a practical guide for learning Rust by building real applications you could use in everyday development. It is not a full step-by-step tutorial for one app. Instead, each chapter gives you:

- the goal of the application area;
- the Rust concepts you need before starting;
- the crates and tools worth knowing;
- the design choices that matter;
- common mistakes to avoid;
- additional app ideas you can build for practice;
- working reference links for deeper study.

The target path is beginner to advanced application developer. The early versions are intentionally small, but the projects are not meant to be disposable toys. You should eventually be able to look at a product idea and decide what Rust architecture, crates, runtime model, storage model, error strategy, testing approach, and release process fit the problem.

## Building Applications With Rust

Rust is often introduced through language features: ownership, borrowing, lifetimes, traits, enums, pattern matching, macros, and concurrency. Those are essential, but applications force you to combine them with product constraints:

- command line usability;
- configuration and data formats;
- files, paths, permissions, and operating system behavior;
- async networking and cancellation;
- HTTP servers and clients;
- persistence and migrations;
- desktop packaging;
- WebAssembly boundaries;
- observability, testing, and releases.

The theme of this guide is simple: learn enough Rust theory to make the next application design decision correctly.

## Project philosophy

Each stage has one main app. The app should be useful even in its smallest version, then grow as your Rust skill improves.

For every app, think in three scopes:

- **V1:** small enough for a beginner to finish.
- **V2:** useful enough to keep using.
- **V3:** serious enough to teach architecture, testing, and release tradeoffs.

When a chapter says "build this," it means build the V1 first. Do not try to build the final product immediately.

## Expected background

You do not need to be an expert programmer, but you should be comfortable with:

- using a terminal;
- editing source files;
- reading compiler errors carefully;
- basic Git workflows;
- basic HTTP and JSON concepts;
- at least one other programming language.

If Rust is your first language, you can still use this guide, but move slowly through the official Rust Book before taking on the later chapters.

## Primary references

Start with these and keep them open:

- [Rust Documentation](https://doc.rust-lang.org/)
- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [The Rust Reference](https://doc.rust-lang.org/reference/)
- [The Cargo Book](https://doc.rust-lang.org/cargo/)
- [The rustdoc Book](https://doc.rust-lang.org/rustdoc/)
- [Rust API documentation](https://doc.rust-lang.org/std/)
- [crates.io](https://crates.io/)
- [docs.rs](https://docs.rs/)
