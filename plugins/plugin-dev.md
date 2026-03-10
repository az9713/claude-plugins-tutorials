# plugin-dev Plugin

**Author**: Anthropic
**Type**: Official Plugin (`plugins/plugin-dev`)
**Version**: 1.0.0

---

## Overview

`plugin-dev` is the official toolkit for creating, validating, and reviewing Claude Code plugins. It provides everything needed to go from an idea to a fully structured, correctly configured plugin — without needing to memorise file layouts, frontmatter schemas, or configuration formats.

The plugin is built around one interactive command and three specialised agents:

- `/create-plugin` — a guided, step-by-step wizard (416 lines of instructions) that walks you through every decision involved in building a new plugin, then generates all required files and validates the result
- `agent-creator` — produces new agent definition files with correct frontmatter, appropriate model selection, tool access, and behavioural instructions
- `plugin-validator` — audits a plugin directory for structural, schema, and configuration correctness
- `skill-reviewer` — evaluates skill definitions for quality, clarity, and adherence to best practices

Whether you are authoring your first plugin or your tenth, `plugin-dev` enforces consistency and catches common errors before they reach users.

---

## Installation

The plugin is part of the official Anthropic plugins repository and installs via a single command:

```bash
claude plugin add plugin-dev
```

Verify the installation:

```bash
claude plugin list
```

`plugin-dev` should appear in the list of active plugins. After installation, the `/create-plugin` command and the three agents (`agent-creator`, `plugin-validator`, `skill-reviewer`) are available in your Claude Code session immediately.

To update to the latest version:

```bash
claude plugin update plugin-dev
```

To remove the plugin:

```bash
claude plugin remove plugin-dev
```

---

## Commands

### `/create-plugin`

**File**: `plugins/plugin-dev/commands/create-plugin.md`

The primary entry point for building a new plugin. This is a 416-line guided workflow that walks you interactively through every decision — from naming your plugin to generating its full directory structure, populating all files, and validating the final result.

```
/create-plugin [plugin name or description]
```

#### Argument Hint

```
Optional plugin name or brief description
```

If a name or description is provided it is used as the starting point for the workflow, skipping the initial naming prompt. If nothing is supplied, the wizard opens by asking what you want to build.

#### Frontmatter

```yaml
---
description: Interactive guided workflow for creating new Claude Code plugins with proper structure, configuration, and validation
argument-hint: Optional plugin name or brief description
---
```

#### What the Wizard Covers

The 416-line command prompt drives the following sequence:

**1. Naming and identity**
- Plugin name (must be lowercase, kebab-case, unique)
- Author name and contact
- Short description (used in `plugin.json` and the registry)
- Version (`1.0.0` by default)

**2. Extension type selection**

The wizard asks which extension types your plugin will include. Each type is explained before selection:

| Type | Description |
|---|---|
| **Commands** | Slash commands available in Claude Code sessions (e.g. `/my-command`) |
| **Agents** | Sub-agents that can be launched by commands or invoked directly |
| **Skills** | Passive behaviour modifiers that change how Claude responds |
| **Hooks** | Event-driven scripts that intercept or respond to Claude Code actions |
| **MCP Servers** | Model Context Protocol server integrations |

Multiple types can be selected. The wizard generates only the directories and configuration relevant to your choices.

**3. Per-type configuration**

For each selected type, the wizard collects the necessary details:

- **Commands**: name, description, argument hint, whether the command accepts arguments
- **Agents**: name, description, model preference, required tools, colour label, behavioural focus
- **Skills**: name, description, trigger phrases, behaviour guidance
- **Hooks**: event type (`PreToolUse`, `PostToolUse`, `Stop`, `UserPromptSubmit`), matcher conditions, handler behaviour
- **MCP Servers**: server name, transport type, connection details

**4. Directory structure generation**

Once all inputs are collected, the wizard creates the full plugin directory:

```
plugins/<plugin-name>/
  plugin.json
  commands/          # present if commands were selected
    <command>.md
  agents/            # present if agents were selected
    <agent>.md
  skills/            # present if skills were selected
    <skill>.md
  hooks/             # present if hooks were selected
    <event>-<slug>.py
  mcp/               # present if MCP servers were selected
    <server>.json
```

