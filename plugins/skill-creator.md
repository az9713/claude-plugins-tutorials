# skill-creator

**Author**: Anthropic
**Type**: Official Plugin (`plugins/skill-creator`)
**Version**: 1.0.0

---

## Overview

`skill-creator` is an official Claude Code plugin for building, improving, and validating Claude Code skills. A skill is a reusable, invocable unit of Claude behavior — defined in a `SKILL.md` file with structured frontmatter, a description, trigger phrases, and a body of instructions. Skills extend what Claude can do without modifying the core assistant; they are the primary mechanism for encoding team workflows, domain expertise, and repeatable processes into Claude Code.

The plugin covers the full skill lifecycle:

- **Create** — scaffold a well-structured `SKILL.md` from scratch, including frontmatter, trigger phrases, and a clear description
- **Improve** — audit an existing skill and produce targeted optimizations to its instructions, trigger coverage, and description quality
- **Eval** — run structured evaluations to test whether a skill reliably produces the expected behavior across representative inputs
- **Benchmark** — measure skill performance across multiple runs with variance analysis to detect inconsistency and regression

Use `skill-creator` when you are authoring a new skill, iterating on one that is underperforming, or trying to understand how reliably an existing skill fires and executes.

---

## Installation

```bash
claude plugin add skill-creator
```

To verify the installation:

```bash
claude plugin list
```

You should see `skill-creator` in the output. No additional configuration is required.

To remove the plugin:

```bash
claude plugin remove skill-creator
```

---

## Capabilities

### Skill Structure

Every skill produced or improved by this plugin follows the standard `SKILL.md` format:

```markdown
---
name: my-skill-name
description: One to two sentence description of what this skill does and when to use it.
triggers:
  - example trigger phrase one
  - example trigger phrase two
  - alternative phrasing that should invoke this skill
version: 1.0.0
author: your-name
---

## Instructions

The body of the skill: what Claude should do when this skill is invoked,
written as direct instructions.
```

**Frontmatter fields:**

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Kebab-case identifier used to invoke the skill explicitly |
| `description` | Yes | Used by Claude to determine when to activate the skill automatically |
| `triggers` | Yes | Natural language phrases that should invoke the skill; the broader and more varied, the better the recall |
| `version` | Recommended | Semantic version string for tracking iterations |
| `author` | Recommended | Skill author identifier for attribution and maintenance |

### Trigger Phrase Quality

Trigger phrases determine when Claude matches a user prompt to a skill. `skill-creator` evaluates and generates triggers across four dimensions:

| Dimension | Description |
|---|---|
| **Coverage** | Enough distinct phrasings that real user prompts will match |
| **Specificity** | Specific enough that unrelated prompts do not accidentally trigger the skill |
| **Variety** | Different syntactic forms (imperative, interrogative, noun-phrase) |
| **Synonyms** | Equivalent terms that users might reach for (e.g., "create", "make", "write", "generate") |

### Eval System

The eval system tests a skill by running representative prompts through Claude and scoring whether the skill fired correctly and whether the output met the expected criteria. Each eval run produces:

- A pass/fail result per test case
- A brief reason for each failure
- An aggregate pass rate
- Specific recommendations for improving low-pass areas

### Benchmark System

The benchmark system runs the same set of prompts across multiple iterations and measures variance. This surfaces skills that are inconsistent — passing on some runs and failing on others — which standard single-run evals miss. Output includes:

- Mean pass rate per test case
- Standard deviation per test case
- Overall skill stability rating
- Flagged test cases with high variance

---

## How to Use

### Creating a New Skill

Describe the skill you want and ask `skill-creator` to build it:

```
Use skill-creator to create a skill for reviewing database migration files
```

```
Use skill-creator to create a skill that formats commit messages according
to our Conventional Commits standard
```

```
Use skill-creator to make a skill for summarizing pull requests before merging
```

`skill-creator` will:

1. Ask clarifying questions if the skill's scope or behavior is ambiguous
2. Identify appropriate trigger phrases based on the described use case
3. Draft the `SKILL.md` with properly structured frontmatter and instructions
4. Present the full file for review before writing it
5. Write the file to the location you specify (defaults to `skills/` in the project root)

If you provide a detailed description upfront, fewer clarifying questions arise. The more context you give — what the skill should do, when it should activate, what good output looks like — the better the initial draft.

### Improving an Existing Skill

Point `skill-creator` at a skill file that is underperforming or incomplete:

```
Use skill-creator to improve the skill at skills/commit-message.md
```

```
Use skill-creator to improve my database-review skill — it is not triggering
reliably and the output is too verbose
```

`skill-creator` will:

1. Read the existing `SKILL.md` in full
2. Audit the description, trigger phrases, and instruction body against quality criteria
3. Identify specific weaknesses (e.g., too few triggers, ambiguous instructions, missing edge case handling)
4. Propose targeted improvements as a diff-style set of changes
5. Apply changes after your explicit approval

