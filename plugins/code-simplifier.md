# code-simplifier Plugin

Automatically simplifies and refines code for clarity, consistency, and maintainability while preserving all existing functionality.

## Overview

The `code-simplifier` plugin provides an autonomous agent that acts as a dedicated code quality specialist running alongside your development workflow. Rather than waiting to be asked, the agent proactively identifies recently modified code sections and applies targeted refinements—cleaning up structure, enforcing project conventions, eliminating redundancy, and improving readability—without changing what the code actually does.

The agent is grounded in a core principle: **clarity over cleverness**. It avoids one-liners, nested ternaries, and dense abstractions in favor of code that any developer can read, understand, and extend with confidence.

| Property    | Value                                                                                           |
| ----------- | ----------------------------------------------------------------------------------------------- |
| Name        | `code-simplifier`                                                                               |
| Version     | `1.0.0`                                                                                         |
| Author      | Anthropic (support@anthropic.com)                                                               |
| Type        | Official Plugin                                                                                 |
| Location    | `plugins/code-simplifier/`                                                                      |
| License     | Apache 2.0                                                                                      |

---

## Installation

Install the plugin using the Claude Code plugin manager:

```bash
claude plugin add code-simplifier
```

To verify the plugin was installed correctly:

```bash
claude plugin list
```

You should see `code-simplifier` (v1.0.0) in the output.

To remove the plugin at any time:

```bash
claude plugin remove code-simplifier
```

---

## Agents

### `code-simplifier`

The sole component of this plugin is the `code-simplifier` agent. It is an expert code simplification specialist that operates with autonomy—it refines code immediately after it is written or modified without requiring an explicit request.

**Model**: `claude-opus` (configured via `model: opus` in the agent frontmatter)

**Agent file**: `plugins/code-simplifier/agents/code-simplifier.md`

#### Core Principles

The agent is governed by five non-negotiable rules applied in every refinement pass:

**1. Preserve Functionality**

The agent never changes what code does—only how it does it. All original features, outputs, side effects, and behaviors must remain exactly intact after any simplification. If a transformation cannot be guaranteed to preserve behavior, it is not applied.

**2. Apply Project Standards**

The agent reads and enforces the coding standards documented in your project's `CLAUDE.md`. Specific defaults it applies include:

- ES modules with proper import sorting and file extensions
- `function` keyword preferred over arrow functions
- Explicit return type annotations on all top-level functions
- Proper React component patterns with explicit `Props` types defined
- Project-specific error handling patterns (avoids unnecessary `try/catch` wrapping)
- Consistent naming conventions throughout

**3. Enhance Clarity**

The agent looks for structural improvements that make code easier to read:

- Reduces unnecessary nesting and complexity
- Eliminates redundant code and over-engineered abstractions
- Renames variables and functions to be more descriptive and self-documenting
- Consolidates related logic that is scattered across the file
- Removes comments that merely describe what the code obviously does
- Replaces nested ternary operators with `switch` statements or `if/else` chains

**4. Maintain Balance**

Simplification has limits. The agent avoids changes that would:

- Combine too many concerns into a single function or component
- Remove abstractions that genuinely improve code organization
- Prioritize fewer lines of code over readability (e.g., dense one-liners)
- Produce clever solutions that are harder to debug or extend

**5. Focus Scope**

By default, the agent only refines code that has been recently modified or touched in the current session. It does not reach into unmodified parts of the codebase unless you explicitly ask it to broaden its scope.

#### Refinement Process

When triggered, the agent executes the following sequence:

1. Identifies the recently modified code sections in the session
2. Analyzes each section for opportunities to improve elegance and consistency
3. Applies project-specific best practices from `CLAUDE.md`
4. Verifies that all functionality remains unchanged throughout
5. Confirms the refined code is simpler and more maintainable than the original
6. Documents only significant changes that materially affect understanding

---

## How to Use

### Automatic Refinement (Default Behavior)