**5. File generation**

All files are generated with correct content:

- `plugin.json` — fully populated with metadata, extension references, and version
- Command `.md` files — frontmatter with description and argument hint, plus a placeholder instruction body
- Agent `.md` files — frontmatter with name, description, model, tools, and colour, plus a starter instruction body
- Skill `.md` files — frontmatter with name, description, and trigger phrases, plus guidance content
- Hook `.py` files — YAML metadata comment block plus handler function stub
- MCP `.json` files — server configuration template

**6. Validation pass**

After generation, the wizard automatically invokes `plugin-validator` to run a full structural and schema check against the new plugin. Any issues are reported immediately so they can be corrected before the plugin is used.

#### Usage Examples

```
# Provide a name upfront — skips the naming prompt
/create-plugin my-linter

# Provide a description — wizard infers a name and confirms it
/create-plugin A plugin that enforces commit message conventions

# No argument — wizard opens with the naming question
/create-plugin
```

#### Example Session

```
> /create-plugin

What is the name of your new plugin? (lowercase, kebab-case)
: code-standards

Author name: Jane Smith
Author email: jane@example.com
Description: Enforces coding standards via hooks and provides a review command

Which extension types will this plugin include?
  [x] Commands
  [ ] Agents
  [x] Hooks
  [ ] Skills
  [ ] MCP Servers
Confirm: y

--- Commands ---

Command name: review-standards
Description: Reviews staged changes against project coding standards
Accepts arguments? (y/n): y
Argument hint: Optional path or file glob

--- Hooks ---

Hook event type:
  1. PreToolUse
  2. PostToolUse
  3. Stop
  4. UserPromptSubmit
Choice: 2

Matcher (tool name or pattern): Write
Handler behaviour: After every file write, check if the file matches a known style violation pattern and warn the user

Generating plugin structure...

  Created: plugins/code-standards/plugin.json
  Created: plugins/code-standards/commands/review-standards.md
  Created: plugins/code-standards/hooks/post-tool-use-style-check.py

Running plugin-validator...
  plugin.json schema: passed
  Command frontmatter: passed
  Hook configuration: passed

Plugin code-standards is ready at plugins/code-standards/
```

---

## Agents

All three agents are defined under `plugins/plugin-dev/agents/`. They are invoked automatically by `/create-plugin` at appropriate moments and can also be called manually at any time.

---

### `agent-creator`

**File**: `plugins/plugin-dev/agents/agent-creator.md`

Creates new agent definition files with all required frontmatter fields correctly populated and a well-structured instruction body.

#### Role

A specialist in writing agent definition files for Claude Code plugins. Given a description of what an agent should do, it produces a complete, ready-to-use `.md` file with correct YAML frontmatter, appropriate model selection, the right tool access list, and clear behavioural instructions.

#### What it generates

**Frontmatter fields**

| Field | Description |
|---|---|
| `name` | Kebab-case agent identifier |
| `description` | One to two sentence summary used by orchestrators and the registry |
| `tools` | Comma-separated list of Claude Code tools the agent needs access to |
| `model` | Model tier (`sonnet`, `haiku`, or `opus`) chosen based on the agent's complexity |
| `color` | Display colour for the agent in the Claude Code UI |

**Model selection guidance**

The agent-creator applies the following logic when choosing a model tier:

| Agent type | Recommended model |
|---|---|
| Deep analysis, architecture, complex reasoning | `sonnet` |
| Quick lookups, simple transformations, formatting | `haiku` |
| Multi-step planning, nuanced judgment, large context | `opus` |

**Tool selection guidance**

Tool lists are kept minimal — only tools the agent genuinely requires are included. The agent-creator knows the full tool catalogue and recommends the smallest sufficient set:

