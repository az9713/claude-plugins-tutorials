# lua-lsp

**Name**: lua-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`lua-lsp` integrates [LuaLS](https://luals.github.io/) (the Lua Language Server) into Claude Code, providing accurate, semantic code intelligence for Lua projects. LuaLS is the most widely adopted Lua language server in the ecosystem and is used by VS Code's Lua extension, Neovim, and many other editors. It understands Lua's dynamic type system, metatables, and module patterns well beyond what simple text search can offer.

LuaLS analyzes your code using its own type inference engine that tracks types through assignments, function returns, and metatable-based inheritance. It understands standard Lua idioms — `require`-based module loading, `pcall`/`xpcall` error handling, coroutines — and can be extended with type annotation comments for projects that want stronger typing guarantees.

This plugin is suited for developers working in:

- Game logic and scripting embedded in engines such as LÖVE, Defold, or Corona (Solar2D)
- Neovim plugin development in Lua
- World of Warcraft addon development
- Embedded scripting layers in applications using Lua as an extension language
- Roblox game development using Luau (a typed superset of Lua)
- Configuration and automation scripts using Lua (e.g., Hammerspoon on macOS, Awesome WM)

---

## What It Does

`lua-lsp` makes the following capabilities available to Claude Code when working inside Lua files:

**Diagnostics** — Reports undefined global variables, type mismatches (when type annotations are present), incorrect number of arguments, unused local variables, and shadowed upvalues. Diagnostics are grounded in LuaLS's own analysis engine and can be extended with workspace-specific diagnostic rules.

**Go to definition** — Navigates to the definition of any local variable, upvalue, function, or module-level identifier, including symbols loaded via `require` when the module can be resolved within the workspace.

**Find references** — Locates all usages of a symbol across Lua files in the workspace, including usages through `require`-imported modules.

**Hover documentation** — Displays the inferred type, function signature, and any `---@param`, `---@return`, or `---@class` annotation comments for any symbol under the cursor. For standard library functions, shows documentation from the Lua 5.x reference manual.

**Code completion** — Provides completion for table fields, method calls (`:` syntax), upvalue and local names, standard library module members, and items from required modules when they can be statically resolved.

**Rename** — Renames a local variable or function and all its references within the scope of the rename, with awareness of Lua's lexical scoping rules.

**Formatting** — Formats Lua files using the configured formatter (e.g., `stylua` if installed and referenced in the workspace settings).

**Code actions** — Adds missing annotation stubs, inserts `---@type` annotations, and applies quick-fixes for common issues flagged by diagnostics.

**Inlay hints** — Displays inferred parameter names in function calls and inferred types for local variable declarations when type annotations are present.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.lua` | Lua source file |

---

## Installation

### macOS — Homebrew (recommended)

```bash
brew install lua-language-server
```

Verify the installation:

```bash
lua-language-server --version
```

To update to the latest release:

```bash
brew upgrade lua-language-server
```

### Linux — snap (Ubuntu and snap-enabled distributions)

```bash
sudo snap install lua-language-server --classic
```

Verify:

```bash
lua-language-server --version
```

### Linux — pacman (Arch Linux and Arch-based distributions)

LuaLS is available in the Arch community repository:

```bash
sudo pacman -S lua-language-server
```

### Linux — dnf (Fedora)

```bash
sudo dnf install lua-language-server
```

### Linux / macOS / Windows — Manual installation from GitHub Releases

Pre-built binaries are available for all major platforms on the [LuaLS releases page](https://github.com/LuaLS/lua-language-server/releases).

**Step 1 — Download the archive for your platform**

| Platform | Archive name pattern |
|----------|---------------------|
| macOS (Apple Silicon) | `lua-language-server-<version>-darwin-arm64.tar.gz` |
| macOS (Intel) | `lua-language-server-<version>-darwin-x64.tar.gz` |
| Linux x86-64 | `lua-language-server-<version>-linux-x64.tar.gz` |
| Windows x86-64 | `lua-language-server-<version>-win32-x64.zip` |

**Step 2 — Extract and install**

```bash
# Example for Linux x86-64
mkdir -p ~/.local/share/lua-language-server
tar -xzf lua-language-server-*.tar.gz -C ~/.local/share/lua-language-server
```

**Step 3 — Add to PATH**

```bash
# Add to ~/.zshrc or ~/.bash_profile
export PATH="$HOME/.local/share/lua-language-server/bin:$PATH"
source ~/.zshrc
```

**Step 4 — Verify**

```bash
lua-language-server --version
```

### Windows — Manual installation

1. Download the `win32-x64` ZIP from the [releases page](https://github.com/LuaLS/lua-language-server/releases)
2. Extract to a directory such as `C:\tools\lua-language-server`
3. Add `C:\tools\lua-language-server\bin` to your system PATH via System Settings > Environment Variables > System variables > Path
4. Verify in a new terminal:

```bash
lua-language-server --version
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add lua-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Configure the workspace (optional but recommended)

LuaLS supports a `.luarc.json` configuration file at the project root that controls which Lua version to target, which standard libraries to include, and which third-party definition sets to load. For most projects, creating a minimal `.luarc.json` is enough to get accurate diagnostics and completions.

**Lua 5.4 project**

```json
{
  "$schema": "https://raw.githubusercontent.com/LuaLS/vscode-lua/master/setting/schema.json",
  "Lua.runtime.version": "Lua 5.4",
  "Lua.diagnostics.globals": [],
  "Lua.workspace.library": []
}
```

**LÖVE 2D game project**

```json
{
  "Lua.runtime.version": "LuaJIT",
  "Lua.workspace.library": ["path/to/love2d-definitions"],
  "Lua.diagnostics.globals": ["love"]
}
```

**Neovim plugin development**

```json
{
  "Lua.runtime.version": "LuaJIT",
  "Lua.workspace.library": ["/path/to/neovim/runtime/lua"],
  "Lua.diagnostics.globals": ["vim"]
}
```

Third-party definition libraries (type stubs for LÖVE, Neovim, Roblox, etc.) are available at the [LuaLS Addons repository](https://github.com/LuaLS/LLS-Addons).

### Open Claude Code at your project root

```bash
cd ~/projects/my-lua-project
claude
```

Claude will automatically activate lua-lsp for files with the `.lua` extension.

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What diagnostics does lua-lsp report for src/player.lua?
```

```
Find all usages of the `EventEmitter:emit` method across the project
```

```
What does the `utils.deepCopy` function return according to its annotations?
```

```
Show all global variables that are used but never defined in this workspace
```

---

## Use Case Examples

### Example 1 — Auditing undefined globals in a large LÖVE game

A LÖVE game project has grown to dozens of files sharing state through global variables. The team wants to identify every global that is accessed without being explicitly declared, both to catch bugs and to begin a migration toward a module-based architecture where state is explicit.

```
Use lua-lsp diagnostics to list every undefined global variable access across
all files in the src/ directory of this LÖVE project
```

LuaLS reports undefined global accesses as diagnostics. Claude aggregates the findings by symbol name, identifies which globals are genuinely undefined versus which ones are engine-provided globals that should be declared in `.luarc.json`, and produces a prioritized list of state to migrate into proper module returns.

---

### Example 2 — Adding type annotations to a shared utility library

A Lua utility library is used by multiple projects. The library has no type annotations, which means callers receive no documentation or type-checking help from LuaLS. The developer wants to add `---@param`, `---@return`, and `---@class` annotations to the public API.

```
Review the utility functions in lib/util.lua using lua-lsp hover information,
then add LuaLS type annotations to each public function's signature
```

With the language server active, Claude can inspect what LuaLS has already inferred about each function — parameter types, return types, and table shapes — and convert those inferences into explicit annotations. This makes the types authoritative rather than inferred, improving the accuracy of diagnostics for callers.

---

### Example 3 — Tracing a Neovim plugin's autocmd callback chain

A Neovim plugin registers several autocommands whose callbacks invoke shared helper functions. A bug has been reported where a function is called with arguments in the wrong order. The developer wants to trace the full call chain from the autocmd registration to the failing function.

```
Starting from the BufWritePre autocmd registered in plugin/init.lua, use
lua-lsp to trace every function call down to the formatBuffer helper and
verify the argument types at each step
```

LuaLS resolves each `require` call and function reference precisely. Claude traces the chain, identifies the point where argument order is reversed (visible because LuaLS's inlay hints show the expected parameter names at each call site), and proposes the minimal fix.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| lua-language-server | 3.0.0 | 3.9.0+ recommended |
| Claude Code | 1.0.0 | Plugin registry support required |
| Lua | 5.1 / 5.2 / 5.3 / 5.4 / LuaJIT | Configured in `.luarc.json`; LuaLS itself does not require a Lua runtime |

**Lua version configuration**

LuaLS supports multiple Lua versions. The version is set in `.luarc.json` under `Lua.runtime.version`. Valid values are `"Lua 5.1"`, `"Lua 5.2"`, `"Lua 5.3"`, `"Lua 5.4"`, and `"LuaJIT"`. If no `.luarc.json` is present, LuaLS defaults to Lua 5.4.

**Platform support**

| Platform | Support |
|----------|---------|
| macOS (Intel and Apple Silicon) | Full support via Homebrew or manual install |
| Linux (x86-64) | Full support via snap, pacman, dnf, or manual install |
| Windows 10/11 | Full support via manual install |

**LuaLS does not require a Lua runtime to be installed**

LuaLS is a standalone binary. It analyzes Lua source files statically without executing them. You do not need Lua installed on your system to use this plugin, although you will need a Lua runtime to actually run your code.

---

## More Information

- [LuaLS website](https://luals.github.io/)
- [LuaLS GitHub repository](https://github.com/LuaLS/lua-language-server)
- [LuaLS configuration reference](https://luals.github.io/wiki/settings/)
- [LuaLS annotation syntax](https://luals.github.io/wiki/annotations/)
- [LuaLS Addons (third-party definition libraries)](https://github.com/LuaLS/LLS-Addons)
