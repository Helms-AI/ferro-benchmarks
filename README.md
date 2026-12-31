# Helms-AI / ferro-benchmarks

Reproducible, zero-unsafe Ferro benchmark suite comparing Ferro against Blood, Rust, C, C++, Go, and Zig — counterpart to `Helms-AI/blood-benchmarks` (`anomalyco/blood-benchmarks`).

## Packages

| Sub-package | Namespace | Contract ID | Role |
| :--- | :--- | :--- | :--- |
| `pkg/bench/` | `dev.benchmarks` | `@ferro/dev-benchmarks@1` | Reproducible benchmark harness & receipts |

## GitFlow

- `main` — production releases (`vX.Y.Z`)
- `develop` — active integration branch (tracks upstream parity waves against `anomalyco/blood-benchmarks` `main`)

## Verification

```sh
node .rules/sync.mjs --check
ferro check --json .
ferro test .
```
