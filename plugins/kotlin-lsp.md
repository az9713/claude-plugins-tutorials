# kotlin-lsp

**Name**: kotlin-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`kotlin-lsp` integrates the [Kotlin Language Server](https://github.com/Kotlin/kotlin-lsp) — the official LSP implementation maintained by JetBrains — into Claude Code, providing accurate, compiler-backed code intelligence for Kotlin projects.

The Kotlin Language Server is built by the same team that created IntelliJ IDEA and the Kotlin compiler. It uses the Kotlin compiler analysis APIs directly, which means its type resolution, diagnostics, and semantic understanding of your code are authoritative — not approximated from static text analysis. Kotlin's advanced type system features, including nullability tracking, smart casts, coroutine types, extension functions, and inline functions, are all understood correctly.

This plugin is suited for developers working in:

- Android applications written in Kotlin
- Backend services built with Ktor, Spring Boot (Kotlin DSL), or http4k
- Multiplatform projects (KMP) targeting JVM, Android, iOS, and web
- Kotlin scripts (`*.kts`) for Gradle build logic or standalone automation
- Libraries published to Maven Central or JitPack

---

## What It Does

`kotlin-lsp` makes the following capabilities available to Claude Code when working inside Kotlin files:

**Diagnostics** — Reports type errors, unresolved references, nullability violations (`null` assigned to a non-nullable type), unused variables, and deprecation warnings using the Kotlin compiler front-end.

**Go to definition** — Navigates to the definition of any symbol: classes, objects, interfaces, functions, properties, extension functions, and companion object members, including symbols in library JARs.

**Find references** — Locates all usages of a symbol across the project, including usages through type aliases, operator overloads, and named argument forms.

**Hover documentation** — Displays KDoc comments, type signatures, and nullability information for any symbol. For functions, shows parameter types, return type, and any `@Throws` annotations. For properties, shows the type and whether it is `val` or `var`.

**Code completion** — Provides context-aware completion for member access, extension function calls, lambda parameter names, named arguments, `when` expression branches, and annotation parameters.

**Rename** — Renames a symbol and all its references across files, with awareness of Kotlin's backtick-quoted identifiers and Java interop naming conventions.

**Formatting** — Formats Kotlin files according to the [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html) using the ktfmt or ktlint formatter depending on project configuration.

**Code actions** — Adds missing imports, converts Java idioms to Kotlin equivalents, implements abstract members, generates data class components, and applies quick-fixes for common Kotlin anti-patterns.

**Inlay hints** — Shows inferred types for `val`/`var` declarations, lambda parameter types, and the return types of functions with expression bodies.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.kt` | Kotlin source file |
| `.kts` | Kotlin script file (Gradle build scripts, standalone scripts) |

---

## Installation

### macOS — Homebrew (recommended)

JetBrains maintains an official Homebrew tap for the Kotlin Language Server:

```bash
brew install JetBrains/utils/kotlin-lsp
```

This installs the `kotlin-lsp` binary and all required runtime dependencies.

Verify the installation:

```bash
kotlin-lsp --version
```

To update to the latest version:

```bash
brew upgrade JetBrains/utils/kotlin-lsp
```

### Linux — Manual installation

JetBrains distributes pre-built binaries for Linux via GitHub Releases:

**Step 1 — Download the latest release**

Go to the [kotlin-lsp releases page](https://github.com/Kotlin/kotlin-lsp/releases) and download the latest Linux archive.

Using the command line (replace the version number with the latest):

```bash
KLSP_VERSION="0.1.0"
curl -Lo kotlin-lsp.tar.gz \
  "https://github.com/Kotlin/kotlin-lsp/releases/download/v${KLSP_VERSION}/kotlin-lsp-linux-x64-${KLSP_VERSION}.tar.gz"
```

**Step 2 — Extract and install**

```bash
mkdir -p ~/.local/share/kotlin-lsp
tar -xzf kotlin-lsp.tar.gz -C ~/.local/share/kotlin-lsp
```

**Step 3 — Add to PATH**

```bash
# Add to ~/.zshrc or ~/.bash_profile
export PATH="$HOME/.local/share/kotlin-lsp/bin:$PATH"
source ~/.zshrc
```

**Verify**

```bash
kotlin-lsp --version
```

### Windows — Manual installation

**Step 1 — Download the Windows release**

Go to the [kotlin-lsp releases page](https://github.com/Kotlin/kotlin-lsp/releases) and download the Windows ZIP archive.

**Step 2 — Extract**

Extract the archive to a directory such as `C:\tools\kotlin-lsp`.

**Step 3 — Add to PATH**

Add `C:\tools\kotlin-lsp\bin` to your system PATH via System Settings > Environment Variables > System variables > Path.

**Verify**

```bash
kotlin-lsp --version
```

### Verifying any installation

```bash
kotlin-lsp --version
```

Expected output format:

```
Kotlin Language Server 0.1.0
Kotlin Compiler: 2.1.0
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add kotlin-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up your Kotlin project

The Kotlin Language Server works with Gradle-based Kotlin projects. Ensure your project has a valid `build.gradle.kts` or `build.gradle` file.

**New Kotlin JVM project with Gradle**

```bash
mkdir my-kotlin-app && cd my-kotlin-app
gradle init \
  --type kotlin-application \
  --dsl kotlin \
  --project-name my-kotlin-app

# Resolve dependencies and compile to generate IDE metadata
./gradlew build
```

**New Ktor API project**

```bash
# Using the Ktor project generator
curl -Lo ktor-project.zip \
  "https://start.ktor.io/p/base-project.zip?features=ktor-server-core,ktor-server-netty,ktor-server-content-negotiation,ktor-serialization-kotlinx-json"
unzip ktor-project.zip
cd ktor-project
./gradlew build
```

**New Android project**

Use Android Studio to create a new project, or use the Android command-line tools:

```bash
sdkmanager --install "cmdline-tools;latest"
avdmanager create avd -n my-avd -k "system-images;android-34;google_apis;x86_64"
```

Building before opening Claude Code ensures that Gradle has downloaded all dependencies and generated the `.gradle` metadata directory that the language server uses to understand the build.

### Open Claude Code at the project root

Open Claude Code at the directory containing your `build.gradle.kts` (or `settings.gradle.kts` for multi-module projects):

```bash
cd ~/projects/my-kotlin-app
claude
```

For multi-module Gradle projects, open at the root project directory containing `settings.gradle.kts`:

```bash
cd ~/projects/my-multimodule-project
claude
```

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What diagnostics does kotlin-lsp report for src/main/kotlin/com/example/Api.kt?
```

```
Find all callers of the fetchUser suspend function across this project
```

```
What extension functions are available on the String type in this project's scope?
```

```
Show me all data classes that have a nullable field in the domain model package
```

---

## Use Case Examples

### Example 1 — Reviewing nullability safety in an Android app

A developer is auditing an Android Kotlin codebase for nullability correctness before enabling strict Kotlin null checks. Several network response types are modeled with nullable fields, and the developer wants to identify every location where a nullable value is accessed without an explicit null check or safe call operator.

```
Use kotlin-lsp diagnostics to find all locations in the networking layer
(src/main/kotlin/com/example/network/) where nullable types are accessed
without a null check, safe call (?.), or the not-null assertion (!!) operator.
```

The Kotlin compiler's nullability flow analysis — surfaced through the language server — identifies every unsafe access. Claude then categorizes the findings: safe calls that can be added, places where the null case should throw a specific exception, and places where the type annotation should be changed from nullable to non-nullable because the value can never actually be null at that call site.

---

### Example 2 — Converting Java code to idiomatic Kotlin

A team is migrating a Java Spring Boot application to Kotlin. The initial conversion was done mechanically (via IntelliJ's Java-to-Kotlin converter) and produces valid but non-idiomatic Kotlin that does not leverage data classes, extension functions, scope functions (`let`, `apply`, `run`), or the Kotlin standard library.

```
Review the converted Kotlin in src/main/kotlin/com/example/service/OrderService.kt.
The original was Java and the code still looks Java-like. Use the language server
to understand the types involved and rewrite it to be idiomatic Kotlin — using
data classes where appropriate, replacing null checks with safe calls, and using
standard library functions instead of explicit loops.
```

With the language server active, Claude understands the exact types of every variable and return value — including Spring-injected beans, `Optional<T>` return types that should become nullable Kotlin types, and collection types that gain Kotlin extension functions. This makes the refactoring both correct (types are preserved) and complete (all idiomatic opportunities are applied consistently).

---

### Example 3 — Debugging a coroutine scope leak in a Ktor service

A developer's Ktor service is seeing memory growth under load. Coroutines launched in request handlers are not being cancelled when requests complete because the wrong `CoroutineScope` is being used — a `GlobalScope` launch instead of the route handler's implicit scope.

```
The Ktor service in src/main/kotlin/com/example/routes/OrderRoutes.kt is leaking
coroutines. Use the language server to find all usages of GlobalScope.launch and
GlobalScope.async in the routes package and help me replace them with the correct
scoped approach.
```

kotlin-lsp's find-references capability locates every `GlobalScope` usage. Claude explains why each is problematic — unstructured concurrency means the coroutine outlives the request scope and is not subject to cancellation — and proposes the correct replacement using `CoroutineScope` derived from the application's lifecycle, or the `call.coroutineContext` available in Ktor route handlers. After the fixes are applied, Claude verifies no remaining `GlobalScope` usages exist in the package.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| Kotlin Language Server | 0.1.0 | Install via `brew install JetBrains/utils/kotlin-lsp` |
| Kotlin | 1.9.0 | 2.0+ recommended for K2 compiler support |
| Gradle | 7.0 | Required for project import and dependency resolution |
| JDK | 11 | JDK 17 or 21 LTS recommended |
| Claude Code | 1.0.0 | Plugin registry support required |

**JDK requirement**

The Kotlin Language Server requires a JDK (not just a JRE) to compile and analyze Kotlin code. Set `JAVA_HOME` to a JDK 11 or later installation:

```bash
# macOS with Homebrew
export JAVA_HOME="$(/usr/libexec/java_home -v 21)"

# Linux
export JAVA_HOME="/usr/lib/jvm/java-21-openjdk-amd64"
```

**Gradle build file requirement**

kotlin-lsp requires a Gradle build file (`build.gradle.kts` or `build.gradle`) to understand the project's source sets, dependencies, and Kotlin compiler options. Projects using Maven are not currently supported — use `jdtls-lsp` for Kotlin Maven projects.

**Kotlin Multiplatform (KMP) support**

Kotlin Multiplatform projects are supported. Open Claude Code at the root project directory (the one containing `settings.gradle.kts`). The language server will analyze each source set (`commonMain`, `jvmMain`, `androidMain`, etc.) independently and report diagnostics appropriate to each target.

**Android projects**

Android projects require the Android SDK to be installed and `ANDROID_HOME` (or `ANDROID_SDK_ROOT`) to be set. The language server uses the Android SDK to resolve Android framework types.

```bash
# Set in your shell profile
export ANDROID_HOME="$HOME/Library/Android/sdk"          # macOS
export ANDROID_HOME="$HOME/Android/Sdk"                  # Linux
export ANDROID_HOME="$env:LOCALAPPDATA\Android\Sdk"      # Windows PowerShell
```

**Operating system support**

| Platform | Support |
|----------|---------|
| macOS (Intel and Apple Silicon) | Full support via Homebrew |
| Linux (x86-64) | Full support via manual install |
| Windows 10/11 | Full support via manual install |

---

## Troubleshooting

**kotlin-lsp not found after Homebrew installation**

Ensure the JetBrains Homebrew tap is correctly linked:

```bash
brew tap JetBrains/utils
brew install JetBrains/utils/kotlin-lsp
```

If the command is still not found, check that `/opt/homebrew/bin` (Apple Silicon) or `/usr/local/bin` (Intel) is in your PATH.

**Slow startup on large Kotlin projects**

The language server builds a semantic index of the project on first launch. For large projects with many source files and dependencies, this can take several minutes. Ensure `./gradlew build` has been run before starting Claude Code so that all dependencies are already downloaded to the Gradle cache.

**Unresolved references for Gradle-generated code**

Gradle annotation processors (e.g., Hilt, Room, Dagger) generate source files in `build/generated/`. Run `./gradlew kaptGenerateStubsDebugKotlin` (for `kapt`) or `./gradlew kspDebugKotlin` (for KSP) before opening Claude Code to ensure generated types are present and resolvable.

**Kotlin script (.kts) files show unexpected errors**

Kotlin script files have a different compilation context than regular source files. Build scripts (`build.gradle.kts`) have access to the Gradle API types, which must be available in the language server's classpath. Ensure you have run `./gradlew tasks` at least once to populate the Gradle daemon cache before opening build scripts in Claude Code.

---

## More Information

- [Kotlin Language Server GitHub](https://github.com/Kotlin/kotlin-lsp)
- [Kotlin official documentation](https://kotlinlang.org/docs/home.html)
- [Kotlin coroutines guide](https://kotlinlang.org/docs/coroutines-guide.html)
- [Kotlin Multiplatform overview](https://kotlinlang.org/docs/multiplatform.html)
- [Ktor framework documentation](https://ktor.io/docs/)
- [JetBrains Homebrew tap](https://github.com/JetBrains/homebrew-utils)