### Running Evals

Test a skill by running structured evaluations:

```
Use skill-creator to run evals on skills/commit-message.md
```

```
Use skill-creator to eval the database-review skill with these test cases:
- "check this migration"
- "is this schema change safe to run?"
- "review my alter table statement"
```

You can supply test cases explicitly or let `skill-creator` generate representative cases from the skill's trigger phrases and description.

Each eval run reports:

```
Eval Results: commit-message

Test cases: 8
Passed:     7 (87.5%)
Failed:     1

Results:
  [PASS] "write a commit message for this change"
  [PASS] "format this as a conventional commit"
  [PASS] "help me write the commit message"
  [PASS] "what should my commit message be"
  [PASS] "generate a commit message"
  [PASS] "commit message for fixing the null pointer bug"
  [PASS] "create a commit message following our standards"
  [FAIL] "summarize this diff in one line"
         Reason: Trigger did not activate skill; prompt was matched to
                 a generic summarization behavior instead. Consider adding
                 "summarize this diff as a commit message" as a trigger.

Recommendation: Add 2-3 triggers covering "summarize diff" phrasing.
```

### Running Benchmarks

Benchmark a skill to measure consistency across multiple runs:

```
Use skill-creator to benchmark skills/commit-message.md
```

```
Use skill-creator to benchmark the database-review skill with variance analysis
across 5 runs
```

Benchmark output includes variance data that single-run evals cannot surface:

```
Benchmark Results: commit-message
Runs: 5 per test case

Test Case                                     Mean   StdDev  Stable?
"write a commit message for this change"      1.00   0.00    Yes
"format this as a conventional commit"        1.00   0.00    Yes
"help me write the commit message"            0.80   0.40    No     <-- high variance
"what should my commit message be"            1.00   0.00    Yes
"generate a commit message"                   0.60   0.49    No     <-- high variance
"commit message for fixing the null pointer"  1.00   0.00    Yes
"create a commit message following standards" 1.00   0.00    Yes
"summarize this diff in one line"             0.20   0.40    No     <-- low pass rate

Overall stability: 75% of test cases stable (StdDev < 0.20)

Flagged test cases (unstable or low pass rate):
  - "help me write the commit message"
    Inconsistent trigger matching. Consider adding more explicit phrasing.
  - "generate a commit message"
    Skill fires in 3/5 runs. Trigger phrase overlap with another skill suspected.
  - "summarize this diff in one line"
    Passes in only 1/5 runs. This phrasing does not reliably map to this skill.

Recommendation: Improve trigger specificity for "generate" phrasing.
  Add: "generate a commit message for this change"
  Add: "generate a conventional commit message"
```

---

## Use Case Examples

### Example 1: Creating a Skill for API Documentation Generation

Your team writes API endpoints and manually documents them in OpenAPI format. You want a skill that automates this when triggered.

```
Use skill-creator to create a skill that generates OpenAPI documentation
for a given API endpoint. It should trigger when someone asks to document
an endpoint, generate API docs, or write OpenAPI spec. The skill should
read the endpoint implementation, infer request/response shapes, and
produce a correctly formatted OpenAPI 3.0 snippet.
```

`skill-creator` drafts the following `SKILL.md`:

```markdown
---
name: openapi-doc-generator
description: Generates OpenAPI 3.0 documentation for a given API endpoint
  by reading its implementation and inferring request and response shapes.
  Use when asked to document an endpoint, write API docs, or produce
  OpenAPI spec for a route.
triggers:
  - document this endpoint
  - generate openapi docs
  - write the openapi spec for this
  - generate api documentation
  - create openapi documentation
  - document this route
  - write api docs for this endpoint
  - produce openapi for this
  - add openapi spec
  - document the api
version: 1.0.0
author: anthropic
---

## Instructions

When invoked, locate the endpoint implementation specified or inferred
from context. Read the handler function to determine:

- HTTP method and path
- Path parameters and their types
- Query parameters and their types
- Request body shape (if applicable)
- All possible response shapes and status codes
- Authentication requirements (if indicated by middleware)

Produce a valid OpenAPI 3.0 path object snippet. Format it as YAML.
Include a concise `summary` and `description`. Include `tags` if the
endpoint belongs to a resource group evident from the file path or
naming conventions. Do not invent behavior — only document what is
present in the implementation.
```

After review and approval, the file is written to `skills/openapi-doc-generator.md`.

Running evals confirms the trigger phrases cover "document this endpoint", "write api docs", and "generate openapi spec" phrasings with a 94% pass rate. The benchmark shows stable pass rates (StdDev < 0.10) across all covered trigger phrases.

---

### Example 2: Improving an Underperforming Skill

