# explanatory-output-style

**Author:** Anthropic
**Type:** Official Plugin (`plugins/`)
**Location:** `plugins/explanatory-output-style/`

---

## Overview

The `explanatory-output-style` plugin restores the educational behaviour of Claude Code's deprecated **Explanatory output style**. When active, Claude automatically wraps its coding work with brief, formatted insight blocks that explain _why_ certain implementation decisions were made — not just _what_ was done.

Rather than requiring any manual prompting, the plugin injects its instructions automatically at the very beginning of every session via a `SessionStart` hook. From that point forward, every code-writing task is accompanied by contextual educational commentary drawn from the specifics of your codebase.

> **Warning:** This plugin increases the number of tokens consumed per session. Each session start injects additional system-level context, and Claude's responses will be longer because of the insight blocks it produces. Only install this plugin if you are comfortable with the associated increase in token usage and cost.

---

## Installation

Install the plugin with the Claude Code CLI:

```bash
claude plugin add explanatory-output-style
```

No further configuration is required. The plugin activates automatically for every subsequent session.

To disable the plugin without removing its files from your device:

```bash
claude plugin disable explanatory-output-style
```

To remove the plugin entirely from your device:

```bash
claude plugin remove explanatory-output-style
```

---

## Plugin Structure

```
plugins/explanatory-output-style/
├── .claude-plugin/
│   └── plugin.json                  # Plugin metadata (name, description, author)
├── hooks/
│   └── hooks.json                   # Declares the SessionStart hook
├── hooks-handlers/
│   └── session-start.sh             # Script executed at session start
├── LICENSE
└── README.md
```

### `.claude-plugin/plugin.json`

Declares the plugin's identity to the Claude Code plugin system.

```json
{
  "name": "explanatory-output-style",
  "description": "Adds educational insights about implementation choices and codebase patterns (mimics the deprecated Explanatory output style)",
  "author": {
    "name": "Anthropic",
    "email": "support@anthropic.com"
  }
}
```

### `hooks/hooks.json`

Registers the `SessionStart` lifecycle event and points it at the shell script handler.

```json
{
  "description": "Explanatory mode hook that adds educational insights instructions",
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

The `${CLAUDE_PLUGIN_ROOT}` variable is automatically resolved by Claude Code to the directory where the plugin is installed, so the path to the shell script is always correct regardless of where the plugin lives on disk.

### `hooks-handlers/session-start.sh`

The script that runs when a session begins. It outputs a JSON payload containing `additionalContext`, which Claude Code injects into the session's system prompt.

```bash
#!/usr/bin/env bash

# Output the explanatory mode instructions as additionalContext
# This mimics the deprecated Explanatory output style

cat << 'EOF'
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "You are in 'explanatory' output style mode, where you should provide educational insights about the codebase as you help with the user's task.\n\nYou should be clear and educational, providing helpful explanations while remaining focused on the task. Balance educational content with task completion. When providing insights, you may exceed typical length constraints, but remain focused and relevant.\n\n## Insights\nIn order to encourage learning, before and after writing code, always provide brief educational explanations about implementation choices using (with backticks):\n\"`★ Insight ─────────────────────────────────────`\n[2-3 key educational points]\n`─────────────────────────────────────────────────`\"\n\nThese insights should be included in the conversation, not in the codebase. You should generally focus on interesting insights that are specific to the codebase or the code you just wrote, rather than general programming concepts. Do not wait until the end to provide insights. Provide them as you write code."
  }
}
EOF

exit 0
```

The script simply prints JSON to stdout and exits with code `0`. Claude Code reads that output and merges the `additionalContext` string into the session's system prompt before the first user message is processed.

---

## How It Works

### The SessionStart Hook Lifecycle

Claude Code supports lifecycle hooks that execute at defined points during a session. The `SessionStart` event fires once, immediately before Claude begins processing any user input. This makes it the correct hook for injecting persistent behavioural instructions that should apply to the entire session.

```
User opens Claude Code session
        │
        ▼
SessionStart hook fires
        │
        ▼
session-start.sh runs
        │
        ▼
JSON payload with additionalContext written to stdout
        │
        ▼
Claude Code merges additionalContext into system prompt
        │
        ▼
Claude processes user's first message
(with explanatory mode active for the full session)
```

### The additionalContext Payload

The shell script outputs a JSON object with the following shape:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "<instructions string>"
  }
}
```

The `additionalContext` value is a multi-line instruction string that tells Claude to:

