# claude-md-management

**Version**: 1.0.0
**Author**: Anthropic
**Type**: Official Plugin (`plugins/`)
**Category**: Project Memory & Documentation

---

## Overview

`claude-md-management` is an official Claude Code plugin that provides tools to maintain, improve, and keep `CLAUDE.md` files current across your projects. `CLAUDE.md` is the primary mechanism through which Claude Code builds persistent project memory — it stores commands, architecture decisions, coding conventions, and other context that Claude reads at the start of every session.

Without maintenance, `CLAUDE.md` files tend to drift: they grow stale, become bloated with redundant information, miss critical patterns discovered during active development, or never reach a quality that makes them genuinely useful. This plugin addresses that problem with two complementary tools:

- A **skill** (`claude-md-improver`) that systematically audits your `CLAUDE.md` against a structured rubric and produces targeted improvements.
- A **command** (`/revise-claude-md`) that captures learnings from the current session and proposes additions before you close out your work.

Together they close the feedback loop between active development and project memory.

---

## Installation

```bash
claude plugin add claude-md-management
```

To verify the plugin installed correctly:

```bash
claude plugin list
```

You should see `claude-md-management` (v1.0.0) in the output.

To remove the plugin:

```bash
claude plugin remove claude-md-management
```

---

## Commands

### `/revise-claude-md`

Updates `CLAUDE.md` with learnings captured from the current Claude Code session.

**Syntax**

```
/revise-claude-md
```

**What it does**

This command walks through a structured five-step process:

#### Step 1 — Reflect on Missing Context

Claude reviews the current session transcript and identifies information that would have been useful to know at the start. This includes:

- Commands or scripts that had to be discovered or explained during the session
- Architecture decisions or constraints that shaped the work
- Non-obvious patterns or workarounds that were used
- Environment-specific setup steps that caused friction
- File or module relationships that were clarified during the session

#### Step 2 — Find CLAUDE.md Files

Claude searches the repository for all `CLAUDE.md` files:

```
CLAUDE.md               # root-level project memory
src/CLAUDE.md           # subdirectory-specific memory
packages/api/CLAUDE.md  # package-level memory (monorepos)
```

If no `CLAUDE.md` exists, Claude will offer to create one using the appropriate template for the project type detected.

#### Step 3 — Draft Additions

Claude drafts new content to add, following the update guidelines bundled with the plugin. Drafts are:

- Concise — each addition is one to three lines unless structure genuinely requires more
- Placed in the correct section — commands go under a commands/workflows section, patterns under a patterns section, etc.
- Written for a future session — phrased as instructions to Claude rather than as a record of what happened

#### Step 4 — Show Proposed Changes

Before writing anything, Claude displays the full set of proposed changes as a diff:

```diff
## Common Commands

  npm run dev          # start development server
  npm run test         # run test suite
+ npm run test:watch   # run tests in watch mode (useful during TDD sessions)
+ npm run build:analyze # generate bundle analysis report at dist/report.html

## Architecture

  Frontend lives in src/client, backend in src/server.
+ API routes follow REST conventions. New routes must be registered in src/server/routes/index.ts.
+ The AuthContext provider (src/client/contexts/AuthContext.tsx) must wrap any component that needs user state.
```

#### Step 5 — Apply with User Approval

Claude waits for explicit approval before writing. You can:

- Approve all changes: `yes` / `approve` / `looks good`
- Reject specific items and approve the rest: describe what to skip
- Reject everything: `no` / `cancel`
- Ask for revisions before approval: describe what to adjust

**Example session**

```
You: /revise-claude-md

Claude: Reviewing this session for context that would improve future sessions...

I found 3 things worth adding to your CLAUDE.md:

1. The `docker-compose.override.yml` file must be present for local development —
   it's gitignored but required. Without it the database container won't mount
   the seed data.

2. When running migrations, always use `npm run db:migrate` rather than calling
   knex directly — the npm script sets required environment variables first.

3. The `UserService` class in src/services/user.ts is a singleton. Do not
   instantiate it directly; import the default export.

Proposed changes to /CLAUDE.md:

[diff shown here]

Apply these changes? (yes/no/edit)

You: yes

Claude: CLAUDE.md updated. 3 additions applied.
```

