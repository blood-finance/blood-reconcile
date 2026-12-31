<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg" />
    <img src="assets/banner-dark.svg" alt="blood-reconcile — Order-independent three-way settlement reconciliation & break classification" width="100%" />
  </picture>
</div>

<p align="center">
  <strong>Order-independent three-way settlement reconciliation &amp; break classification.</strong>
</p>

<p align="center">
  <a href="https://github.com/anomalyco/blood"><img src="https://img.shields.io/badge/Blood-0.0.28-dc2626?style=flat-square" alt="Blood 0.0.28" /></a>
  <img src="https://img.shields.io/badge/caps-none%20%5B%5D-dc2626?style=flat-square" alt="caps: []" />
  <a href="https://github.com/jackrdye/blood-mutants"><img src="https://img.shields.io/badge/mutants-95.61%25-238636?style=flat-square" alt="Mutation kill rate 95.61%" /></a>
  <a href="LICENSE-MIT"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-1f6feb?style=flat-square" alt="MIT OR Apache-2.0" /></a>
</p>

<p align="center">
  <a href="#verification--performance-scorecard">Scorecard</a> ·
  <a href="#install">Quickstart</a> ·
  <a href="#quick-example">Demo</a> ·
  <a href="https://github.com/blood-finance">Blood Finance Org</a>
</p>

> [!WARNING]
> **Pre-alpha / unaudited.** Built on pre-alpha `anomalyco/blood` (`v0.0.28`). Not audited and not intended for production real-money funds — use synthetic data only.

## Verification & Performance Scorecard

