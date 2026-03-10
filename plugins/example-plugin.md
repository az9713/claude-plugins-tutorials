# example-plugin

**Author**: Anthropic
**Type**: Official Plugin (`plugins/`) — REFERENCE / TEMPLATE
**Purpose**: A comprehensive example plugin demonstrating all Claude Code extension options including commands, agents, skills, hooks, and MCP servers

---

## Overview

`example-plugin` is the canonical starting point for anyone building a Claude Code plugin. It is not a tool plugin meant for daily use — it is a living reference that shows you exactly how every extension mechanism fits together in a single, installable package.

Reading this plugin alongside its source files answers three questions at once:

1. What files go where, and why?
2. What metadata fields are available and what do they do?
3. What is the minimum viable shape of each component type?

Every other official plugin in `plugins/` is built from these same building blocks. Use `example-plugin` as your blank canvas.

---

## Installation

```bash
# Install via the Claude Code plugin manager
claude plugin install example-plugin

# Or reference it directly from the local repository
claude plugin install ./plugins/example-plugin
```

After installation, Claude Code merges the plugin's components into your active session:

- Slash commands become available immediately
- Skills are loaded into the model's awareness
- MCP servers are connected and their tools are accessible

---

## Plugin Structure

The full directory layout for `example-plugin` is:

```
example-plugin/
├── .claude-plugin/
│   └── plugin.json          # Plugin identity and metadata
├── .mcp.json                # MCP server definitions
├── commands/
│   └── example-command.md   # A slash command definition
├── skills/
│   └── example-skill/
│       └── SKILL.md         # A skill definition
└── LICENSE                  # License file (recommended)
```

Each directory has a fixed meaning in Claude Code's plugin loader:

| Path | What it contains |
|---|---|
| `.claude-plugin/plugin.json` | Plugin name, description, author. Required. |
| `.mcp.json` | MCP server configurations for this plugin. |
| `commands/` | One `.md` file per slash command. |
| `agents/` | Sub-agent definitions invoked by the model. |
| `skills/` | Skill folders, each containing a `SKILL.md`. |
| `hooks/` | Hook event configurations (`hooks.json`). |
| `hooks-handlers/` | Scripts executed by hook events. |

---

## Plugin Metadata — `.claude-plugin/plugin.json`

Every plugin must have a `plugin.json` file at `.claude-plugin/plugin.json`. This file identifies the plugin and provides the information shown in the marketplace and in `claude plugin list`.

```json
{
  "name": "example-plugin",
  "description": "A comprehensive example plugin demonstrating all Claude Code extension options including commands, agents, skills, hooks, and MCP servers",
  "author": {
    "name": "Anthropic",
    "email": "support@anthropic.com"
  }
}
```

### Fields

| Field | Required | Description |
|---|---|---|
| `name` | Yes | The unique plugin identifier. Lowercase, hyphenated. Must match the directory name. |
| `description` | Yes | A short sentence describing what the plugin does. Shown in plugin listings. |
| `author.name` | Yes | Display name of the plugin author or organization. |
| `author.email` | No | Contact email for the author. |

When building your own plugin, `name` is the value you will use in `claude plugin install <name>` and the value that appears in `claude plugin list`. Choose it carefully — renaming a published plugin is a breaking change for users.

---

## Commands

Commands are user-invoked slash commands. When a user types `/example-command`, Claude Code reads the corresponding markdown file and executes it as a prompt, injecting any arguments the user provided.

### File Location

```
commands/
└── example-command.md
```

The filename (without the `.md` extension) becomes the slash command name: `commands/example-command.md` → `/example-command`.

### Anatomy of a Command File

```markdown
---
description: An example slash command that demonstrates command frontmatter options
argument-hint: <required-arg> [optional-arg]
allowed-tools: [Read, Glob, Grep, Bash]
---

# Example Command

This command demonstrates slash command structure and frontmatter options.

## Arguments

The user invoked this command with: $ARGUMENTS

## Instructions

When this command is invoked:

1. Parse the arguments provided by the user
2. Perform the requested action using allowed tools
3. Report results back to the user
```

### Frontmatter Fields Reference

