# Serena

## Overview

| Field       | Value           |
|-------------|-----------------|
| Name        | serena          |
| Author      | Oraios          |
| Type        | External Plugin |

Serena is a semantic code analysis MCP server that brings intelligent code understanding directly into your Claude Code workflow. By integrating with the Language Server Protocol (LSP), Serena can reason about your codebase at a structural level rather than treating files as plain text. This enables accurate refactoring suggestions, cross-file navigation, symbol resolution, and context-aware code comprehension at scale.

---

## Installation

Run the following command inside Claude Code:

```
claude plugin add serena
```

No additional package manager setup is required. The MCP server is launched automatically via `uvx` when the plugin is active.

---

## Configuration

Serena runs as a stdio-based MCP server. The transport is managed by the plugin system and requires no manual configuration.

**MCP server definition (.mcp.json):**

```json
{
  "serena": {
    "command": "uvx",
    "args": ["--from", "git+https://github.com/oraios/serena", "serena", "start-mcp-server"]
  }
}
```

**Transport type:** stdio (command-based process)

**Runtime dependency:** `uvx` must be available on your system PATH. `uvx` is part of the [uv](https://github.com/astral-sh/uv) Python package manager toolchain.

### Prerequisites

- Python 3.10 or later
- `uv` / `uvx` installed: `pip install uv` or `curl -Ls https://astral.sh/uv/install.sh | sh`
- An active LSP-compatible language server for your target language (e.g., `pyright`, `typescript-language-server`, `rust-analyzer`)
- Internet access on first run to pull the Serena package from GitHub

---

## Commands / Skills / Tools

Serena exposes its capabilities through the MCP tool interface. Tools are surfaced automatically to Claude once the server is running. Core capabilities include:

| Capability               | Description                                                       |
|--------------------------|-------------------------------------------------------------------|
| Symbol resolution        | Resolve definitions, references, and type information via LSP     |
| Codebase navigation      | Jump to definitions and find all usages across files              |
| Refactoring suggestions  | Identify rename opportunities, dead code, and structural issues   |
| Semantic search          | Search for symbols and patterns with structural awareness         |
| Code understanding       | Summarize what a module, class, or function does in context       |

There are no slash commands registered by Serena. All interaction happens through natural language requests that Claude routes to the MCP tools.

---

## How to Use

Once installed, Serena works passively in the background. Simply describe what you want to understand or change in your codebase and Claude will use Serena's LSP-backed tools to give accurate, context-aware answers.

**Example natural language prompts:**

- "Where is `UserService` defined and what classes extend it?"
- "Find all usages of the `createOrder` function across the codebase."
- "Suggest refactoring opportunities in the `checkout` module."
- "What does `applyDiscount` return and where is it called?"

Serena works best when a language server for your project's language is already installed and accessible on your system.

---

## Use Case Examples

### 1. Cross-file refactoring

You want to rename a function that is used in 15 different files. Instead of doing a text search, ask Claude with Serena active:

> "Rename `fetchUser` to `getUserById` everywhere it is used, making sure to update all call sites and imports."

Serena resolves all references via LSP, ensuring only the correct symbol is renamed and not unrelated string occurrences.

### 2. Understanding an unfamiliar codebase

You have just joined a project and need to understand how authentication works:

> "Explain the full authentication flow starting from the login endpoint. Show me which modules are involved and how data flows between them."

Serena traces the call graph and class hierarchy to give Claude a structural map of the feature, not just keyword matches.

### 3. Dead code detection

Before a major release you want to clean up unused exports:

> "Find all exported functions in the `utils` directory that are never imported elsewhere in the project."

Serena uses reference analysis to identify truly unreferenced symbols, avoiding false positives that a plain text grep would produce.

---

## Requirements

| Requirement         | Detail                                                    |
|---------------------|-----------------------------------------------------------|
| Claude Code version | Latest recommended                                        |
| Runtime             | `uvx` (part of the `uv` toolchain)                        |
| Python              | 3.10 or later                                             |
| Language server     | LSP server for your project language must be installed    |
| Network             | Required on first install to fetch from GitHub            |
| OS                  | macOS, Linux, Windows (WSL recommended on Windows)        |

**Source repository:** https://github.com/oraios/serena
