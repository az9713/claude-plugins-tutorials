# csharp-lsp

**Name**: csharp-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`csharp-lsp` integrates the [csharp-ls](https://github.com/razzmatazz/csharp-language-server) language server into Claude Code, providing code intelligence for C# projects. csharp-ls is a lightweight, cross-platform LSP implementation for C# built on top of the Roslyn compiler platform — the same compiler engine that powers Visual Studio and the .NET SDK.

When this plugin is active, Claude Code gains real compiler-backed understanding of your C# code: accurate type resolution, symbol cross-referencing, live diagnostics, and refactoring operations that respect the full .NET type system.

This plugin is suited for developers working in:

- ASP.NET Core web APIs and web applications
- Console applications and background services written in C#
- .NET class libraries and NuGet packages
- Blazor applications (server and WebAssembly)
- Unity game scripts (requires appropriate project configuration)

---

## What It Does

`csharp-lsp` makes the following capabilities available to Claude Code when working inside C# files:

**Diagnostics** — Reports compiler errors and warnings from the Roslyn compiler in real time, including errors across project references in multi-project solutions.

**Go to definition** — Navigates to the definition of any symbol: classes, interfaces, methods, properties, fields, and extension methods, including symbols in referenced assemblies.

**Find references** — Locates every usage of a symbol across the entire solution, respecting C# scoping rules and partial class definitions.

**Hover documentation** — Displays XML documentation comments (`<summary>`, `<param>`, `<returns>`) for any symbol, including framework types from the .NET BCL.

**Code completion** — Provides context-aware completion for member access, LINQ extension methods, attribute parameters, using directives, and generic type parameters.

**Rename** — Renames a symbol and all references across solution files, including within XML documentation comments and string literals when the rename is semantic.

**Formatting** — Formats C# files according to the project's `.editorconfig` rules or the server's default formatting settings.

**Code actions** — Surfaces Roslyn code fixes and refactoring suggestions: extract method, introduce variable, implement interface members, add missing `using` directives, and more.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.cs` | C# source file |

---

## Installation

### .NET tool — Recommended

The recommended installation method installs `csharp-ls` as a global .NET tool, which integrates cleanly with the .NET SDK toolchain:

```bash
dotnet tool install --global csharp-ls
```

Verify the installation:

```bash
csharp-ls --version
```

To update to the latest version at any time:

```bash
dotnet tool update --global csharp-ls
```

Make sure the .NET global tools directory is in your PATH. It is added automatically by the .NET SDK installer on most systems, but if `csharp-ls` is not found after installation, add it manually:

```bash
# Add to ~/.zshrc or ~/.bash_profile
export PATH="$HOME/.dotnet/tools:$PATH"
```

### macOS — Homebrew

```bash
brew install csharp-ls
```

Verify:

```bash
csharp-ls --version
```

### Linux — Manual via .NET tool

Linux distributions do not have a native package for `csharp-ls`. Use the .NET global tool installation:

```bash
dotnet tool install --global csharp-ls
```

Ensure the tools path is in your shell profile:

```bash
echo 'export PATH="$HOME/.dotnet/tools:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

### Windows — .NET tool

```bash
dotnet tool install --global csharp-ls
```

The .NET SDK installer adds `%USERPROFILE%\.dotnet\tools` to the user PATH automatically on Windows. If the command is not found, restart your terminal or add the path manually in System Settings > Environment Variables.

### Verifying the installation

On any platform:

```bash
csharp-ls --version
```

Expected output format:

```
0.12.0
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add csharp-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up your .NET project

`csharp-ls` requires a valid `.sln` (solution) or `.csproj` (project) file to understand the project structure. For a single-project application:

```bash
# Create a new web API project
dotnet new webapi -n MyApi
cd MyApi

# Build the project to restore dependencies
dotnet build
```

For a multi-project solution:

```bash
dotnet new sln -n MySolution
dotnet new webapi -n MyApi
dotnet new classlib -n MyApi.Core
dotnet sln add MyApi/MyApi.csproj
dotnet sln add MyApi.Core/MyApi.Core.csproj
dotnet add MyApi/MyApi.csproj reference MyApi.Core/MyApi.Core.csproj
dotnet restore
dotnet build
```

Building the project before starting Claude Code ensures that all NuGet packages are restored and all generated files (e.g., source generators) are present, which improves the accuracy of language server analysis.

### Open Claude Code at the solution root

```bash
cd ~/projects/MySolution
claude
```

Claude will automatically activate csharp-lsp for `.cs` files.

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What diagnostics does csharp-ls report for Controllers/OrderController.cs?
```

```
Find all implementations of the IOrderRepository interface in this solution
```

```
What methods are available on the DbContext in Services/AppDbContext.cs?
```

```
Show me all references to the ProcessPayment method across the solution
```

---

## Use Case Examples

### Example 1 — Implementing an interface across a layered architecture

A developer is building a new feature and needs to implement a repository interface that is defined in a shared core library and consumed by both an API controller and a background job. They want Claude to help scaffold the implementation without missing any required members.

```
The IProductRepository interface in MyApi.Core/Repositories/IProductRepository.cs
has several methods. Help me implement it in MyApi/Repositories/ProductRepository.cs
```

With csharp-lsp active, Claude can inspect the full interface definition — including default implementations, generic constraints, and XML documentation — and generate a complete, correctly-typed implementation class with all required members, appropriate `override` keywords, and matching nullability annotations.

---

### Example 2 — Diagnosing nullable reference type warnings

A developer is migrating a legacy .NET Framework project to .NET 8 with nullable reference types enabled (`<Nullable>enable</Nullable>` in the project file). The build now produces hundreds of nullability warnings across the codebase.

```
csharp-ls is reporting nullability warnings throughout Services/CustomerService.cs.
Walk me through each one and suggest the correct fix — whether that's a null check,
a null-forgiving operator, or a change to the type annotation.
```

The language server provides precise diagnostics including the exact nullable flow analysis path that triggered each warning. Claude uses this to explain why each warning occurs (e.g., "the return value of `FindById` is `Customer?` but you are dereferencing it without a null check on line 47") and applies targeted fixes rather than blanket suppression.

---

### Example 3 — Auditing a solution for unused dependencies and dead code

A team has inherited a large ASP.NET Core solution that has accumulated unused service registrations, unreferenced helper classes, and stale NuGet package references over several years.

```
Use the language server to find all public types and methods in MyApi.Core that
have no references from any other project in the solution. List them so I can
decide which to remove.
```

csharp-ls's find-references capability covers the full solution graph. Claude compiles the list of unreferenced symbols, organizes them by namespace, and presents them with enough context (file, line, visibility modifier) to make informed deletion decisions safe and straightforward.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| .NET SDK | 6.0 | .NET 8.0 LTS recommended |
| csharp-ls | 0.9.0 | Install via `dotnet tool install --global csharp-ls` |
| Claude Code | 1.0.0 | Plugin registry support required |

**Project file requirement**

`csharp-ls` requires a `.sln` or `.csproj` file to be present. It locates this file by searching upward from the file being analyzed. For best results:

- Open Claude Code at the directory containing your `.sln` file for multi-project solutions
- Open Claude Code at the directory containing your `.csproj` file for single-project applications

**NuGet restore requirement**

Run `dotnet restore` before starting a Claude Code session. If NuGet packages are not restored, csharp-ls cannot resolve types from third-party libraries and will report false errors for any imported namespaces.

**Operating system support**

| Platform | Support |
|----------|---------|
| macOS (Intel and Apple Silicon) | Full support |
| Linux (x86-64 and ARM64) | Full support |
| Windows 10/11 | Full support |

**Compatibility with .NET target frameworks**

| Target Framework | Supported |
|-----------------|-----------|
| .NET 6.0 | Yes |
| .NET 7.0 | Yes |
| .NET 8.0 (LTS) | Yes (recommended) |
| .NET 9.0 | Yes |
| .NET Framework 4.x | Partial — some features limited |
| .NET Standard 2.0/2.1 | Yes |

---

## Troubleshooting

**csharp-ls cannot find the project file**

Ensure you are opening Claude Code at the directory that contains your `.sln` or `.csproj` file. Running from a subdirectory may prevent the server from locating the project root.

**Type resolution errors after adding a NuGet package**

Run `dotnet restore` and then restart your Claude Code session. The language server reads the restored package assets from `obj/project.assets.json`, which is only created after a restore.

**csharp-ls not found after installation**

Confirm the .NET global tools directory is in your PATH:

```bash
dotnet tool list --global
```

If `csharp-ls` is listed but the command is not found, the tools directory is not in your PATH. Add it:

```bash
# macOS/Linux
export PATH="$HOME/.dotnet/tools:$PATH"

# Windows (PowerShell)
$env:PATH += ";$env:USERPROFILE\.dotnet\tools"
```

---

## More Information

- [csharp-ls GitHub repository](https://github.com/razzmatazz/csharp-language-server)
- [.NET SDK download](https://dotnet.microsoft.com/download)
- [Roslyn (C# compiler platform)](https://github.com/dotnet/roslyn)
- [.NET global tools documentation](https://docs.microsoft.com/en-us/dotnet/core/tools/global-tools)
- [Language Server Protocol specification](https://microsoft.github.io/language-server-protocol/)
