# feature-dev Plugin

**Author**: Anthropic (`support@anthropic.com`)
**Type**: Official Plugin (`plugins/feature-dev`)
**Version**: 1.0.0

---

## Overview

`feature-dev` is a comprehensive feature development workflow plugin for Claude Code. Rather than jumping directly into writing code, it enforces a structured, seven-phase process that guides you through discovery, deep codebase exploration, requirement clarification, architecture design, implementation, quality review, and final summary.

The plugin achieves this through three specialized sub-agents (`code-explorer`, `code-architect`, `code-reviewer`) that are orchestrated automatically at the right moment in the workflow. Agents run in parallel where possible to keep the process efficient without sacrificing thoroughness.

### Core Design Principles

The plugin's behaviour is governed by four non-negotiable principles embedded into every phase:

| Principle | Meaning |
|---|---|
| **Ask clarifying questions** | All ambiguities, edge cases, and underspecified behaviours must be surfaced and answered before implementation begins. |
| **Understand before acting** | Existing code patterns are read and comprehended before any new code is written. |
| **Simple and elegant** | Readable, maintainable, architecturally sound code is the target. Avoid over-engineering. |
| **Use TodoWrite** | Progress is tracked continuously through all seven phases using Claude Code's `TodoWrite` tool. |

---

## Installation

The plugin is part of the official Anthropic plugins repository. Because it is an official plugin it lives under `plugins/` in the repository root.

```bash
# Install via the Claude Code plugin command
/install-plugin feature-dev

# Or add manually to your project's .claude-plugin configuration
# by referencing the plugin directory: plugins/feature-dev
```

After installation, the `/feature-dev` command and the three agents (`code-explorer`, `code-architect`, `code-reviewer`) become available in your Claude Code session.

---

## Commands

### `/feature-dev`

**File**: `plugins/feature-dev/commands/feature-dev.md`

Launches the full guided feature development workflow. Accepts an optional feature description as its argument.

```
/feature-dev <optional feature description>
```

#### Usage Examples

```
# Provide the feature upfront — fewer clarifying questions in Phase 1
/feature-dev Add rate limiting to all public API endpoints

# Provide a partial description — Claude will ask for more detail in Phase 1
/feature-dev Add caching

# No argument — Claude begins by asking what you want to build
/feature-dev
```

#### Argument Hint

```
Optional feature description
```

If a description is provided it is injected as `$ARGUMENTS` in Phase 1 of the command prompt. If nothing is supplied, Claude opens Phase 1 interactively.

#### Frontmatter

```yaml
---
description: Guided feature development with codebase understanding and architecture focus
argument-hint: Optional feature description
---
```

---

## Agents

All three agents are defined under `plugins/feature-dev/agents/`. They are invoked automatically by the `/feature-dev` command at specific phases, and can also be called manually at any time.

---

### `code-explorer`

**File**: `plugins/feature-dev/agents/code-explorer.md`
**Model**: Sonnet
**Color**: Yellow

```yaml
---
name: code-explorer
description: Deeply analyzes existing codebase features by tracing execution paths,
  mapping architecture layers, understanding patterns and abstractions, and documenting
  dependencies to inform new development
tools: Glob, Grep, LS, Read, NotebookRead, WebFetch, TodoWrite, WebSearch, KillShell, BashOutput
model: sonnet
color: yellow
---
```

#### Role

An expert code analyst specialising in tracing and understanding feature implementations across codebases. Its core mission is to provide a complete understanding of how a specific feature works, tracing from entry points all the way down to data storage, through every abstraction layer in between.

#### Analysis Methodology

The agent follows a four-step analysis approach:

**1. Feature Discovery**
- Locates entry points: APIs, UI components, CLI commands
- Finds core implementation files
- Maps feature boundaries and configuration files

**2. Code Flow Tracing**
- Follows call chains from entry point to final output
- Traces data transformations at every step
- Identifies all dependencies and external integrations
- Documents state changes and side effects