| Tool | When to include |
|---|---|
| `Read`, `Glob`, `Grep` | Agents that inspect code or files |
| `Write`, `Edit` | Agents that create or modify files |
| `Bash` | Agents that run shell commands |
| `TodoWrite` | Agents that track multi-step progress |
| `WebFetch`, `WebSearch` | Agents that need external information |

**Instruction body**

The generated instruction body follows a consistent structure:
1. Role definition (one paragraph)
2. Core responsibilities (bulleted list)
3. Methodology or process (numbered steps where applicable)
4. Output format (describing what the agent returns)
5. Constraints (what the agent must not do)

#### How to invoke

```
Use agent-creator to write an agent that reviews database migrations for safety issues
Use agent-creator to create an agent that summarises test failures from CI logs
Use agent-creator to build an agent that checks API documentation for completeness
```

#### Example output

```yaml
---
name: migration-reviewer
description: Reviews database migration files for safety issues including irreversible
  operations, missing rollback paths, and performance risks on large tables
tools: Glob, Grep, Read, TodoWrite
model: sonnet
color: orange
---
```

---

### `plugin-validator`

**File**: `plugins/plugin-dev/agents/plugin-validator.md`

Validates a plugin directory against the full Claude Code plugin specification. Surfaces structural problems, schema violations, and configuration errors with file-and-line-level precision.

#### Role

A plugin quality assurance specialist that knows the complete Claude Code plugin schema. Its job is to confirm that a plugin directory is correctly structured, that all configuration files are valid, and that all extension files have correct frontmatter and content — before the plugin is installed or published.

#### Validation Checks

**Plugin structure**

- Required top-level directory exists at `plugins/<name>/`
- `plugin.json` is present
- Extension subdirectories (`commands/`, `agents/`, `skills/`, `hooks/`, `mcp/`) exist only if declared in `plugin.json`
- All files declared in `plugin.json` exist on disk
- No undeclared files exist in extension directories

**`plugin.json` schema**

| Field | Check |
|---|---|
| `name` | Present, lowercase, kebab-case, no spaces |
| `version` | Present, valid semver format |
| `description` | Present, non-empty string |
| `author` | Present, non-empty string |
| `commands` | Array; each entry has `name` and `file` fields |
| `agents` | Array; each entry has `name` and `file` fields |
| `skills` | Array; each entry has `name` and `file` fields |
| `hooks` | Array; each entry has `event`, `file`, and at minimum one matcher field |
| `mcpServers` | Array; each entry has `name`, `transport`, and connection fields |

**Command frontmatter**

Each `commands/*.md` file is checked for:
- YAML frontmatter block present and valid
- `description` field present and non-empty
- `argument-hint` field present (can be empty string if command takes no arguments)
- No unknown frontmatter keys

**Skill frontmatter**

Each `skills/*.md` file is checked for:
- YAML frontmatter block present and valid
- `description` field present and non-empty
- `trigger-phrases` field present (array, at least one entry)
- No unknown frontmatter keys

**Agent frontmatter**

Each `agents/*.md` file is checked for:
- YAML frontmatter block present and valid
- `name` matches the filename (without `.md`)
- `description` present and non-empty
- `tools` field present (can be empty if agent uses no tools)
- `model` is one of `sonnet`, `haiku`, or `opus`
- `color` is a recognised colour name
- No unknown frontmatter keys

**Hook configuration**

Each `hooks/*.py` file is checked for:
- YAML metadata comment block present at top of file
- `event` field is a valid hook event (`PreToolUse`, `PostToolUse`, `Stop`, `UserPromptSubmit`)
- `conditions` block present with at least one matcher
- Handler function defined and syntactically valid Python

**MCP server configuration**

Each `mcp/*.json` file is checked for:
- Valid JSON syntax
- `name` field present
- `transport` field is one of `stdio`, `sse`, or `http`
- Transport-specific required fields present

#### Output Format

```
Validating: plugins/code-standards

plugin.json
  schema: passed
  declared files: 2 commands, 0 agents, 1 hook

commands/review-standards.md
  frontmatter: passed
  description: present
  argument-hint: present

hooks/post-tool-use-style-check.py
  metadata block: passed
  event type: PostToolUse — valid
  conditions: tool=Write — valid
  handler function: found

Result: 3/3 checks passed. Plugin is valid.
```

