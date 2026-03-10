# Context7 Plugin

## Overview

| Field       | Value                                  |
|-------------|----------------------------------------|
| Name        | context7                               |
| Author      | Upstash                                |
| Type        | External Plugin                        |
| MCP Type    | Command                                |
| MCP Command | `npx -y @upstash/context7-mcp`         |

The Context7 plugin gives Claude direct access to up-to-date, version-specific library documentation and code examples pulled straight from source repositories. Rather than relying on training data that may be outdated, Context7 fetches real documentation at the time of your request — so Claude always works with accurate API references, correct method signatures, and current code samples.

This is especially valuable when working with fast-moving libraries where APIs change frequently between versions.

---

## Installation

```bash
claude plugin add context7
```

Context7 runs as a local command via `npx`, so no separate server or account is required. Node.js must be available on your system.

---

## Configuration

Context7 requires no mandatory environment variables for basic usage. The plugin runs the MCP server locally via `npx` and proxies documentation requests to the Upstash Context7 service.

### Optional Environment Variables

| Variable                  | Required | Description                                              |
|---------------------------|----------|----------------------------------------------------------|
| `CONTEXT7_API_KEY`        | No       | API key for higher rate limits (available at context7.com) |
| `DEFAULT_MINIMUM_TOKENS`  | No       | Minimum token count for documentation results (default: 10000) |

### Obtaining an API Key (Optional)

1. Visit [context7.com](https://context7.com) and sign up for an account.
2. Navigate to your dashboard and generate an API key.
3. Export it in your environment:

```bash
export CONTEXT7_API_KEY="your_key_here"
```

Without a key, Context7 still works but may be subject to lower rate limits.

---

## Available Tools

| Tool                    | Description                                                         |
|-------------------------|---------------------------------------------------------------------|
| `resolve-library-id`    | Resolve a library name to its canonical Context7 library ID         |
| `get-library-docs`      | Fetch documentation for a library, optionally scoped to a topic     |

### Tool Details

**`resolve-library-id`**
- Input: a plain-language library name (e.g., `"react"`, `"prisma"`, `"fastapi"`)
- Output: the canonical Context7 library ID used for subsequent doc lookups

**`get-library-docs`**
- Input: a Context7 library ID, optional topic filter, optional token count
- Output: structured documentation text with code examples from the library's source repository

---

## How to Use

Context7 works best when you tell Claude which library and version you are working with. Claude will automatically call `resolve-library-id` and then `get-library-docs` to retrieve fresh documentation before answering.

Effective prompts include the phrase "use context7" to trigger doc fetching explicitly:

- "How do I use `useEffect` with cleanup in React 18? Use context7."
- "Show me how to define a Prisma schema with a many-to-many relation. Use context7."
- "What is the correct way to create a streaming response in FastAPI? Use context7."
- "How does Zustand's `persist` middleware work? Use context7."

You can also specify a version:

- "Show me the Drizzle ORM `select` API for version 0.30. Use context7."

---

## Use Case Examples

### Example 1: Avoiding Outdated API Errors

You are building with Next.js 15 and ask:

> "How do I use the new `use` hook for data fetching in Next.js 15? Use context7."

Claude calls Context7, pulls the current Next.js 15 docs on the `use` hook, and provides a working code example using the actual current API — not a pattern from an older version that may have changed.

### Example 2: Library Migration

You are migrating from one version of a library to another:

> "What changed in React Query v5 compared to v4? Specifically around `useQuery` options. Use context7."

Claude fetches the v5 migration guide from the TanStack Query repository and gives you a side-by-side comparison of the changed options, with examples for each.

### Example 3: Unfamiliar Library Onboarding

You are picking up an unfamiliar library for the first time:

> "I need to set up Hono.js with middleware for JWT auth and CORS on Bun. Show me a complete working setup. Use context7."

Claude resolves the Hono library ID, fetches relevant sections of the Hono docs covering middleware, JWT, and CORS, then produces a complete, accurate boilerplate based on the actual current Hono API.

---

## Requirements

- Node.js 18+ installed and available on your `PATH` (required to run `npx`)
- Claude Code with plugin support enabled
- Internet access to reach Upstash Context7 documentation endpoints
- No Asana or third-party accounts required for basic use
