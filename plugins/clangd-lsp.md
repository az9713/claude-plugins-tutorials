# clangd-lsp

**Name**: clangd-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`clangd-lsp` integrates the [clangd](https://clangd.llvm.org/) language server into Claude Code, providing deep code intelligence for C and C++ projects. clangd is the official language server from the LLVM project and is built directly on top of the Clang compiler front-end, which means it understands your code with the same accuracy as the compiler itself.

When this plugin is active, Claude Code gains live access to compiler diagnostics, symbol resolution, cross-reference information, and formatting — all grounded in the actual build semantics of your project rather than heuristic text analysis.

This plugin is suited for developers working in:

- Embedded systems and firmware written in C
- High-performance applications and game engines written in C++
- Cross-platform libraries targeting multiple compilers and standards
- Projects that use CMake, Bazel, Meson, or other build systems that emit a `compile_commands.json`

---

## What It Does

`clangd-lsp` makes the following capabilities available to Claude Code when working inside C and C++ files:

**Diagnostics** — clangd reports compiler errors and warnings in real time as files are analyzed. These are the same diagnostics Clang would produce during a full build, including template instantiation errors, type mismatches, undefined behavior warnings (with `-Wundefined-behavior`), and clang-tidy checks if configured.

**Go to definition** — Resolves symbols across translation units, including definitions in third-party headers and system libraries, using the build graph from `compile_commands.json`.

**Find references** — Locates all usages of a symbol — functions, variables, types, macros — across the entire codebase.

**Hover documentation** — Displays type information, function signatures, and Doxygen comments for any symbol under the cursor.

**Code completion** — Provides member access completion (`obj.`, `ptr->`), function argument hints, template parameter completion, and include path completion.

**Rename** — Renames a symbol and all its references across files in a coordinated, build-aware way.

**Formatting** — Formats files and ranges using `clang-format`, respecting your project's `.clang-format` configuration file if present.

**Inlay hints** — Displays inferred type annotations and parameter names inline in the editor view.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.c` | C source file |
| `.h` | C/C++ header file |
| `.cpp` | C++ source file |
| `.cc` | C++ source file (alternative extension) |
| `.cxx` | C++ source file (alternative extension) |
| `.hpp` | C++ header file |
| `.hxx` | C++ header file (alternative extension) |
| `.C` | C++ source file (case-sensitive systems) |
| `.H` | C++ header file (case-sensitive systems) |

---

## Installation

### macOS — Homebrew (recommended)

Homebrew installs the full LLVM toolchain, which includes clangd:

```bash
brew install llvm
```

After installation, add the LLVM bin directory to your PATH. Add the following line to your shell profile (`~/.zshrc`, `~/.bash_profile`, or equivalent):

```bash
export PATH="/opt/homebrew/opt/llvm/bin:$PATH"
```

Reload your shell:

```bash
source ~/.zshrc
```

Verify the installation:

```bash
clangd --version
```

You should see output similar to:

```
Ubuntu clangd version 17.0.6
  Features: linux+grpc
  Platform: x86_64-pc-linux-gnu
```

### Linux — Package managers

**Ubuntu and Debian**

The `clangd` package is available in the standard repositories. Install a specific version for reproducibility:

```bash
sudo apt install clangd
```

To install a specific version (recommended for teams to pin a version):

```bash
sudo apt install clangd-17
```

If your distribution's default version is outdated, use the LLVM apt repository:

```bash
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 17    # replace 17 with the desired version
sudo apt install clangd-17
```

**Fedora and RHEL/CentOS**

```bash
sudo dnf install clang-tools-extra
```

**Arch Linux**

```bash
sudo pacman -S clang
```

clangd is included with the `clang` package on Arch.

**Verify on Linux**

```bash
which clangd
clangd --version
```

### Windows

**Option 1 — winget (recommended for Windows 10/11)**

```bash
winget install LLVM.LLVM
```

After installation, add the LLVM bin directory to your system PATH. The default installation path is `C:\Program Files\LLVM\bin`.

**Option 2 — Manual download**

1. Go to the [LLVM releases page](https://github.com/llvm/llvm-project/releases)
2. Download the latest `LLVM-<version>-win64.exe` installer
3. Run the installer and select "Add LLVM to the system PATH for all users" during setup

**Option 3 — Chocolatey**

```bash
choco install llvm
```

**Verify on Windows**

```bash
clangd --version
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add clangd-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up compile_commands.json

clangd requires a `compile_commands.json` file at your project root to understand how your code is compiled. Without it, clangd falls back to best-effort parsing, which limits accuracy for projects with complex include paths or preprocessor flags.

**CMake projects**

```bash
cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -B build
# or, if already configured:
cmake --build build -- -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

This generates `build/compile_commands.json`. Symlink it to the project root so clangd finds it automatically:

```bash
ln -s build/compile_commands.json compile_commands.json
```

**Bear (for Make-based projects)**

[Bear](https://github.com/rizsotto/Bear) intercepts compiler calls during a build and produces `compile_commands.json`:

```bash
# Ubuntu/Debian
sudo apt install bear

# macOS
brew install bear

# Run your build through Bear
bear -- make
```

**Meson projects**

```bash
meson setup builddir
cd builddir
ninja   # generates compile_commands.json in builddir/
```

Symlink from the project root:

```bash
ln -s builddir/compile_commands.json compile_commands.json
```

### Open Claude Code at your project root

```bash
cd ~/projects/my-cpp-project
claude
```

Claude will automatically activate clangd-lsp for files with supported extensions.

### Interact with code intelligence

Once inside a Claude Code session with the plugin active, you can ask Claude to use language server information directly:

```
What errors does clangd report in src/renderer.cpp?
```

```
Find all usages of the `parseConfig` function across the project
```

```
What is the full type signature of the `transform` method in include/matrix.hpp?
```

```
Format src/main.cpp using the project's clang-format configuration
```

---

## Use Case Examples

### Example 1 — Diagnosing template errors in a C++ library

A developer is working on a header-only template library and receives a cryptic error when a downstream user tries to instantiate a template with an unexpected type. The error spans multiple levels of template instantiation.

The developer opens the failing test file in Claude Code and asks:

```
clangd is reporting an error in tests/type_traits_test.cpp around line 42.
Show me the full diagnostic chain and explain what's going wrong.
```

With clangd active, Claude can retrieve the full error tree — including the point of instantiation, the template parameters at each level, and the static assertion or concept constraint that failed — and explain it in plain language, then propose a fix (e.g., adding a `static_assert` with a clear error message, or constraining the template with a concept).

---

### Example 2 — Refactoring a C codebase to reduce global state

A developer maintaining a large embedded C codebase wants to eliminate a set of global variables that are accessed from multiple translation units. They need to find every location that reads or writes each variable before changing the calling convention.

```
Use the language server to find all references to the global variable `g_sensor_state`
defined in src/sensors/state.c, then help me plan a refactor to pass it as a
parameter instead.
```

clangd's find-references capability returns precise file-and-line locations for every access, including indirect access through pointer aliasing that a simple text search would miss. Claude uses this list to produce a concrete refactor plan with the exact function signatures that need to change.

---

### Example 3 — Enforcing clang-tidy checks before code review

A team wants to catch common issues — use of deprecated C APIs, missing null checks, performance anti-patterns — before code goes to review. They configure a `.clang-tidy` file in the project root and ask Claude to run an audit:

```
Run clang-tidy checks via clangd on all files in src/networking/ and report
any violations grouped by check name
```

clangd surfaces tidy diagnostics alongside compiler diagnostics. Claude aggregates the findings, explains each violation in context, and can apply automated fixes for checks that support them (e.g., `modernize-use-nullptr`, `readability-braces-around-statements`).

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| clangd | 14.0 | 16.0+ recommended for C++20 and concept support |
| Claude Code | 1.0.0 | Plugin registry support required |
| compile_commands.json | — | Strongly recommended; generated by CMake, Bear, or Meson |

**Build system compatibility**

clangd works best when a `compile_commands.json` is available. Projects using the following build systems can generate one:

- CMake (via `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`)
- Meson (generated automatically in the build directory)
- Bazel (via [bazel-compile-commands-extractor](https://github.com/hedronvision/bazel-compile-commands-extractor))
- Make/Autotools (via [Bear](https://github.com/rizsotto/Bear))
- Ninja (directly supported)

**C++ standard support**

| Standard | Minimum clangd version |
|----------|----------------------|
| C++11 / C++14 | 6.0 |
| C++17 | 8.0 |
| C++20 | 14.0 |
| C++23 (partial) | 16.0+ |

---

## More Information

- [clangd website](https://clangd.llvm.org/)
- [clangd installation guide](https://clangd.llvm.org/installation)
- [clangd configuration reference](https://clangd.llvm.org/config)
- [compile_commands.json specification](https://clang.llvm.org/docs/JSONCompilationDatabase.html)
- [LLVM releases](https://github.com/llvm/llvm-project/releases)
- [Bear (compile_commands generator for Make)](https://github.com/rizsotto/Bear)
