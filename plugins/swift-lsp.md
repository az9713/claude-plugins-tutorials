# swift-lsp

**Name**: swift-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`swift-lsp` integrates [SourceKit-LSP](https://github.com/apple/sourcekit-lsp) — Apple's official language server for Swift and C-family languages in Apple's toolchains — into Claude Code. SourceKit-LSP is built on top of SourceKit, the same language analysis framework that powers Xcode's code intelligence features, which means it provides authoritative understanding of Swift's type system, generics, protocol conformances, and the Swift package ecosystem.

Because SourceKit-LSP ships as part of the Swift toolchain, no separate installation is needed if Swift is already installed. The language server speaks LSP and understands Swift Package Manager (SPM) projects natively, making it well suited for server-side Swift, cross-platform Swift libraries, and command-line tools.

This plugin is suited for developers working in:

- Server-side Swift applications built with Vapor, Hummingbird, or the Swift HTTP server libraries
- Swift command-line tools using `ArgumentParser`
- Cross-platform Swift libraries distributed via Swift Package Manager
- iOS, macOS, watchOS, and tvOS application logic (when working in the Swift source layer outside of storyboards and XIBs)
- Embedded Swift targets
- Swift macros (introduced in Swift 5.9)

---

## What It Does

`swift-lsp` makes the following capabilities available to Claude Code when working inside Swift files:

**Diagnostics** — Reports type errors, undefined identifiers, protocol conformance failures, unused variable warnings, deprecated API usage, and availability errors (e.g., using an API that requires iOS 17 without an availability check) using the Swift compiler front-end.

**Go to definition** — Navigates to the definition of any declaration: functions, methods, types, protocols, extensions, typealiases, operators, and macro definitions — including declarations in Swift standard library modules and third-party SPM dependencies.

**Find references** — Locates all usages of a symbol across Swift files in the workspace, including usages through protocol conformance, dynamic dispatch, and `@_disfavoredOverload` resolution.

**Hover documentation** — Displays the type signature and documentation comments (written in Swift's documentation markup format) for any declaration. For protocols, lists required methods and associated types. For generics, shows constraints.

**Code completion** — Provides context-aware completion for member access (`.`), protocol conformance stubs, generic type arguments, result builder DSLs (SwiftUI-style), and attribute arguments.

**Rename** — Renames a declaration and all its references across the workspace, with awareness of Swift's argument label system (external and internal parameter names are handled correctly).

**Formatting** — Formats Swift files using `swift-format` when it is installed and configured in the workspace.

**Code actions** — Adds missing protocol conformance stubs, fills in `switch` cases for all enum variants, applies `@available` attributes, and implements fix-its suggested by the Swift compiler.

**Inlay hints** — Displays inferred types for `let`/`var` bindings, parameter labels at call sites, and the return types of computed properties.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.swift` | Swift source file |

---

## Installation

SourceKit-LSP ships as part of the Swift toolchain. Installing Swift automatically makes `sourcekit-lsp` available. No separate installation step is required.

### macOS — Xcode (recommended for Apple platform development)

Install Xcode from the Mac App Store, or download a specific version from [developer.apple.com/downloads](https://developer.apple.com/download/all/).

After installation, accept the Xcode license and install additional components:

```bash
sudo xcode-select --install
sudo xcodebuild -license accept
```

Verify that SourceKit-LSP is available:

```bash
xcrun sourcekit-lsp --version
```

### macOS — Homebrew (recommended for server-side and CLI Swift)

If you do not need the full Xcode IDE and only want the Swift toolchain for server-side or cross-platform development:

```bash
brew install swift
```

Verify:

```bash
swift --version
sourcekit-lsp --version
```

### macOS — Switching toolchains with swiftenv or swift.org downloads

For projects that require a specific Swift version, download the toolchain from [swift.org/install](https://www.swift.org/install/):

1. Download the `.pkg` installer for the desired Swift version
2. Run the installer — this places the toolchain in `/Library/Developer/Toolchains/`
3. Select the toolchain using Xcode's preferences or by setting the `TOOLCHAINS` environment variable:

```bash
export TOOLCHAINS=$(plutil -extract CFBundleIdentifier raw \
  /Library/Developer/Toolchains/swift-latest.xctoolchain/Info.plist)
```

### Linux — Official Swift toolchain

Swift does not ship in most Linux distribution package managers. Install the official toolchain from [swift.org/install](https://www.swift.org/install/).

**Ubuntu (example for Ubuntu 22.04)**

```bash
# Install dependencies
sudo apt update
sudo apt install -y \
  binutils git gnupg2 libc6-dev libcurl4-openssl-dev \
  libedit2 libgcc-11-dev libpython3-stdlib libsqlite3-0 \
  libstdc++-11-dev libxml2-dev libz3-dev pkg-config tzdata \
  unzip zlib1g-dev

# Download and install the toolchain
SWIFT_VERSION="swift-6.0.3-RELEASE"
SWIFT_PLATFORM="ubuntu2204"
curl -Lo swift.tar.gz \
  "https://download.swift.org/swift-6.0.3-release/${SWIFT_PLATFORM}/${SWIFT_VERSION}/${SWIFT_VERSION}-${SWIFT_PLATFORM}.tar.gz"

tar -xzf swift.tar.gz
sudo mv ${SWIFT_VERSION}-${SWIFT_PLATFORM} /opt/swift

# Add to PATH
echo 'export PATH="/opt/swift/usr/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Verify:

```bash
swift --version
sourcekit-lsp --version
```

**Linux — Docker (alternative)**

The official Swift Docker images include SourceKit-LSP:

```bash
docker pull swift:latest
```

### Windows

Swift on Windows is supported from Swift 5.7 onwards. Download the installer from [swift.org/install](https://www.swift.org/install/) under the Windows section and follow the installation instructions. The installer places the Swift toolchain and `sourcekit-lsp.exe` in your PATH automatically.

Verify in a new terminal:

```bash
swift --version
sourcekit-lsp --version
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add swift-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up your Swift package

SourceKit-LSP works natively with Swift Package Manager projects. Create or verify your project has a `Package.swift` manifest:

```bash
# Create a new executable package
swift package init --name MyApp --type executable
cd MyApp

# Create a new library package
swift package init --name MyLib --type library
cd MyLib

# Resolve dependencies
swift package resolve

# Build to ensure the package graph is fully materialized
swift build
```

For packages with dependencies, building before opening Claude Code ensures that all dependency sources are downloaded into `.build/checkouts/` where SourceKit-LSP can index them.

### Open Claude Code at the package root

Open Claude Code at the directory containing `Package.swift`:

```bash
cd ~/projects/my-swift-package
claude
```

For packages that contain both library targets and executable targets, open at the root — SourceKit-LSP understands the target structure from `Package.swift`.

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What diagnostics does SourceKit-LSP report for Sources/App/Routes/OrderRoutes.swift?
```

```
Find all types that conform to the Codable protocol in this package
```

```
What is the full signature of the async init method on DatabaseConnection?
```

```
Show all usages of the deprecated synchronous fetch method across the package
```

---

## Use Case Examples

### Example 1 — Migrating synchronous code to Swift Concurrency (async/await)

A Vapor application uses a callback-based networking layer that was written before Swift Concurrency was available. The developer wants to migrate the networking layer to use `async`/`await` and `async let` for parallel fetches, and `Task` and `TaskGroup` for structured concurrency.

```
The networking layer in Sources/App/Services/NetworkService.swift uses
completion handler callbacks. Use SourceKit-LSP to understand all the types
involved, then rewrite the file to use Swift Concurrency — async/await for
sequential calls and async let or TaskGroup where requests can run in parallel.
```

With SourceKit-LSP active, Claude can hover over each callback parameter to see its exact type (including any generic constraints), inspect the `Result` types being passed through completions, and understand which functions are already marked `@Sendable`. This type-accurate understanding of the code allows the migration to produce correct `async` signatures with the right `throws` annotations and `Sendable` conformances rather than guessing at the types from context alone.

---

### Example 2 — Auditing protocol conformances in a plugin architecture

A command-line tool uses a plugin architecture where third-party plugins conform to a `Command` protocol. Several protocol requirements were added in a recent refactor, and the developer needs to verify which built-in command implementations are now incomplete.

```
The Command protocol in Sources/Core/Command.swift was updated to add
two new required methods. Use SourceKit-LSP diagnostics to find all
types that conform to Command but are missing one or both of the new
methods, then add default stub implementations to each.
```

SourceKit-LSP reports protocol conformance failures as diagnostics. Claude identifies each non-conforming type, inspects the existing method implementations for context and naming conventions, and generates stub implementations for the new required methods — using the protocol's documentation comments to infer appropriate default behavior.

---

### Example 3 — Reviewing Swift macro usage in a DSL

A library uses Swift macros (introduced in Swift 5.9) to generate boilerplate for a DSL. A bug has been reported where one macro-generated implementation produces an incorrect result. The developer wants to inspect the expanded macro output to understand what code the compiler is actually compiling.

```
The @Route macro in Sources/Macros/RouteMacro.swift is generating incorrect
code for routes with optional path components. Use SourceKit-LSP to expand
the macro on the failing route definition in Sources/App/Routes.swift and
show me the generated code so I can identify the bug in the macro implementation.
```

SourceKit-LSP can request macro expansion from the language server and return the generated source. Claude examines the expanded output, identifies the incorrect code path in the macro expansion (e.g., a missing `Optional` wrapper in the path parameter binding), locates the corresponding code in the macro implementation, and proposes the fix.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| Swift | 5.8 | 5.10 / 6.0 recommended for full concurrency support |
| SourceKit-LSP | Included with Swift | No separate installation; ships with the Swift toolchain |
| Swift Package Manager | Included with Swift | Required for dependency resolution and build graph |
| Claude Code | 1.0.0 | Plugin registry support required |

**Xcode vs. command-line toolchain on macOS**

Both Xcode and the standalone Swift toolchain from swift.org include SourceKit-LSP. If both are installed, Claude Code uses whichever `sourcekit-lsp` binary appears first on `PATH`. To use the Xcode-bundled version:

```bash
export PATH="$(xcode-select -p)/Toolchains/XcodeDefault.xctoolchain/usr/bin:$PATH"
```

To use the swift.org toolchain instead, place its `bin` directory earlier in PATH.

**Swift 6 strict concurrency**

Swift 6 enables strict concurrency checking by default, which may surface data race safety errors in codebases written for Swift 5.x. If you are on a Swift 6 toolchain but are not yet ready to adopt strict concurrency, add the following to your `Package.swift` to opt into the Swift 5 concurrency model:

```swift
.swiftSetting(.swiftLanguageVersion(.v5))
```

**Linux limitations**

On Linux, SourceKit-LSP supports Swift Package Manager projects fully. Xcode project files (`.xcodeproj`, `.xcworkspace`) and iOS/watchOS/tvOS targets are macOS-only and not supported on Linux.

**Operating system support**

| Platform | Support |
|----------|---------|
| macOS 13+ (Intel and Apple Silicon) | Full support via Xcode or swift.org toolchain |
| Ubuntu 20.04, 22.04, 24.04 | Full support via swift.org toolchain |
| Windows 10/11 | Full support via swift.org installer |

---

## More Information

- [SourceKit-LSP GitHub repository](https://github.com/apple/sourcekit-lsp)
- [Swift.org — Download and install Swift](https://www.swift.org/)
- [Swift Package Manager documentation](https://www.swift.org/documentation/package-manager/)
- [Swift Concurrency documentation](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
- [Swift Evolution proposals](https://github.com/swiftlang/swift-evolution)
- [Vapor — Swift web framework](https://vapor.codes/)