---

## Skills

### `claude-md-improver`

A structured skill that audits an existing `CLAUDE.md` file against a quality rubric, assigns a letter grade, and generates targeted improvements.

**Invoke**

```
Use the claude-md-improver skill to audit my CLAUDE.md
```

```
Run claude-md-improver on the CLAUDE.md in the api/ package
```

**Discovery Phase**

Before scoring, the skill runs a discovery phase to build context:

1. Reads the target `CLAUDE.md` in full
2. Scans the project structure to understand what exists (languages, frameworks, test setup, CI config, monorepo layout, etc.)
3. Reads `package.json`, `pyproject.toml`, `Makefile`, or equivalent build files to discover actual commands
4. Checks for discrepancies between what `CLAUDE.md` documents and what the project actually contains

This ensures the quality assessment is grounded in reality rather than evaluated in isolation.

---

### Quality Assessment — Grading Rubric

The skill grades `CLAUDE.md` quality across six criteria. Total possible score is 100 points; final grade is a letter from A to F.

| Grade | Score Range | Meaning |
|-------|-------------|---------|
| A | 90 – 100 | Excellent. Minimal improvement needed. |
| B | 75 – 89 | Good. A few gaps worth addressing. |
| C | 60 – 74 | Adequate but noticeably incomplete or stale. |
| D | 40 – 59 | Poor. Missing critical information. |
| F | 0 – 39 | Failing. Provides little useful context. |

---

#### Criterion 1 — Commands & Workflows (20 points)

Measures whether Claude can look up and execute the project's key commands without guessing or exploring.

| Score | Description |
|-------|-------------|
| 18–20 | All essential commands documented with inline explanations. Includes dev server, test runner, build, lint, format, and any project-specific scripts. Commands are correct and current. |
| 13–17 | Most commands present. Minor gaps (e.g., missing a test flag or a less common but useful script). |
| 8–12 | Core commands present but important workflows missing (e.g., how to run a single test, how to do a production build). |
| 3–7 | Commands section sparse or significantly out of date. |
| 0–2 | No commands documented, or documented commands are wrong. |

**What is evaluated:**
- Are the dev, test, build, and lint commands all present?
- Do commands have short explanatory comments where the purpose is not obvious?
- Are there commands for common sub-tasks (e.g., running a single test file, generating types, seeding the database)?
- Do the documented commands match what actually exists in the build configuration?

---

#### Criterion 2 — Architecture Clarity (20 points)

Measures whether Claude can understand the high-level structure of the project without reading every file.

| Score | Description |
|-------|-------------|
| 18–20 | Directory layout explained with purpose of each major area. Key module relationships and boundaries described. Entry points identified. |
| 13–17 | Good overview with minor gaps (e.g., a significant subdirectory unexplained). |
| 8–12 | Top-level layout present but module relationships and boundaries unclear. |
| 3–7 | Only cursory architecture description. |
| 0–2 | No architecture information. |

**What is evaluated:**
- Is the directory structure described with purpose annotations?
- Are the primary entry points identified (e.g., `src/index.ts`, `app/main.py`)?
- Are key service, module, or package boundaries described?
- Are important cross-cutting concerns called out (e.g., shared utilities, global state locations)?

---

#### Criterion 3 — Non-Obvious Patterns (15 points)

Measures whether Claude is warned about things it would not discover through normal code reading.

| Score | Description |
|-------|-------------|
| 13–15 | Gotchas, conventions, and non-obvious patterns are well-documented. A new session starts without common pitfalls. |
| 9–12 | Several patterns documented but known sharp edges missing. |
| 5–8 | A few patterns mentioned but major non-obvious behaviors undocumented. |
| 1–4 | Minimal pattern documentation. |
| 0 | No non-obvious patterns documented. |

