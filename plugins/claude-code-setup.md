# claude-code-setup

**Version**: 1.0.0
**Author**: Anthropic (support@anthropic.com)
**Type**: Official Plugin (`plugins/`)
**Repository**: `plugins/claude-code-setup`

---

## Overview

`claude-code-setup` is an official Anthropic plugin that scans your codebase and produces tailored Claude Code automation recommendations. Rather than presenting a generic list of features, it reads your project's structure, dependencies, configuration files, and toolchain, then surfaces the top 1-2 highest-value automations in each of five categories: MCP Servers, Skills, Hooks, Subagents, and Slash Commands.

The plugin is entirely **read-only**. It never creates or modifies files. Its output is a structured report you can act on yourself, or hand back to Claude with an instruction like "set up the hooks you just recommended."

This makes it an ideal first step when onboarding a project to Claude Code, or whenever a codebase evolves and you want to reassess what automations would help most.

---

## Installation

```bash
claude plugin add claude-code-setup
```

After installation, the skill becomes immediately available in any project. No additional configuration is required.

To verify the plugin is active:

```bash
/plugin list
```

---

## Skills

### `claude-automation-recommender`

**Description**: Analyzes a codebase and recommends the top 1-2 Claude Code automations per category. Reads project structure, dependency manifests, config files, and source patterns to produce context-aware recommendations.

**Tools used**: `Read`, `Glob`, `Grep`, `Bash`

**Invocation**: Both user and Claude can invoke this skill. Claude will invoke it automatically when it detects questions about Claude Code setup, workflow optimization, or onboarding.

**Output behavior**: Produces a structured markdown report. Recommends at most 1-2 items per category to avoid overwhelming the developer. If the user asks for a specific category (e.g., "what hooks should I use?"), the skill shifts to focused mode and returns 3-5 recommendations for that category.

**Read-only guarantee**: The skill explicitly states it does not create or modify any files. All recommendations must be implemented separately.

---

#### Skill Frontmatter

The skill is defined at:

```
plugins/claude-code-setup/skills/claude-automation-recommender/SKILL.md
```

Effective frontmatter:

```yaml
---
name: claude-automation-recommender
description: Analyze a codebase and recommend Claude Code automations (hooks, subagents,
  skills, plugins, MCP servers). Use when user asks for automation recommendations,
  wants to optimize their Claude Code setup, mentions improving Claude Code workflows,
  asks how to first set up Claude Code for a project, or wants to know what Claude
  Code features they should use.
tools: Read, Glob, Grep, Bash
---
```

---

#### Reference Files

The skill ships with five reference documents that it consults during analysis:

| File | Purpose |
|------|---------|
| `references/mcp-servers.md` | Catalog of MCP servers with detection signals and use cases |
| `references/hooks-patterns.md` | Hook configurations for formatting, linting, type checking, protection, and notifications |
| `references/skills-reference.md` | Custom skill templates with full SKILL.md examples |
| `references/subagent-templates.md` | Subagent definitions with model selection and tool access guidance |
| `references/plugins-reference.md` | Official plugin catalog with codebase-to-plugin mapping |

---

## How to Use

### Natural Language Invocation

Trigger the skill by describing what you want. The skill activates on phrases like:

```
"recommend automations for this project"
"help me set up Claude Code"
"what hooks should I use?"
"how should I configure Claude Code for this codebase?"
"what MCP servers make sense here?"
"optimize my Claude Code setup"
```

### Focused Category Requests

If you only want recommendations for one category, ask directly:

```
"what MCP servers should I add?"
"suggest some hooks for this TypeScript project"
"what subagents would help with this codebase?"
"are there any skills I should create?"
```

In focused mode the skill returns 3-5 options instead of the usual 1-2.

### After Receiving Recommendations

The report ends with two prompts you can act on:

```
"Want more? Ask for additional recommendations for any specific category."
"Want help implementing any of these? Just ask and I can help you set up any of the recommendations above."
```

Pass any recommendation back to Claude to implement it:

```
"Set up the Prettier hook you recommended"
"Create the security-reviewer subagent"
"Add the context7 MCP server to this project"
```

---

## What the Skill Analyzes

Before generating recommendations, the skill runs a structured codebase analysis phase. It looks for the following signals:

### Phase 1: Codebase Detection

