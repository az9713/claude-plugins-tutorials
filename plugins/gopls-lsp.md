# gopls-lsp

**Name**: gopls-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`gopls-lsp` integrates [gopls](https://pkg.go.dev/golang.org/x/tools/gopls) — the official Go language server maintained by the Go team at Google — into Claude Code. gopls provides compiler-accurate code intelligence for Go projects by directly using the Go build system, module graph, and type checker rather than approximating behavior from text analysis.

Because gopls is built on the same toolchain that `go build` and `go vet` use, its diagnostics, completions, and type information are authoritative. If gopls reports a type error, the compiler will too. If gopls resolves a symbol to a specific definition, that is the definition the runtime will use.

This plugin is suited for developers working in:

- Go microservices and HTTP APIs built with the standard library or frameworks such as Gin, Echo, or Chi
- CLI tools using packages like `cobra` or `urfave/cli`
- Go modules with complex dependency graphs managed via `go.mod`
- Projects using Go generics (introduced in Go 1.18)
- Concurrent programs leveraging goroutines, channels, and the `sync` package

---

## What It Does

`gopls-lsp` makes the following capabilities available to Claude Code when working inside Go files:

**Diagnostics** — Reports type errors, unused imports, undefined symbols, and mismatched function signatures in real time. Also surfaces `go vet` findings and staticcheck lints if configured.

**Go to definition** — Navigates to the definition of any identifier: functions, types, variables, constants, interface methods, and struct fields, including symbols in third-party modules in the module cache.

**Find references** — Locates all usages of a symbol across all packages in the module, respecting Go's exported/unexported visibility rules.

**Hover documentation** — Displays the type signature and GoDoc comment for any identifier. For interface types, lists all methods. For struct types, lists all fields with their types and tags.

**Code completion** — Provides completion for package members, struct field access, method calls on values and pointers, imported package identifiers, and function parameters with type-guided suggestions.

**Rename** — Renames an identifier and all its references across packages in the module, with awareness of exported vs. unexported naming conventions.

**Formatting** — Formats Go files using `gofmt` semantics, including import organization (equivalent to `goimports`).

**Code actions** — Fills in struct fields, implements interface methods, extracts functions, organizes imports, and applies standard Go refactoring patterns.

**Inlay hints** — Shows parameter names for function calls, composite literal field names, and inferred type parameters for generic functions.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.go` | Go source file |

---

## Installation

### Install gopls via the Go toolchain

The standard installation method uses `go install`, which downloads and compiles gopls from source using your local Go installation:

```bash
go install golang.org/x/tools/gopls@latest
```

This places the `gopls` binary in your Go binary directory (`$GOPATH/bin` or `$HOME/go/bin` if `GOPATH` is not set).

### Add the Go binary directory to your PATH

gopls must be accessible on your system PATH for Claude Code to launch it. Add the following to your shell profile:

```bash
# ~/.zshrc or ~/.bash_profile
export PATH="$HOME/go/bin:$PATH"
```

If you have set a custom `GOPATH`:

```bash
export PATH="$GOPATH/bin:$PATH"
```

Reload your shell after editing:

```bash
source ~/.zshrc    # or source ~/.bash_profile
```

Verify that gopls is on the PATH:

```bash
which gopls
gopls version
```

Expected output format:

```
golang.org/x/tools/gopls v0.15.3
    golang.org/x/tools v0.19.0
```

### Keeping gopls up to date

The Go team releases gopls frequently, and newer versions support new language features and provide better performance. Update with:

```bash
go install golang.org/x/tools/gopls@latest
```

### macOS — Alternative via Homebrew

If you prefer not to compile from source:

```bash
brew install gopls
```

Note that the Homebrew formula may lag behind the latest release. Using `go install ... @latest` ensures you have the most recent version.

### Windows

On Windows, the `go install` method works identically. The binary is placed in `%USERPROFILE%\go\bin\` by default.

Add to PATH via PowerShell (persistent):

```powershell
[Environment]::SetEnvironmentVariable(
    "Path",
    [Environment]::GetEnvironmentVariable("Path", "User") + ";$env:USERPROFILE\go\bin",
    "User"
)
```

Or via System Settings > Environment Variables > User variables > Path.

Verify:

```bash
gopls version
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add gopls-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up your Go module

gopls works within Go modules. Ensure your project has an initialized `go.mod` file:

```bash
# For a new project
mkdir myproject && cd myproject
go mod init github.com/yourname/myproject

# For an existing project without go.mod
go mod init github.com/yourname/existingproject
go mod tidy
```

Build the project at least once before starting Claude Code to ensure the module graph is resolved and all dependencies are downloaded:

```bash
go build ./...
```

### Open Claude Code at the module root

Open Claude Code at the directory containing your `go.mod` file. gopls uses the module root as the workspace boundary:

```bash
cd ~/projects/myproject
claude
```

For monorepos or workspaces using [Go workspaces](https://go.dev/doc/tutorial/workspaces) (`go.work`), open Claude Code at the directory containing `go.work`:

```bash
cd ~/projects/my-workspace
claude
```

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What diagnostics does gopls report for pkg/handlers/order_handler.go?
```

```
Find all implementations of the http.Handler interface in this module
```

```
What is the full signature of the Transact method on the db.Store type?
```

```
Show all callers of the processPayment function across the module
```

---

## Use Case Examples

### Example 1 — Navigating a large microservice codebase

A developer joins a team with a Go microservice spanning dozens of packages. They need to trace the flow of an HTTP request from the router registration through middleware, handler, service layer, and repository layer to understand how a particular endpoint works.

```
Starting from the route registration for POST /orders in cmd/server/main.go,
use the language server to trace the full call chain down to the database query
```

With gopls active, Claude can follow each function call precisely — resolving interface implementations, pointer receiver methods, and function values stored in variables — producing an accurate end-to-end trace without guessing at which concrete type satisfies each interface.

---

### Example 2 — Safely adding a new method to a widely-used interface

A developer wants to add a new method to an interface that is already implemented by several types across multiple packages. Before making the change, they need to know every type that implements the interface so no implementation is forgotten.

```
The Storage interface in pkg/storage/storage.go is being extended with a new
DeleteBatch method. Use the language server to find all types that currently
implement this interface so I can add the method to each one.
```

gopls tracks interface satisfaction relationships across the full module. Claude returns the complete list of implementing types with their file locations, then helps add the new method to each with a consistent implementation signature, parameter names, and error handling pattern.

---

### Example 3 — Reviewing goroutine and channel usage for correctness

A developer has written a concurrent pipeline using goroutines and channels and wants a review focused on correctness — specifically, checking for goroutine leaks, unbuffered channel deadlocks, and improper use of `sync.WaitGroup`.

```
Use gopls diagnostics and review the goroutine pipeline in pkg/pipeline/pipeline.go.
Are there any data races, goroutine leaks, or channel usage issues I should fix?
```

gopls surfaces `go vet`-level diagnostics including `copylocks` violations (copying a mutex by value), `waitgroup` misuse, and potential nil channel operations. Claude combines these diagnostics with a structural code review, identifying patterns such as goroutines launched without a corresponding drain path for their output channels, which would cause the goroutine to block forever if the consumer exits early.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| Go | 1.21 | gopls requires the same or older Go version used to compile it |
| gopls | 0.14.0 | Install via `go install golang.org/x/tools/gopls@latest` |
| Claude Code | 1.0.0 | Plugin registry support required |
| go.mod | — | Required; gopls operates within Go modules |

**Go module requirement**

gopls does not support GOPATH mode. Your project must have a `go.mod` file. If your project predates Go modules, run `go mod init` to create one.

**Go workspace support**

Multi-module workspaces using `go.work` are supported by gopls 0.10.0 and later. Ensure your `go.work` file lists all modules in the workspace:

```bash
go work init
go work use ./module-a ./module-b
```

**Supported Go versions**

gopls maintains compatibility with the two most recent stable Go releases. As of gopls 0.15.x, this means Go 1.22 and Go 1.23 are the primary supported versions. Older versions may work but receive less testing.

**Operating system support**

| Platform | Support |
|----------|---------|
| macOS (Intel and Apple Silicon) | Full support |
| Linux (x86-64 and ARM64) | Full support |
| Windows 10/11 | Full support |

---

## Troubleshooting

**gopls not found after installation**

Confirm the Go binary directory is in your PATH:

```bash
echo $PATH | tr ':' '\n' | grep go
```

If the Go bin directory is not listed, add it to your shell profile and reload.

**Slow startup on first use**

gopls indexes the entire module — including all dependencies — on first launch. This can take 30 to 90 seconds on large modules with many dependencies. Subsequent launches use a cache and are significantly faster.

**Diagnostics showing errors that build does not**

Run `go mod tidy` to ensure the module graph is clean. Stale `go.sum` entries or missing indirect dependencies can cause gopls to report spurious errors.

```bash
go mod tidy
go build ./...
```

---

## More Information

- [gopls documentation](https://pkg.go.dev/golang.org/x/tools/gopls)
- [gopls GitHub repository](https://github.com/golang/tools/tree/master/gopls)
- [Go modules reference](https://go.dev/ref/mod)
- [Go workspace documentation](https://go.dev/doc/tutorial/workspaces)
- [gopls configuration options](https://github.com/golang/tools/blob/master/gopls/doc/settings.md)
