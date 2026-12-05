# Darner Engine V2 — experimental maintenance patch

Base: user-supplied 2026.12.03.02 source (not 2026.12.04.01 binary). Built independently of Alpha Resolve V1; that experimental shader override is intentionally excluded.

## Changes
- `shadow.rs`: atomic checked reservation avoids transient over-budget counters and integer overflow. Adds a concurrent reservation regression test.
- `host/send.rs`: critical commit spare-buffer trim drains idle buffers without allocating sorting/partition scratch space; normal trim avoids intermediate tuple vectors. The original retention policy and async resource release remain unchanged.
- `cardmeter.rs`: removes stale list metadata on retired timestamp slots and moves regular list report formatting/sorting outside the global meter mutex. Detailed pipeline reporting remains unchanged.

No game passes are skipped, no synchronization barriers removed, no TDR settings changed, and no `CARD_ALL` change. The existing GPU shader translator and the high-cost game compute shaders are unchanged. These improvements are candidates for CPU overhead and memory-pressure reduction, not a demonstrated fix for GPU execution time or device reset.

## Validation
Unified patch applied cleanly to a fresh extraction; the three resulting files matched the modified source. Rust compilation, regression test execution, GPU validation and FPS testing have not been performed. No Windows compiler is present in the authoring environment.

## Windows build
Use the repository's Rust toolchain and Windows MSVC build prerequisites. From this directory:

    cargo test --locked -p darner-gpu --lib card_reservations_never_publish_over_budget_or_wrap
    cargo build --release --locked -p darner

Output: `target\release\darner.exe` if successful. For driver reset diagnosis, optionally use `cargo build --locked --profile diag -p darner --features diagnostics` and the repository's documented diagnostic switches. Do not assume a diagnostics run has representative performance.

Back up the current executable, saves and settings. Prefer a separate test installation; the base version is older than the current executable. Compare on identical settings, route and save with FG disabled. Compare median/p95 frame time, GPU time, process commit, Windows commit headroom and device-reset frequency. Preserve the original binary for rollback. Do not overwrite the current installation before validation.
