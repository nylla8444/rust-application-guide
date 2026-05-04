# Stage 10: Systems And Performance

## Goal

Understand the lower-level parts of Rust that matter when applications need performance, predictable resource use, concurrency, FFI, or platform integration.

## Prerequisites

- Strong ownership and borrowing fundamentals.
- Comfort reading standard library documentation.
- Basic operating system concepts.
- Testing and profiling discipline.

## What you need to know

### Performance starts with measurement

Do not optimize from vibes. Measure:

- wall-clock time;
- allocations;
- memory use;
- CPU profiles;
- I/O wait;
- contention;
- binary size;
- startup time.

Use release builds for performance measurements:

```powershell
cargo build --release
cargo bench
```

### Data layout

Rust gives you control over allocation and layout, but application code should use that power deliberately.

Learn:

- stack versus heap;
- `Box<T>`, `Rc<T>`, and `Arc<T>`;
- `Vec<T>` capacity behavior;
- slices and iterators;
- `Cow<'a, T>` when borrowed-or-owned data is useful;
- avoiding unnecessary allocation in hot paths.

### Concurrency

Rust makes data races hard, not architecture automatic.

Learn:

- threads;
- channels;
- `Send` and `Sync`;
- `Arc`;
- `Mutex` and `RwLock`;
- atomics at a high level;
- when async is not the same as parallelism.

### Unsafe and FFI

Most application developers should avoid `unsafe` until they can explain the exact invariant being upheld. FFI and low-level integration may require it, but isolate it behind safe APIs and test heavily.

## Design decisions

- What is the actual bottleneck?
- Is the workload CPU-bound, I/O-bound, or lock-bound?
- Is latency or throughput more important?
- Can data be streamed instead of buffered?
- Is a dependency doing unnecessary work?
- Is unsafe justified by a measured need or external API boundary?

## Common traps

- Optimizing debug builds.
- Replacing clear code with complex code without measurement.
- Using `Arc<Mutex<T>>` as the default design.
- Copying large values accidentally.
- Holding locks during I/O.
- Adding unsafe code to silence the compiler.

## Build something useful: Spending history analyzer

Create a tool named `spend-analyzer` that analyzes larger transaction histories and reports trends, category totals, recurring merchants, and unusual spending.

### What it should do

- Read one or more large transaction exports.
- Parse each row into a structured transaction when possible.
- Count monthly income, expenses, and savings rate.
- Track top categories and merchants.
- Compare single-threaded and parallel implementations.
- Benchmark parsing and aggregation.

### Beginner-friendly V1

Read one transaction CSV, calculate monthly totals by category, and print a summary.

### Useful V2

Add top merchants, invalid-row reporting, recurring spending detection, and multiple input files.

### Serious V3

Add parallel processing, benchmarks, and allocation-focused optimization.

### Shape of the app

```text
src/
  main.rs
  parser.rs       # parse one row
  aggregate.rs    # combine records into stats
  parallel.rs     # parallel execution strategy
  report.rs
benches/
  parse.rs
```

Make the parser pure and testable. Make aggregation explicit so parallel workers can produce partial summaries and merge them.

### How to approach it

Start with correctness on a small fixture. Then create a larger generated fixture. Measure the baseline before adding parallelism. If parsing dominates, optimize parsing. If I/O dominates, parallel parsing may not help.

### Rust you practice

- Iterators and slices.
- Avoiding unnecessary allocation.
- Parallel processing with Rayon.
- Benchmarking with Criterion.
- Designing mergeable data structures.

### Done criteria

- Benchmarks compare at least two approaches.
- The optimized version is justified by measurement.
- Invalid rows are counted and reported.
- Large files do not require loading everything into memory at once unless you measured and accepted that tradeoff.

## More Apps To Build

- Benchmark two parsers for the same input format.
- Build a directory scanner that compares single-threaded and parallel versions.
- Profile a JSON processing CLI and reduce allocations.
- Wrap a small C library behind a safe Rust API.

## References

- [Rust Performance Book](https://nnethercote.github.io/perf-book/)
- [Criterion documentation](https://docs.rs/criterion/latest/criterion/)
- [rayon documentation](https://docs.rs/rayon/latest/rayon/)
- [std::thread](https://doc.rust-lang.org/std/thread/)
- [std::sync](https://doc.rust-lang.org/std/sync/)
- [The Rustonomicon](https://doc.rust-lang.org/nomicon/)
- [Rust FFI Omnibus](https://jakegoulding.com/rust-ffi-omnibus/)
