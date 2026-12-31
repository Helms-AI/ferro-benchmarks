# Helms-AI / ferro-benchmarks

Reproducible, zero-unsafe Ferro benchmark suite comparing Ferro against Blood, Rust, C, C++, Go, and Zig — counterpart to `Helms-AI/blood-benchmarks` (`anomalyco/blood-benchmarks`).

## Packages

| Sub-package | Namespace | Contract ID | Role |
| :--- | :--- | :--- | :--- |
| `pkg/bench/` | `dev.benchmarks` | `@ferro/dev-benchmarks@1` | Reproducible benchmark harness & receipts |
| `pkg/bench.driver/` | `dev.bench.driver` | `@ferro/dev-bench-driver@1` | `bbench.v1` locked receipt validator & ABBA schedule |
| `pkg/bench.suites/` | `dev.bench.suites` | `@ferro/dev-bench-suites@1` | 41 zero-unsafe suites registry & deterministic kernel hash |
| `pkg/bench.conformance/` | `dev.bench.conformance` | `@ferro/dev-bench-conformance@1` | Ecosystem-wide 100% parity conformance lock gate |

## GitFlow

- `main` — production releases (`vX.Y.Z`)
- `develop` — active integration branch (tracks upstream parity waves against `anomalyco/blood-benchmarks` `main`)

## Verification

```sh
node .rules/sync.mjs --check
ferro check --json .
ferro test .
```