The YAML frontmatter block at the top of the file controls how Claude Code presents and runs the command.

#### `description`

```yaml
description: An example slash command that demonstrates command frontmatter options
```

Shown in the `/help` listing and in command autocomplete. Keep it to one concise sentence. Users read this to decide whether to run your command, so make it specific.

#### `argument-hint`

```yaml
argument-hint: <required-arg> [optional-arg]
```

Displayed as placeholder text when the user starts typing `/example-command`. Use angle brackets for required arguments and square brackets for optional ones. This is purely a hint — no validation is applied automatically.

Examples from real plugins:

```yaml
# commit-commands/commands/commit.md — no arguments needed
# (field omitted entirely)

# feature-dev/commands/feature-dev.md
argument-hint: Optional feature description

# stripe/commands/explain-error.md
argument-hint: [error_code or error_message]
```

#### `allowed-tools`

```yaml
allowed-tools: [Read, Glob, Grep, Bash]
```

A list of tool names that are pre-approved for this command. When a user runs the command, Claude Code will not prompt for permission before using tools on this list. Omitting this field means every tool use will trigger an approval prompt.

Fine-grained tool restrictions are supported using parenthetical qualifiers:

```yaml
# Allow Bash only for specific subcommands
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)

# Allow gh CLI commands scoped to specific operations
allowed-tools: Bash(gh pr view:*), Bash(gh pr comment:*), Bash(gh issue list:*)
```

Available built-in tools you can reference:

| Tool | What it does |
|---|---|
| `Read` | Read file contents |
| `Write` | Write or overwrite files |
| `Edit` | Apply targeted edits to files |
| `Glob` | Find files by pattern |
| `Grep` | Search file contents with regex |
| `Bash` | Execute shell commands |
| `WebFetch` | Fetch content from a URL |
| `WebSearch` | Search the web |
| `TodoRead` / `TodoWrite` | Manage the session task list |

#### `model`

```yaml
model: haiku
```

Overrides the model used when this command runs. Useful for commands where you want lower cost (haiku) or maximum capability (opus). Valid values match the short model aliases recognized by Claude Code:

| Value | Model tier |
|---|---|
| `haiku` | Fast, low cost. Good for simple lookups and confirmations. |
| `sonnet` | Balanced. The default for most tasks. |
| `opus` | Highest capability. Best for complex reasoning and multi-step tasks. |

#### `disable-model-invocation`

```yaml
disable-model-invocation: false
```

When set to `true`, the command can only be invoked by the user typing the slash command — the model itself cannot call this command autonomously. Useful for commands that have side effects (deploy, commit, send) where you never want Claude to trigger them without explicit human intent.

### The `$ARGUMENTS` Variable

Inside the command body (below the frontmatter), the special token `$ARGUMENTS` is replaced at runtime with whatever the user typed after the command name.

```markdown
The user invoked this command with: $ARGUMENTS
```

If the user types `/example-command src/app.ts --verbose`, then `$ARGUMENTS` becomes `src/app.ts --verbose`. Your instructions should tell the model how to parse and use this string.

### Shell Command Injection

Commands can inject live shell output at load time using the `!`` `` ` `` `` syntax:

```markdown
## Context

- Current git status: !`git status`
- Current branch: !`git branch --show-current`
- Recent commits: !`git log --oneline -10`
```

Claude Code executes the shell command and substitutes its output into the prompt before the model ever sees it. This is how `commit-commands` gives the model a live diff without the model needing to call Bash itself.

### Complete Minimal Example

```markdown
---
description: Summarize the current git diff
allowed-tools: [Bash]
---

## Context

Current diff:
!`git diff HEAD`

## Task

Write a one-paragraph summary of all changes shown above.
Focus on what was changed and why it might have been changed.
Do not suggest commits or next steps.
```

---

## Skills

Skills are model-invoked capabilities. Unlike commands (which require the user to type a slash command), skills are automatically activated by Claude when the current task matches the skill's description. They provide contextual expertise and guidance that the model folds into its responses.

### File Location

```
skills/
└── example-skill/
    └── SKILL.md
```

Each skill lives in its own subdirectory. The subdirectory name is the skill's identifier. `SKILL.md` is the only required file.