**What is evaluated:**
- Are gotchas and known pitfalls called out explicitly?
- Are implicit conventions documented (naming rules, file organization rules, patterns to follow or avoid)?
- Are integration-level surprises captured (e.g., "the API returns 200 even on validation failure", "config is loaded at module import time")?
- Are environment or toolchain quirks described?

---

#### Criterion 4 — Conciseness (15 points)

Measures signal density. A `CLAUDE.md` that is too long is as harmful as one that is too short — Claude reads all of it on every session start.

| Score | Description |
|-------|-------------|
| 13–15 | Every line earns its place. No padding, no redundancy, no content that could be inferred from code. |
| 9–12 | Mostly concise with some minor verbosity. |
| 5–8 | Noticeable padding or content that repeats what the code already makes obvious. |
| 1–4 | Significant portions of the file add little value. |
| 0 | File is either empty or so bloated that finding useful information is difficult. |

**What is evaluated:**
- Does each bullet point or section add information that cannot be inferred from reading the code directly?
- Are there redundant sections covering the same ground?
- Is prose kept to essential explanations rather than lengthy narratives?
- Is the overall length proportionate to the project's actual complexity?

---

#### Criterion 5 — Currency (15 points)

Measures whether the documented information is still accurate.

| Score | Description |
|-------|-------------|
| 13–15 | Information matches the current state of the project. No detectable drift. |
| 9–12 | Mostly current with minor staleness (e.g., a deprecated script still listed). |
| 5–8 | Noticeable gaps between documented state and actual project state. |
| 1–4 | Significant portions are out of date. |
| 0 | Information is so outdated it may actively mislead. |

**What is evaluated:**
- Do documented commands match what is in `package.json` / build files?
- Are referenced files, directories, and modules still present?
- Have framework or library versions shifted in ways that affect the documented patterns?
- Have any sections become obsolete due to architectural changes?

---

#### Criterion 6 — Actionability (15 points)

Measures whether Claude can act on what is documented without needing to ask clarifying questions.

| Score | Description |
|-------|-------------|
| 13–15 | Instructions are specific and complete. Claude can execute tasks described without additional research. |
| 9–12 | Most instructions actionable. A few areas where more specificity would help. |
| 5–8 | Instructions present but often vague (e.g., "follow the coding style" without describing it). |
| 1–4 | Instructions too abstract to act on reliably. |
| 0 | No actionable guidance. |

**What is evaluated:**
- Are coding conventions specific enough to follow (e.g., "use named exports, not default exports" rather than "follow our style guide")?
- Are processes described step-by-step where steps matter?
- Is ambiguity avoided in instructions?
- Are examples included where a pattern is easier to show than to describe?

---

### Quality Report Output

After scoring, the skill produces a structured report:

```
CLAUDE.md Quality Report
========================
File: /path/to/CLAUDE.md
Assessed: 2026-03-09

SCORE BREAKDOWN
---------------
Commands & Workflows     16/20   B
Architecture Clarity     12/20   C
Non-Obvious Patterns      9/15   C
Conciseness              13/15   A
Currency                  8/15   C
Actionability             7/15   C

TOTAL: 65/100   Grade: C

SUMMARY
-------
The CLAUDE.md covers the basics but has meaningful gaps. The commands section
is solid but architecture documentation is shallow, and several non-obvious
patterns from the codebase are undocumented. The file has also drifted from
the current project state — three documented commands no longer exist, and
two new major directories have no description.

DETAILED FINDINGS
-----------------

Commands & Workflows (16/20)
  [+] Dev server, test, and build commands present
  [+] Commands include brief descriptions
  [-] Missing: npm run db:seed (exists in package.json, undocumented)
  [-] Missing: npm run type-check (distinct from build, useful to know)

Architecture Clarity (12/20)
  [+] Top-level directory layout described
  [-] src/workers/ directory has no description (contains 4 background job handlers)
  [-] No mention of how frontend and backend share types (src/shared/)
  [-] Entry points not identified

Non-Obvious Patterns (9/15)
  [+] Auth flow described
  [-] No mention that all API errors return HTTP 200 with error in body
  [-] No mention that environment variables must be in .env.local, not .env
  [-] Singleton pattern for ServiceRegistry not documented

Conciseness (13/15)
  [+] Good signal density throughout
  [-] "About this project" section restates what README already covers

Currency (8/15)
  [-] `npm run server` documented but renamed to `npm run dev` 6 months ago
  [-] References to `src/api/` which was moved to `src/server/api/`
  [-] `src/workers/` directory not mentioned (added 3 months ago)

Actionability (7/15)
  [-] "Follow the TypeScript conventions" without specifying what they are
  [-] "Write tests for new features" without specifying where or what kind
  [-] PR process described but review criteria not mentioned

RECOMMENDED IMPROVEMENTS
-------------------------
[Targeted additions and corrections follow — see next section]
```