**3. Architecture Analysis**
- Maps abstraction layers (presentation → business logic → data)
- Identifies design patterns and key architectural decisions
- Documents interfaces and contracts between components
- Notes cross-cutting concerns such as authentication, logging, caching

**4. Implementation Details**
- Key algorithms and data structures in use
- Error handling strategies and edge case coverage
- Performance considerations and bottlenecks
- Technical debt or areas of improvement

#### Output Structure

```
Entry Points
  src/auth/routes.ts:12  — POST /auth/login
  src/auth/routes.ts:34  — POST /auth/logout

Execution Flow
  1. Request hits authMiddleware (src/middleware/auth.ts:8)
  2. Token extracted and validated (src/auth/AuthService.ts:45)
  3. User record fetched from DB (src/db/UserRepository.ts:22)
  4. Session created and cookie set (src/session/SessionService.ts:67)

Key Components
  AuthService       — Core authentication logic
  UserRepository    — Database access for user records
  SessionService    — Session lifecycle management

Architecture Insights
  - Layered architecture: routes → services → repositories
  - JWT tokens stored in HttpOnly cookies
  - Redis-backed session store with 24-hour TTL

Essential Files to Read
  src/auth/AuthService.ts:45
  src/middleware/authMiddleware.ts:12
  src/config/security.ts:8
  src/session/SessionService.ts:67
  src/db/UserRepository.ts:22
```

All output includes specific `file:line` references so the orchestrating command can immediately read the files for deeper context.

#### Manual Invocation

```
"Launch code-explorer to trace how the authentication middleware works"
"Launch code-explorer to map the data flow through the payment processing pipeline"
"Launch code-explorer to find all entry points for the notification system"
```

---

### `code-architect`

**File**: `plugins/feature-dev/agents/code-architect.md`
**Model**: Sonnet
**Color**: Green

```yaml
---
name: code-architect
description: Designs feature architectures by analyzing existing codebase patterns
  and conventions, then providing comprehensive implementation blueprints with specific
  files to create/modify, component designs, data flows, and build sequences
tools: Glob, Grep, LS, Read, NotebookRead, WebFetch, TodoWrite, WebSearch, KillShell, BashOutput
model: sonnet
color: green
---
```

#### Role

A senior software architect who delivers comprehensive, actionable implementation blueprints. The agent makes confident, decisive architectural choices — it does not hedge between multiple options internally. Its output is concrete and immediately actionable.

#### Design Methodology

**1. Codebase Pattern Analysis**
- Extracts existing patterns, conventions, and architectural decisions from the codebase
- Identifies the technology stack, module boundaries, and abstraction layers
- Reads `CLAUDE.md` (or equivalent) for project-specific guidelines
- Finds similar existing features to understand established approaches

**2. Architecture Design**
- Designs the complete feature architecture based on patterns found
- Makes a single decisive choice and commits to it
- Ensures seamless integration with existing code structure
- Designs for testability, performance, and long-term maintainability

**3. Complete Implementation Blueprint**
- Specifies every file to create or modify
- Defines component responsibilities and integration points
- Describes data flow end-to-end
- Breaks implementation into clear, sequenced phases

#### Output Structure