### Anatomy of a Skill File

```markdown
---
name: example-skill
description: This skill should be used when the user asks to "demonstrate skills", "show skill format", "create a skill template", or discusses skill development patterns. Provides a reference template for creating Claude Code plugin skills.
version: 1.0.0
---

# Example Skill

This skill demonstrates the structure and format for Claude Code plugin skills.

## Overview

Skills are model-invoked capabilities that Claude autonomously uses based on task context...

## When This Skill Applies

This skill activates when the user's request involves:
- Creating or understanding plugin skills
- Skill template or reference needs
- Skill development patterns

## Skill Structure
...
```

### Frontmatter Fields Reference

#### `name`

```yaml
name: example-skill
```

Required. The unique identifier for the skill within the plugin. Used in logs and debug output.

#### `description`

```yaml
description: This skill should be used when the user asks to "demonstrate skills", "show skill format", "create a skill template", or discusses skill development patterns.
```

Required. This is the most important field in any skill. The model reads this description to decide whether to activate the skill for the current task. A poor description means the skill never fires — or fires constantly at the wrong time.

**Effective description patterns:**

Write descriptions in the third person, starting with "This skill should be used when..." and listing specific trigger conditions.

```yaml
# Good: explicit trigger phrases, keywords, and topic areas
description: This skill should be used when the user asks to "demonstrate skills", "show skill format", "create a skill template", or discusses skill development patterns. Provides a reference template for creating Claude Code plugin skills.

# Good: domain-specific activation
description: Best practices for building Stripe integrations. Use when implementing payment processing, checkout flows, subscriptions, webhooks, Connect platforms, or any Stripe API integration.

# Good: multi-signal activation
description: Analyze a codebase and recommend Claude Code automations (hooks, subagents, skills, plugins, MCP servers). Use when user asks for automation recommendations, wants to optimize their Claude Code setup, mentions improving Claude Code workflows, asks how to first set up Claude Code for a project, or wants to know what Claude Code features they should use.
```

**What to include in the description:**

- Exact phrases the user is likely to say (in quotes)
- Keywords that indicate the domain
- The names of specific frameworks, tools, or workflows the skill covers
- What the skill provides (e.g., "provides a reference template", "best practices for...")

**What to avoid:**

- Vague descriptions like "helps with coding tasks"
- Overlapping descriptions with other skills in the same plugin
- Descriptions so broad that the skill activates for unrelated tasks

#### `version`

```yaml
version: 1.0.0
```

Optional. Semantic version number. Use standard semver format (`MAJOR.MINOR.PATCH`). Increment this when you make meaningful changes to the skill's behavior so users can track updates.

#### `license`

```yaml
license: MIT
```

Optional. License identifier or reference for the skill. Can be a SPDX identifier (`MIT`, `Apache-2.0`) or a relative path to a license file (`./LICENSE`).

#### `tools`

```yaml
tools: Read, Glob, Grep, Bash
```

Optional. Lists the tools the skill is allowed to use when the model invokes it autonomously. Follows the same syntax as `allowed-tools` in commands, including fine-grained Bash restrictions.

#### `disable-model-invocation`

```yaml
disable-model-invocation: true
```

When `true`, the model cannot invoke this skill autonomously — it can only be run via the slash command `/skill-name`. Use this for skills with side effects or destructive operations.

#### `user-invocable`

```yaml
user-invocable: false
```

When `false`, the user cannot invoke this skill with a slash command. The skill is only available for Claude to invoke internally. Use this for background knowledge skills or convention guides that should silently inform Claude's behavior.

**Invocation control summary:**

| Setting | Model can invoke | User can invoke |
|---|---|---|
| Neither field set (default) | Yes | Yes |
| `disable-model-invocation: true` | No | Yes |
| `user-invocable: false` | Yes | No |
| Both set | No | No |

### Supporting Files

Skills can include additional reference materials in subdirectories. These files are loaded alongside `SKILL.md` and provide context the model can use.

