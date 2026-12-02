---
name: add-tracy-spans
description: Add or refine Rust tracing spans for Tracy profiling across Teamy projects, deciding which spans should stay always-on versus gated behind feature = "tracy".
---

# Add Tracy Spans

Instrument a concrete user flow so Tracy captures explain where time goes without adding hot-loop overhead to normal builds. For the broader profiling, `CommandTimer`, and `teamy-profiler` workflow, read `G:/Programming/Repos/teamy-docs/src/performance-analysis.md` (or [Optimize performance](https://teamdman.github.io/teamy-docs/performance-analysis.html)).

## Workflow

Work top down on one concrete flow (startup, query, render frame, parse pipeline) instead of instrumenting an entire file:

1. Add a small number of always-on coarse spans at major phase boundaries.
2. Capture a trace using `teamy-profiler run cargo ...` (or the repo's profiling wrapper such as `run-profiler.ps1` / `run-tracing.ps1` if present).
3. Identify the hottest child region and add one deeper layer only there, gating high-volume inner spans behind `feature = "tracy"`.
4. Re-capture and prune spans that add noise without answering the performance question.

## Always-on vs. `tracy`-gated spans

| Situation | Style |
| --- | --- |
| App/command entrypoint, one-time startup phase, major lifecycle boundary | Always-on `#[instrument(level = "info", skip_all)]` or `tracing::info_span!` |
| Expensive OS, file, device, network, or resource-load call | Always-on `info_span!` |
| Tight per-item loop (cell, glyph, line, record, packet, chunk) | `#[cfg(feature = "tracy")]` block `debug_span!` |
| Per-frame render work, per-message loop, or rayon parallel closure | `#[cfg(feature = "tracy")]` block `debug_span!` |
| Hot helper function | `#[cfg_attr(feature = "tracy", instrument(level = "debug", skip_all))]` |
| Tiny helper called constantly | Omit unless actively diagnosing it |

Do not gate every span behind `feature = "tracy"`—keep coarse phase spans available for normal structured logging (`--log-file` NDJSON span-close timings). Reference style: `teamy-mft` (`src/mft/fast_entry.rs` for gated hot spans, `src/cli/command/query/query_cli.rs` for coarse always-on spans).

## Rust patterns

```rust
// Coarse function boundary
#[tracing::instrument(level = "info", skip_all)]
fn run_query(...) -> eyre::Result<()> { ... }

// Hot inner function (Tracy builds only)
#[cfg_attr(feature = "tracy", tracing::instrument(level = "debug", skip_all))]
fn hot_inner_step(...) { ... }

// Gated block span (clippy-safe when semicolon_outside_block and semicolon_if_nothing_returned are enabled)
let () = {
    #[cfg(feature = "tracy")]
    let _span = tracing::debug_span!("rasterize_glyph_run").entered();
    do_work();
};
```

- **Async code:** do not hold an `.entered()` guard across `.await`; use `#[instrument]` or `Future::instrument(...)`.
- **Frame-based apps:** emit a frame mark at the end of each frame:

```rust
#[cfg(feature = "tracy")]
tracing::info!(message = "finished frame", tracy.frame_mark = true);
```

## Span fields and logs

- **Skip large or noisy arguments** with `skip_all` or explicit `skip(...)`.
- **Do not attach dynamic fields to short, high-frequency spans** you want to aggregate in Tracy statistics. Tracy groups statistics by rendered span name, so `flush_output{bytes=6246}` fragments into thousands of separate entries instead of one aggregate. Put bounded fields (counts, modes, identifiers) on coarse, low-frequency spans only.
- **Keep logs separate from spans:** use `info!`/`warn!`/`error!` for state changes and failures, and spans for timing boundaries.
