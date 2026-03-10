# jdtls-lsp

**Name**: jdtls-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`jdtls-lsp` integrates the [Eclipse JDT Language Server](https://github.com/eclipse-jdtls/eclipse.jdt.ls) (JDT.LS) into Claude Code, providing production-grade code intelligence for Java projects. JDT.LS is the same language server that powers Java support in Visual Studio Code (via the Red Hat Java extension) and is maintained by the Eclipse Foundation.

JDT.LS uses the Eclipse Java Development Tools — a mature, battle-tested Java compiler and analysis framework — to provide diagnostics, navigation, and refactoring capabilities that reflect the actual Java compiler's understanding of your code, including full support for the Java module system, annotation processing, and incremental compilation.

This plugin is suited for developers working in:

- Spring Boot applications and REST APIs
- Standard Java command-line applications and libraries
- Multi-module Maven and Gradle projects
- Android development (with appropriate configuration)
- Projects using Java 17+ features such as records, sealed classes, and pattern matching

---

## What It Does

`jdtls-lsp` makes the following capabilities available to Claude Code when working inside Java files:

**Diagnostics** — Reports compiler errors, type mismatches, unchecked cast warnings, unused variables, and annotation processor errors in real time, using the full Eclipse Java compiler (ECJ) under the hood.

**Go to definition** — Navigates to the definition of any symbol: classes, interfaces, enums, annotation types, methods, fields, and constructors, including types in JARs in the local Maven or Gradle cache.

**Find references** — Locates all usages of a symbol across the entire project and its sub-modules, respecting Java visibility rules (public, protected, package-private, private).

**Hover documentation** — Displays Javadoc comments, method signatures, and type information for any symbol, including standard library types from the JDK.

**Code completion** — Provides member access completion (`object.`, `ClassName.`), constructor completion, generic type parameter completion, and annotation attribute completion.

**Rename** — Renames a symbol and all its references across files and packages, including within string-based references in Spring annotations and XML configuration files when detected.

**Formatting** — Formats Java files using the Eclipse Java formatter, respecting your project's formatter settings if exported to an Eclipse formatter XML file.

**Code actions** — Generates constructors, getters/setters, `equals`/`hashCode`/`toString` overrides, implements abstract methods, organizes imports, adds missing annotations, and extracts methods and variables.

**Refactoring** — Supports move type, extract interface, inline method, introduce parameter, and other classic Java refactorings.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.java` | Java source file |

---

## Installation

### macOS — Homebrew (recommended)

```bash
brew install jdtls
```

Homebrew installs jdtls and creates a `jdtls` wrapper script in the Homebrew bin directory, which is already on your PATH after a standard Homebrew setup.

Verify:

```bash
jdtls --version
```

### Linux — Package managers

**Arch Linux (AUR)**

```bash
# Using yay
yay -S jdtls

# Using paru
paru -S jdtls
```

**Ubuntu, Debian, Fedora, and other distributions**

No native package is available on most Linux distributions. Use the manual installation below.

### Linux / Windows — Manual installation

**Step 1 — Download the latest release**

Go to the [Eclipse JDT.LS milestones page](https://download.eclipse.org/jdtls/milestones/) or the [snapshots page](https://download.eclipse.org/jdtls/snapshots/) and download the latest `.tar.gz` archive.

Using the command line:

```bash
# Find the latest version at https://download.eclipse.org/jdtls/milestones/
JDTLS_VERSION="1.37.0"
curl -Lo jdtls.tar.gz \
  "https://download.eclipse.org/jdtls/milestones/${JDTLS_VERSION}/jdt-language-server-${JDTLS_VERSION}-*.tar.gz"
```

**Step 2 — Extract to a directory**

```bash
mkdir -p ~/.local/share/jdtls
tar -xzf jdtls.tar.gz -C ~/.local/share/jdtls
```

**Step 3 — Create a wrapper script**

Create a script named `jdtls` in a directory that is on your PATH (e.g., `~/.local/bin/`):

```bash
mkdir -p ~/.local/bin
cat > ~/.local/bin/jdtls << 'EOF'
#!/usr/bin/env bash
# jdtls wrapper script
# Adjust JDTLS_HOME to match your extraction path
JDTLS_HOME="$HOME/.local/share/jdtls"

# Use a per-project data directory to avoid workspace conflicts
DATA_DIR="$HOME/.local/share/jdtls-data/$(basename "$PWD")"
mkdir -p "$DATA_DIR"

exec java \
  -Declipse.application=org.eclipse.jdt.ls.core.id1 \
  -Dosgi.bundles.defaultStartLevel=4 \
  -Declipse.product=org.eclipse.jdt.ls.core.product \
  -Dlog.level=ALL \
  -Xmx1G \
  --add-modules=ALL-SYSTEM \
  --add-opens java.base/java.util=ALL-UNNAMED \
  --add-opens java.base/java.lang=ALL-UNNAMED \
  -jar "$JDTLS_HOME/plugins/org.eclipse.equinox.launcher_"*.jar \
  -configuration "$JDTLS_HOME/config_linux" \
  -data "$DATA_DIR" \
  "$@"
EOF
chmod +x ~/.local/bin/jdtls
```

On macOS, replace `config_linux` with `config_mac`. On Windows, use `config_win`.

**Step 4 — Add to PATH**

```bash
# Add to ~/.zshrc or ~/.bash_profile
export PATH="$HOME/.local/bin:$PATH"
source ~/.zshrc
```

**Verify**

```bash
which jdtls
```

### Windows — Manual installation

**Step 1 — Download and extract**

Download the `.tar.gz` from the [Eclipse JDT.LS releases](https://download.eclipse.org/jdtls/milestones/) and extract it to a directory such as `C:\tools\jdtls`.

**Step 2 — Create a wrapper batch file**

Create `jdtls.bat` in a directory on your PATH (e.g., `C:\tools\bin\`):

```batch
@echo off
set JDTLS_HOME=C:\tools\jdtls
set DATA_DIR=%USERPROFILE%\.jdtls-data\%~n0

if not exist "%DATA_DIR%" mkdir "%DATA_DIR%"

java ^
  -Declipse.application=org.eclipse.jdt.ls.core.id1 ^
  -Dosgi.bundles.defaultStartLevel=4 ^
  -Declipse.product=org.eclipse.jdt.ls.core.product ^
  -Xmx1G ^
  --add-modules=ALL-SYSTEM ^
  --add-opens java.base/java.util=ALL-UNNAMED ^
  --add-opens java.base/java.lang=ALL-UNNAMED ^
  -jar "%JDTLS_HOME%\plugins\org.eclipse.equinox.launcher_*.jar" ^
  -configuration "%JDTLS_HOME%\config_win" ^
  -data "%DATA_DIR%" ^
  %*
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add jdtls-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up your Java project

JDT.LS works with Maven and Gradle projects. Ensure your project has a valid build file before opening Claude Code.

**Maven project**

```bash
# Create a new Maven project
mvn archetype:generate \
  -DgroupId=com.example \
  -DartifactId=my-app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false

cd my-app

# Download dependencies (important for accurate type resolution)
mvn dependency:resolve
```

**Gradle project**

```bash
# Create a new Gradle project
mkdir my-app && cd my-app
gradle init --type java-application --dsl groovy

# Resolve dependencies
./gradlew dependencies
```

**Spring Boot project**

```bash
# Using Spring Initializr CLI
curl https://start.spring.io/starter.zip \
  -d dependencies=web,data-jpa \
  -d name=my-app \
  -d javaVersion=21 \
  -o my-app.zip
unzip my-app.zip -d my-app
cd my-app
./mvnw dependency:resolve
```

### Open Claude Code at the project root

Open Claude Code at the directory containing your `pom.xml` (Maven) or `build.gradle` (Gradle):

```bash
cd ~/projects/my-app
claude
```

JDT.LS discovers the build file automatically and imports the project structure, resolving all dependencies from the local Maven or Gradle cache.

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What diagnostics does jdtls report for src/main/java/com/example/OrderService.java?
```

```
Find all classes that implement the PaymentProcessor interface in this project
```

```
What methods does Spring's JpaRepository expose for my OrderRepository interface?
```

```
Generate getters, setters, and toString for the Order entity class
```

---

## Use Case Examples

### Example 1 — Implementing Spring Data repository methods

A developer is building a Spring Boot application and wants to add a custom repository query method to fetch orders by status and date range. They are not sure which Spring Data JPA method naming conventions to use.

```
In OrderRepository.java (which extends JpaRepository<Order, Long>), I need a
method that fetches all orders with a given status, created between two dates,
ordered by creation date descending. Help me write the correct method signature
so Spring Data generates the query automatically.
```

With jdtls active, Claude can inspect the `Order` entity class — reading field names, types, and `@Column` annotations — to derive the exact method name that Spring Data's query derivation mechanism will parse correctly. It also checks that the parameter types (`OrderStatus`, `LocalDateTime`) match the field types on the entity, catching type mismatches before runtime.

---

### Example 2 — Auditing checked exception handling in a legacy codebase

A team is reviewing a large Java 11 codebase that was written before the team adopted a consistent error handling strategy. Many methods declare broad `throws Exception` clauses and catch blocks that swallow exceptions with empty bodies.

```
Use the language server to find all methods in src/main/java/com/example/service/
that have empty catch blocks or catch clauses that catch Exception or Throwable
at the top level. List them with file and line numbers.
```

jdtls provides diagnostics for empty catch blocks via its built-in inspections. Claude combines these diagnostics with a structural review, producing a prioritized list of locations where exception handling needs to be improved, organized by risk (swallowed checked exceptions first, logging-only catches second, broad catch clauses third).

---

### Example 3 — Refactoring a large class using extract method

A developer has a 400-line service class where a single `processOrder` method has grown to 80 lines handling validation, inventory checking, payment processing, and notification dispatch in a single body. They want to extract each logical block into a named method.

```
The processOrder method in OrderService.java is too long. Use the language server
to help me extract the four logical sections (validation, inventory check, payment,
notification) into separate private methods with appropriate names and parameter
passing.
```

JDT.LS's extract method refactoring identifies which local variables are used within each section and determines which need to be passed as parameters versus which can be declared locally in the extracted method. Claude performs the extraction in sequence, verifying after each step that the diagnostics remain clean before proceeding to the next.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| Java JDK | 17 | JDK required (not just JRE); 21 LTS recommended |
| JDT.LS | 1.30.0 | Install via Homebrew, AUR, or manual download |
| Maven or Gradle | any current | Required for multi-module project support |
| Claude Code | 1.0.0 | Plugin registry support required |

**JDK vs. JRE**

JDT.LS requires a full JDK (Java Development Kit), not just a JRE (Java Runtime Environment). The JDK includes the compiler (`javac`) and development tools that JDT.LS needs. If you only have a JRE installed, download a JDK from:

- [Eclipse Temurin (Adoptium)](https://adoptium.net/) — Recommended, free, LTS releases
- [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) — Free for development
- [Amazon Corretto](https://aws.amazon.com/corretto/) — Free, AWS-maintained

Verify you have a JDK (not just a JRE):

```bash
java -version      # shows runtime version
javac -version     # only present with a JDK
```

**JAVA_HOME environment variable**

JDT.LS uses `JAVA_HOME` to locate the JDK. Set it in your shell profile:

```bash
# macOS with Homebrew OpenJDK
export JAVA_HOME="$(brew --prefix openjdk@21)/libexec/openjdk.jdk/Contents/Home"

# Linux (adjust path to match your JDK installation)
export JAVA_HOME="/usr/lib/jvm/java-21-openjdk-amd64"

# macOS using /usr/libexec/java_home
export JAVA_HOME="$(/usr/libexec/java_home -v 21)"
```

**Memory requirements**

JDT.LS is an Eclipse-based application and is more memory-intensive than lightweight language servers. The wrapper scripts above allocate 1 GB (`-Xmx1G`). For large multi-module projects, increase this to 2–4 GB:

```bash
# In your wrapper script
-Xmx2G
```

**Operating system support**

| Platform | Support |
|----------|---------|
| macOS (Intel and Apple Silicon) | Full support |
| Linux (x86-64 and ARM64) | Full support |
| Windows 10/11 | Full support |

---

## Troubleshooting

**JDT.LS takes a long time to start**

JDT.LS builds an index of the project on first launch and when dependencies change. For large Maven or Gradle projects with many dependencies, this can take 1–3 minutes. Subsequent starts use the cached index and are faster. Ensure you have sufficient RAM allocated (see the `-Xmx` flag in the wrapper script).

**"Unable to find a JDK" error**

Ensure `JAVA_HOME` is set and points to a JDK directory (not a JRE). The directory should contain a `bin/javac` executable.

**Diagnostics not matching actual compiler output**

Run `mvn compile` or `./gradlew compileJava` to confirm the actual compiler output. If the results differ significantly, run `mvn dependency:resolve` or `./gradlew dependencies` to refresh the dependency graph, then restart Claude Code.

---

## More Information

- [Eclipse JDT.LS GitHub](https://github.com/eclipse-jdtls/eclipse.jdt.ls)
- [Eclipse JDT.LS releases](https://download.eclipse.org/jdtls/milestones/)
- [VSCode Java extension (uses JDT.LS)](https://github.com/redhat-developer/vscode-java)
- [Eclipse Temurin JDK downloads](https://adoptium.net/)
- [Spring Initializr](https://start.spring.io/)