You have an existing skill that converts inline SQL queries to use a query builder, but it rarely activates when you want it to.

```
Use skill-creator to improve skills/sql-to-query-builder.md — it is not
triggering when I say things like "clean up this query" or "refactor the
SQL in this file"
```

`skill-creator` reads the skill and identifies:

- Only 3 trigger phrases, all using the word "convert"
- The description mentions "SQL" and "query builder" but not "refactor", "clean up", or "rewrite"
- Instructions are clear but do not specify handling for multi-statement SQL blocks

Proposed improvements:

```
1. ADD to triggers:
   - refactor this sql query
   - clean up this query
   - rewrite the sql in this file
   - improve this database query
   - replace raw sql with query builder
   - convert raw sql
   - replace this sql

2. UPDATE description:
   CURRENT: Converts raw SQL queries to use the project query builder.
   PROPOSED: Converts, refactors, or rewrites raw SQL queries to use the
             project query builder. Use when asked to convert, clean up,
             refactor, or replace a SQL statement.

3. ADD to instructions:
   When multiple SQL statements are present in the same file or block,
   convert each one individually. Preserve comments and formatting
   context around each query. If a statement cannot be expressed cleanly
   in the query builder, note the limitation rather than producing
   incorrect output.
```

After approval, the skill is updated. A follow-up eval run shows the pass rate improving from 52% to 89%.

---

### Example 3: Benchmarking a Skill Before Shipping

Before publishing a `code-complexity-analyzer` skill to your team's shared skills library, you want to confirm it performs consistently.

```
Use skill-creator to benchmark skills/code-complexity-analyzer.md
with 10 runs per test case
```

The benchmark reveals that two trigger phrasings are highly unstable:

```
"is this function too complex"    Mean: 0.60  StdDev: 0.49  Stable? No
"analyze complexity"              Mean: 0.50  StdDev: 0.50  Stable? No
```

`skill-creator` traces the instability to overlap with a generic "analyze this code" behavior. It recommends:

- Making the trigger phrases more specific: "analyze the cyclomatic complexity of this function"
- Updating the description to explicitly mention complexity metrics so Claude's routing is more deterministic

After applying the recommendations and re-benchmarking, both previously unstable cases reach a mean of 1.0 with StdDev of 0.0. The skill is ready to ship.

---

### Example 4: Creating a Skill from Scratch for a Team Workflow

Your team has a standard process for writing ADRs (Architecture Decision Records). It is documented in your wiki but Claude does not know the format. You want to encode it as a skill.

```
Use skill-creator to create a skill for writing Architecture Decision Records.
Our format has these sections: Title, Status, Context, Decision, Consequences.
Status is one of: Proposed, Accepted, Deprecated, Superseded.
The skill should trigger when anyone asks to write, create, or draft an ADR.
```

`skill-creator` asks one clarifying question: where should ADR files be created (a specific directory, or wherever the user specifies)?

After you answer, it produces a complete `SKILL.md` covering:

- Six trigger phrases in varying phrasings
- A description that accurately scopes when to activate
- Instructions that enforce the five-section format, the enumerated Status values, and the file naming convention (`NNNN-kebab-case-title.md`)
- A note on how to determine the next ADR number by checking the existing ADRs in the directory

The skill is written to `skills/adr-writer.md`. Running evals against ten representative prompts yields a 100% pass rate.

---

## Requirements

| Requirement | Details |
|---|---|
| **Claude Code** | Latest version recommended; skills support required |
| **`skills/` directory** | The plugin defaults to writing skill files here; the directory is created if absent. You may specify an alternate path. |
| **Existing skill file** | Required only for the improve, eval, and benchmark capabilities. The create capability starts from scratch. |
| **CLAUDE.md** (recommended) | If your project has a `CLAUDE.md` describing skill conventions or naming standards, `skill-creator` reads it and follows those conventions when creating new skills. |

### When to Use This Plugin

**Best suited for**:
- Authoring a new skill from a description or workflow
- Diagnosing a skill that is not triggering reliably
- Tuning trigger phrase coverage and specificity
- Verifying a skill's behavior before distributing it to a team
- Detecting skill instability that only manifests across multiple runs

**Not suited for**:
- Running skills themselves (invoke skills directly or via their trigger phrases)
- Managing which skills are active in a project (handled by Claude Code's plugin configuration)
- Writing CLAUDE.md files (see the `claude-md-management` plugin)

---

## Related Plugins

| Plugin | Description |
|---|---|
| `claude-md-management` | Creates and maintains `CLAUDE.md` project memory files that complement skill definitions |
| `feature-dev` | Multi-agent feature development workflow; skills created with `skill-creator` can be used to encode recurring steps in your feature development process |
| `code-review` | Automated pull request review; skill-creator can be used to create custom review skills for domain-specific concerns not covered by the default plugin |