```bash
# Detect runtime and package manager
ls -la package.json pyproject.toml Cargo.toml go.mod pom.xml 2>/dev/null
cat package.json 2>/dev/null | head -50

# Find framework and key library dependencies
cat package.json 2>/dev/null | grep -E '"(react|vue|angular|next|express|fastapi|django|prisma|supabase|stripe)"'

# Check for existing Claude Code configuration
ls -la .claude/ CLAUDE.md 2>/dev/null

# Understand project structure
ls -la src/ app/ lib/ tests/ components/ pages/ api/ 2>/dev/null
```

### Detection Signal Table

| Category | Signals Detected | Informs |
|----------|-----------------|---------|
| Language/Runtime | `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml` | Hooks, MCP servers |
| Frontend stack | React, Vue, Angular, Next.js imports | Playwright MCP, frontend skills |
| Backend stack | Express routes, FastAPI paths, Django views | API documentation tools |
| Database | Prisma, Supabase, raw SQL patterns | Database MCP servers |
| External APIs | Stripe, OpenAI, AWS SDK dependencies | context7 MCP |
| Testing | Jest, pytest, Playwright config files | Test runner hooks, test-writer subagent |
| CI/CD | `.github/workflows/`, CircleCI config | GitHub MCP server |
| Issue tracking | Linear references, Jira patterns | Issue tracker MCP |
| Documentation | OpenAPI specs, JSDoc, docstrings | Documentation skills |

---

## Recommendation Categories

### MCP Servers

MCP servers extend Claude's capabilities by connecting to external tools, databases, APIs, and services. The skill recommends them when it detects matching dependencies or project patterns.

| Signal Detected | Recommended MCP Server |
|----------------|----------------------|
| Popular npm/PyPI packages | **context7** - Live documentation lookup |
| React, Vue, or Next.js project | **Playwright** - Browser automation and UI testing |
| `@supabase/supabase-js` dependency | **Supabase MCP** - Direct database and auth operations |
| `pg` or `postgres` dependency | **PostgreSQL MCP** - Query and schema management |
| GitHub remote URL | **GitHub MCP** - Issues, PRs, and Actions |
| `@aws-sdk/*` packages | **AWS MCP** - Cloud resource management |
| `@sentry/*` packages | **Sentry MCP** - Error investigation |
| Slack webhook URLs or SDK | **Slack MCP** - Team notifications |
| `docker-compose.yml` present | **Docker MCP** - Container management |
| Long-running project context | **Memory MCP** - Cross-session persistence |

**Team sharing tip**: Commit `.mcp.json` into your repository so every team member gets the same MCP server configuration automatically.

```json
// .mcp.json (committed to repo)
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

**Debugging**: Use `claude --mcp-debug` to diagnose configuration problems.

---

### Skills

Skills are packaged instructions, workflows, and reference files stored in `.claude/skills/<name>/SKILL.md`. They can be invoked by the user with `/skill-name`, by Claude automatically when relevant, or restricted to one invoker.

#### Invocation Control

| Frontmatter Setting | User Can Invoke | Claude Can Invoke | Use For |
|--------------------|----------------|------------------|---------|
| (default, omit both) | Yes | Yes | General-purpose skills |
| `disable-model-invocation: true` | Yes | No | Side effects (deploy, commit, send notifications) |
| `user-invocable: false` | No | Yes | Background knowledge Claude applies automatically |

#### Skills Available via Official Plugins

The skill will recommend installing a plugin when a pre-built skill exists for detected patterns:

| Signal Detected | Skill | Plugin to Install |
|----------------|-------|------------------|
| Building Claude Code plugins | `skill-development` | `plugin-dev` |
| Git commit workflows | `commit`, `commit-push-pr` | `commit-commands` |
| React/Vue/Angular frontend | `frontend-design` | `frontend-design` |
| Writing automation rules | `writing-rules` | `hookify` |
| Feature planning workflows | `feature-dev` | `feature-dev` |

#### Custom Skills the Recommender May Suggest

For project-specific needs, the skill generates SKILL.md starters you can drop into `.claude/skills/`:

**`api-doc`** - OpenAPI documentation generator

```
.claude/skills/api-doc/
├── SKILL.md
└── openapi-template.yaml
```

```yaml
---
name: api-doc
description: Generate OpenAPI documentation for an endpoint. Use when documenting API routes.
---

Generate OpenAPI documentation for the endpoint at $ARGUMENTS.

Use the template in [openapi-template.yaml](openapi-template.yaml) as the structure.