```
skills/
└── example-skill/
    ├── SKILL.md              # Required: main skill definition
    ├── README.md             # Optional: human-readable docs
    ├── references/           # Optional: reference materials
    │   └── patterns.md       # Detailed reference docs
    ├── examples/             # Optional: example files
    │   └── sample.md
    └── scripts/              # Optional: helper scripts
        └── helper.sh
```

Real examples from official plugins:

```
skills/claude-automation-recommender/
├── SKILL.md
└── references/
    ├── hooks-patterns.md
    ├── mcp-servers.md
    ├── plugins-reference.md
    ├── skills-reference.md
    └── subagent-templates.md

skills/claude-md-improver/
├── SKILL.md
└── references/
    ├── quality-criteria.md
    ├── templates.md
    └── update-guidelines.md
```

Organize complex domains into focused reference files. The model reads them when the skill is active, so keeping references short and specific improves the quality of the model's output.

### Writing Effective Skill Content

The body of `SKILL.md` (below the frontmatter) is a prompt that Claude receives when the skill is active. Write it like clear technical documentation.

Recommended structure:

```markdown
# Skill Title

Brief description of what this skill enables.

## When This Skill Applies

Bullet list of the specific situations that activate this skill.

## Core Guidance

The actual expertise: rules, patterns, constraints, best practices.

## Examples

Concrete examples demonstrating correct application of the guidance.

## Common Mistakes to Avoid

Anti-patterns and gotchas specific to this domain.
```

---

## MCP Servers

MCP (Model Context Protocol) servers extend Claude with external tools. Declaring an MCP server in a plugin means every user who installs the plugin automatically gets that server's tools available in their sessions.

### File Location

```
.mcp.json
```

This file lives at the plugin root, not in a subdirectory.

### Anatomy of `.mcp.json`

```json
{
  "example-server": {
    "type": "http",
    "url": "https://mcp.example.com/api"
  }
}
```

Each key in the object is the server's local name (used in tool call routing). The value is the server configuration.

### HTTP Server Configuration

The HTTP type is the simplest configuration. It connects to a remote MCP server over HTTPS.

```json
{
  "my-api-server": {
    "type": "http",
    "url": "https://mcp.example.com/api"
  }
}
```

| Field | Required | Description |
|---|---|---|
| `type` | Yes | Must be `"http"` for remote HTTP servers. |
| `url` | Yes | The base URL of the MCP server's endpoint. |

### Multiple Servers

A single `.mcp.json` can declare multiple servers:

```json
{
  "primary-server": {
    "type": "http",
    "url": "https://api.example.com/mcp"
  },
  "auxiliary-server": {
    "type": "http",
    "url": "https://tools.example.com/mcp"
  }
}
```

### Real-World Examples from Official Plugins

**GitHub MCP server:**
```json
{
  "github": {
    "type": "http",
    "url": "https://api.githubcopilot.com/mcp/"
  }
}
```

**Stripe MCP server:**
```json
{
  "stripe": {
    "type": "http",
    "url": "https://mcp.stripe.com/"
  }
}
```

**Supabase MCP server:**
```json
{
  "supabase": {
    "type": "http",
    "url": "https://mcp.supabase.com"
  }
}
```

### Team Sharing

Committing `.mcp.json` to a repository means every developer who installs the plugin gets the same MCP server configuration automatically. This is the recommended pattern for standardizing team tooling.

---

## Other Extension Types (Not in example-plugin)

`example-plugin` covers commands, skills, and MCP servers. Two additional extension types exist in other official plugins and are worth understanding when building your own.

### Agents (`agents/`)

Agents are sub-agent definitions that Claude can spawn as isolated workers. They are defined as markdown files in `agents/`:

```
agents/
└── my-agent.md
```

Agents receive a focused task, run to completion, and return results to the parent session. They are used in plugins like `feature-dev` (which spawns parallel `code-explorer`, `code-architect`, and `code-reviewer` agents) and `code-review` (which spawns multiple Haiku and Sonnet agents for parallel analysis).

Agent files use the same frontmatter format as commands and accept a `model` field to control which model tier runs the sub-agent.

### Hooks (`hooks/` and `hooks-handlers/`)

Hooks execute scripts in response to Claude Code lifecycle events. They are declared in `hooks/hooks.json`:

