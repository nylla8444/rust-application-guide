# Stage 5: Async And Networking

## Goal

Understand Rust async well enough to build networked applications without guessing about runtimes, tasks, cancellation, and shared state.

## Prerequisites

- Ownership and borrowing.
- `Result` and error context.
- Basic HTTP concepts.
- Basic thread and process concepts.

## What you need to know

### Async model

Rust async functions return futures. Futures are lazy until polled by an executor. In most application code, the executor is provided by a runtime such as Tokio.

Learn:

- `async fn` and `.await`;
- `Future`;
- task spawning;
- cancellation by dropping futures;
- timeouts;
- channels;
- `Send` and `'static` bounds when spawning tasks;
- why blocking work should not run on async worker threads.

### Runtime choice

For most networked applications, use [Tokio](https://tokio.rs/). It is widely used and integrates with many crates, including `reqwest`, `axum`, `tonic`, and `sqlx`.

### HTTP clients

Use [reqwest](https://docs.rs/reqwest/latest/reqwest/) for high-level HTTP clients. It supports async and blocking clients, JSON, forms, multipart, redirects, proxies, cookies, and TLS.

### Observability

Async apps are harder to debug with plain prints because many tasks interleave. Use [tracing](https://docs.rs/tracing/latest/tracing/) for structured events and spans.

### Shared state

Use the simplest state model that works:

- owned values passed into tasks;
- channels for work queues;
- `Arc<T>` for shared immutable state;
- `Arc<Mutex<T>>` or async locks only when shared mutation is truly needed;
- database or storage when state must survive process restart.

## Design decisions

- What is the runtime boundary?
- Which tasks own which resources?
- How does shutdown work?
- What gets cancelled on timeout?
- How are retries limited?
- Is backpressure needed?

## Common traps

- Calling blocking file, CPU, or network operations inside async tasks.
- Holding a mutex guard across `.await`.
- Spawning tasks without tracking their lifecycle.
- Retrying forever without jitter, limits, or observability.
- Using async because it sounds advanced when synchronous code is enough.

## Build something useful: Exchange rate monitor

Create a CLI named `ratewatch` that fetches exchange rates or public price data concurrently and reports the latest values. This is useful if your finance tracker has multi-currency transactions.

### What it should do

- Read currency pairs or symbols from a file.
- Fetch many sources concurrently with a configurable limit.
- Apply request timeouts.
- Retry transient failures a limited number of times.
- Print a summary table.
- Optionally emit JSON for automation.

### Beginner-friendly V1

Fetch one public endpoint and print one value.

### Useful V2

Add bounded concurrency, timeouts, retries, and JSON output.

### Shape of the app

```text
src/
  main.rs
  config.rs
  monitor.rs    # async fetching logic
  model.rs      # RateCheck, CheckResult
  output.rs
```

Use Tokio as the runtime and `reqwest::Client` for HTTP. Reuse one client instead of creating one per request.

### How to approach it

Model the result first. A failed DNS lookup, timeout, invalid response, and successful value are different outcomes. Do not flatten them all into "failed" too early.

Use a concurrency limiter such as a semaphore or a stream with bounded concurrency. This teaches that async is not permission to start unlimited work.

### Rust you practice

- `async fn` and `.await`.
- Shared client ownership.
- Timeouts and retries.
- Structured errors.
- `tracing` spans around requests.

### Done criteria

- A slow source does not block all other checks.
- Concurrency is bounded.
- Timeouts are visible in output.
- The app can run repeatedly without leaking tasks.

## More Apps To Build

- A concurrent URL checker with timeouts and JSON output.
- A file downloader with progress and cancellation.
- A TCP echo server with connection limits.
- A job runner that uses channels and graceful shutdown.

## References

- [Async Book](https://rust-lang.github.io/async-book/)
- [Tokio tutorial](https://tokio.rs/tokio/tutorial)
- [Tokio async in depth](https://tokio.rs/tokio/tutorial/async)
- [tokio crate documentation](https://docs.rs/tokio/latest/tokio/)
- [reqwest documentation](https://docs.rs/reqwest/latest/reqwest/)
- [tracing documentation](https://docs.rs/tracing/latest/tracing/)
- [std::future](https://doc.rust-lang.org/std/future/)