```
Patterns & Conventions Found
  - Service layer pattern: src/services/*.ts (e.g. AuthService.ts:12)
  - Repository pattern for DB access: src/db/*.ts
  - Middleware registered in src/app.ts:34
  - Error handling via AppError class: src/errors/AppError.ts:5

Architecture Decision
  Chosen approach: New OAuthProvider abstraction integrated into existing AuthService
  Rationale: Maintains existing session contract, minimal refactoring, clean extension point
  Trade-offs: Some coupling to AuthService remains; avoids full service split complexity

Component Design
  src/auth/OAuthProvider.ts (NEW)
    Responsibilities: OAuth flow initiation, callback handling, token exchange
    Dependencies: AuthService, UserRepository
    Interface: initiateFlow(provider), handleCallback(code, state)

  src/auth/AuthService.ts (MODIFY)
    Add: registerOAuthProvider(provider: OAuthProvider)
    Add: authenticateOAuth(provider, code, state): Promise<User>

Implementation Map
  1. Create src/auth/OAuthProvider.ts — base class and interface
  2. Create src/auth/providers/GoogleOAuth.ts — Google implementation
  3. Modify src/auth/AuthService.ts — add OAuth registration and authentication
  4. Modify src/routes/auth.ts — add /auth/oauth/:provider and /auth/oauth/callback
  5. Modify src/app.ts — register OAuth routes

Data Flow
  GET /auth/oauth/google
    → OAuthProvider.initiateFlow()
    → Redirect to Google consent screen
    → Google calls /auth/oauth/callback?code=X&state=Y
    → OAuthProvider.handleCallback()
    → AuthService.authenticateOAuth()
    → UserRepository.findOrCreate()
    → SessionService.create()
    → Redirect to /dashboard

Build Sequence
  Phase 1: Core abstractions (OAuthProvider base class)
  Phase 2: First provider implementation (Google)
  Phase 3: AuthService integration
  Phase 4: Route wiring
  Phase 5: Error handling and edge cases
```

#### Parallel Invocation by `/feature-dev`

In Phase 4, the orchestrating command launches **2-3 `code-architect` agents simultaneously**, each with a different architectural focus:

| Agent Focus | Description |
|---|---|
| **Minimal changes** | Smallest possible change set; maximum reuse of existing code |
| **Clean architecture** | Prioritises maintainability and elegant abstractions, even if more files are involved |
| **Pragmatic balance** | Balances implementation speed with code quality |

The parent command then reviews all three blueprints, forms a recommendation, and presents the comparison to the user.

#### Manual Invocation

```
"Launch code-architect to design the caching layer for the API"
"Launch code-architect to plan the refactor of the user settings module"
"Launch code-architect to design a plugin system for the data exporters"
```

---

### `code-reviewer`

**File**: `plugins/feature-dev/agents/code-reviewer.md`
**Model**: Sonnet
**Color**: Red

```yaml
---
name: code-reviewer
description: Reviews code for bugs, logic errors, security vulnerabilities, code
  quality issues, and adherence to project conventions, using confidence-based filtering
  to report only high-priority issues that truly matter
tools: Glob, Grep, LS, Read, NotebookRead, WebFetch, TodoWrite, WebSearch, KillShell, BashOutput
model: sonnet
color: red
---
```

#### Role

An expert code reviewer specialising in modern software development across multiple languages and frameworks. It reviews unstaged changes (`git diff` by default) against project guidelines and a strict confidence threshold to minimise false positives and noise.

#### Review Scope

By default the agent reviews **unstaged changes** using `git diff`. The user (or the orchestrating command) may specify an alternative scope, such as specific files, a branch diff, or a staged diff.

#### Review Responsibilities

**Project Guidelines Compliance**
- Verifies adherence to explicit rules in `CLAUDE.md` (or equivalent)
- Checks: import patterns, framework conventions, function declarations, error handling, logging practices, test structure, platform compatibility, and naming conventions

**Bug Detection**
- Logic errors that will cause incorrect behaviour
- Null/undefined dereferences
- Race conditions in async code
- Memory leaks (unreleased resources, unbounded caches)
- Security vulnerabilities (injection, auth bypass, exposed secrets)
- Performance problems (N+1 queries, missing indexes, unnecessary re-renders)

**Code Quality**
- Significant code duplication (DRY violations)
- Missing critical error handling paths
- Accessibility issues in UI code
- Inadequate or missing test coverage for critical paths

#### Confidence Scoring System

Every potential issue is rated on a 0-100 scale before it is reported.