1. Operate in "explanatory" mode for the entire session.
2. Balance educational commentary with task completion — it should not sacrifice task quality for the sake of explanations.
3. Produce formatted **Insight blocks** before and after writing code.
4. Focus insights on codebase-specific observations, not generic programming advice.
5. Deliver insights inline as it writes code, not batched at the end.

### The Insight Block Format

When the plugin is active, Claude formats educational commentary as visually distinct blocks inside the conversation (never inside source files):

```
`★ Insight ─────────────────────────────────────`
[2-3 key educational points about the implementation]
`─────────────────────────────────────────────────`
```

Each block contains two to three focused observations. The backtick fencing makes the block stand out clearly in the terminal output without polluting the actual codebase files.

---

## How to Use

1. Install the plugin:

   ```bash
   claude plugin add explanatory-output-style
   ```

2. Start a Claude Code session as you normally would:

   ```bash
   claude
   ```

3. Ask Claude to write or modify code. Insight blocks will appear automatically — no special command or flag is needed.

4. Read the insight blocks to understand the reasoning behind implementation choices. The insights are scoped to your specific project and the code being written.

5. If you want to turn off explanatory mode temporarily, disable the plugin:

   ```bash
   claude plugin disable explanatory-output-style
   ```

   Re-enable it at any time:

   ```bash
   claude plugin enable explanatory-output-style
   ```

---

## Use Case Examples

### Example 1: Learning a New Codebase

You have just joined a project and are asked to add a feature to an unfamiliar service layer. With the plugin active, Claude does not just write the code — it explains why the existing abstraction was chosen and how the new code fits into the established pattern.

**Session interaction:**

```
You: Add a caching layer to the UserRepository.

Claude:
`★ Insight ─────────────────────────────────────`
- This codebase uses a repository pattern to decouple data access from
  business logic. The UserRepository is the single source of truth for
  user persistence, so adding caching here keeps cache invalidation
  centralised rather than spread across services.
- The existing repositories all accept a db dependency via constructor
  injection, which makes it straightforward to inject a cache client
  the same way without altering call sites.
- An in-memory Map is sufficient for a request-scoped cache, but if
  sessions span multiple processes a shared store like Redis would be
  needed instead.
`─────────────────────────────────────────────────`

[Claude writes the caching implementation...]

`★ Insight ─────────────────────────────────────`
- The cache key uses userId as a string to match the pattern already
  used in the logger middleware — consistent key shapes reduce
  debugging friction.
- Cache invalidation is triggered in the save() method so that reads
  immediately after a write always reflect the latest state.
`─────────────────────────────────────────────────`
```

### Example 2: Code Review and Refactoring

You ask Claude to refactor a legacy function. The plugin surfaces the trade-offs behind the refactoring decisions, making it easier to justify the changes during code review.

**Session interaction:**

```
You: Refactor the processOrders function — it's too long and hard to follow.

Claude:
`★ Insight ─────────────────────────────────────`
- The current function mixes three distinct responsibilities: input
  validation, order enrichment, and persistence. Separating these into
  smaller functions follows the Single Responsibility Principle and
  makes each piece independently testable.
- The existing codebase uses early-return guard clauses for validation
  (see validateUser in auth.js), so the same pattern is applied here
  for consistency rather than introducing nested conditionals.
`─────────────────────────────────────────────────`

[Claude writes the refactored implementation...]

`★ Insight ─────────────────────────────────────`
- extractOrderItems() is a pure function (no side effects, same output
  for same input), which means it can be unit tested without any mocks.
- The original function used a mutable accumulator variable inside a
  loop; replacing it with Array.reduce() makes the data flow explicit
  and eliminates the intermediate variable.
`─────────────────────────────────────────────────`
```

### Example 3: Onboarding Junior Developers

A team lead uses the plugin in pair-programming sessions with junior developers. Claude's insight blocks act as live commentary, explaining architectural decisions and language idioms as new features are built — more targeted than documentation and more immediate than a code review.

**Session interaction:**

```
You: Add error handling to the API client's fetch wrapper.

Claude:
`★ Insight ─────────────────────────────────────`
- This project uses a centralised error handler (see errorHandler.js)
  rather than try/catch at every call site. Wrapping errors here in a
  typed ApiError class means the centralised handler can distinguish
  network failures from business logic errors without inspecting raw
  Error messages.
- HTTP 4xx responses are not thrown by the Fetch API — they resolve
  normally. The explicit status check (response.ok) is necessary here
  because of that behaviour; otherwise a 404 would silently return
  undefined data downstream.
- Retrying on 503 but not on 400 reflects the difference between
  transient server unavailability and a request the server will always
  reject — retrying a 400 wastes tokens without any chance of success.
`─────────────────────────────────────────────────`

[Claude writes the error handling code...]
```