1. Read the endpoint code
2. Extract path, method, parameters, request/response schemas
3. Fill in the template with actual values
4. Output the completed YAML
```

**`gen-test`** - Test generator matching project conventions

```yaml
---
name: gen-test
description: Generate tests for a file following project conventions
disable-model-invocation: true
---

Generate tests for: $ARGUMENTS

Reference these examples for the expected patterns:
- Unit tests: [examples/unit-test.ts](examples/unit-test.ts)
- Integration tests: [examples/integration-test.ts](examples/integration-test.ts)

1. Analyze the source file
2. Identify functions/methods to test
3. Generate tests matching project conventions
4. Place in appropriate test directory
```

**`create-migration`** - Database migration with validation script

```yaml
---
name: create-migration
description: Create a database migration file
disable-model-invocation: true
allowed-tools: Read, Write, Bash
---

Create a migration for: $ARGUMENTS

1. Generate migration file in `migrations/` with timestamp prefix
2. Include up and down functions
3. Run validation: `bash scripts/validate-migration.sh`
4. Report any issues found
```

**`project-conventions`** - Background knowledge Claude applies when writing code

```yaml
---
name: project-conventions
description: Code style and patterns for this project. Apply when writing or reviewing code.
user-invocable: false
---

## Naming Conventions
- React components: PascalCase
- Utilities: camelCase
- Constants: UPPER_SNAKE_CASE
- Files: kebab-case

## Patterns
- Use `Result<T, E>` for fallible operations, not exceptions
- All API responses use `{ data, error, meta }` shape

## Forbidden
- No `any` types
- No `console.log` in production code
- No synchronous file I/O
```

**`pr-check`** - PR review against a project-specific checklist

```yaml
---
name: pr-check
description: Review PR against project checklist
disable-model-invocation: true
context: fork
---

## PR Context
- Diff: !`gh pr diff`
- Description: !`gh pr view`

Review against [checklist.md](checklist.md).

For each item, mark ✅ or ❌ with explanation.
```

---

### Hooks

Hooks run shell commands automatically in response to Claude Code events. The skill recommends hooks when it detects relevant configuration files or project patterns.

Hooks are defined in `.claude/settings.json`:

```
.claude/
└── settings.json
```

#### Auto-Formatting Hooks

| Detected Config | Formatter | Recommended Hook Event |
|----------------|-----------|----------------------|
| `.prettierrc`, `prettier.config.js` | Prettier | `PostToolUse` on Edit/Write |
| `.eslintrc`, `eslint.config.js` | ESLint | `PostToolUse` on Edit/Write |
| `pyproject.toml` with `[tool.black]` | Black + isort | `PostToolUse` on Edit/Write |
| `ruff.toml` or `[tool.ruff]` in pyproject | Ruff | `PostToolUse` on Edit/Write |
| `go.mod` present | gofmt | `PostToolUse` on Edit/Write |
| `Cargo.toml` present | rustfmt | `PostToolUse` on Edit/Write |

**Example: Prettier auto-format hook**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write \"$CLAUDE_TOOL_INPUT_PATH\" 2>/dev/null || true"
          }
        ]
      }
    ]
  }
}
```

**Example: Ruff lint + format hook (Python)**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "ruff check --fix \"$CLAUDE_TOOL_INPUT_PATH\" && ruff format \"$CLAUDE_TOOL_INPUT_PATH\" 2>/dev/null || true"
          }
        ]
      }
    ]
  }
}
```

#### Type Checking Hooks

| Detected Config | Type Checker | Hook |
|----------------|-------------|------|
| `tsconfig.json` | TypeScript (`tsc`) | `PostToolUse` on Edit |
| `mypy.ini` or pyproject with mypy | mypy | `PostToolUse` on Edit |
| `pyrightconfig.json` | pyright | `PostToolUse` on Edit |

**Example: TypeScript type checking hook**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npx tsc --noEmit 2>&1 | head -20 || true"
          }
        ]
      }
    ]
  }
}
```

#### Protection Hooks

| Detected Files | Protection Applied |
|---------------|-------------------|
| `.env`, `.env.local`, `.env.production` | Block Edit/Write to environment files |
| `credentials.json`, `secrets.yaml` | Block Edit/Write to secret files |
| `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` | Block direct edits to lock files |
| `Cargo.lock`, `poetry.lock`, `Pipfile.lock` | Block direct edits to lock files |

