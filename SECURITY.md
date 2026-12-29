# Security Policy (`blood-reconcile`)

> **Pre-Alpha / Unaudited:** `blood-reconcile` is experimental, built on pre-alpha `anomalyco/blood` (`v0.0.26`), and has not undergone an independent security or financial-controls audit. Do **not** deploy as an authoritative production settlement control without independent verification.

## Security Scope

High-priority issues for `blood-reconcile` include:
- Any conservation violation where an internal or external entry is dropped, double-matched, or fails `matched_internal == matched_external + total_fees` per `(currency, direction)`
- Any integer overflow or underflow in batch summation, fee-tolerance comparison, date-lag calculation, or `Sum128` conservation accumulation
- Any bypass of currency, direction, date-lag, fee-ceiling, or duplicate-external (`DuplicateExternal`) checks
- Any non-determinism or input-order dependence in `reconcile` output
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