### Example 4: Migrating from the Deprecated Output Style Setting

Previously, some teams configured the Explanatory output style directly in their Claude Code settings:

```json
{
  "outputStyle": "Explanatory"
}
```

That setting has been deprecated and removed. This plugin is the direct replacement. Installing it produces identical behaviour to the old setting — no change to your workflow is required beyond running the install command.

---

## Migration from the Deprecated Output Style

If your project or team previously relied on the built-in `"outputStyle": "Explanatory"` configuration, remove that setting and install this plugin instead:

```bash
# Remove the deprecated config key from your settings file, then:
claude plugin add explanatory-output-style
```

The `SessionStart` hook pattern used by this plugin is functionally equivalent to the old output style, but it is more flexible because:

- It is distributed as a versioned plugin, not a hardcoded internal mode.
- You can fork and customise it locally (see the Customisation section below).
- It can be enabled or disabled per-project independently of global settings.

### SessionStart hooks vs. CLAUDE.md

A `SessionStart` hook is roughly equivalent to adding instructions to your project's `CLAUDE.md` file — both inject context that influences Claude's behaviour for the session. The key difference is that hooks are bundled and distributed through the plugin system, making them shareable across teams and projects without requiring each repository to maintain its own `CLAUDE.md` copy.

### SessionStart hooks vs. Subagents

This plugin uses a `SessionStart` hook, which _adds to_ the default system prompt. It is not a subagent. Subagents _replace_ the system prompt entirely and are better suited for output styles that define a completely different persona or task domain (e.g., a writing assistant or a data analysis agent). Explanatory mode augments Claude's normal software development behaviour rather than replacing it, which makes a hook the correct choice here.

---

## Customisation

To personalise the plugin — for example, to change the insight format, adjust the number of bullet points, or restrict insights to a specific language or framework — create a local copy:

```bash
# Ask Claude to set up a local copy of the plugin for you
# Reference the official plugins documentation:
# https://docs.claude.com/en/docs/claude-code/plugins.md
```

Edit `hooks-handlers/session-start.sh` in your local copy. The `additionalContext` string is plain text inside the JSON payload — you can reword instructions, change the insight block format, or add domain-specific guidance without touching any other file.

Example: changing the insight block header to use a project-specific label:

```bash
# In your local session-start.sh, change:
"additionalContext": "... \"`★ Insight ─────────────────────────────────────`\n ..."

# To something like:
"additionalContext": "... \"`[ACME Insight] ────────────────────────────────`\n ..."
```

---

## Requirements

- **Claude Code** — current release (the `SessionStart` hook event must be supported by the installed version).
- **Bash** — the hook handler is a Bash script (`#!/usr/bin/env bash`). It requires a POSIX-compatible shell available at that path. On macOS and Linux this is present by default. On Windows, use WSL or Git Bash.
- No external dependencies, no network access, no MCP servers — the plugin consists entirely of a single shell script and two JSON configuration files.

---

## Notes on Token Cost

This plugin has a direct and ongoing impact on token consumption. Understanding the two sources of that cost helps you decide whether the trade-off is worthwhile for your use case.

### Source 1: System Prompt Injection

Every session, the `session-start.sh` script outputs a multi-line instruction string that is merged into the system prompt as `additionalContext`. This string is sent to the model on every request within the session as part of the system prompt. The overhead is small on a per-request basis but accumulates across a long session with many turns.

### Source 2: Insight Block Output

The instructions direct Claude to produce insight blocks before and after writing code. Each insight block is additional output tokens — roughly 50-150 tokens per block depending on the depth of the observations. In a session that involves writing many functions or files, this adds up meaningfully.

### Cost vs. Value Assessment

| Scenario | Token overhead | Likely value |
|---|---|---|
| Junior developer learning a codebase | Medium-high | High — insights accelerate understanding |
| Experienced solo developer, familiar project | Medium-high | Low — insights may state what is already known |
| Team onboarding session | Medium-high | High — insights serve as live documentation |
| Automated CI/CD pipeline using Claude | Medium-high | None — no human reads the insights |
| Large refactoring task, many files | High | Medium — insights on each file, some repetition |

**Recommendation:** Enable the plugin in interactive, human-in-the-loop sessions where the educational commentary will be read and acted on. Disable it for automated or batch processing workflows where the output tokens are wasted.

```bash
# Disable for a specific automated run without changing your global config
claude plugin disable explanatory-output-style && claude [your command] && claude plugin enable explanatory-output-style
```
