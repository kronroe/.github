# Kronroe

**Embedded temporal property graph database — bi-temporal facts as a first-class engine primitive.**

Kronroe redesigns the embedded graph engine for temporal knowledge evolution. The DuckDB analogy: DuckDB didn't do SQLite better — it redesigned the engine for analytical workloads. Kronroe does the same for graph databases with temporal data.

## What it is

- **Pure Rust** — no C dependencies, cross-compiles to iOS/Android/WASM
- **Bi-temporal by design** — every fact carries valid time + transaction time at the engine level, not the application level
- **Embedded** — no server required, runs on-device like SQLite
- **AI-native** — built-in MCP server, vector search, and a high-level agent memory API

## Availability

Kronroe is **pre-launch**. The source repository is private, and Kronroe is **not distributed through public package registries**. Earlier AGPL-3.0 versions were yanked from crates.io and PyPI on 9 May 2026 as part of a relicensing transition; the core packages will not return to those registries.

Distribution will be exclusively through [kronroe.dev](https://kronroe.dev), which currently serves a holding page while the new site is deployed. For access or licensing enquiries in the meantime, contact **hi@kronroe.dev**.

## Platform support

| Platform | Ships as | Status |
|----------|----------|--------|
| Native (macOS / Linux / Windows) | Rust crate, built from source | ✅ |
| iOS / iPadOS | XCFramework + Swift Package | ✅ |
| WebAssembly (browser) | WASM module (`wasm-pack`) | ✅ |
| Python | PyO3 extension module | ✅ |
| AI agents (MCP) | stdio MCP server binary | ✅ |
| Android | Kotlin wrapper over hand-written JNI (`.so` per ABI) | 🚧 |

Android bindings are built and cross-compile for all four ABIs, but the exposed surface is still limited to the bi-temporal store and per-entity fact lookup — search is not yet available there.

## Why bi-temporal matters

Standard databases record *what you know*. Bi-temporal databases record *what you know* and *when it was true in the world* — independently. This makes Kronroe the right foundation for AI agent memory, audit logs, and any system where facts evolve over time and history must be queryable.

## What it displaces

- **Graphiti + Neo4j** — requires a server; no mobile
- **mcp-memory-service** — no temporal model at the engine level; no mobile

---

[Website](https://kronroe.dev) · [hi@kronroe.dev](mailto:hi@kronroe.dev)

Source-available under the Kronroe Commercial Licence v1.0. Commercial and verification licences available — contact hi@kronroe.dev.