---

### Targeted Updates

After the report, the skill generates specific content to add, correct, or remove. These are presented as proposed changes (not applied automatically) so you can review and accept selectively:

```
Proposed additions to /CLAUDE.md:

1. ADD to Commands section:
   npm run db:seed        # populate database with development seed data
   npm run type-check     # run tsc without emitting (faster than full build for type validation)

2. ADD to Architecture section:
   src/workers/           # background job handlers (email, exports, webhooks)
   src/shared/            # types and utilities shared between frontend and backend

3. ADD to Patterns section:
   All API responses use HTTP 200. Check response.ok boolean for error state.
   Environment variables go in .env.local (gitignored), not .env (committed).
   ServiceRegistry (src/server/ServiceRegistry.ts) is a singleton — import the default export.

4. CORRECT in Commands section:
   REMOVE: npm run server
   ADD:    npm run dev    # start development server (frontend + backend)

5. CORRECT in Architecture section:
   CHANGE: src/api/ -> src/server/api/

6. REMOVE from CLAUDE.md:
   "About this project" section (duplicates README)

Apply all? (yes / no / select)
```

---

## How to Use

### Auditing a CLAUDE.md Before a Major Project Phase

Before starting a significant feature or sprint, run the audit to ensure Claude's project memory is current:

```
Use claude-md-improver to audit the CLAUDE.md in this repository
```

Review the grade and apply improvements before beginning the work. A `C` or below is worth improving — the audit typically takes two to three minutes and the quality gains persist across all future sessions.

### Capturing Learnings at Session End

At the end of any productive session, especially after debugging a non-obvious problem or making architectural decisions:

```
/revise-claude-md
```

Run this before closing Claude Code. The learnings from the current session are fresh, and this is the best time to capture them.

### Bootstrapping a New Project

For a project with no `CLAUDE.md`, invoke the skill and it will detect the absence and offer to create one from a template appropriate to the project type:

```
Use claude-md-improver on this project
```

Available templates:

- **Minimal** — three to five lines covering essential commands. Good starting point for small projects.
- **Comprehensive** — full structure with all six sections. Good for medium to large projects.
- **Package** — focused template for a single package or library.
- **Monorepo** — template for monorepo roots, with guidance on per-package CLAUDE.md files and how they relate to the root.

### Reviewing a Teammate's CLAUDE.md

On a project you've just joined or taken over:

```
Use claude-md-improver to assess the quality of the CLAUDE.md and tell me
what important context might be missing based on the actual project structure
```

The discovery phase will surface gaps between what is documented and what the project contains, giving you a map of undocumented territory.

---

## Use Case Examples

### Example 1 — Debugging Session Aftermath

You spent three hours tracking down a bug caused by environment variable loading order. Claude helped find it, but it required a lot of back-and-forth explaining how your config system works. At the end of the session:

```
/revise-claude-md
```

Claude proposes adding to your `CLAUDE.md`:

```markdown
## Gotchas

- Config is loaded at module import time in `src/config/index.ts`.
  Environment variables must be set before any module in `src/` is imported.
  In tests, set env vars before requiring the module under test, or use
  `jest.resetModules()` between tests that need different config values.
```

Next session, Claude knows this upfront and does not need a lengthy explanation before it can help.

---

### Example 2 — Post-Refactor Audit