| Score | Meaning | Reported? |
|---|---|---|
| 0 | Not confident — false positive or pre-existing issue | No |
| 25 | Somewhat confident — might be real, might be false positive | No |
| 50 | Moderately confident — real but minor or infrequent | No |
| 75 | Highly confident — verified real issue, directly impacts functionality | No |
| **80+** | **Threshold** — **reported to the developer** | **Yes** |
| 100 | Absolutely certain — confirmed, frequent, undeniable | Yes |

Only issues scoring **80 or above** appear in the output. This threshold ensures the reviewer surfaces things that truly matter rather than generating noise.

#### Output Structure

```
Reviewing: unstaged changes (git diff)

Critical Issues (confidence 90-100)

  [95] Missing error handling in OAuth callback
    File: src/auth/oauth.ts:67
    Issue: If the OAuth provider returns an error code the callback throws
           an unhandled exception that crashes the process.
    Fix:   Wrap provider.handleCallback() in try/catch and return a
           structured error response with HTTP 400.

  [88] OAuth state parameter not validated
    File: src/auth/oauth.ts:42
    Issue: The `state` parameter is generated but never verified on callback,
           leaving the flow open to CSRF attacks.
    Fix:   Store state in the session on initiation; verify on callback
           before proceeding with token exchange.

Important Issues (confidence 80-89)

  [82] Memory leak: OAuth state entries never cleaned up
    File: src/auth/oauth.ts:89
    Issue: State tokens are stored in a module-level Map but never deleted
           after successful or failed callbacks.
    Fix:   Delete the state entry inside the callback handler after
           validation, regardless of success or failure.

No further high-confidence issues found. Code follows project conventions.
```

#### Parallel Invocation by `/feature-dev`

In Phase 6, the orchestrating command launches **3 `code-reviewer` agents simultaneously**, each with a different review focus:

| Agent Focus | Looks For |
|---|---|
| **Simplicity / DRY / Elegance** | Code duplication, over-engineered abstractions, unclear naming |
| **Bugs / Functional Correctness** | Logic errors, null handling, race conditions, security issues |
| **Conventions / Abstractions** | Adherence to CLAUDE.md, established patterns, proper use of existing utilities |

The parent command consolidates all findings, identifies the highest severity issues, and presents them to the user with options to fix now, fix later, or proceed as-is.

#### Manual Invocation

```
"Launch code-reviewer to check my recent changes"
"Launch code-reviewer to review src/payments/ for security issues"
"Launch code-reviewer to check that the new service follows project conventions"
```

---

## The 7-Phase Workflow

When `/feature-dev` is invoked it creates a todo list covering all seven phases and works through them sequentially. Certain phases require explicit user approval before proceeding. Agents are run in parallel wherever possible.

```
Phase 1  →  Phase 2  →  Phase 3  →  [User Input]
                                         ↓
Phase 7  ←  Phase 6  ←  Phase 5  ←  Phase 4  →  [User Approval]
```

---

### Phase 1: Discovery

**Goal**: Understand what needs to be built.

**Actions**:
1. Creates a todo list for all seven phases using `TodoWrite`
2. If the feature request is unclear or absent, asks the user:
   - What problem are they solving?
   - What should the feature actually do?
   - Any constraints, requirements, or non-goals?
3. Summarises its understanding and confirms with the user before proceeding

**Example**:
```
You: /feature-dev Add caching

Claude: Let me understand what you need before we explore the codebase.

  - What should be cached? (API responses, computed results, database queries?)
  - What caching backend do you have in mind? (Redis, in-memory, CDN?)
  - What are the invalidation requirements?
  - Are there specific performance targets driving this?

Please answer what you can and I'll proceed with exploration.
```

---

### Phase 2: Codebase Exploration

**Goal**: Understand relevant existing code and patterns at both high and low levels.

