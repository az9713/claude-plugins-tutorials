# rust-analyzer-lsp

**Name**: rust-analyzer-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`rust-analyzer-lsp` integrates [rust-analyzer](https://rust-analyzer.github.io/) — the official Rust language server — into Claude Code, providing comprehensive, compiler-accurate code intelligence for Rust projects. rust-analyzer is the successor to the original Rust Language Server (RLS) and is the standard language server for the Rust ecosystem, maintained by the Rust community and endorsed by the Rust language team.

rust-analyzer performs incremental, on-demand analysis of your Rust workspace using the same representation as the Rust compiler. It understands ownership and borrowing at a semantic level, resolves traits and their implementations, expands macros (including `derive` macros, procedural macros, and `macro_rules!`), and tracks lifetimes across function boundaries. This means the intelligence it provides is not guesswork — it reflects what `rustc` would actually accept or reject.

This plugin is suited for developers working in:

- Systems programming and embedded firmware written in Rust
- CLI tools using `clap`, `argh`, or the standard library argument parsers
- Web services and APIs built with Axum, Actix-web, or Rocket
- WebAssembly targets compiled from Rust
- Async programs using Tokio, async-std, or Smol
- Libraries published to crates.io
- Projects using unsafe code where precise understanding of the borrow checker is critical

---

## What It Does

`rust-analyzer-lsp` makes the following capabilities available to Claude Code when working inside Rust files:

**Diagnostics** — Surfaces compiler errors and warnings from `rustc` in real time, including borrow checker violations, type mismatches, unused variable warnings, dead code, and clippy lints if clippy is configured. Diagnostics reflect the actual compiler's verdict — if rust-analyzer says code is valid, `cargo build` will agree.

**Go to definition** — Navigates to the definition of any item: functions, structs, enums, traits, type aliases, constants, macro definitions, and associated items — including items in external crates in the Cargo registry.

**Find references** — Locates all usages of a symbol across the workspace, including usages through trait method dispatch, `use` imports, and re-exports.

**Hover documentation** — Displays the type, signature, and `///` doc comments for any item. For generic functions, shows the instantiated type for the specific usage. For trait methods, identifies the concrete implementation being called.

**Code completion** — Provides type-aware completion for struct field access, method calls, enum variant names, trait implementations, `use` path imports, `derive` attribute arguments, and feature-gated items.

**Rename** — Renames an item and all its references across the workspace, with awareness of Rust's module system, `pub use` re-exports, and crate visibility.

**Formatting** — Formats Rust files using `rustfmt`, respecting the project's `rustfmt.toml` or `.rustfmt.toml` configuration.

**Code actions** — Fills in `match` arm patterns for all enum variants, implements trait methods, adds missing fields to struct literals, expands macros inline, converts between `if let` and `match`, extracts functions and variables, and applies clippy suggestions.

**Inlay hints** — Displays inferred types for `let` bindings, lifetime annotations, parameter names at call sites, and the concrete type arguments substituted into generic functions.

**Macro expansion** — Expands any macro — `derive`, `macro_rules!`, or procedural — and shows the expanded code, enabling Claude to reason about what the compiler sees after expansion.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.rs` | Rust source file |

---

## Installation

### rustup (recommended)

The simplest and most reliable way to install rust-analyzer is through `rustup`, the official Rust toolchain installer:

```bash
rustup component add rust-analyzer
```

This installs `rust-analyzer` as a component of the active toolchain, ensuring it is always compatible with the `rustc` version in use.

If `rustup` is not installed:

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Follow the on-screen prompts. After installation, reload your shell:

```bash
source ~/.cargo/env
```

Then add the component:

```bash
rustup component add rust-analyzer
```

Verify the installation:

```bash
rust-analyzer --version
```

Update rust-analyzer along with the toolchain:

```bash
rustup update
```

### macOS — Homebrew (alternative)

```bash
brew install rust-analyzer
```

Note: The Homebrew formula tracks the latest stable release but may lag slightly behind the rustup component. Using `rustup component add rust-analyzer` ensures version compatibility with the active `rustc`.

Verify:

```bash
rust-analyzer --version
```

### Linux — apt (Debian / Ubuntu)

```bash
sudo apt install rust-analyzer
```

Note: Distribution repositories often carry older versions of rust-analyzer. For the most recent version, use `rustup component add rust-analyzer`.

### Linux — pacman (Arch Linux)

```bash
sudo pacman -S rust-analyzer
```

### Linux / macOS / Windows — Manual installation from GitHub Releases

Pre-built binaries are available on the [rust-analyzer releases page](https://github.com/rust-lang/rust-analyzer/releases).

**Step 1 — Download the binary for your platform**

| Platform | Binary name |
|----------|-------------|
| macOS (Apple Silicon) | `rust-analyzer-aarch64-apple-darwin.gz` |
| macOS (Intel) | `rust-analyzer-x86_64-apple-darwin.gz` |
| Linux x86-64 | `rust-analyzer-x86_64-unknown-linux-gnu.gz` |
| Windows x86-64 | `rust-analyzer-x86_64-pc-windows-msvc.zip` |

**Step 2 — Extract and install (Linux/macOS)**

```bash
gunzip rust-analyzer-x86_64-unknown-linux-gnu.gz
chmod +x rust-analyzer-x86_64-unknown-linux-gnu
sudo mv rust-analyzer-x86_64-unknown-linux-gnu /usr/local/bin/rust-analyzer
```

**Step 3 — Verify**

```bash
rust-analyzer --version
```

### Windows — Manual installation

1. Download the `.zip` from the [releases page](https://github.com/rust-lang/rust-analyzer/releases)
2. Extract and place `rust-analyzer.exe` in a directory on your PATH (e.g., `C:\tools\`)
3. Verify in a new terminal:

```bash
rust-analyzer --version
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add rust-analyzer-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up your Rust project

rust-analyzer works within Cargo workspaces. Ensure your project has a `Cargo.toml` at the root:

```bash
# Create a new binary project
cargo new my-app
cd my-app

# Create a new library project
cargo new --lib my-lib
cd my-lib
```

Build the project at least once before opening Claude Code. This downloads all crate dependencies and populates the Cargo registry cache, which rust-analyzer uses to provide completions and definitions for external crates:

```bash
cargo build
```

For projects that use procedural macros, also run:

```bash
cargo build --all-targets
```

### Open Claude Code at the workspace root

Open Claude Code at the directory containing your `Cargo.toml` (or `Cargo.toml` workspace manifest for multi-crate workspaces):

```bash
cd ~/projects/my-rust-app
claude
```

For Cargo workspaces with multiple member crates, open at the workspace root (the directory with the `[workspace]` section in `Cargo.toml`):

```bash
cd ~/projects/my-workspace
claude
```

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What borrow checker errors does rust-analyzer report in src/network/connection.rs?
```

```
Find all implementations of the Handler trait in this workspace
```

```
Expand the derive macros on the RequestContext struct and show me the generated code
```

```
What is the concrete type of the iterator returned by process_records in line 83?
```

---

## Use Case Examples

### Example 1 — Resolving lifetime errors in a data structure

A developer is implementing a tree data structure with parent back-references. The borrow checker rejects the initial implementation because the lifetime relationships between parent and child nodes create a cycle that violates Rust's ownership rules.

```
rust-analyzer is reporting lifetime errors in src/tree.rs. Show me the
full diagnostic messages, explain what the borrow checker objects to,
and help me restructure the Node type to satisfy the lifetime constraints
— either using Rc<RefCell<T>>, arena allocation, or index-based references
```

With rust-analyzer active, Claude can see the exact error messages, inspect the current type definitions via hover, and reason about the precise ownership relationships involved. The analysis is grounded in what the borrow checker actually says, not a general description of lifetime issues — allowing Claude to identify whether the fix should be structural (changing how references are stored) or annotation-based (adding explicit lifetime parameters).

---

### Example 2 — Auditing unsafe code in a systems library

A systems library uses `unsafe` blocks in several places to interface with C APIs via FFI. Before a security review, the developer wants to audit every unsafe block, understand what invariants each one relies on, and add safety documentation comments where they are missing.

```
Use rust-analyzer to find all unsafe blocks and unsafe function definitions
in src/ffi.rs and src/platform/. For each one, show me the surrounding
context and help me write a safety comment documenting the invariants
that must hold for the code to be sound.
```

rust-analyzer's find-references and hover capabilities let Claude locate all `unsafe` items precisely. For each unsafe block, Claude examines the surrounding code to identify the invariants being relied upon — pointer alignment, non-null guarantees, exclusive access assumptions — and writes `/// # Safety` documentation following Rust's established convention.

---

### Example 3 — Implementing a new trait for all types in an enum

A developer has added a new variant to an existing enum that is used throughout a large codebase. The enum implements several traits, and all existing `match` expressions that cover the enum's variants now produce a "non-exhaustive patterns" error. The developer needs to add the missing variant to every `match` and every trait `impl`.

```
I added a new variant `Retry(Duration)` to the ErrorKind enum in src/error.rs.
Use rust-analyzer diagnostics to find every match expression and trait impl
that now needs to handle the new variant, then add a sensible implementation
for each one.
```

rust-analyzer reports non-exhaustive pattern errors at every `match` site across the workspace. Claude visits each location via the diagnostic list, inspects the existing arms to understand the handling pattern, and adds a consistent `Retry` arm. For trait impls like `Display` and `From`, Claude infers the correct implementation from the other variants and the semantics of the new `Duration` payload.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| rust-analyzer | 2024-01-01 nightly or stable equivalent | Install via `rustup component add rust-analyzer` |
| Rust / rustc | 1.70.0 | 1.80.0+ recommended |
| Cargo | Included with Rust | Required for workspace and dependency resolution |
| Claude Code | 1.0.0 | Plugin registry support required |

**Toolchain compatibility**

rust-analyzer installed via `rustup component add rust-analyzer` is always compatible with the active toolchain. If you use a `rust-toolchain.toml` file in your project to pin a specific Rust version, rust-analyzer will use the version specified there automatically.

**Cargo feature flags**

rust-analyzer analyzes the code for the default set of Cargo features. If your project uses feature flags to conditionally compile significant portions of code, you can configure rust-analyzer to analyze with additional features by setting `rust-analyzer.cargo.features` in your editor or workspace settings.

**Proc-macro support**

rust-analyzer expands procedural macros by compiling and running the macro crate. This requires that `cargo build` has succeeded at least once, as proc-macro crates must be compiled to native code before they can be executed. If proc-macro expansion fails, rust-analyzer falls back to treating macro invocations as opaque.

**Operating system support**

| Platform | Support |
|----------|---------|
| macOS (Intel and Apple Silicon) | Full support |
| Linux (x86-64 and ARM64) | Full support |
| Windows 10/11 | Full support |

---

## More Information

- [rust-analyzer website](https://rust-analyzer.github.io/)
- [rust-analyzer GitHub repository](https://github.com/rust-lang/rust-analyzer)
- [rust-analyzer configuration reference](https://rust-analyzer.github.io/manual.html#configuration)
- [rustup documentation](https://rust-lang.github.io/rustup/)
- [The Rust Programming Language book](https://doc.rust-lang.org/book/)
- [Cargo reference](https://doc.rust-lang.org/cargo/)