Your team completed a major refactoring that moved from a REST API to a GraphQL API and reorganized the `src/` directory. The `CLAUDE.md` still describes the old structure. You run:

```
Use claude-md-improver to audit the CLAUDE.md
```

The skill scores Currency at 4/15 (F) and Architecture Clarity at 8/20 (D) because:

- All references to `src/api/routes/` are stale (directory deleted)
- GraphQL schema location (`src/schema/`) is undocumented
- The resolver pattern is undocumented
- `npm run dev` now starts a different server than documented

The skill proposes a complete update to the Architecture and Commands sections. You accept the changes, and the next session starts with accurate context.

---

### Example 3 — Onboarding a New Developer

A new developer joins your team and their first Claude Code sessions are slow because Claude keeps asking about setup, tooling, and conventions. You run the audit on their behalf:

```
Use claude-md-improver to audit the CLAUDE.md and focus especially on
what a developer new to this codebase would need to know in their first week
```

The skill assesses Non-Obvious Patterns at 3/15 and Actionability at 4/15 and surfaces:

- No documentation of the local development prerequisites (Docker required, specific Node version via `.nvmrc`)
- No explanation of the feature flag system used throughout the codebase
- "Follow our PR conventions" is mentioned but the conventions themselves are not
- The test database setup steps are not documented

After applying improvements, a new developer's first Claude Code session starts with the context needed to be productive immediately.

---

### Example 4 — Monorepo with Per-Package Memory

Your monorepo has a root `CLAUDE.md` and you want per-package memory for the three packages that have significantly different patterns:

```
Use claude-md-improver on the packages/auth-service directory specifically
```

The skill discovers that `packages/auth-service/` has no `CLAUDE.md` and offers to create one from the Package template, pre-populated with:

- Commands from `packages/auth-service/package.json`
- The directory structure of `packages/auth-service/src/`
- A note that this package is described at a high level in the root `CLAUDE.md`

You review, add the non-obvious patterns you know from experience, and save it. Future sessions scoped to that package start with focused context.

---

## Requirements

**Claude Code version**: 1.0.0 or later

**Supported project types**: Any. The skill and command are language and framework agnostic. The discovery phase adapts to what it finds in the project.

**CLAUDE.md location**: The plugin works with `CLAUDE.md` files at any level of your project hierarchy. Claude Code automatically reads `CLAUDE.md` files at the root and in subdirectories relevant to the current working context.

**Permissions**: The plugin reads files across your project directory during the discovery phase and writes only to `CLAUDE.md` files after explicit user approval.

---

## Reference Files

The plugin bundles the following reference files, which the skill and command use internally:

| File | Purpose |
|------|---------|
| `quality-rubric.md` | Full scoring rubric with per-criterion descriptors for each score band |
| `templates/minimal.md` | Minimal CLAUDE.md template (3–5 lines) |
| `templates/comprehensive.md` | Full-structure CLAUDE.md template with all six sections |
| `templates/package.md` | Single-package or library template |
| `templates/monorepo.md` | Monorepo root template with per-package guidance |
| `update-guidelines.md` | Rules governing what to add, how to phrase it, and what to leave out |

These files are not intended to be edited directly. They define the plugin's behavior and are updated with new plugin versions.

---

## Tips

**Run `/revise-claude-md` at session end, not session start.** The command reflects on the current session. Running it before you have done any work produces nothing useful.

**A `B` grade is a reasonable target.** Not every project warrants an `A`. Small projects with simple tooling do not need comprehensive documentation. The goal is that the next Claude session starts with all the context that would have been useful in this one.

**Trust the discovery phase.** The skill reads your actual build configuration files to verify commands. If it flags a command as stale, check before dismissing — the project may have changed more than you realized.

**Use subdirectory CLAUDE.md files in large projects.** A root `CLAUDE.md` covering the whole project can become bloated. For distinct packages, services, or areas with their own conventions, a focused per-directory `CLAUDE.md` is more useful than a single sprawling root file.

**The command `/revise-claude-md` will never apply changes without approval.** All proposed changes are shown as a diff first. You remain in control of what enters project memory.
