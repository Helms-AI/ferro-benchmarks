---
description: "Core repository invariants, naming taxonomy, build/test commands, and fairness standards for Helms-AI/ferro-benchmarks"
mode: always
priority: 10
---

# Repo Scope: `Helms-AI/ferro-benchmarks`

- **Owns:** Reproducible, zero-unsafe Ferro benchmark suite (`dev.benchmarks`, `@ferro/dev-benchmarks@1`) comparing Ferro against Blood, Rust, C, C++, Go, and Zig — counterpart to `Helms-AI/blood-benchmarks` (`anomalyco/blood-benchmarks`).
- **Pure-Ferro `pkg/` & 0 `.blood` files:** Keep every file inside `pkg/` strictly `.ferro` (zero `.blood`, `.md`, `.json`, `.py`, `.sh`, `.js`, `.ts`). Place docs/results at root/`docs/`.
- **Blood parity & taxonomy:** Match Blood's `Workspace { members: ["pkg/**"] }` and `Package { name, src, version, caps, deps }` manifests; use `namespace dev.benchmarks;` and zero-vtable harnesses.
- **Measurement integrity:** Enforce reproducible fixture isolation, explicit compiler version/SHA pinning, parity verification before timing comparisons, and honest noise/load reporting.
- **Stop boundary:** Modify only `Helms-AI/ferro-benchmarks` — never edit `ferro`, `blood`, or `blood-benchmarks`.
- **Verification commands:** `node .rules/sync.mjs --check`, `ferro check --json .`, and `ferro test .`.