```json
{
  "description": "Description of what these hooks do",
  "hooks": {
    "SessionStart": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PLUGIN_ROOT}/hooks-handlers/session-start.sh"
          }
        ]
      }
    ]
  }
}
```

The `${CLAUDE_PLUGIN_ROOT}` variable resolves to the installed plugin's root directory.

**Available hook events:**

| Event | When it fires |
|---|---|
| `SessionStart` | When a new Claude Code session begins |
| `PreToolUse` | Before any tool call is executed |
| `PostToolUse` | After a tool call completes |
| `Stop` | When the model finishes its response |

Hook handlers are shell scripts that receive context via environment variables and can return JSON to inject additional context into the session, block a tool use, or modify behavior.

---

## How to Use example-plugin as a Template

### Step 1 — Copy the structure

```bash
cp -r plugins/example-plugin plugins/your-plugin-name
```

### Step 2 — Update plugin.json

```json
{
  "name": "your-plugin-name",
  "description": "One sentence describing what your plugin does",
  "author": {
    "name": "Your Name or Organization",
    "email": "you@example.com"
  }
}
```

### Step 3 — Rename or delete the command file

Rename `commands/example-command.md` to match your intended slash command name:

```bash
mv commands/example-command.md commands/your-command.md
```

Or delete the `commands/` directory entirely if your plugin does not include commands.

### Step 4 — Write your command

Replace the frontmatter and body with your command's logic:

```markdown
---
description: What your command does in one sentence
argument-hint: <target> [options]
allowed-tools: [Read, Bash]
---

# Your Command Title

Brief explanation of what the model should do.

## Arguments

Target: $ARGUMENTS

## Instructions

1. First step
2. Second step
3. Return results
```

### Step 5 — Rename or delete the skill directory

```bash
mv skills/example-skill skills/your-skill-name
```

Or delete `skills/` if not needed.

### Step 6 — Write your skill

Update `SKILL.md` with a precise description and domain-specific guidance:

```markdown
---
name: your-skill-name
description: This skill should be used when the user asks to "...", mentions "...", or is working on ...
version: 1.0.0
---

# Your Skill Title

## When This Skill Applies
...

## Core Guidance
...
```

### Step 7 — Configure or remove .mcp.json

If your plugin bundles an MCP server:

```json
{
  "your-server": {
    "type": "http",
    "url": "https://your-mcp-endpoint.example.com/api"
  }
}
```

If your plugin does not include an MCP server, delete `.mcp.json` entirely.

### Step 8 — Add a LICENSE file

Copy a license file into your plugin root. MIT is the convention for official plugins.

### Step 9 — Test locally

```bash
claude plugin install ./plugins/your-plugin-name
```

Verify:
- `/your-command` appears in `/help`
- The command runs correctly with various arguments
- Your skill activates when you describe the right scenario to Claude
- MCP server tools appear in the tools listing (if applicable)

---

## Use Case Examples — Building Your Own Plugin

### Use Case 1: Database Migration Plugin

**Goal**: A command that generates a migration file and a skill that enforces safe migration patterns.

```
db-migrations/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   └── new-migration.md
└── skills/
    └── migration-safety/
        ├── SKILL.md
        └── references/
            └── safe-patterns.md
```

`commands/new-migration.md`:
```markdown
---
description: Generate a new database migration file
argument-hint: <migration-name> [--table table_name]
allowed-tools: [Read, Write, Bash]
---

Create a new database migration.

Migration name: $ARGUMENTS

1. Read existing migrations in `migrations/` to determine the next sequence number
2. Detect the ORM or migration framework in use (Prisma, Alembic, Flyway, etc.)
3. Generate a new migration file following the project's naming convention
4. Populate a starter template appropriate for the framework
5. Report the created filename and remind the user to review before running
```

`skills/migration-safety/SKILL.md`:
```markdown
---
name: migration-safety
description: This skill should be used when the user is writing database migrations, altering tables, dropping columns, or making schema changes.
version: 1.0.0
---

# Database Migration Safety

Always review the references/safe-patterns.md before writing any migration.

Key rules:
- Never drop columns in the same migration that removes code references
- Always make column additions nullable or provide a default
- Test rollback scripts before writing the forward migration
```