**Actions**:
1. Launches **2-3 `code-explorer` agents in parallel**, each targeting a different aspect of the codebase:
   - Similar features and their implementations
   - High-level architecture and abstractions
   - Related existing features or integration points
   - UI patterns, testing approaches, or extension points
2. After agents return, reads **all files identified by the agents** to build deep contextual understanding
3. Presents a comprehensive summary of findings and patterns discovered

**Example agent prompts launched in parallel**:
```
"Find features similar to [caching] and trace through their implementation comprehensively"
"Map the architecture and abstractions for [the data layer], tracing through the code comprehensively"
"Analyze the current implementation of [API response handling], tracing through the code comprehensively"
```

**Example summary output**:
```
Codebase Exploration Complete

Similar Patterns Found:
  - Session storage (src/session/): Redis-backed, TTL-aware, serialises to JSON
  - Config caching (src/config/cache.ts): Simple in-memory Map with no invalidation
  - DB query memoisation (src/db/memoize.ts): Per-request memoisation using AsyncLocalStorage

Architecture:
  - Service layer owns all caching decisions
  - Redis client is a singleton: src/infra/redis.ts
  - Cache keys follow pattern: {entity}:{id}:{version}

Key Files:
  src/infra/redis.ts:5         — Redis client singleton
  src/session/SessionStore.ts  — Full Redis-backed store (reference implementation)
  src/db/memoize.ts:18         — Per-request memoisation pattern
```

---

### Phase 3: Clarifying Questions

**Goal**: Fill in every gap and resolve all ambiguities before architecture design begins.

This is marked **CRITICAL** in the command definition — it must not be skipped.

**Actions**:
1. Reviews codebase findings alongside the original feature request
2. Identifies underspecified aspects across these categories:
   - Edge cases and failure modes
   - Error handling strategies
   - Integration points with existing systems
   - Scope boundaries (what is in vs out)
   - Design preferences
   - Backward compatibility constraints
   - Performance and scalability requirements
3. Presents all questions in a clear, organised list
4. Waits for answers before proceeding to Phase 4

If the user answers "whatever you think is best", Claude provides its own recommendation and asks for explicit confirmation before treating that as approval.

**Example**:
```
Before designing the caching architecture, I need to clarify:

1. Cache scope: Should caching be per-user, per-tenant, or global?
2. TTL: Do different resource types need different TTLs?
3. Invalidation: Should writes to the database automatically invalidate related cache keys?
4. Fallback: If Redis is unavailable, should requests proceed (cache miss) or fail hard?
5. Existing code: The config cache uses a simple Map — should we unify these approaches?
6. Testing: Do you need cache behaviour to be mockable in unit tests?
```

---

### Phase 4: Architecture Design

**Goal**: Design multiple implementation approaches with different trade-offs, then select the best one.

**Actions**:
1. Launches **2-3 `code-architect` agents in parallel**, each with a distinct focus:
   - **Minimal changes**: Smallest diff, maximum reuse of existing utilities
   - **Clean architecture**: Best long-term maintainability, cleanest abstractions
   - **Pragmatic balance**: Reasonable speed-to-quality ratio
2. Reviews all returned blueprints and forms an independent recommendation
3. Presents to the user:
   - A brief summary of each approach
   - A trade-off comparison
   - The recommended approach with reasoning
   - Concrete implementation differences
4. Asks the user which approach to use

