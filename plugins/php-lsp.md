# php-lsp

**Name**: php-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`php-lsp` integrates [Intelephense](https://intelephense.com/) into Claude Code, providing high-performance, accurate code intelligence for PHP projects. Intelephense is one of the most widely used PHP language servers, offering deep understanding of PHP's type system, class hierarchy, and namespace resolution — including features that go well beyond what simpler symbol-indexing tools provide.

Intelephense performs full static analysis of PHP source files, resolves types through inheritance chains, understands PHP 8.x union types, intersection types, fibers, named arguments, and attributes, and maintains a fast in-memory index of the workspace that enables low-latency responses even for very large codebases.

This plugin is suited for developers working in:

- Laravel, Symfony, Slim, or Lumen web applications
- WordPress plugin and theme development
- Drupal module development
- Legacy PHP 7.x codebases being migrated to PHP 8.x
- API backends built with PHP frameworks
- Composer-managed library packages

---

## What It Does

`php-lsp` makes the following capabilities available to Claude Code when working inside PHP files:

**Diagnostics** — Reports type errors, undefined variables, undefined class members, calls to undefined functions, unreachable code, and incorrect argument counts. Also detects issues specific to PHP's dynamic type system, such as accessing a property on a potentially-null value without a null check.

**Go to definition** — Navigates to the definition of any class, interface, trait, enum, function, method, constant, or property — including symbols from Composer-managed vendor packages.

**Find references** — Locates all usages of a symbol across the project, including usages through late static binding (`static::`), trait inclusions, and dynamic method calls where the type can be statically resolved.

**Hover documentation** — Displays PHPDoc comments, type signatures (including union and intersection types), and visibility modifiers for any symbol. For built-in PHP functions, shows documentation from the PHP manual.

**Code completion** — Provides completion for class member access (`->`), static member access (`::`), namespace-qualified names, `use` import statements, function parameters with type hints, and magic method signatures.

**Rename** — Renames a symbol and all its references across the workspace, with awareness of PHP's case-insensitive class names and namespace conventions.

**Formatting** — Formats PHP files according to PSR-12 or other configured coding standards when a formatter such as `php-cs-fixer` or `phpcs` is configured in the workspace.

**Code actions** — Adds missing `use` import statements, generates constructor property promotion, implements abstract class methods and interface contracts, and applies quick-fixes for common diagnostics.

**Inlay hints** — Displays parameter names at call sites and inferred return types for methods and functions.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.php` | PHP source file |

---

## Installation

Intelephense is distributed as a Node.js package and requires Node.js to be installed on your system.

### Prerequisites — Node.js

Intelephense requires Node.js 14 or later. If Node.js is not installed:

**macOS**

```bash
brew install node
```

**Ubuntu / Debian**

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
```

**Windows**

Download and run the installer from [nodejs.org](https://nodejs.org/).

Verify Node.js is installed:

```bash
node --version
npm --version
```

### Install Intelephense — npm (recommended)

```bash
npm install -g intelephense
```

Verify the installation:

```bash
intelephense --version
```

### Install Intelephense — yarn

```bash
yarn global add intelephense
```

If using Yarn, ensure the Yarn global bin directory is in your PATH:

```bash
# Add to ~/.zshrc or ~/.bash_profile
export PATH="$(yarn global bin):$PATH"
source ~/.zshrc
```

Verify:

```bash
intelephense --version
```

### Keeping Intelephense up to date

```bash
# npm
npm update -g intelephense

# yarn
yarn global upgrade intelephense
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add php-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up your PHP project

Intelephense works best when Composer dependencies are installed, as it indexes the vendor directory to provide completions and definitions for third-party packages.

**Install Composer dependencies**

```bash
composer install
```

If you do not have Composer installed:

```bash
# macOS
brew install composer

# Linux (via official installer)
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

**Verify the project structure**

Intelephense uses `composer.json` to understand the project's PSR-4 autoload mappings, which tell it how namespaces map to directories. Ensure `composer.json` is present at the project root and `vendor/autoload.php` exists after `composer install`.

### Open Claude Code at the project root

```bash
cd ~/projects/my-php-app
claude
```

Claude will automatically activate php-lsp for files with the `.php` extension.

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What diagnostics does intelephense report for src/Http/Controllers/OrderController.php?
```

```
Find all classes that implement the PaymentGatewayInterface
```

```
What is the full type signature of the User::find() method?
```

```
Show all usages of the deprecated getUserById method across this project
```

---

## Use Case Examples

### Example 1 — Auditing PHP 8.x migration compatibility

A team is upgrading a legacy PHP 7.4 codebase to PHP 8.2. Several deprecated features — `create_function`, dynamic properties without `#[AllowDynamicProperties]`, implicit nullable parameter types — must be identified and updated before the version bump.

```
Use intelephense diagnostics to identify all PHP 8.x compatibility issues
in the src/ directory. Focus on deprecated dynamic properties, implicit
nullable types, and any calls to removed functions.
```

Intelephense's diagnostics surface deprecation warnings and incompatibilities at the symbol level. Claude categorizes the findings by type, explains what the PHP 8.x behavior change is for each, and provides the recommended replacement pattern — for example, replacing implicit nullable `function foo(string $x = null)` with explicit nullable `function foo(?string $x = null)`.

---

### Example 2 — Tracing a Laravel request through middleware and controller layers

A developer investigating a bug needs to understand how an HTTP request flows through a Laravel application — which middleware runs, how the service container resolves dependencies into the controller constructor, and what the controller action actually does.

```
Starting from the route definition for POST /api/orders in routes/api.php,
use intelephense to trace the request through every middleware and into the
OrderController@store method, including all injected dependencies
```

With Intelephense active, Claude resolves each middleware class via go-to-definition, inspects its `handle` method signature, traces the controller constructor to identify all type-hinted dependencies (and what the service container will inject for each), and then examines the `store` method body. The result is a precise, accurate trace of the full request lifecycle — not a guess based on naming conventions.

---

### Example 3 — Finding all implementations of a shared interface in a Symfony project

A Symfony application uses a `MessageHandlerInterface` to process events from a message queue. Before refactoring the interface to add a new method, the developer needs a complete list of all handler classes that currently implement it.

```
Use intelephense to find all classes that implement MessageHandlerInterface
in this Symfony project, including any in vendor packages
```

Intelephense indexes the entire workspace including the vendor directory. Claude returns the complete list of implementing classes with their file paths, identifies any that use Symfony's `#[AsMessageHandler]` attribute form (which implies interface implementation implicitly), and helps add the new method stub to each handler with a consistent default implementation.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| Intelephense | 1.10.0 | Install via `npm install -g intelephense` |
| Node.js | 14.0 | Required to run Intelephense |
| PHP | 7.4 | PHP 8.0+ recommended; Intelephense supports PHP 5.3–8.3 syntax |
| Claude Code | 1.0.0 | Plugin registry support required |

**Composer and vendor directory**

Intelephense can analyze projects without Composer, but completions and definitions for third-party packages will not be available. Running `composer install` before opening Claude Code ensures the full index is built from the start.

**Intelephense Premium**

Intelephense has a free tier and a paid premium tier. The free tier covers all core LSP features and is fully supported by this plugin. The premium tier adds additional features such as code folding, code actions for generating getters/setters, and smart select. A license key for premium features can be configured in `.vscode/settings.json` or equivalent workspace settings. Contact [intelephense.com](https://intelephense.com/) for licensing details.

**PHP version targeting**

Intelephense automatically detects the PHP version from `composer.json`'s `require.php` constraint (e.g., `"php": "^8.2"`). If no `composer.json` is present, it defaults to analyzing for PHP 8.0.

**Operating system support**

| Platform | Support |
|----------|---------|
| macOS (Intel and Apple Silicon) | Full support |
| Linux (x86-64) | Full support |
| Windows 10/11 | Full support |

---

## More Information

- [Intelephense website](https://intelephense.com/)
- [Intelephense on npm](https://www.npmjs.com/package/intelephense)
- [PHP Language Specification](https://www.php.net/manual/en/)
- [Composer documentation](https://getcomposer.org/doc/)
- [PSR-12 coding standard](https://www.php-fig.org/psr/psr-12/)
