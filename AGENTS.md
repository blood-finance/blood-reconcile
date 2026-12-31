# `blood-reconcile` — Agent & Contributor Guide

Permutation-invariant two-way and three-way financial settlement reconciliation & break classification (`caps: []`). (Verified on Blood `0.0.28`.)

## 1. Fast Orientation
```sh
blood map .                  # Package modules & public symbols
blood show blood_reconcile.Error  # Inspect typed error / core definitions
```

## 2. File Map
- `types.blood` — Ledger/statement entry structs, tolerance policy, match pairs, and break classifications
- `engine.blood` — Deterministic order-independent matching and break detection engine
- `reconcile_tests.blood / bench_tests.blood` — Permutation-invariance, conservation, fuzz, and benchmark suites

## 3. Hard Invariants
- Strict `caps: []` and zero floats.
- Reconciliation results must be permutation-invariant (identical matches/breaks regardless of input ordering) with zero dropped entries.
- Keep `bench_*` functions strictly in `bench_tests.blood` and `blood lint` at `0` findings.

## 4. Mandatory Verification Gate
```sh
blood check --all-errors && blood lint
blood test && blood test --release --engine native
blood test --release --guard=underflow && blood test --release --asan
blood test --fuzz 5s
blood-mutants --repo . --diff origin/main --fail-under 90
```