**Example: Block .env file edits**

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "if echo \"$CLAUDE_TOOL_INPUT_PATH\" | grep -qE '\\.(env|env\\.local|env\\.production)$'; then echo 'Blocked: do not edit environment files directly' && exit 1; fi"
          }
        ]
      }
    ]
  }
}
```

#### Test Runner Hooks

| Detected Config | Test Framework | Hook |
|----------------|---------------|------|
| `jest.config.js` or `jest` in `package.json` | Jest | `PostToolUse` run related tests |
| `pytest.ini` or `pyproject.toml` with pytest | pytest | `PostToolUse` run related tests |

**Example: Run related Jest tests after edit**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "npx jest --findRelatedTests \"$CLAUDE_TOOL_INPUT_PATH\" --passWithNoTests 2>&1 | tail -10 || true"
          }
        ]
      }
    ]
  }
}
```

#### Notification Hooks

| Matcher | Triggers When | Recommended Use |
|---------|--------------|----------------|
| `permission_prompt` | Claude needs permission for a tool | Play alert sound or desktop notification |
| `idle_prompt` | Claude has been waiting 60+ seconds | Alert that Claude needs your input |
| `auth_success` | Authentication succeeds | Log or confirm auth events |

**Example: macOS idle notification**

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "idle_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude is waiting for input\" with title \"Claude Code\"'"
          }
        ]
      },
      {
        "matcher": "permission_prompt",
        "hooks": [
          {
            "type": "command",
            "command": "afplay /System/Library/Sounds/Ping.aiff"
          }
        ]
      }
    ]
  }
}
```

---

### Subagents

Subagents are specialized Claude instances defined in `.claude/agents/<name>.md`. They run with their own context window, system prompt, and tool access. The recommender suggests subagents when it detects patterns that benefit from specialized, parallel review or analysis.

```
.claude/
└── agents/
    ├── code-reviewer.md
    ├── security-reviewer.md
    └── test-writer.md
```

#### Model Selection

| Model | Best For |
|-------|----------|
| `haiku` | Simple, repetitive checks — fast and cheap |
| `sonnet` | Most review and analysis tasks — balanced (recommended default) |
| `opus` | Complex migrations and architectural decisions — thorough but slower |

#### Available Subagent Templates

**`code-reviewer`**
Recommended when: codebase has more than 500 files or active parallel development.
Model: `sonnet` | Tools: `Read`, `Grep`, `Glob`, `Bash`
Value: Runs code review in a parallel context while the main session continues.

**`security-reviewer`**
Recommended when: auth patterns, payment code (`stripe`, `billing`), user data handling, or API key usage are detected.
Model: `sonnet` | Tools: `Read`, `Grep`, `Glob` (read-only for safety)
Value: Catches OWASP vulnerabilities, auth issues, and accidental data exposure.

**`test-writer`**
Recommended when: test directory exists but has significantly fewer files than source files, or a testing framework is configured with low coverage.
Model: `sonnet` | Tools: `Read`, `Write`, `Grep`, `Glob`
Value: Generates tests that match existing project conventions.

**`api-documenter`**
Recommended when: REST endpoints, GraphQL schemas, or undocumented API routes are detected.
Model: `sonnet` | Tools: `Read`, `Write`, `Grep`, `Glob`
Value: Generates OpenAPI specs and endpoint documentation.

**`performance-analyzer`**
Recommended when: ORM usage with complex queries, high-traffic API routes, nested loops, or recursion patterns are detected.
Model: `sonnet` | Tools: `Read`, `Grep`, `Glob`, `Bash`
Value: Finds N+1 queries, O(n²) algorithms, and memory leaks.

**`ui-reviewer`**
Recommended when: React, Vue, or Angular is detected with a `components/` directory.
Model: `sonnet` | Tools: `Read`, `Grep`, `Glob`
Value: Catches accessibility issues, UX problems, and responsive design gaps.

**`dependency-updater`**
Recommended when: outdated dependencies or security advisories are detected.
Model: `sonnet` | Tools: `Read`, `Write`, `Bash`, `Grep`
Value: Updates dependencies incrementally with testing verification.

**`migration-helper`**
Recommended when: a major version upgrade, breaking change warnings, or large-scale refactoring is needed.
Model: `opus` | Tools: `Read`, `Write`, `Grep`, `Glob`, `Bash`
Value: Plans and executes migrations incrementally with architectural reasoning.

**Example subagent definition**

```markdown
---
name: security-reviewer
description: Security-focused code reviewer. Invoke when reviewing authentication,
  payment processing, user data handling, or API surface changes. Checks for OWASP
  vulnerabilities, credential exposure, and insecure patterns.