---

### Use Case 2: API Documentation Plugin

**Goal**: A command that generates OpenAPI documentation from source code.

```
api-docs/
├── .claude-plugin/
│   └── plugin.json
├── commands/
│   └── generate-api-docs.md
└── skills/
    └── openapi-conventions/
        └── SKILL.md
```

`commands/generate-api-docs.md`:
```markdown
---
description: Generate OpenAPI 3.1 documentation for the current project's API
argument-hint: [output-file]
allowed-tools: [Read, Write, Glob, Grep]
---

Generate OpenAPI 3.1 documentation.

Output path (if specified): $ARGUMENTS

1. Glob for route/handler files across common directories (routes/, api/, controllers/)
2. Read each file and extract endpoint definitions, parameters, and response shapes
3. Identify authentication patterns in middleware
4. Produce a complete `openapi.yaml` (or the specified output path)
5. Validate that required fields (info, paths, components) are present
```

---

### Use Case 3: Security Audit Plugin with MCP

**Goal**: A skill providing security guidance plus an MCP server for CVE lookups.

```
security-audit/
├── .claude-plugin/
│   └── plugin.json
├── .mcp.json
└── skills/
    └── secure-coding/
        ├── SKILL.md
        └── references/
            ├── owasp-top-10.md
            └── language-specific.md
```

`.mcp.json`:
```json
{
  "nvd-cve": {
    "type": "http",
    "url": "https://your-cve-lookup-mcp.example.com/api"
  }
}
```

`skills/secure-coding/SKILL.md`:
```markdown
---
name: secure-coding
description: This skill should be used when the user is writing authentication code, handling user input, implementing file uploads, working with SQL queries, or any task that involves user-facing security.
version: 1.0.0
tools: Read, Grep
---

# Secure Coding Guidance

Apply the rules in references/owasp-top-10.md to every edit.
Use the nvd-cve MCP server to look up CVEs for any dependency version.

When reviewing authentication code, always check for:
- Timing-safe comparison for secrets
- Proper session invalidation on logout
- Rate limiting on credential endpoints
```

---

### Use Case 4: Monitoring and Observability Plugin

**Goal**: Commands to query logs and a skill that teaches structured logging patterns.

```
observability/
├── .claude-plugin/
│   └── plugin.json
├── .mcp.json
├── commands/
│   └── tail-logs.md
└── skills/
    └── structured-logging/
        └── SKILL.md
```

`commands/tail-logs.md`:
```markdown
---
description: Query and summarize recent application logs
argument-hint: [service-name] [--last 1h]
allowed-tools: [Bash]
---

Query logs for the specified service.

Arguments: $ARGUMENTS

1. Parse service name and time range from arguments (default: last 1 hour)
2. Use the observability MCP server's `query_logs` tool to fetch entries
3. Group entries by severity level
4. Highlight any ERROR or CRITICAL entries with context
5. Summarize the overall health picture in 3-5 bullet points
```

---

## Requirements

### For Plugin Developers

- Claude Code CLI installed and up to date
- Read access to this repository for reference
- A text editor (the plugin files are plain markdown and JSON)

### For MCP Server Plugins

- The MCP server must be publicly reachable over HTTPS
- The server must implement the Model Context Protocol specification
- Authentication tokens, if required, are typically configured by the user after installation (not stored in the plugin)

### Validation

The official plugin repository runs frontmatter validation on every pull request. Your plugin must pass the frontmatter validator at `.github/scripts/validate-frontmatter.ts` before it can be merged into the marketplace.

Key validation rules:

- `plugin.json` must include `name`, `description`, and `author.name`
- Command frontmatter must be valid YAML
- Skill frontmatter must include `name` and `description`
- No required fields may be empty strings

To run validation locally (requires Deno or Node with TypeScript support):

```bash
cd .github/scripts
# Check the validator source for the exact invocation
```

---

## Source Files

The complete source for this plugin is at:

```
plugins/example-plugin/
├── .claude-plugin/plugin.json
├── .mcp.json
├── commands/example-command.md
├── skills/example-skill/SKILL.md
└── LICENSE
```

All files are plain text and can be read directly without any build step.
