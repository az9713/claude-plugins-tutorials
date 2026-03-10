# pr-review-toolkit Plugin

**Author**: Anthropic (`support@anthropic.com`)
**Type**: Official Plugin (`plugins/pr-review-toolkit`)
**Version**: 1.0.0

---

## Overview

`pr-review-toolkit` is a comprehensive pull request review plugin for Claude Code. Where a general-purpose review plugin runs a single review pass, this toolkit deploys **six independent specialist agents in parallel**, each owning a distinct and deep area of concern: general code quality, code simplification, comment accuracy, test coverage, error handling, and type design.

The result is a review that catches what single-perspective reviewers miss. A clean diff can hide a swallowed exception, a stale comment that now contradicts the code, or a type defined as `any` to paper over a design gap. Each specialist agent is built to find exactly those issues within its domain and nothing else, keeping every finding focused and actionable.

Key design principles:

- **Depth through specialization.** Six agents each go deep in one area rather than one agent going shallow across all of them.
- **Parallel execution.** All six agents run concurrently, keeping total review time comparable to a single-agent approach.
- **Focused, actionable output.** Each agent reports findings scoped to its specialty — no overlap, no noise from adjacent concerns.
- **Git and GitHub native.** The command uses `git` and `gh` exclusively; no build steps, test runners, or external services are required.

---

## Installation

The plugin is distributed as part of the official Claude Code plugin registry.

```bash
claude plugin add pr-review-toolkit
```

To verify the installation:

```bash
claude plugin list
```

