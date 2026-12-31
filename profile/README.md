<div align="center">

<img src="https://reflexor.com.br/og/en/card.jpg" alt="Reflexor, local AI coding assistant" width="100%" />

# Reflexor

### AI for software development, running on your own machine

[Website & Docs](https://reflexor.com.br/en/) · [Site em Português](https://reflexor.com.br/) · [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=reflexor-app.reflexor) · [Open VSX](https://open-vsx.org/extension/reflexor-app/reflexor) · [Contact](mailto:contato@reflexor.com.br)

</div>

---

Reflexor runs AI models on your computer. You do not need a cloud account or an API key to use it, and telemetry is off unless you turn it on.

It is still early software. The extension is the main product. The CLI and the IDE are newer and have had less testing on real machines, and some builds are not signed yet. Each release page says what is signed and what has actually been tested. Read that before you install.

## Products

| Surface | Where to get it | Platforms | What it does |
|---|---|---|---|
| **Editor Extension** | [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=reflexor-app.reflexor) · [Open VSX](https://open-vsx.org/extension/reflexor-app/reflexor) | VS Code, Cursor, VSCodium, Windsurf, Antigravity | Chat about your codebase, inline completion, and an agent that shows you a diff before anything is written |
| **Reflexor CLI** | [`Reflexor-app/cli-releases`](https://github.com/Reflexor-app/cli-releases) | Windows, Linux, macOS (`x64` / `ARM64`) | The same agent in your terminal, plus `reflexor index`, `search` and `hardware` |
| **Reflexor IDE** | [`Reflexor-app/ide-releases`](https://github.com/Reflexor-app/ide-releases) | Windows, Linux, macOS (`x64` / `ARM64`) | A standalone editor with the extension and CLI bundled. It checks for updates when it starts and every few hours |

The first run needs a model. Reflexor can download a small catalog model (about 468 MB for the smallest one) after you confirm, or it can use an Ollama you already have. Nothing is downloaded without your confirmation.

## How it works

```mermaid
flowchart LR
    A[Editor / Terminal / IDE] --> B[Agent Core]
    B --> C[Native Rust Backend]
    C --> D[Local SQLite RAG]
    C --> E[Embedded Runtime · llama.cpp]
    C -. Optional .-> F[Local Ollama]
    B --> G[Diff & Approval Gate]
```

- Inference runs in a native Rust runtime built on llama.cpp. Ollama is an option if you prefer it. If you point Reflexor at a host that is not your own machine, it asks for your consent first, because your prompts and code go to that machine.
- Before recommending a model, Reflexor looks at your CPU, RAM and GPU so it does not suggest something your machine cannot run.
- Edits are shown as diffs. You approve or reject them, per change or for the whole conversation.
- Your code, prompts, chat history and project index stay on your machine. Web search and MCP servers only run if you turn them on. See the [Privacy Policy](https://reflexor.com.br/en/privacy/) and [Terms of Use](https://reflexor.com.br/en/terms/).

## Documentation

- [Documentation Hub](https://reflexor.com.br/en/docs/) · [Installation](https://reflexor.com.br/en/docs/getting-started/) · [CLI Reference](https://reflexor.com.br/en/docs/cli-reference/) · [Models & Hardware](https://reflexor.com.br/en/docs/models/)
- [Architecture](https://reflexor.com.br/en/architecture/) · [Hardware Requirements](https://reflexor.com.br/en/requirements/) · [FAQ](https://reflexor.com.br/en/faq/)
- [Reflexor vs GitHub Copilot](https://reflexor.com.br/en/compare/github-copilot/) · [Reflexor vs Cursor](https://reflexor.com.br/en/compare/cursor/) · [Reflexor vs Continue](https://reflexor.com.br/en/compare/continue/)
- [Offline AI Code Assistant](https://reflexor.com.br/en/solutions/offline-code-assistant/) · [Local RAG on Your Repository](https://reflexor.com.br/en/solutions/local-rag/)

---

<div align="center">

[reflexor.com.br](https://reflexor.com.br/en/) · [contato@reflexor.com.br](mailto:contato@reflexor.com.br)

© 2026 Reflexor

</div>
