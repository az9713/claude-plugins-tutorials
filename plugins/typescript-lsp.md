# typescript-lsp

**Name**: typescript-lsp
**Author**: Anthropic
**Type**: Official Plugin
**Category**: Language Server Protocol / Code Intelligence

---

## Overview

`typescript-lsp` integrates [typescript-language-server](https://github.com/typescript-language-server/typescript-language-server) into Claude Code, providing accurate, TypeScript-compiler-backed code intelligence for TypeScript and JavaScript projects. The language server wraps the TypeScript compiler's language services API, which means every diagnostic, type inference result, and refactoring it produces is grounded in the same analysis that `tsc` performs.

Because `typescript-language-server` delegates analysis to the TypeScript compiler, it supports the full breadth of TypeScript's type system: conditional types, mapped types, template literal types, type guards and narrowing, discriminated unions, overloads, module augmentation, and declaration merging. It also handles JavaScript projects fully — including those with `// @ts-check` annotations and projects that mix TypeScript and JavaScript source files.

This plugin is suited for developers working in:

- TypeScript web applications using React, Vue, Angular, Svelte, or SolidJS
- Node.js backends and APIs built with Express, Fastify, NestJS, or tRPC
- Full-stack TypeScript monorepos managed with Turborepo or Nx
- TypeScript libraries published to npm
- JavaScript projects with or without JSDoc type annotations
- Projects using ES modules (`.mts`, `.mjs`) or CommonJS (`.cts`, `.cjs`)

---

## What It Does

`typescript-lsp` makes the following capabilities available to Claude Code when working inside TypeScript and JavaScript files:

**Diagnostics** — Reports type errors, undefined variables, incorrect argument counts, missing required properties in object literals, unreachable code, and unused local declarations — exactly as `tsc --noEmit` would report them.

**Go to definition** — Navigates to the definition of any identifier: functions, classes, interfaces, type aliases, enum members, imported names, and JSX components — including definitions in `node_modules` packages via their bundled declaration files (`.d.ts`).

**Find references** — Locates all usages of a symbol across TypeScript and JavaScript files in the workspace, including usages through re-exports, namespace imports (`import * as`), and JSX attribute usage.

**Hover documentation** — Displays the full inferred or declared type for any expression, function signature with all overloads, TSDoc/JSDoc comment, and parameter documentation. For complex types (mapped types, conditional types), shows the resolved form for the current usage context.

**Code completion** — Provides type-aware completion for object property access, method calls, destructuring patterns, import paths, JSX element names and props, template literal expressions, and type annotation positions.

**Rename** — Renames a symbol and all its references across the workspace, with awareness of TypeScript's declaration merging, module re-export chains, and JSX component usage in `.tsx`/`.jsx` files.

**Formatting** — Delegates to the configured formatter — typically Prettier or the built-in TypeScript formatter — depending on workspace settings.

**Code actions** — Adds missing imports, removes unused imports, converts CommonJS `require` to ES module `import`, converts JavaScript files to TypeScript, implements interface members, extracts types and functions, adds missing `async`/`await`, and applies all TypeScript quick-fixes.

**Inlay hints** — Displays inferred parameter names at call sites, inferred types for `let`/`const` bindings without explicit annotations, and inferred return types for functions.

---

## Supported File Types

| Extension | Description |
|-----------|-------------|
| `.ts` | TypeScript source file |
| `.tsx` | TypeScript source file with JSX |
| `.js` | JavaScript source file |
| `.jsx` | JavaScript source file with JSX |
| `.mts` | TypeScript ES module source file |
| `.cts` | TypeScript CommonJS source file |
| `.mjs` | JavaScript ES module source file |
| `.cjs` | JavaScript CommonJS source file |

---

## Installation

`typescript-language-server` is a Node.js package and requires both Node.js and the `typescript` package to function.

### Prerequisites — Node.js

Ensure Node.js 16 or later is installed.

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

Verify:

```bash
node --version
npm --version
```

### Install typescript-language-server — npm (recommended)

Both the language server and the TypeScript compiler must be installed globally:

```bash
npm install -g typescript-language-server typescript
```

Verify the installation:

```bash
typescript-language-server --version
tsc --version
```

### Install typescript-language-server — yarn

```bash
yarn global add typescript-language-server typescript
```

If using Yarn, ensure the global bin directory is in your PATH:

```bash
# Add to ~/.zshrc or ~/.bash_profile
export PATH="$(yarn global bin):$PATH"
source ~/.zshrc
```

Verify:

```bash
typescript-language-server --version
tsc --version
```

### Using a project-local TypeScript version

`typescript-language-server` can use the TypeScript version installed in a project's `node_modules` rather than the globally installed one. This is important for projects that pin a specific TypeScript version. When Claude Code opens a project with a local `typescript` in `node_modules`, the language server automatically prefers it.

To install TypeScript as a project dependency:

```bash
npm install --save-dev typescript
```

### Keeping the language server up to date

```bash
# npm
npm update -g typescript-language-server typescript

# yarn
yarn global upgrade typescript-language-server typescript
```

---

## How to Use with Claude Code

### Install the plugin

```bash
claude plugin add typescript-lsp
```

Verify the plugin is active:

```bash
claude plugin list
```

### Set up your TypeScript project

Ensure your project has a `tsconfig.json` at the root. The TypeScript language server uses `tsconfig.json` to understand the project's file inclusions, compiler options, and path aliases.

**Initialize a new TypeScript project**

```bash
mkdir my-ts-app && cd my-ts-app
npm init -y
npm install --save-dev typescript
npx tsc --init
```

**Install dependencies**

```bash
npm install
```

**Install type declarations for untyped packages**

Many npm packages ship without TypeScript types. Install the corresponding `@types/` package from the [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) project:

```bash
npm install --save-dev @types/node @types/react @types/lodash
```

Run a build or type check before opening Claude Code to ensure all types are resolved:

```bash
npx tsc --noEmit
```

### Configure `tsconfig.json` (recommended)

A well-configured `tsconfig.json` ensures the language server analyzes the same files and applies the same rules as `tsc`:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "esModuleInterop": true,
    "skipLibCheck": false
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Open Claude Code at the project root

```bash
cd ~/projects/my-ts-app
claude
```

For monorepos with multiple packages, open at the workspace root. If each package has its own `tsconfig.json`, the language server resolves the correct config per file automatically.

### Interact with code intelligence

Once inside a Claude Code session with the plugin active:

```
What type errors does the TypeScript compiler report in src/api/handlers.ts?
```

```
Find all usages of the UserRepository class across the project
```

```
What is the exact inferred type of the response variable at line 72 of src/services/payment.ts?
```

```
Show all functions that accept a parameter typed as any in src/
```

---

## Use Case Examples

### Example 1 — Enabling strict mode in an existing JavaScript project migrated to TypeScript

A project was migrated from JavaScript to TypeScript using a permissive `tsconfig.json` with `"strict": false`. Now the team wants to enable strict mode incrementally — starting with `strictNullChecks` — without fixing hundreds of errors at once. They need a clear inventory of all type errors that strict mode would surface.

```
Enable strictNullChecks in tsconfig.json and use typescript-lsp to report
all resulting type errors in src/. Group them by error code and sort by
frequency so we can prioritize the most common patterns first.
```

The TypeScript language server reports diagnostics in real time as the `tsconfig.json` change takes effect. Claude aggregates the errors by TypeScript error code (e.g., `TS2322` for type assignment errors, `TS2531` for object possibly null), explains what each code means, and identifies the top patterns — often `Object is possibly 'undefined'` errors in code that assumes API responses are always present — to attack first.

---

### Example 2 — Typing a complex Redux selector correctly

A Redux application has a selector that chains multiple `reselect` selectors and whose return type is currently inferred as `any` because an intermediate selector uses a poorly-typed library function. The developer wants to add explicit types to the selector chain and ensure the return type is correct end-to-end.

```
The selectUserOrderSummary selector in src/store/selectors/orders.ts is
returning any. Use typescript-lsp hover to show me what each intermediate
selector currently returns, then help me add explicit types to fix the
inference so the final selector has a correctly typed return value.
```

With the language server active, Claude can hover over each `createSelector` call to see what TypeScript has inferred for that stage of the chain, identify exactly where the `any` type is introduced (typically at the boundary with the poorly-typed library function), and add an explicit type annotation at that single point to restore correct inference for the entire downstream chain — without over-annotating the rest of the file.

---

### Example 3 — Refactoring a REST API client to use discriminated unions for response types

A REST API client currently types all responses as `{ data: any; error: any }`, losing all type information. The developer wants to refactor it to use discriminated unions — `{ success: true; data: T }` or `{ success: false; error: ApiError }` — so that TypeScript can narrow the type after an error check.

```
Refactor the ApiClient class in src/lib/api-client.ts to use discriminated
union response types. Use typescript-lsp to find all call sites across the
project and update them to use the narrowed types correctly — checking
result.success before accessing result.data.
```

The language server's find-references capability returns every call site. Claude examines each one, determines whether the calling code already checks for errors (and needs only its type annotations updated) or skips error handling entirely (and needs the check added), and applies the appropriate transformation. After the refactor, Claude uses the language server to verify that no remaining `result.data` accesses exist without a prior `result.success` check.

---

## Requirements

| Requirement | Minimum version | Notes |
|-------------|----------------|-------|
| typescript-language-server | 4.0.0 | Install via `npm install -g typescript-language-server typescript` |
| TypeScript | 4.7.0 | 5.0+ recommended; used for type checking |
| Node.js | 16.0 | Required to run the language server |
| Claude Code | 1.0.0 | Plugin registry support required |

**tsconfig.json requirement**

The language server resolves the `tsconfig.json` for each file by walking up the directory tree from the file's location. If no `tsconfig.json` is found, the language server uses default compiler settings, which may differ from your project's intended configuration. Always keep a `tsconfig.json` at the project root.

**JavaScript support**

JavaScript files are supported without any TypeScript compilation. For best results in JavaScript projects, add `"checkJs": true` and `"allowJs": true` to `tsconfig.json`, or use `// @ts-check` at the top of individual files to opt into type checking on a file-by-file basis.

**Monorepo and path alias support**

For monorepos that use TypeScript project references or path aliases (`paths` in `tsconfig.json`), ensure the root `tsconfig.json` references all sub-packages and that the build has been run at least once to generate declaration files (`.d.ts`) for referenced projects.

**Operating system support**

| Platform | Support |
|----------|---------|
| macOS (Intel and Apple Silicon) | Full support |
| Linux (x86-64 and ARM64) | Full support |
| Windows 10/11 | Full support |

---

## More Information

- [typescript-language-server GitHub repository](https://github.com/typescript-language-server/typescript-language-server)
- [TypeScript official documentation](https://www.typescriptlang.org/docs/)
- [TypeScript tsconfig reference](https://www.typescriptlang.org/tsconfig)
- [DefinitelyTyped — community type declarations](https://github.com/DefinitelyTyped/DefinitelyTyped)
- [TypeScript error codes reference](https://www.typescriptlang.org/docs/handbook/2/understanding-errors.html)
- [TSDoc comment standard](https://tsdoc.org/)
