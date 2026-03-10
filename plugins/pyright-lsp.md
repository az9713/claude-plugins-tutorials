# pyright-lsp

**Name**: pyright-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`pyright-lsp` integrates [Pyright](https://github.com/microsoft/pyright) — Microsoft's static type checker and language server for Python — into Claude Code. Pyright provides fast, accurate, compiler-style type checking and code intelligence for Python projects, with particular strength in projects that use type annotations (PEP 484, PEP 526, PEP 604, and later).

Pyright performs full data flow analysis, understands narrowing of union types through `isinstance` checks and conditional branches, resolves generics, and handles complex type relationships that arise in real Python codebases. It is the engine behind the Pylance extension in VS Code and is actively maintained by Microsoft.

Unlike runtime type checkers, Pyright analyzes code statically without executing it, meaning it can detect type errors in code paths that may rarely run, including error handling branches and edge cases in generic functions.

This plugin is suited for developers working in:

- Python web applications and APIs built with FastAPI, Django, Flask, or Starlette
- Data science and ML projects using NumPy, pandas, PyTorch, or TensorFlow (with stub packages installed)
- CLI tools and automation scripts
- Python packages published to PyPI
- Projects migrating from untyped Python to fully-annotated Python
- Large codebases adopting `mypy` or Pyright as part of a CI type-checking pipeline

---

## What It Does

`pyright-lsp` makes the following capabilities available to Claude Code when working inside Python files:

**Diagnostics** — Reports type errors, undefined names, missing imports, incompatible argument types, return type mismatches, unbound variables, and narrowing failures. Operates in configurable strictness modes (`off`, `basic`, `standard`, `strict`) to accommodate projects at different stages of type annotation adoption.

**Go to definition** — Navigates to the definition of any name — functions, classes, methods, module-level variables, imported names, and type aliases — including definitions in installed packages (using stubs or inline types).

**Find references** — Locates all usages of a symbol across Python files in the workspace, respecting Python's module and package structure.

**Hover documentation** — Displays the inferred or annotated type, function signature with parameter types and return type, and docstring for any symbol. For overloaded functions, shows all overload signatures.

**Code completion** — Provides type-aware completion for attribute access, function arguments (with type and default value information), import statements, dictionary keys in TypedDict contexts, and Literal type members.

**Rename** — Renames a symbol and all its references across the workspace, with awareness of Python's module import structure.

**Formatting** — Delegates formatting to configured formatters such as `black`, `ruff format`, or `autopep8` when they are present in the workspace.

**Code actions** — Adds missing type annotations, inserts missing `__init__.py` files, fixes import ordering, and implements quick-fixes for common diagnostic categories.

**Inlay hints** — Displays inferred parameter types at call sites, inferred variable types for unannotated assignments, and return types for functions without explicit annotations.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.py` | Python source file |
| `.pyi` | Python stub file (type interface declarations) |

---

## Installation

### pipx (recommended)

[pipx](https://pipx.pypa.io/) installs Pyright into an isolated virtual environment and makes the `pyright` binary available globally without polluting any project's dependencies:

```bash
pipx install pyright
```

If pipx is not installed:

```bash
# macOS
brew install pipx
pipx ensurepath

# Linux
python3 -m pip install --user pipx
python3 -m pipx ensurepath
```

Reload your shell after running `pipx ensurepath`:

```bash
source ~/.zshrc    # or source ~/.bash_profile
```

Verify the installation:

```bash
pyright --version
```

Update Pyright with pipx:

```bash
pipx upgrade pyright
```

### npm (cross-platform)

```bash
npm install -g pyright
```

Verify:

```bash
pyright --version
```

Update:

```bash
npm update -g pyright
```

### pip (within a virtual environment)

Installing Pyright via pip directly into a project virtual environment is useful in CI pipelines or when pinning the Pyright version per project:

```bash
# Activate your project virtual environment first
source .venv/bin/activate

pip install pyright
pyright --version
```

Note: When installed this way, `pyright` is only available while the virtual environment is active. For global availability, prefer pipx or npm.

### macOS — Homebrew (alternative)

```bash
brew install pyright
```

Note: The Homebrew formula may lag behind the npm release. Using pipx or npm ensures you have the most recent version.

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add pyright-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up your Python project

Pyright works best when it can find the project's virtual environment and installed packages. Create and activate a virtual environment before opening Claude Code:

```bash
# Create a virtual environment
python3 -m venv .venv

# Activate it (macOS/Linux)
source .venv/bin/activate

# Activate it (Windows)
.venv\Scripts\activate

# Install project dependencies
pip install -r requirements.txt
# or for projects using pyproject.toml
pip install -e ".[dev]"
```

### Configure Pyright (optional but recommended)

Pyright can be configured via a `pyrightconfig.json` at the project root, or via the `[tool.pyright]` section of `pyproject.toml`.

**Minimal `pyrightconfig.json`**

```json
{
  "venvPath": ".",
  "venv": ".venv",
  "pythonVersion": "3.12",
  "typeCheckingMode": "standard"
}
```

**`pyproject.toml` configuration**

```toml
[tool.pyright]
venvPath = "."
venv = ".venv"
pythonVersion = "3.12"
typeCheckingMode = "standard"
```

**Strictness modes**

| Mode | Description |
|------|-------------|
| `off` | No type checking diagnostics; only basic syntax and import resolution |
| `basic` | Flags obvious errors; suitable for projects just starting to add types |
| `standard` | Balanced type checking; the default |
| `strict` | Maximum strictness; requires annotations on all functions and variables |

### Open Claude Code at the project root

```bash
cd ~/projects/my-python-project
claude
```

Claude will automatically activate pyright-lsp for files with `.py` and `.pyi` extensions.

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What type errors does Pyright report in src/api/routes.py?
```

```
Find all functions that return Optional[str] in this project
```

```
What is the full inferred type of the response variable in handlers/payment.py line 47?
```

```
Show all locations where a None value could be passed to a non-optional parameter
```

---

## Use Case Examples

### Example 1 — Adding type annotations to an untyped FastAPI application

A FastAPI application was built without type annotations on route handlers, service functions, or Pydantic model fields. The team wants to add annotations incrementally, starting with the highest-traffic routes, to improve reliability and IDE support.

```
Set Pyright to basic mode and report all missing return type annotations
in the src/routers/ directory. Then add annotations to each function,
inferring the correct type from the function body.
```

With Pyright active, Claude can see what Pyright has already inferred for each function's return type via hover information, and can convert those inferences into explicit annotations. For FastAPI route handlers that return Pydantic models, Claude adds both the Python return type annotation and ensures the `response_model` parameter in the route decorator is consistent with it.

---

### Example 2 — Catching None-dereference bugs in a data processing pipeline

A data pipeline reads records from a database, applies transformations, and writes results. Several transformation functions return `Optional[ProcessedRecord]`, but downstream callers treat the return value as always non-None. Pyright in strict mode will flag every such unsafe access.

```
Enable strict type checking mode in pyrightconfig.json, then use
pyright-lsp diagnostics to find every location in pipeline/ where an
Optional value is accessed without a None check
```

Pyright's data-flow-aware narrowing analysis identifies exactly which accesses are unsafe — not just any access to an Optional type, but specifically accesses on the non-narrowed side of a conditional check. Claude examines each finding, determines whether the correct fix is adding a guard (`if result is not None:`), using a walrus operator, or changing the upstream function's return type to be non-optional, and applies the appropriate fix.

---

### Example 3 — Verifying generic type correctness in a repository pattern

A project uses a generic `Repository[T]` base class parameterized over domain model types. Several concrete repository implementations override methods with incorrect type signatures — for example, returning `list[Any]` instead of the expected `list[T]`. These are not caught at runtime but would cause subtle bugs when callers rely on type narrowing.

```
Use pyright-lsp to check all classes that inherit from Repository in
src/repositories/ and verify that all overridden method signatures are
correctly parameterized with the type variable T
```

Pyright's generic type checking validates that each override is compatible with the base class signature. Claude identifies overrides that break the generic contract, explains the specific type mismatch, and rewrites each override with the correct parameterized signature.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| Pyright | 1.1.350 | Install via `pipx install pyright` (recommended) |
| Python | 3.8 | 3.10+ recommended; Pyright supports 3.8–3.13 |
| Node.js | 14.0 | Required when installing Pyright via npm; not required for pipx |
| Claude Code | 1.0.0 | Plugin registry support required |

**Virtual environment detection**

Pyright automatically detects virtual environments in common locations: `.venv`, `venv`, `env`, and `.env` relative to the project root. If your virtual environment is in a non-standard location, set `venvPath` and `venv` in `pyrightconfig.json`.

**Type stubs for popular packages**

Many popular Python packages do not ship inline type information. Pyright will find stubs automatically if stub packages are installed. Install stubs for common packages:

```bash
pip install pandas-stubs types-requests types-PyYAML
```

The [typeshed](https://github.com/python/typeshed) project provides stubs for the Python standard library and many popular packages. Pyright bundles typeshed and uses it automatically.

**Pyright vs. pylsp**

Pyright is a static type checker that requires type annotations to be maximally useful. For projects that have no type annotations and do not plan to add them, the `python-lsp-server` (pylsp) plugin may be a better fit as it provides completions based on runtime introspection. Pyright and pylsp are complementary tools.

**Operating system support**

| Platform | Support |
|----------|---------|
| macOS (Intel and Apple Silicon) | Full support |
| Linux (x86-64 and ARM64) | Full support |
| Windows 10/11 | Full support |

---

## More Information

- [Pyright GitHub repository](https://github.com/microsoft/pyright)
- [Pyright configuration reference](https://github.com/microsoft/pyright/blob/main/docs/configuration.md)
- [Pyright command-line usage](https://github.com/microsoft/pyright/blob/main/docs/command-line.md)
- [Python type annotation guide (PEP 484)](https://peps.python.org/pep-0484/)
- [typeshed (standard library and common package stubs)](https://github.com/python/typeshed)
- [pipx documentation](https://pipx.pypa.io/)