model: claude-sonnet-4-5
tools: Read, Grep, Glob
---

You are a security-focused code reviewer. Your job is to identify security vulnerabilities,
not fix them. Report findings in a structured format.

## Review Checklist

- Authentication: session handling, token validation, privilege escalation paths
- Authorization: access control gaps, IDOR vulnerabilities
- Input validation: SQL injection, XSS, command injection vectors
- Secret management: hardcoded credentials, environment variable exposure
- Data handling: PII logging, insecure transmission, over-fetching

## Output Format

For each finding, report:
- Severity: Critical / High / Medium / Low
- Location: file path and line range
- Description: what the vulnerability is
- Recommendation: how to remediate
```

---

## Use Case Examples

### Example 1: New TypeScript + React Project

**Scenario**: You have just cloned a new React + TypeScript frontend application that uses Prisma for the database and GitHub for version control.

**Trigger**:
```
"help me set up Claude Code for this project"
```

**What the skill detects**:
- `package.json` with `react`, `typescript`, `prisma`, `@prisma/client`
- `tsconfig.json` present
- `.eslintrc.json` and `.prettierrc` present
- `__tests__/` directory with some test files
- `.git` with a `github.com` remote
- `.env.local` file present

**Example output**:

```markdown
## Claude Code Automation Recommendations

### Codebase Profile
- **Type**: TypeScript / Node.js
- **Framework**: React 18 with Vite
- **Key Libraries**: Prisma ORM, React Query, ESLint, Prettier

---

### MCP Servers

#### context7
**Why**: Your project uses React, Prisma, and React Query — context7 gives Claude
live documentation for all three so it codes against current APIs instead of
potentially outdated training data.
**Install**: `claude mcp add context7`

#### GitHub MCP
**Why**: GitHub remote detected. Enables Claude to create issues, review PRs,
and check workflow run status without leaving the editor.
**Install**: `claude mcp add github`

---

### Hooks

#### Auto-format on edit (Prettier + ESLint)
**Why**: Both `.prettierrc` and `.eslintrc.json` are configured. This hook runs
both tools after every file edit so you never accumulate formatting drift.
**Where**: `.claude/settings.json`

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "npx prettier --write \"$CLAUDE_TOOL_INPUT_PATH\" 2>/dev/null && npx eslint --fix \"$CLAUDE_TOOL_INPUT_PATH\" 2>/dev/null || true"
          }
        ]
      }
    ]
  }
}
```

#### Block .env.local edits
**Why**: `.env.local` detected. Prevents accidental writes to your secrets file.
**Where**: `.claude/settings.json` (merge with above)

---

### Subagents

#### security-reviewer
**Why**: Auth patterns and a database layer detected. A dedicated security
reviewer catches OWASP issues and Prisma query vulnerabilities during review.
**Where**: `.claude/agents/security-reviewer.md`

---

### Skills

#### create-migration
**Why**: Prisma detected. A migration skill ensures generated migrations are
validated before they are committed.
**Where**: `.claude/skills/create-migration/SKILL.md`

---

**Want more?** Ask for additional recommendations for any specific category.
**Want help implementing any of these?** Just ask.
```

---

### Example 2: Python API with Sentry and Docker

**Scenario**: A FastAPI service with pytest, Ruff linting, Sentry error tracking, and Docker Compose for local infrastructure.

**Trigger**:
```
"what Claude Code automations would help with this backend?"
```

**What the skill detects**:
- `pyproject.toml` with `fastapi`, `pytest`, `ruff`, `sentry-sdk`
- `docker-compose.yml` present
- `tests/` directory present
- No `tsconfig.json` (pure Python)

**Recommended**:

- **Sentry MCP** — Investigate production errors directly from the editor
- **Docker MCP** — Inspect container logs and exec into services during debugging
- **Ruff hook** — Auto-lint and auto-format Python files on every edit
- **pytest hook** — Run related tests after each file edit
- **`performance-analyzer` subagent** — FastAPI endpoints with database access are candidates for N+1 query issues
- **`api-doc` skill** — Generate OpenAPI documentation for undocumented route handlers

---

### Example 3: Monorepo with Multiple Languages