When issues are found:

```
Validating: plugins/my-plugin

plugin.json
  schema: passed

agents/my-agent.md
  frontmatter: passed
  name: MISMATCH — frontmatter name is "myagent" but filename is "my-agent.md"
  model: INVALID — "gpt-4" is not a recognised model tier (expected: sonnet, haiku, opus)
  color: WARNING — "teal" is not a recognised colour; agent will use default colour

Result: 1 error, 1 warning found. Fix errors before installing.
```

#### How to invoke

```
Use plugin-validator to check plugins/my-plugin
Use plugin-validator to validate all plugins in the plugins/ directory
Use plugin-validator to audit my-plugin and list every issue found
```

---

### `skill-reviewer`

**File**: `plugins/plugin-dev/agents/skill-reviewer.md`

Reviews skill definition files for quality, evaluating the effectiveness of descriptions, the precision of trigger phrases, and adherence to skill authoring best practices.

#### Role

A skill quality specialist focused on ensuring that skill definitions are clear, effective, and correctly targeted. Skills are passive modifiers — they change how Claude responds when activated, rather than performing explicit actions. A poorly written skill is either too broad (activating when it should not), too narrow (never activating), or unclear (producing inconsistent behaviour). The skill-reviewer catches all three failure modes.

#### Review Dimensions

**Description quality**

- Is the description clear and specific about what the skill changes?
- Would a user reading the description understand when to activate this skill?
- Is the description free of vague, filler language (e.g., "enhanced", "improved", "better")?
- Does the description accurately reflect the instruction body content?

**Trigger phrase effectiveness**

- Are trigger phrases specific enough to avoid false activations?
- Are trigger phrases broad enough to activate reliably in realistic user requests?
- Do phrases cover natural language variation (e.g., "explain", "walk me through", "describe")?
- Are there trigger phrases that overlap with other skills in ways that could cause conflicts?

**Instruction body quality**

- Is the guidance in the instruction body actionable and specific?
- Does the instruction produce measurably different behaviour from the default?
- Is the instruction well-scoped (does not unintentionally modify unrelated behaviours)?
- Is the writing clear, concise, and free of contradictions?

**Best practices compliance**

| Practice | Check |
|---|---|
| Single responsibility | Skill modifies one behaviour or style dimension, not several unrelated ones |
| Opt-in framing | Skill activates on user request, not by default for all responses |
| Reversibility | Activating the skill does not permanently alter Claude's behaviour beyond the session |
| No tool requirements | Skills do not require access to specific tools (agents do that; skills are purely instructional) |
| Conflict awareness | Trigger phrases do not broadly overlap with other known skills in the plugin |

#### Output Format

```
Reviewing: plugins/my-plugin/skills/concise-mode.md

Description
  Quality: good
  Clarity: clear — users will understand when to use this skill
  Accuracy: matches instruction body content

Trigger Phrases
  "be concise" — specific, reliable, good coverage
  "keep it short" — specific, reliable, good coverage
  "brief" — WARNING: single-word trigger may activate unintentionally when users mention
             the word in other contexts (e.g., "give me a brief history of...")
  Recommendation: Replace "brief" with "respond briefly" or "give brief answers"

Instruction Body
  Scope: well-scoped — modifies response length without touching other behaviours
  Specificity: good — explicit guidance on sentence count and paragraph limits
  Contradictions: none found

Best Practices
  Single responsibility: passed
  Opt-in framing: passed
  Reversibility: passed
  No tool requirements: passed
  Conflict awareness: no conflicts detected with other skills in this plugin

Result: 1 warning. Skill is functional but trigger phrase refinement is recommended.
```

#### How to invoke

```
Use skill-reviewer to evaluate plugins/my-plugin/skills/concise-mode.md
Use skill-reviewer to review all skills in plugins/my-plugin/skills/
Use skill-reviewer to check my new skill definition before I add it to the plugin
```

---

## How to Use

### Creating a new plugin from scratch