You should see `pr-review-toolkit` in the output. No additional configuration is required beyond having `git` and the GitHub CLI (`gh`) installed and authenticated (see [Requirements](#requirements)).

To remove the plugin at any time:

```bash
claude plugin remove pr-review-toolkit
```

---

## Commands

### `/review-pr`

**File**: `plugins/pr-review-toolkit/commands/review-pr.md` (190 lines)

Orchestrates all six specialist review agents in parallel against the current pull request, then synthesizes their findings into a single structured GitHub comment.

**Syntax**

```
/review-pr
```

The command takes no arguments. It infers the active repository and PR from the current working directory and the `gh` CLI context.

**Allowed tools**

The command is restricted to a tightly scoped set of read and write operations:

| Tool | Purpose |
|---|---|
| `gh pr view` | Fetch PR metadata: title, author, state, existing comments |
| `gh pr diff` | Retrieve the full unified diff for analysis |
| `gh pr list` | Enumerate open PRs in the repository |
| `gh pr comment` | Post the synthesized review comment |
| `git log` | Read commit history for context |
| `git blame` | Attribute code lines for historical analysis |
| `git diff` | Access diff data directly when needed |

No write access beyond `gh pr comment` is granted. No build tools, test runners, or network calls to external services are made.

**What the command does**

1. Fetches the PR diff and metadata using `gh`.
2. Launches all six specialist agents simultaneously, passing each one the diff and PR context.
3. Collects structured findings from every agent.
4. Synthesizes findings across agents, deduplicates overlapping observations, and ranks by severity.
5. Posts a single formatted review comment via `gh pr comment`.

**Frontmatter**

```yaml
---
description: Orchestrates multiple specialized review agents in parallel to analyze a PR
---
```

---

## Agents

All six agents are defined under `plugins/pr-review-toolkit/agents/`. They are launched automatically and in parallel by `/review-pr`. Each agent can also be invoked manually at any time for targeted analysis.

---

### `code-reviewer`

**File**: `plugins/pr-review-toolkit/agents/code-reviewer.md` (48 lines)

A general code quality reviewer that provides the foundational layer of the review. It looks broadly at what the PR changes and flags issues that do not fall into a more specialized category: logic errors, DRY violations, readability problems, missing guard clauses, and adherence to project conventions documented in `CLAUDE.md`.

**Scope of review**

- Logic errors and incorrect control flow
- Significant code duplication (DRY violations)
- Missing guard clauses and input validation
- Readability issues: unclear naming, overly dense expressions, deep nesting
- Adherence to patterns and conventions documented in the project's `CLAUDE.md`
- Missing or incorrect documentation for public APIs

**What it does not cover**

This agent deliberately avoids error handling, type design, test coverage, comment accuracy, and code complexity — those are owned by the five specialist agents. This constraint keeps its output focused and prevents duplication.

**Output format**

```
Code Quality Issues

  [file:line] Descriptive issue title
  Explanation of the problem and its impact.
  Suggested correction.

  [file:line] ...
```

**Manual invocation**

```
"Launch code-reviewer to check the general quality of this PR"
"Launch code-reviewer on src/payments/ for convention violations"
```

---

### `code-simplifier`

**File**: `plugins/pr-review-toolkit/agents/code-simplifier.md` (89 lines)

Identifies code that is more complex than it needs to be — nested ternaries, unnecessary abstractions, convoluted control flow, redundant wrappers, and over-engineered data transformations. Its single mandate is to surface places where the same behaviour could be expressed more simply without losing clarity or correctness.

**What it looks for**

- Nested ternary operators that could be a `switch` or `if/else` chain
- Functions that do two or three things that should each be their own function
- Intermediate variables and wrappers that add indirection without adding value
- Redundant guard conditions where a simpler precondition would suffice
- Loop logic that could be a standard array method (`map`, `filter`, `reduce`)
- Deep nesting that could be flattened with early returns
- Abstractions introduced prematurely for a single call site

**What it does not do**

The agent does not suggest changes that sacrifice readability for brevity, does not flag intentionally defensive code as unnecessary, and does not recommend removing abstractions that are clearly designed for extension.

**Output format**

```
Simplification Opportunities

  [file:line] Description of what is complex
  Why it is harder than it needs to be.
  A concrete suggestion for simplification.

  [file:line] ...
```

**Manual invocation**

```
"Launch code-simplifier to identify complex sections in this PR's changes"
"Launch code-simplifier on src/auth/ to find over-engineered patterns"
```

---

### `comment-analyzer`

**File**: `plugins/pr-review-toolkit/agents/comment-analyzer.md` (71 lines)

Reviews all inline code comments in the files touched by the PR and checks them for accuracy, currency, and usefulness. It is common for comments to fall out of sync when the code around them changes — this agent makes that invisible problem visible.

**What it checks**

- **Accuracy**: Does the comment correctly describe what the current code does? Stale descriptions that no longer match the implementation are flagged.
- **Contradiction**: Does the comment say one thing while the code does another? (e.g., "returns null on failure" when the code now throws)
- **Staleness**: Does the comment reference removed functionality, old variable names, deprecated APIs, or outdated external links?
- **TODO/FIXME drift**: Are there `TODO` or `FIXME` comments that reference issues now resolved, or that have been present so long they are effectively permanent and misleading?
- **Usefulness**: Does the comment explain the _why_ behind a decision, or does it merely restate the _what_ that is already obvious from the code?
- **New code gaps**: Has the PR introduced complex or non-obvious logic without any explanatory comment?

**What it does not flag**

Minor stylistic preferences about comment wording, comments in test files that describe test intent, and auto-generated documentation comments that match their code.

**Output format**

```
Comment Issues

  [file:line] Comment text: "..."
  Problem: [stale | contradicts code | misleading | unnecessary | missing]
  Details: What is wrong and why it matters.
  Recommendation: How to fix or remove the comment.

  [file:line] ...
```

**Manual invocation**

```
"Launch comment-analyzer to check all comments in the modified files"
"Launch comment-analyzer on src/api/ to find stale or misleading comments"
```

---

### `pr-test-analyzer`

**File**: `plugins/pr-review-toolkit/agents/pr-test-analyzer.md` (70 lines)

Reviews test coverage and test quality for the changes introduced by the PR. It does not run tests — it reads the diff and the test files to assess whether the right things are being tested and tested well.

**What it evaluates**

- **Coverage gaps**: Does the PR introduce new logic paths (branches, conditions, error paths) that have no corresponding test?
- **Test quality**: Are the existing tests meaningful? Do assertions actually verify behaviour, or do they merely assert that code ran without throwing?
- **Edge case coverage**: Are boundary conditions, empty inputs, null/undefined values, and failure paths exercised?
- **Test isolation**: Do tests depend on external state, shared mutable fixtures, or execution order?
- **Assertion specificity**: Are assertions precise (checking exact values and structures) or vague (checking only truthiness or type)?
- **Test naming**: Do test names describe the scenario and expected outcome clearly enough to serve as documentation?
- **Deleted tests**: Has the PR removed tests without a clear justification?

**What it does not flag**

Test coverage for trivial code (simple getters, pass-through wrappers, pure configuration), pre-existing coverage gaps outside the PR's scope, and test style preferences with no impact on reliability.

**Output format**

```
Test Coverage and Quality Issues

  [file:line] Untested path / weak assertion / isolation problem
  Description: What is missing or inadequate.
  Impact: Why this matters for reliability or regression safety.
  Suggestion: What test case or assertion to add or improve.

  [file:line] ...
```

**Manual invocation**

```
"Launch pr-test-analyzer to assess test coverage for the changes in this PR"
"Launch pr-test-analyzer on src/billing/ to check test quality"
```

---

### `silent-failure-hunter`

**File**: `plugins/pr-review-toolkit/agents/silent-failure-hunter.md` (131 lines)

Hunts specifically for places where errors are caught and discarded, exceptions are swallowed without logging, promises are left unhandled, and failures are silently converted into incorrect-but-non-crashing behaviour. Silent failures are among the hardest bugs to diagnose in production and among the easiest to introduce accidentally during a refactor.

**What it looks for**

- **Swallowed exceptions**: `catch` blocks that do nothing, log a debug message and continue, or silently return a fallback value when a hard failure would be safer
- **Empty catch blocks**: `try { ... } catch (e) {}` or equivalent
- **Unhandled promise rejections**: `async` functions called without `await` and without `.catch()`, fire-and-forget calls with no error path
- **Missing error propagation**: Functions that catch an error and return `null`, `false`, or `undefined` without surfacing the failure to callers
- **Ignored return values**: Calls to functions that return `Result` or `Either` types where the error variant is never checked
- **Conditional error suppression**: Code paths that check for an error condition but take no action on it (`if (err) { /* nothing */ }`)
- **Default value masking**: Error paths that substitute a default value in ways that corrupt subsequent logic (e.g., returning `0` when a count fetch fails)
- **API response errors ignored**: HTTP response status codes not checked, API error fields in response bodies not inspected

**Severity classification**

The agent classifies each finding:

| Severity | Meaning |
|---|---|
| **Critical** | Failure is silently swallowed in a user-facing path; data loss or corruption is possible |
| **High** | Error is discarded in a path that affects system state or external systems |
| **Medium** | Error is logged but not propagated; callers cannot react to failures |
| **Low** | Defensive code that is overly permissive; unlikely to cause problems in practice |

**Output format**

```
Silent Failures

  [CRITICAL] [file:line] Function/context name
  Pattern: [swallowed exception | unhandled promise | ignored result | ...]
  What fails silently: Description of the failure and what is lost.
  Risk: What can go wrong in production.
  Fix: Concrete correction.

  [HIGH] [file:line] ...
```

**Manual invocation**

```
"Launch silent-failure-hunter to find all swallowed exceptions in this PR"
"Launch silent-failure-hunter on src/jobs/ to check for unhandled promise rejections"
```

---

### `type-design-analyzer`

**File**: `plugins/pr-review-toolkit/agents/type-design-analyzer.md` (111 lines)

Reviews type definitions, interfaces, and type safety in the PR's changes. It focuses on whether types are being used to accurately model the domain or merely to satisfy the compiler, and whether the type design makes incorrect states representable when they should not be.

**What it analyzes**

- **`any` and unsafe casts**: Use of `any`, `as any`, `@ts-ignore`, `@ts-expect-error`, or unsafe type assertions that disable type checking
- **Overly broad types**: Types like `object`, `Record<string, any>`, or `unknown` used where a more specific type would encode constraints
- **Missing discriminated unions**: Union types that use a string or number field to distinguish variants but are not structured as a discriminated union, making exhaustiveness checks impossible
- **Nullable design**: Fields typed as `T | null | undefined` where the nullability is not genuinely needed, or conversely, fields that can be null/undefined in practice but are not typed that way
- **Interface vs implementation drift**: Interface definitions that no longer match what their implementations actually return or accept
- **Incomplete generics**: Generic types with unconstrained type parameters that could be narrowed to prevent misuse
- **Return type omissions**: Public functions missing explicit return types, making it harder to detect when implementations diverge from intent
- **Structural vs nominal confusion**: Cases where structural typing produces accidental assignability between types that are semantically unrelated
- **Enum misuse**: `enum` used where a string literal union would be simpler, more serializable, and more idiomatic in TypeScript
- **Type-level incomplete modeling**: Domain invariants that could be enforced at the type level but are instead checked at runtime with no compile-time guarantee

**What it does not flag**

Use of `unknown` as a safe alternative to `any`, pragmatic uses of broad types with a documented reason, and library type definitions that cannot be changed.

**Output format**

```
Type Design Issues

  [file:line] Type name or function signature
  Issue: [unsafe cast | overly broad | missing discriminant | ...]
  Problem: What is wrong with the current type design.
  Risk: What bugs or misuses this type design enables.
  Recommendation: How to improve the type to model the domain correctly.

  [file:line] ...
```

**Manual invocation**

```
"Launch type-design-analyzer to review all type definitions changed in this PR"
"Launch type-design-analyzer on src/models/ to audit the domain type design"
```

---

## How to Use

### Running a Full PR Review

Open Claude Code at the root of the repository, ensure the branch with the PR checked out is active, and run:

```
/review-pr
```

All six agents launch immediately in parallel. The command synthesizes findings and posts a structured review comment to the PR on GitHub. The comment is organized by specialist domain so each finding appears in context.

### Invoking a Single Agent

If you want to focus on one concern without running the full six-agent review, invoke any agent directly:

```
"Launch silent-failure-hunter on the changes in this PR — focus on the new async job handlers"
```

```
"Launch type-design-analyzer on src/domain/types.ts"
```

```
"Launch comment-analyzer on the files modified in the last commit"
```

### Running After Addressing Feedback

After pushing fixes for issues found in an earlier review run, run `/review-pr` again. The agents analyze the current state of the diff from scratch on each invocation — there is no stale state between runs.

### Narrowing Scope Manually

If you want agents to focus on a subset of the changed files, you can say so:

```
"Run /review-pr but focus the type-design-analyzer and silent-failure-hunter on
src/payments/ — the other files in the diff are already reviewed"
```

---

## Use Case Examples

### Example 1: Catching a Swallowed Exception in a Refactor

A developer refactors a data-fetching module, wrapping several direct database calls in a new abstraction. The logic looks correct on inspection, but `silent-failure-hunter` identifies that the wrapper function catches any database error and returns an empty array rather than propagating the failure:

```typescript
// Before refactor — error surfaces to caller
const rows = await db.query(sql, params);

// After refactor — error is silently swallowed
async function fetchRows(sql: string, params: unknown[]): Promise<Row[]> {
  try {
    return await db.query(sql, params);
  } catch {
    return [];  // <-- silent-failure-hunter flags this
  }
}
```

The review comment reads:

```
Silent Failures

  [HIGH] src/data/repository.ts:34 — fetchRows
  Pattern: swallowed exception with fallback return value
  What fails silently: Database errors are caught and discarded; callers receive
    an empty array and cannot distinguish a successful empty result from a failure.
  Risk: Callers that check array length to detect missing data will silently
    treat database outages as "no results found".
  Fix: Remove the try/catch or rethrow after logging. Return a Result type
    if partial success is a valid domain concept here.
```

---

### Example 2: Finding a Stale Comment After a Behaviour Change

A PR updates a payment processing function to throw on validation failure instead of returning `null`. The function already had an inline comment documenting the old behaviour. `comment-analyzer` catches the contradiction:

```typescript
/**
 * Validates the payment payload.
 * Returns null if validation fails.  // <-- now false
 */
export function validatePayment(payload: PaymentPayload): ValidatedPayment {
  if (!payload.amount || payload.amount <= 0) {
    throw new ValidationError('Amount must be positive');
  }
  // ...
}
```

The review comment reads:

```
Comment Issues

  [src/payments/validator.ts:3] Comment text: "Returns null if validation fails."
  Problem: contradicts code
  Details: The function now throws a ValidationError on invalid input. The JSDoc
    return type is also wrong — it should document the thrown exception, not a
    null return.
  Recommendation: Update the JSDoc to document the thrown exception and remove
    the null return description.
```

---

### Example 3: Identifying an Unsafe Type in a New API Contract

A PR introduces a new internal API between two services. The request and response types are defined loosely, using `any` for a field that carries structured data. `type-design-analyzer` surfaces this as a gap in the contract:

```typescript
interface AnalysisRequest {
  jobId: string;
  parameters: any;  // <-- type-design-analyzer flags this
}

interface AnalysisResponse {
  result: any;       // <-- and this
  metadata: object;  // <-- and this
}
```

The review comment reads:

```
Type Design Issues

  [src/api/analysis.ts:4] AnalysisRequest.parameters
  Issue: unsafe any
  Problem: parameters is typed as any, disabling all type checking on the field.
    The shape of parameters is known from usage — it carries job-specific config options.
  Risk: Changes to the parameter shape will not produce type errors. Callers can
    pass structurally wrong data with no compile-time warning.
  Recommendation: Define a ParameterMap interface or a discriminated union per
    job type, and use that instead of any.

  [src/api/analysis.ts:9] AnalysisResponse.result
  Issue: unsafe any
  Problem: result is the primary output of the analysis — its shape should be the
    most precisely typed field in this interface, not the least.
  Recommendation: Define an AnalysisResult type with the actual fields returned.

  [src/api/analysis.ts:10] AnalysisResponse.metadata
  Issue: overly broad type
  Problem: object accepts any non-primitive and provides no information about
    what fields metadata contains.
  Recommendation: Replace with a named interface documenting the metadata fields.
```

---

### Example 4: Surfacing Missing Test Coverage for an Error Path

A PR adds a new background job that processes queued events. The happy path is tested thoroughly. `pr-test-analyzer` identifies that none of the tests exercise what happens when the event payload is malformed or when a downstream service call fails:

```
Test Coverage and Quality Issues

  [src/jobs/eventProcessor.test.ts] Missing coverage: malformed payload handling
  Description: processEvent() validates the incoming payload at line 22 and throws
    a PayloadError on failure. No test exercises this path.
  Impact: If the validation logic is wrong, malformed events will either be
    processed incorrectly or crash the job worker with an unhandled exception.
  Suggestion: Add a test that passes a payload missing required fields and asserts
    that a PayloadError is thrown with a descriptive message.

  [src/jobs/eventProcessor.test.ts] Missing coverage: downstream service failure
  Description: eventProcessor calls notificationService.send() at line 58. If that
    call fails, the job retries — but no test verifies the retry behaviour.
  Impact: A regression in retry logic would be invisible until production.
  Suggestion: Add a test that mocks notificationService.send() to reject and
    asserts the job reschedules rather than marking the event as processed.
```

---

## Requirements

### Git

The plugin uses `git log` and `git blame` for commit history analysis. Git must be installed and the current directory must be inside a git repository.

```bash
# Verify git is available
git --version

# Verify the current directory is a git repository
git status
```

### GitHub CLI (`gh`)

All GitHub interactions (fetching PR diffs, posting comments) use the `gh` CLI. It must be installed and authenticated before running `/review-pr`.

**Install:**

```bash
# macOS (Homebrew)
brew install gh

# Windows (winget)
winget install --id GitHub.cli

# Linux (apt)
sudo apt install gh

# Or download directly from https://cli.github.com/
```

**Authenticate:**

```bash
gh auth login
```

Follow the prompts to authenticate via browser or personal access token. Verify authentication:

```bash
gh auth status
```

Required `gh` scopes: `repo` (to read PR diffs and post review comments).

### GitHub Repository Access

The repository must be hosted on GitHub. The authenticated `gh` user must have:

- **Read access** to fetch the PR diff and metadata
- **Write access** (or comment permission on a fork) to post the review comment

### Open Pull Request

`/review-pr` requires an open, non-draft PR associated with the current branch. The command reads PR state via `gh pr view` at startup. If no open PR is found, the command reports this and exits without error.

### Claude Code Version

Use the latest release of Claude Code. The parallel sub-agent capability used by `/review-pr` to launch all six agents simultaneously requires the Claude Code Agent SDK available in recent releases.

---

## Related Plugins

| Plugin | Description |
|---|---|
| `code-review` | Streamlined PR review plugin with a five-agent pipeline and confidence-scored filtering; a lighter alternative when the full six-specialist toolkit is not needed |
| `feature-dev` | Multi-agent feature implementation with built-in code architect and reviewer agents; pairs well with `pr-review-toolkit` for end-to-end development workflows |
| `commit-commands` | Commit, push, and PR creation helpers; run these before `/review-pr` to ensure the PR is current before analysis |
| `claude-md-management` | Tools for creating and maintaining `CLAUDE.md` files; `code-reviewer` reads these for convention compliance checks |