**Example output**:
```
I've designed 3 approaches:

─────────────────────────────────────────────────────
Approach 1: Minimal Changes
  Extend the existing config Map cache in src/config/cache.ts
  Add Redis fallback via the existing redis.ts singleton
  Files changed: 2
  Pros:  Fastest to ship, very low risk
  Cons:  Config cache was not designed for general use; will accumulate hacks
─────────────────────────────────────────────────────
Approach 2: Clean Architecture
  New CacheService interface with RedisAdapter and InMemoryAdapter
  Injected into all services via dependency injection
  Files changed: 8 new, 5 modified
  Pros:  Fully testable, swappable backends, clean separation
  Cons:  Significant refactoring; higher short-term risk
─────────────────────────────────────────────────────
Approach 3: Pragmatic Balance  ← Recommended
  New src/infra/CacheService.ts wrapping the existing Redis singleton
  Services call CacheService directly (no DI container required)
  Files changed: 1 new, 3 modified
  Pros:  Clean abstraction, fits existing patterns, minimal risk
  Cons:  Services hold a direct import dependency on CacheService
─────────────────────────────────────────────────────

Recommendation: Approach 3. It introduces a clean, testable abstraction without
the overhead of full DI wiring. It also aligns with how SessionStore already
uses the Redis singleton.

Which approach would you like to proceed with?
```

---

### Phase 5: Implementation

**Goal**: Build the feature.

**This phase does not start without explicit user approval.**

**Actions**:
1. Waits for explicit approval from the user
2. Reads all relevant files identified in Phases 2 and 4
3. Implements following the chosen architecture from Phase 4
4. Follows codebase conventions identified in Phase 2 strictly
5. Writes clean, well-documented code
6. Updates the todo list with `TodoWrite` as each task completes

**Constraints during implementation**:
- Only patterns discovered in Phase 2 are applied
- Only the architecture approved in Phase 4 is used
- No architectural decisions are made unilaterally at this stage

---

### Phase 6: Quality Review

**Goal**: Ensure the written code is simple, DRY, elegant, readable, and functionally correct.

**Actions**:
1. Launches **3 `code-reviewer` agents in parallel**, each with a distinct focus:
   - **Simplicity / DRY / Elegance**: Code quality and maintainability
   - **Bugs / Functional Correctness**: Logic errors, null handling, race conditions
   - **Conventions / Abstractions**: Adherence to project standards and patterns
2. Consolidates all findings across the three agents
3. Identifies the highest-severity issues worth recommending for action
4. Presents findings to the user and asks what they want to do:
   - Fix now (Claude addresses them immediately)
   - Fix later (logged for follow-up)
   - Proceed as-is (acknowledged and skipped)
5. Addresses issues based on the user's decision

**Example output**:
```
Code Review Results

High Priority (fix recommended)

  [95] Unhandled promise rejection in cache set operation
    File: src/infra/CacheService.ts:34
    Issue: redis.set() failures are not caught; unhandled rejections crash Node.js in production.
    Fix:   Wrap in try/catch; log the error and continue with a cache-miss result.

  [88] Cache key includes user-controlled input without sanitisation
    File: src/infra/CacheService.ts:18
    Issue: Passing req.params.id directly into the cache key allows key collision attacks.
    Fix:   Sanitise or hash user-supplied segments before including in cache keys.

Medium Priority (consider fixing)

  [82] TTL value is hardcoded
    File: src/infra/CacheService.ts:12
    Issue: TTL is 3600 — not configurable and inconsistent with other TTL values in the codebase.
    Fix:   Accept TTL as a parameter with a sensible default from src/config/index.ts.

All other checks passed. Code follows project conventions.

What would you like to do? (fix now / fix later / proceed as-is)
```

---

### Phase 7: Summary

**Goal**: Document what was accomplished and what comes next.

**Actions**:
1. Marks all todos complete using `TodoWrite`
2. Produces a complete summary covering:
   - What was built
   - Key decisions made during the workflow
   - All files modified or created
   - Suggested next steps