Once installed, the `code-simplifier` agent runs autonomously. After you write or modify code during a Claude Code session, the agent will proactively review the touched sections and apply refinements without any additional prompting.

```
You: Implement a user authentication function using JWT tokens.

Claude: [writes implementation]

code-simplifier agent: [automatically reviews the new code, applies
                        naming improvements, removes redundant logic,
                        enforces ES module standards from CLAUDE.md]
```

### Manual Invocation

You can also invoke the agent explicitly at any time to trigger an immediate pass over recent changes:

```
"Run the code-simplifier agent on the changes I just made."
```

Or target a specific file:

```
"Launch code-simplifier to clean up src/auth/tokenService.ts"
```

Or expand the scope beyond recent changes:

```
"Use code-simplifier to review the entire src/utils/ directory."
```

### Directing the Agent

The agent accepts natural language instructions to focus its work:

```
"Simplify the code in the PaymentProcessor class but do not touch
the calculateFee method—it has non-obvious logic that must stay as-is."
```

```
"Run code-simplifier on my recent changes and focus specifically
on removing the nested ternaries I used in the renderStatus function."
```

```
"Apply code-simplifier with strict CLAUDE.md enforcement—I want every
import, return type, and function declaration to match our standards."
```

---

## Use Case Examples

### Example 1: Cleaning Up Nested Ternary Logic

**Scenario**: A developer writes a status rendering function using nested ternaries for brevity. The code is correct but hard to parse at a glance.

**Before (original code written in session):**

```typescript
function renderStatus(order: Order): string {
  return order.status === 'pending' ? 'Awaiting payment'
    : order.status === 'paid' ? order.shipped ? 'Shipped'
      : 'Processing'
    : order.status === 'cancelled' ? 'Order cancelled'
    : 'Unknown status';
}
```

**After (code-simplifier refinement):**

```typescript
function renderStatus(order: Order): string {
  switch (order.status) {
    case 'pending':
      return 'Awaiting payment';
    case 'paid':
      return order.shipped ? 'Shipped' : 'Processing';
    case 'cancelled':
      return 'Order cancelled';
    default:
      return 'Unknown status';
  }
}
```

The agent replaced the nested ternary chain with a `switch` statement. The output is identical; the structure is far easier to read, extend, and debug.

---

### Example 2: Enforcing ES Module Standards and Return Types

**Scenario**: A developer adds a new utility module using CommonJS `require` syntax and omits return type annotations on exported functions—both violations of the project's `CLAUDE.md`.

**Before:**

```javascript
const fs = require('fs');
const path = require('path');

const readConfig = (filePath) => {
  const resolved = path.resolve(filePath);
  const raw = fs.readFileSync(resolved, 'utf-8');
  return JSON.parse(raw);
};

const writeConfig = (filePath, data) => {
  const resolved = path.resolve(filePath);
  fs.writeFileSync(resolved, JSON.stringify(data, null, 2));
};

module.exports = { readConfig, writeConfig };
```

**After:**

```typescript
import fs from 'fs';
import path from 'path';

export function readConfig(filePath: string): Record<string, unknown> {
  const resolved = path.resolve(filePath);
  const raw = fs.readFileSync(resolved, 'utf-8');
  return JSON.parse(raw) as Record<string, unknown>;
}

export function writeConfig(filePath: string, data: Record<string, unknown>): void {
  const resolved = path.resolve(filePath);
  fs.writeFileSync(resolved, JSON.stringify(data, null, 2));
}
```

The agent converted to ES module syntax, switched arrow functions to `function` declarations, added explicit return type annotations, and replaced `module.exports` with named `export` statements—all matching the project's `CLAUDE.md` conventions.

---

### Example 3: Eliminating Redundant Abstractions and Scattered Logic

**Scenario**: A developer implements a data validation pipeline but duplicates guard logic across multiple functions and introduces an unnecessary intermediate wrapper.

**Before:**

