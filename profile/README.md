<div align="center">

<img src="https://reflexor.com.br/og/en/card.jpg" alt="Reflexor — Local-first AI coding assistant" width="100%" />

# Reflexor

### Private AI for software development — on your own machine

**Local-first · Offline-capable · Privacy-first · Hardware-aware**

[Website & Docs](https://reflexor.com.br/en/) · [Site em Português](https://reflexor.com.br/) · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=reflexor-app.reflexor) · [Open VSX](https://open-vsx.org/extension/reflexor-app/reflexor) · [Contact](mailto:contato@reflexor.com.br)

</div>

---

## Products & Distribution

Reflexor runs local AI models directly on your computer — **no mandatory cloud account, no API keys, and telemetry off by default**.

| Surface | Distribution | Platforms | Highlights |
|---|---|---|---|
| **Editor Extension** | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=reflexor-app.reflexor) · [Open VSX](https://open-vsx.org/extension/reflexor-app/reflexor) | VS Code, Cursor, VSCodium, Windsurf, Antigravity | Codebase chat, local SQLite RAG, inline completion, approval-first Agent with reviewable diffs, opt-in MCP |
| **Reflexor CLI** | [`Reflexor-app/cli-releases`](https://github.com/Reflexor-app/cli-releases) | Windows, Linux, macOS (`x64` / `ARM64`) | Standalone native terminal binary, interactive Agent & read-only Ask, `reflexor index` / `search` / `hardware` |
| **Reflexor IDE** | [`Reflexor-app/ide-releases`](https://github.com/Reflexor-app/ide-releases) | Windows, Linux, macOS (`x64` / `ARM64`) | Standalone desktop IDE built around local AI with bundled extension, CLI, and zero cloud sign-in |

---

## Architecture & Principles

```mermaid
flowchart LR
    A[Editor / Terminal / IDE] --> B[Agent Core]
    B --> C[Native Rust Backend]
    C --> D[Local SQLite RAG]
    C --> E[Embedded Runtime · llama.cpp]
    C -. Optional .-> F[Local Ollama]
    B --> G[Diff & Approval Gate]
```

- **Embedded local inference by default:** ships with a native Rust `llama.cpp` runtime (`reflexor-runtime`) and a verified `catalog.json` manifest; stock **Ollama** stays available as an explicit option/fallback.
- **Hardware-aware admission:** detects CPU, RAM, GPU, and VRAM to recommend models that fit your machine and never downloads weights without your explicit confirmation.
- **Approval-first edits:** review every change with **Keep All / Undo All** and per-conversation approval levels (`Manual`, `Accept edits`, `Bypass`).
- **Privacy by design:** code, prompts, chat history, and the project index (`rag.db`) stay on your machine; web search and MCP servers are strictly opt-in. Read our [Privacy Policy](https://reflexor.com.br/en/privacy/) and [Terms of Use](https://reflexor.com.br/en/terms/).

---

## Documentation & Comparisons

- [Documentation Hub](https://reflexor.com.br/en/docs/) · [Installation](https://reflexor.com.br/en/docs/getting-started/) · [CLI Reference](https://reflexor.com.br/en/docs/cli-reference/) · [Models & Hardware](https://reflexor.com.br/en/docs/models/)
- [Architecture](https://reflexor.com.br/en/architecture/) · [Hardware Requirements](https://reflexor.com.br/en/requirements/) · [FAQ](https://reflexor.com.br/en/faq/)
- [Reflexor vs GitHub Copilot](https://reflexor.com.br/en/compare/github-copilot/) · [Reflexor vs Cursor](https://reflexor.com.br/en/compare/cursor/) · [Reflexor vs Continue](https://reflexor.com.br/en/compare/continue/)
- [Offline AI Code Assistant](https://reflexor.com.br/en/solutions/offline-code-assistant/) · [Local RAG on Your Repository](https://reflexor.com.br/en/solutions/local-rag/)

---

<div align="center">

**Your code. Your hardware. Your models. Your control.**

[reflexor.com.br](https://reflexor.com.br/en/) · [contato@reflexor.com.br](mailto:contato@reflexor.com.br)

© 2026 Reflexor

</div>