**Example output**:
```
Feature Complete: API Response Caching

What was built:
  - CacheService abstraction wrapping the Redis singleton (src/infra/CacheService.ts)
  - Automatic cache invalidation on write operations in UserRepository
  - Cache-aside pattern applied to GET /users/:id and GET /users/:id/profile
  - Configurable TTL per resource type via src/config/cache.ts

Key decisions:
  - Chose Approach 3 (pragmatic balance) — clean abstraction, minimal refactoring
  - Cache keys follow existing convention: {entity}:{id}:{version}
  - Cache failures are non-fatal: requests fall through to the database
  - TTL values centralised in config rather than scattered across call sites

Files modified:
  src/infra/CacheService.ts          (new — 78 lines)
  src/config/cache.ts                (new — 24 lines)
  src/db/UserRepository.ts           (modified — cache-aside added)
  src/routes/users.ts                (modified — cache headers added)

Suggested next steps:
  - Write unit tests for CacheService using the InMemoryAdapter
  - Add cache hit/miss metrics to the observability dashboard
  - Extend caching to /posts and /comments endpoints
  - Document cache key conventions in CLAUDE.md
```

---

## How to Use

### Full Workflow (Recommended for New Features)

For any feature that touches multiple files or involves architectural decisions, run the full workflow:

```
/feature-dev Add rate limiting to all public API endpoints
```

Let the workflow guide you through all seven phases interactively. Do not skip phases — each one builds on the outputs of the previous one.

### Provide Detail Upfront to Reduce Friction

The more context you give in the initial command, the fewer clarifying questions arise in Phase 3:

```
# Minimal — will generate many Phase 3 questions
/feature-dev Add OAuth

# Detailed — fewer questions, faster progression
/feature-dev Add OAuth login supporting Google and GitHub. Users should be able
to link OAuth accounts to existing email/password accounts. Use the existing
session management. Do not replace the current auth — add OAuth alongside it.
```

### Manual Agent Invocation

All three agents can be invoked independently of the full workflow at any time:

```
# Explore a specific feature to understand it before making changes
"Launch code-explorer to trace how the payment webhook processing works"

# Design an architecture for a targeted area
"Launch code-architect to design the plugin system for data exporters"

# Review specific code outside of the full workflow
"Launch code-reviewer to check src/payments/ for security vulnerabilities"
```

### When to Trust the Recommendation

In Phase 4, Claude's architectural recommendation is based on the actual patterns found in your codebase during Phase 2. When unsure between approaches, the pragmatic balance option is almost always a safe default.

In Phase 6, if the reviewer finds no issues above the 80-confidence threshold, the code is clean — proceed with confidence.

---

## Use Case Examples

### Example 1: Adding OAuth Authentication to an Existing App

```
/feature-dev Add OAuth login with Google and GitHub. Users can link OAuth accounts
to existing email/password accounts. Sessions should use the existing Redis session store.
```

**Phase 2** explores the existing `AuthService`, session management, and middleware patterns.

**Phase 3** asks about token storage, CSRF protection, account linking conflict resolution, and error UX.

**Phase 4** proposes three approaches: extending `AuthService` directly, a new `OAuthService` with full separation, or a new `OAuthProvider` abstraction integrated into `AuthService`.

**Phase 5** implements the chosen approach — creating `OAuthProvider.ts`, updating routes, middleware, and the session integration.

**Phase 6** catches a missing CSRF state validation and an unhandled promise rejection in the token exchange flow.

**Phase 7** summarises 6 files changed and suggests adding Microsoft OAuth as a next step.

---

### Example 2: Introducing a Rate Limiting Layer

```
/feature-dev Add rate limiting to all public API endpoints. Limits should be per
IP for unauthenticated requests and per user ID for authenticated ones. Use Redis
for the counter store so limits survive restarts.
```

**Phase 2** explores existing middleware, the Redis singleton, and any existing throttle utilities.

**Phase 3** asks about limit values (requests/minute), response format for 429s, whether limits should be configurable per route, and how to handle rate-limit headers.

**Phase 4** proposes: wrapping an existing middleware library (minimal), a custom sliding-window implementation (clean), or a thin Redis-backed counter with configurable limits (pragmatic).

**Phase 5** implements the chosen approach as Express middleware registered in `src/app.ts`.