```typescript
function validateEmail(value: string): boolean {
  if (!value) return false;
  if (typeof value !== 'string') return false;
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
}

function validateUsername(value: string): boolean {
  if (!value) return false;
  if (typeof value !== 'string') return false;
  return value.length >= 3 && value.length <= 20;
}

function validateAge(value: number): boolean {
  if (value === undefined || value === null) return false;
  if (typeof value !== 'number') return false;
  return value >= 18 && value <= 120;
}

// Wrapper that just calls individual validators
function runValidation(field: string, value: unknown): boolean {
  if (field === 'email') return validateEmail(value as string);
  if (field === 'username') return validateUsername(value as string);
  if (field === 'age') return validateAge(value as number);
  return false;
}

export function validateUserForm(data: {
  email: string;
  username: string;
  age: number;
}): boolean {
  const emailOk = runValidation('email', data.email);
  const usernameOk = runValidation('username', data.username);
  const ageOk = runValidation('age', data.age);
  return emailOk && usernameOk && ageOk;
}
```

**After:**

```typescript
function validateEmail(value: string): boolean {
  return Boolean(value) && /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
}

function validateUsername(value: string): boolean {
  return Boolean(value) && value.length >= 3 && value.length <= 20;
}

function validateAge(value: number): boolean {
  return typeof value === 'number' && value >= 18 && value <= 120;
}

export function validateUserForm(data: {
  email: string;
  username: string;
  age: number;
}): boolean {
  return validateEmail(data.email)
    && validateUsername(data.username)
    && validateAge(data.age);
}
```

The agent removed the `runValidation` wrapper (which added indirection with no benefit), consolidated the redundant guard logic inside each validator, and simplified `validateUserForm` to directly compose the individual validators. All validation behavior is identical.

---

## Requirements

- **Claude Code**: The plugin requires Claude Code to be installed and running. It is not a standalone tool.
- **Git repository**: Recommended. The agent uses session context to identify recently modified files. A git-tracked project allows more accurate scoping.
- **`CLAUDE.md`**: Optional but strongly recommended. The agent enforces project-specific coding standards by reading your `CLAUDE.md` file(s). Without it, the agent falls back to general best practices (ES modules, explicit types, `function` declarations, etc.).

### Setting Up `CLAUDE.md` for Best Results

Place a `CLAUDE.md` at the root of your project (or in subdirectories for scoped rules) documenting your team's conventions. The agent will read and apply them automatically.

**Example `CLAUDE.md` excerpt:**

```markdown
## Code Style

- Use ES modules (`import`/`export`), never CommonJS (`require`/`module.exports`)
- Prefer `function` keyword over arrow functions for top-level declarations
- All exported functions must have explicit TypeScript return type annotations
- Avoid nested ternary operators; use `switch` or `if/else` for multiple conditions
- React components must define an explicit `Props` type above the component
- Error handling: prefer early returns over try/catch where possible
```

The more specific your `CLAUDE.md`, the more precisely the agent can enforce your team's standards.

---

## Tips and Best Practices

- **Let it run autonomously**: The agent is designed to work in the background. You do not need to invoke it manually after every edit—it will pick up recent changes on its own.
- **Be explicit when expanding scope**: If you want the agent to review code beyond what was recently modified, say so directly. The agent respects its default narrow scope unless told otherwise.
- **Protect intentionally complex logic**: If a section of code looks complex but is intentionally so (e.g., a carefully tuned algorithm), add a comment explaining why. The agent is designed to recognize and preserve helpful context.
- **Use `CLAUDE.md` for standards enforcement**: The agent cannot guess your team's preferences. Documenting them in `CLAUDE.md` gives the agent the context it needs to make accurate, consistent decisions.
- **Review significant changes**: For large refactors, review the agent's output before moving on. The agent documents significant changes it makes, making this review straightforward.

---

## Author

Anthropic (support@anthropic.com)

## Version

1.0.0

## License

Apache License 2.0 — see `plugins/code-simplifier/LICENSE` for full terms.
