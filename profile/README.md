<p align="center">
  <img src="https://raw.githubusercontent.com/dass-blood/.github/main/assets/icon.png" alt="dass-blood" width="96" height="96">
</p>

<h1 align="center">dass-blood</h1>

<p align="center">
  Developer tools, debuggers, WebAssembly bridges, and testing harnesses for the <a href="https://github.com/anomalyco/blood">Blood</a> programming language.
</p>

---

## Projects

| Tool | What it does | Docs | Status |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/dass-blood/stopframe/main/assets/icon.png" width="24" height="24" align="absmiddle" alt=""> **[stopframe](https://github.com/dass-blood/stopframe)** | Trap post-mortems, backtraces, decoded Blood locals, and GDB pretty-printers (CLI, JSON, MCP). | [Docs](https://dass-blood.github.io/stopframe/) | [![CI](https://github.com/dass-blood/stopframe/actions/workflows/ci.yml/badge.svg)](https://github.com/dass-blood/stopframe/actions/workflows/ci.yml) |
| <img src="https://raw.githubusercontent.com/dass-blood/lookback/main/assets/icon.png" width="24" height="24" align="absmiddle" alt=""> **[lookback](https://github.com/dass-blood/lookback)** | Executed compiler bug and advisory database across Blood releases (`0.0.19`–`0.0.26`) with upgrade diffing and a GitHub Action. | [Docs](https://dass-blood.github.io/lookback/) | [![CI](https://github.com/dass-blood/lookback/actions/workflows/ci.yml/badge.svg)](https://github.com/dass-blood/lookback/actions/workflows/ci.yml) |
| <img src="https://raw.githubusercontent.com/dass-blood/apheresis/main/assets/icon.png" width="24" height="24" align="absmiddle" alt=""> **[apheresis](https://github.com/dass-blood/apheresis)** | WIT bindings and WASI 0.2 Component Model toolchain compiling Blood packages to WebAssembly components and typed TypeScript. | [Docs](https://dass-blood.github.io/apheresis/) | [![CI](https://github.com/dass-blood/apheresis/actions/workflows/ci.yml/badge.svg)](https://github.com/dass-blood/apheresis/actions/workflows/ci.yml) |
| <img src="https://raw.githubusercontent.com/dass-blood/stagehand/main/assets/icon.png" width="24" height="24" align="absmiddle" alt=""> **[stagehand](https://github.com/dass-blood/stagehand)** | Headless semantic UI automation and deterministic replay testing for Blood `pkg/ui` apps via the accessibility tree. | [Docs](https://dass-blood.github.io/stagehand/) | [![CI](https://github.com/dass-blood/stagehand/actions/workflows/ci.yml/badge.svg)](https://github.com/dass-blood/stagehand/actions/workflows/ci.yml) |
| <img src="https://raw.githubusercontent.com/dass-blood/serotype/main/assets/icon.png" width="24" height="24" align="absmiddle" alt=""> **[serotype](https://github.com/dass-blood/serotype)** | Modular OpenID Connect Relying Party, OpenID Provider, JOSE (JWS/JWE/JWK/JWT), FAPI 2.0, and `blood-web` server adapter. | [Docs](https://dass-blood.github.io/serotype/) | [![CI](https://github.com/dass-blood/serotype/actions/workflows/ci.yml/badge.svg)](https://github.com/dass-blood/serotype/actions/workflows/ci.yml) |

## Design principles

- **Zero runtime lock-in where possible.** `stopframe`, `lookback`, and `apheresis` sit outside your Blood dependency graph; `stagehand` only hooks into test/driver entry points.
- **Measured against real Blood releases.** Every tool is tested end-to-end against actual `blood` toolchains rather than mocked output.
- **Honest about limits.** Platform constraints, unsupported DWARF shapes, and upstream compiler quirks are documented up front.

## Contributing

Bug reports, new `lookback` advisories, platform fixes, and docs improvements are welcome. Each repository has its own `CONTRIBUTING.md` and `SECURITY.md`.
