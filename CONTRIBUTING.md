# Contributing to `blood-reconcile`

`blood-reconcile` is a pure, deterministic, zero-capability (`caps: []`) settlement reconciliation engine written in Blood.

## Non-Negotiable Invariants

- **`caps: []` stays empty:** Never add `.Fs`, `.Net`, `.Clock`, `.Env`, or `.Process` to `package.blood` or add host-service `needs` to production functions.
- **Zero floating-point math:** All minor-unit amounts, fee deductions, batch sums, and 128-bit `Sum128` conservation totals use exact unsigned integer arithmetic with explicit overflow checks.
- **Strict order-independence & conservation:** Permuting `internal` or `external` input slices in any order MUST produce a bit-for-bit identical `ReconcileReport`, and every report MUST satisfy `verify_report_conservation` (every input entry accounted for exactly once + exact per-`(currency, direction)` integer conservation `matched_internal == matched_external + total_fees`).
- **Fail-closed batch matching:** Many-to-one `BatchNet` matching MUST reject mixed-currency or mixed-direction batches, date-lag violations on any member entry, batch sum overflows, and negative fees (`sum_internal < external.amount_minor`).

## Local Verification

```sh
blood check --all-errors
blood lint
blood test
blood test --release --engine native
blood test --release --guard=underflow
blood test --release --asan
blood test --fuzz 5s
blood bench --samples 10 --min-ms 150
blood-mutants --repo . --diff origin/main --fail-under 85
```

*(Pass `--allow-empty` to `blood-mutants` on docs-only/test-only PRs.)* Keep benchmarks in `bench_tests.blood` so downstream `caps: []` consumers resolve cleanly. Contributions are dual-licensed under **`MIT OR Apache-2.0`**.