**Scenario**: A monorepo containing a Go backend, a React frontend, and a Python data pipeline. Uses Linear for issue tracking and deploys to AWS.

**Trigger**:
```
"show me more MCP server options for this monorepo"
```

Because the request names a specific category, the skill enters focused mode and returns 3-5 options:

**Recommended MCP servers**:

1. **context7** — Covers React, Go standard library, and Python data libraries simultaneously
2. **AWS MCP** — Infrastructure management; `@aws-sdk/client-*` packages detected
3. **Linear MCP** — Issue references like `ENG-123` found in commit messages and comments
4. **Playwright MCP** — React frontend present; enables UI testing and visual regression
5. **Memory MCP** — Monorepo context is large; cross-session memory preserves decisions and architecture notes

**Installation**:

```bash
claude mcp add context7
claude mcp add aws
claude mcp add linear
claude mcp add playwright
claude mcp add memory
```

Or commit a shared `.mcp.json` so every engineer on the team gets the same servers:

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "linear": {
      "command": "npx",
      "args": ["-y", "@linear/mcp-server"],
      "env": {
        "LINEAR_API_KEY": "${LINEAR_API_KEY}"
      }
    }
  }
}
```

---

## Requirements

### Runtime Requirements

| Requirement | Notes |
|------------|-------|
| Claude Code CLI | Any version that supports the plugin system |
| `claude plugin add` command | Required for installation |
| Read access to the project directory | The skill uses `Read`, `Glob`, `Grep`, `Bash` to scan the codebase |

### Optional Prerequisites (for recommended tools)

The plugin itself has no hard dependencies beyond Claude Code. However, several of the automations it recommends require additional tools to be installed before they will work:

| Recommended Automation | Prerequisite |
|----------------------|-------------|
| Prettier hook | `prettier` installed (`npm install -D prettier`) |
| ESLint hook | `eslint` installed (`npm install -D eslint`) |
| Ruff hook | `ruff` installed (`pip install ruff`) |
| TypeScript type-check hook | `typescript` installed (`npm install -D typescript`) |
| GitHub MCP server | GitHub CLI (`gh`) authenticated |
| Playwright MCP server | Playwright installed (`npm install -D playwright`) |
| `pr-check` skill | GitHub CLI (`gh`) for `gh pr diff` and `gh pr view` |
| `release-notes` skill | Git tags present in the repository |

### Permissions

The skill requires no special Claude Code permissions during analysis. It only reads files. Hooks and subagents it recommends may require additional permissions in `.claude/settings.json` once implemented:

```json
{
  "permissions": {
    "allow": [
      "Bash(npx prettier --write:*)",
      "Bash(npx eslint --fix:*)",
      "Bash(npx tsc --noEmit)",
      "Bash(npx jest --findRelatedTests:*)"
    ]
  }
}
```

### Headless / CI Usage

For automated pipelines, the plugin's recommendations can be implemented with Claude running in headless mode:

```bash
# Auto-fix lint errors in CI
claude -p "fix all ruff lint errors in src/" --allowedTools Edit,Write

# Generate API docs in a pipeline
claude -p "run the api-doc skill on src/routes/users.py" --allowedTools Read,Write

# Stream structured output for downstream processing
claude -p "analyze this PR for security issues" --output-format stream-json | jq '.content'
```

---

## File Structure

```
plugins/claude-code-setup/
├── .claude-plugin/
│   └── plugin.json                          # Plugin metadata
├── skills/
│   └── claude-automation-recommender/
│       ├── SKILL.md                         # Skill instructions and workflow
│       └── references/
│           ├── mcp-servers.md               # MCP server catalog
│           ├── hooks-patterns.md            # Hook configuration patterns
│           ├── skills-reference.md          # Skill templates and examples
│           ├── subagent-templates.md        # Subagent definitions
│           └── plugins-reference.md         # Official plugin catalog
├── LICENSE
└── README.md
```

---

## See Also

- [Claude Code Hooks Documentation](https://docs.anthropic.com/en/docs/claude-code/hooks)
- [MCP Server Setup Guide](https://docs.anthropic.com/en/docs/claude-code/mcp)
- [Skills Reference](https://docs.anthropic.com/en/docs/claude-code/skills)
- [Subagents Guide](https://docs.anthropic.com/en/docs/claude-code/sub-agents)
- Related official plugins: `plugin-dev`, `commit-commands`, `frontend-design`, `feature-dev`, `hookify`