| Axis | Verified Status (`Blood 0.0.28 #43475fb3` check/lint/test/fuzz; baseline mutants/benches `0.0.26`, `macos-arm64`) |
| :--- | :--- |
| **Capability Isolation** | `caps: []` · zero production `needs {}` host services · zero floats |
| **Checks & Sanitizers** | `blood check --all-errors` · `0` lint · 14/14 VM & `-O3` native · `--guard=underflow` · `--asan` |
| **Timed VM Fuzzing** | `blood test --fuzz 5s` — **0 failures** (1,426 cases, 86 corpus, **1,305 edges** observed) |
| **Mutation Testing** | [`blood-mutants`](https://github.com/jackrdye/blood-mutants) unfiltered: **95.61%** (109/114 viable killed, 5 survived, **0 unviable**, 0 timeouts) |
| **Native `-O3` Speed** | `bench_reconcile_100_exact_and_fee`: **10,666 ns/iter** (200 entries) · `bench_reconcile_batch_payouts`: **6,009.2 ns/iter** (20 batches / 100 internal entries) |

## Features (`v0.1.0`)

- **Strict input validation & canonical order-independence (`engine.blood`):**
  - Rejects zero IDs (`ZeroId`), duplicate internal or external IDs (`DuplicateInternalId` / `DuplicateExternalId`), empty `ref_key` / `batch_key` / `currency` (`EmptyRefKey` / `EmptyBatchKey` / `EmptyCurrency`), and zero amounts (`ZeroAmount`).
  - Canonicalizes both internal and external inputs by ascending `Entry.id` before matching so **any permutation of input slices produces a bit-for-bit identical `ReconcileReport`**.
- **Duplicate external statement detection (`BreakKind.DuplicateExternal`):**
  - Detects duplicate external `(ref_key, currency, amount_minor, direction)` entries deterministically, retaining the lowest-ID external entry as active and emitting `DuplicateExternal` breaks for higher-ID duplicates.
- **Multi-pass deterministic reconciliation pipeline (`reconcile`):**
  - **Pass 1a (`MatchKind.Exact`):** 1-to-1 exact matching on `ref_key` enforcing currency equality, direction equality, and `abs_diff(value_date) <= max_date_lag_days`.
  - **Pass 1b (`MatchKind.WithinFeeTolerance`):** 1-to-1 matching on `ref_key` where `0 < internal - external <= max_fee_tolerance_minor` (choosing the smallest valid fee; external amounts strictly above internal are never accepted as negative fees).
  - **Pass 2 (`MatchKind.BatchNet`):** Many-to-one batch payout matching grouping unmatched internal entries by `batch_key` against a single unmatched external payout line with `ref_key == batch_key` (exact or within `max_fee_tolerance_minor`), failing closed on mixed currency/direction batches, date-lag violations on any member entry, or `u64` batch-sum overflow (`Error.Overflow`).
  - **Pass 3 (Mismatch classification):** Pairs remaining shared-`ref_key` entries and classifies breaks in strict precedence: `CurrencyMismatch` → `DirectionMismatch` → `DateLagExceeded` → `AmountMismatch`.
  - **Pass 4 (Unmatched breaks):** Emits remaining unmatched entries deterministically as `MissingExternal` and `MissingInternal`.
- **128-bit conservation verifier (`verify_report_conservation`):**
  - Proves exact-once bijection of every internal and external input entry (zero dropped entries, zero double-matching, zero fabricated IDs), per-record `ref_key` / `batch_key`, `MatchKind` cardinality and fee invariants, currency, direction, and amount consistency, valid `BreakKind` ID presence shapes and source-entry cross-checks (`ref_key`, currency, direction, value-date, and amount), and overflow-free 128-bit `Sum128` conservation per `(currency, direction)` (`matched_internal == matched_external + total_fees`).

## Install

```sh
blood pkg add github:blood-finance/blood-reconcile@v0.1.0 --name blood_reconcile
```

Or pin directly in `package.blood` with zero ambient capabilities:

```blood
deps: [
    Dep {
        name: "blood_reconcile"
        source: .Git {
            url: "https://github.com/blood-finance/blood-reconcile"
            tag: "v0.1.0"
        }
        caps: []
    }
]
```

```sh
blood pkg lock && blood map blood_reconcile
```

## Quick Example

```blood
namespace demo

pub fn run_reconcile() -> blood_reconcile.ReconcileReport fails { blood_reconcile.Error } {
    let internal: [blood_reconcile.Entry; 3] = [
        blood_reconcile.Entry {
            id: 1,
            ref_key: "TX-100",
            batch_key: .None,
            currency: "USD",
            amount_minor: 10_000,
            direction: blood_reconcile.Direction.Credit,
            value_date: 20_000u32,
        },
        blood_reconcile.Entry {
            id: 2,
            ref_key: "CH-1",
            batch_key: .Some("PO-2026-01"),
            currency: "USD",
            amount_minor: 4_000,
            direction: blood_reconcile.Direction.Credit,
            value_date: 20_000u32,
        },
        blood_reconcile.Entry {
            id: 3,
            ref_key: "CH-2",
            batch_key: .Some("PO-2026-01"),
            currency: "USD",
            amount_minor: 6_000,
            direction: blood_reconcile.Direction.Credit,
            value_date: 20_001u32,
        },
    ]
    let external: [blood_reconcile.Entry; 2] = [
        blood_reconcile.Entry {
            id: 101,
            ref_key: "TX-100",
            batch_key: .None,
            currency: "USD",
            amount_minor: 9_975,
            direction: blood_reconcile.Direction.Credit,
            value_date: 20_001u32,
        },
        blood_reconcile.Entry {
            id: 102,
            ref_key: "PO-2026-01",
            batch_key: .None,
            currency: "USD",
            amount_minor: 9_950,
            direction: blood_reconcile.Direction.Credit,
            value_date: 20_001u32,
        },
    ]
    let cfg: blood_reconcile.ReconcileConfig = blood_reconcile.ReconcileConfig {
        max_fee_tolerance_minor: 50,
        max_date_lag_days: 2u32,
    }
    let report: blood_reconcile.ReconcileReport = blood_reconcile.reconcile(internal, external, cfg)?
    blood_reconcile.verify_report_conservation(internal, external, report)?
    report
}
```

> Star `blood-reconcile` to keep permutation-invariant settlement matching, batch payout netting, and 128-bit conservation checks handy.

## Verification & Benchmarks

Verified on Apple Silicon (`macos-arm64`, Blood `0.0.26` `#26b18274`; benchmark timings vary with CPU model and machine load):

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
```

| Benchmark | Sampled Median (`-O3`) | p95 | Peak RSS | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `blood_reconcile.bench_reconcile_100_exact_and_fee` | **10,666 ns/iter** | 10,781 ns/iter | 2.2 MiB | 100 internal vs. 100 external entries (60 exact + 35 fee-tolerance + 5 `AmountMismatch` breaks) |
| `blood_reconcile.bench_reconcile_batch_payouts` | **6,009.2 ns/iter** | 6,170.8 ns/iter | 1.9 MiB | 20 many-to-one batch payouts (100 internal entries grouped 5-per-batch against 20 external net payout lines) |

## Contributing & Security

See [AGENTS.md](AGENTS.md) (for coding agents & fast repo orientation), [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md).

## License

Dual-licensed under **`MIT OR Apache-2.0`** ([LICENSE-MIT](LICENSE-MIT) / [LICENSE-APACHE](LICENSE-APACHE)).