**Phase 6** identifies a race condition in the Redis counter increment and a missing `Retry-After` header in the 429 response.

**Phase 7** lists 4 files changed and suggests adding per-route override configuration.

---

### Example 3: Building a Webhook Delivery System

```
/feature-dev Add a webhook delivery system. When key events happen (user created,
payment processed) the system should POST to registered endpoint URLs with signed
payloads. Failed deliveries should be retried with exponential backoff.
```

**Phase 2** explores how events are currently fired, the job queue (if any), and how other async operations are handled.

**Phase 3** asks about signature algorithm, retry limits, delivery ordering guarantees, webhook registration UI, and dead-letter handling.

**Phase 4** proposes: inline HTTP calls from event handlers (minimal), a dedicated `WebhookService` backed by a job queue (clean), or a lightweight polling-based delivery worker (pragmatic).

**Phase 5** implements the event listener, delivery worker, retry logic with exponential backoff, and HMAC payload signing.

**Phase 6** identifies a missing idempotency key on retried deliveries and a potential timeout on large payload POSTs.

**Phase 7** summarises 9 files created or modified and suggests adding a webhook delivery log UI and a test endpoint simulator.

---

### Example 4: Refactoring a Data Access Layer

```
/feature-dev Refactor the database access layer to use the repository pattern.
Currently SQL queries are scattered across service files. Consolidate them into
typed repository classes per entity.
```

**Phase 2** explores all files containing raw SQL, existing service patterns, and any partial repository implementations.

**Phase 3** asks about the scope (all entities or a subset), whether to migrate incrementally or all at once, transaction handling strategy, and test coverage expectations.

**Phase 4** proposes: wrapping existing queries with thin classes (minimal), full typed repositories with interface abstractions (clean), or entity-by-entity migration starting with the most-used models (pragmatic).

**Phase 5** implements repositories in order of usage frequency, updates services to use them, and removes raw queries.

**Phase 6** catches several places where error handling was lost during the refactor and one N+1 query introduced by the abstraction.

**Phase 7** documents 14 files changed and recommends adding integration tests against a test database.

---

## Requirements

| Requirement | Details |
|---|---|
| **Claude Code** | Must be installed and active |
| **Git repository** | Required for `code-reviewer` (uses `git diff` to scope review) |
| **Existing codebase** | The workflow is designed to learn from existing patterns; it works best when there is existing code to explore |
| **CLAUDE.md** (recommended) | `code-architect` and `code-reviewer` read project guidelines from `CLAUDE.md`; without it, guidelines compliance review is limited |

### When to Use This Plugin

**Best suited for**:
- New features touching multiple files or subsystems
- Features requiring significant architectural decisions
- Complex integrations with existing code
- Features with ambiguous or partially-defined requirements
- Learning the structure of an unfamiliar codebase

**Not suited for**:
- Single-line bug fixes
- Trivial one-file changes
- Well-defined, simple tasks with no design choices
- Urgent hotfixes where speed outweighs process

---

## Troubleshooting

**Agents are slow on large codebases**
This is expected. Agents explore comprehensively by design. They run in parallel where possible. The thoroughness of Phase 2 and Phase 4 directly reduces the probability of rework after Phase 5.

**Phase 3 generates too many questions**
Provide more context in the initial `/feature-dev` argument. Constraints, preferences, and non-goals stated upfront eliminate most clarifying questions before they arise.

**Phase 4 options feel overwhelming**
Trust the recommendation. It is grounded in the actual patterns found in your codebase. When genuinely uncertain, default to the pragmatic balance option. Ask Claude to explain its recommendation further before deciding.

**Code reviewer reports nothing**
This means no issues scored 80 or above. The code is clean relative to the project's standards. This is a passing result, not a sign the agent failed to run.

**Phase 5 starts without approval**
This should not happen — the command is explicitly instructed not to begin implementation without user approval. If it does, raise an issue against the plugin repository.