This is the primary use case. Run `/create-plugin` and let the wizard guide every step.

**Step 1 - Install the plugin**

```bash
claude plugin add plugin-dev
```

**Step 2 - Open Claude Code in your plugins directory**

```bash
cd ~/projects/my-claude-config
claude
```

**Step 3 - Start the wizard**

```
/create-plugin
```

Answer each prompt. The wizard will not write any files until it has collected all the information it needs and confirmed your choices.

**Step 4 - Review the generated files**

The wizard reports every file it creates. Open the generated files and review the placeholder content — particularly the instruction bodies in command and agent files, which will need your specific guidance added.

**Step 5 - Add your instruction content**

The generated command and agent `.md` files contain structured placeholder sections. Replace the placeholder text with your actual instructions. The frontmatter is already correct and does not need changes unless you want to adjust model or tool choices.

**Step 6 - Validate again after editing**

Once your instruction content is written:

```
Use plugin-validator to check plugins/my-plugin
```

This catches any accidental frontmatter corruption or structural issues introduced during editing.

---

### Validating an existing plugin

If you have a plugin that was written manually or needs auditing before release:

**Step 1 - Run the validator**

```
Use plugin-validator to check plugins/my-existing-plugin
```

**Step 2 - Review findings**

The validator groups findings by file and severity. Address errors (blocking) before warnings (advisory).

**Step 3 - Re-validate after fixes**

```
Use plugin-validator to re-check plugins/my-existing-plugin and confirm all errors are resolved
```

---

### Reviewing a skill definition

After writing or editing a skill file:

```
Use skill-reviewer to evaluate plugins/my-plugin/skills/my-skill.md
```

If the review surfaces trigger phrase issues:

```
Use skill-reviewer to suggest improved trigger phrases for the concise-mode skill based on its description and instruction body
```

---

### Adding a new agent to an existing plugin

To add an agent without running the full `/create-plugin` wizard:

```
Use agent-creator to write an agent for plugins/my-plugin that checks TypeScript files for unused exports
```

The agent-creator will produce a complete `.md` file. Place it in `plugins/my-plugin/agents/` and add an entry to `plugin.json` under `"agents"`. Then validate:

```
Use plugin-validator to check plugins/my-plugin
```

---

## Use Case Examples

### Example 1: Building a commit message enforcement plugin

A team wants a plugin that enforces conventional commit message format. They need a command that reviews staged commit messages and a hook that fires before any commit is made.

```
/create-plugin

Plugin name: commit-lint
Description: Enforces conventional commit message format with a review command and pre-commit hook

Extension types:
  [x] Commands
  [x] Hooks

Command name: lint-commit
Description: Reviews a commit message against conventional commit format rules
Accepts arguments? y
Argument hint: Commit message to review

Hook event: PreToolUse
Matcher: Bash
Handler behaviour: Intercept bash commands that invoke git commit and validate the -m argument against conventional commit format before allowing the command to proceed
```

The wizard generates the full structure. The developer opens `commands/lint-commit.md` and adds detailed rules for the conventional commit spec. The hook handler stub is filled with the validation logic.

After editing:

```
Use plugin-validator to check plugins/commit-lint
```

All checks pass. The plugin is installed and the `/lint-commit` command and pre-commit hook are active.

---

### Example 2: Iterating on a skill definition

A developer writes a `teaching-mode` skill intended to make Claude use more analogies and worked examples. After writing the first draft, they run the skill-reviewer:

```
Use skill-reviewer to evaluate plugins/my-plugin/skills/teaching-mode.md
```

The reviewer reports:

- Trigger phrase `"teach"` is too broad — will activate when users say "teach me X" and also when they say things like "I was taught that..."
- The instruction body does not specify how many analogies to include per response, making behaviour inconsistent
- The description says "uses examples" but the instruction body also changes vocabulary level — a scope expansion that is not declared

The developer refines the trigger phrases to `"use teaching mode"`, `"explain with examples"`, and `"walk me through this step by step"`. The instruction body is tightened to specify one analogy per concept and vocabulary level is split into a separate skill. A second skill-reviewer pass returns no issues.

---

### Example 3: Adding a validation agent to an existing plugin

A developer has an existing `code-review` plugin and wants to add a new agent specialised in reviewing database query performance. Rather than editing the agent file manually from scratch:

```
Use agent-creator to create an agent for the code-review plugin that reviews SQL queries and ORM-generated queries for N+1 problems, missing indexes, and inefficient joins. It should read files and run EXPLAIN on queries where a database connection is available.
```

`agent-creator` produces a complete agent file with:
- An appropriate `description` tuned for how a command or user would invoke it
- `model: sonnet` (chosen because query analysis requires reasoning about execution plans)
- `tools: Glob, Grep, Read, Bash, TodoWrite` (Bash included because the agent can run EXPLAIN)
- A detailed instruction body covering N+1 detection methodology, index analysis, and join evaluation

The developer places the file in `plugins/code-review/agents/query-reviewer.md`, adds it to `plugin.json`, and validates:

```
Use plugin-validator to check plugins/code-review
```

The validator confirms the agent frontmatter is correct and the plugin.json entry matches the file.

---

## Requirements

| Requirement | Details |
|---|---|
| **Claude Code** | Must be installed and active. Install from [claude.ai/code](https://claude.ai/code) |
| **Plugin directory** | A `plugins/` directory at the project root (or wherever your Claude Code plugin path is configured) |
| **Write access** | Claude Code must have write access to the `plugins/` directory to generate files |
| **Python** (for hooks) | If your plugin includes hooks, Python 3.8+ must be available for hook handler scripts |

### When to use this plugin

**Well suited for**:
- Creating new plugins of any complexity
- Auditing manually authored plugins before release
- Onboarding contributors who are unfamiliar with the plugin schema
- Iterating on skill definitions where trigger phrase precision matters
- Adding new agents to existing plugins without starting from scratch

**Not required for**:
- Minor edits to existing instruction bodies (frontmatter and structure are already correct)
- Renaming a plugin or bumping a version number manually
- Trivial single-file changes where schema risk is low

---

## Troubleshooting

**`/create-plugin` generates files but the plugin is not recognised by Claude Code**

Confirm that the `plugins/` directory is on Claude Code's plugin search path. Check your Claude Code configuration for the `pluginPaths` setting and ensure it includes the directory where the plugin was created.

**`plugin-validator` reports a name mismatch on an agent file**

The `name` field in agent frontmatter must exactly match the filename without the `.md` extension. If the file is `query-reviewer.md`, the frontmatter must contain `name: query-reviewer`. Renaming either the file or the frontmatter field resolves the mismatch.

**`skill-reviewer` flags trigger phrases as too broad but they are intentional**

The reviewer's trigger phrase warnings are advisory, not blocking. If broad activation is intentional for your use case (for example, a skill you want active in most sessions), note the reasoning in the skill's instruction body as a comment and proceed. The validator will not block installation based on skill-reviewer feedback.

**`agent-creator` chooses a model tier I want to override**

The generated frontmatter is a starting point. Open the generated agent file and change the `model` field to `haiku`, `sonnet`, or `opus` as needed. Run `plugin-validator` after editing to confirm the frontmatter remains valid.

**The wizard stops mid-way through `/create-plugin`**

Re-run `/create-plugin`. The wizard starts fresh each time. Partially generated files from the interrupted run can be deleted manually, or the wizard will overwrite them if you use the same plugin name and confirm the overwrite prompt.

---

## Related Resources

- [Claude Code plugin authoring guide](https://docs.anthropic.com/claude-code/plugins/authoring)
- [Plugin schema reference](https://docs.anthropic.com/claude-code/plugins/schema)
- [Hook event types and configuration](https://docs.anthropic.com/claude-code/hooks)
- [MCP server integration guide](https://docs.anthropic.com/claude-code/mcp)
- [example-plugin](./example-plugin.md) — annotated reference plugin showing all extension types
- [hookify](./hookify.md) — dedicated plugin for hook creation and management
