# hookify

Easily create hooks to prevent unwanted behaviors by analyzing conversation patterns.

- **Author**: Anthropic
- **Type**: Official Plugin (`plugins/`)
- **Version**: 1.0.0

---

## Overview

hookify is a Claude Code plugin designed to make creating and managing hooks frictionless. Instead of manually writing JSON configurations or Python scripts, you describe the behavior you want to prevent or automate, and hookify analyzes your conversation context, generates appropriately named rule files, and writes the hook configuration to your project.

Hooks are event-driven triggers that intercept or respond to Claude Code actions — file edits, bash commands, session starts, and user prompts. hookify targets the full hook lifecycle:

1. **Gather** — understand the behavior you want to control
2. **Present** — summarize findings and proposed rules before writing anything
3. **Generate** — produce Python handler scripts and JSON configuration
4. **Confirm** — verify placement and report what was created

This plugin is particularly useful for teams that want to enforce policies (e.g., never edit `.env` files), automate repetitive post-edit tasks (e.g., auto-format on save), or audit actions taken during a session.

---

## Installation

hookify ships as part of the official Claude Code plugins repository. No additional installation steps are required beyond having Claude Code set up.

If you are managing plugins manually, ensure the plugin folder is present at:

```
plugins/hookify/
```

and that your `.claude-plugin/plugin.json` includes hookify in your active plugins list.

---

## Commands

### `/hookify`

The primary command. Analyzes conversation history or explicit instructions to identify unwanted behaviors, then generates hook rule files to prevent or respond to them.

**Syntax:**

```
/hookify [description]
```

**Arguments:**

| Argument | Required | Description |
|---|---|---|
| `description` | Optional | Natural language description of the behavior to prevent or automate. If omitted, hookify analyzes the current conversation for patterns. |

**What it does:**

1. **Gathers behavior info** — reads the current conversation or the provided description to identify what action, tool, or pattern should be intercepted
2. **Presents findings** — summarizes the detected pattern, proposed event type, matcher conditions, and output file names before writing anything
3. **Generates rule files** — writes a Python handler script under `.claude/hooks/` and updates `.claude/settings.json` with the hook entry
4. **Confirms creation** — reports file paths created and shows a summary of active hook rules

**Usage examples:**

```
/hookify
/hookify prevent editing .env files
/hookify block bash commands that use sudo
/hookify log every file write to a daily audit log
/hookify warn me before deleting any file outside the src/ directory
```

**Rule naming conventions:**

Generated rule files follow the pattern `<event>-<slug>.py`, where `slug` is a kebab-case summary of the rule's purpose derived from your description.

| Hook Type | Generated Filename Example |
|---|---|
| PreToolUse | `pre-tool-use-block-env-edits.py` |
| PostToolUse | `post-tool-use-format-python.py` |
| Stop | `stop-audit-session-end.py` |
| UserPromptSubmit | `user-prompt-submit-filter-pii.py` |

**YAML frontmatter in rule files:**

Each generated Python script includes a YAML frontmatter block at the top of the file (inside a Python comment) that documents the rule's metadata:

```python
# ---
# name: block-env-edits
# event: PreToolUse
# description: Prevent Claude from writing to .env files
# author: hookify
# created: 2026-03-09
# conditions:
#   tool: Write
#   pattern: ".*\\.env(\\..*)?$"
# ---
```

This frontmatter is parsed by `/hookify:list` to display rule summaries without executing the scripts.

**Condition fields:**

| Field | Type | Description |
|---|---|---|
| `tool` | string | Tool name to match (`Write`, `Edit`, `Bash`, `Read`, etc.) |
| `pattern` | regex string | Regex applied to the tool input (file path, command string, etc.) |
| `event` | string | Hook event type (see Event Types section) |
| `action` | `block` or `warn` or `log` | What the hook should do when matched |

**Pattern syntax:**

Patterns use Python `re` module syntax. Common examples:

```python
# Match any .env file or .env.* variant
r".*\.env(\..*)?"

# Match files in secrets/ directory
r".*/secrets/.*"

# Match bash commands that invoke sudo
r"\bsudo\b"

# Match commands that use rm -rf
r"rm\s+-[a-zA-Z]*r[a-zA-Z]*\s+-[a-zA-Z]*f|rm\s+-[a-zA-Z]*f[a-zA-Z]*\s+-[a-zA-Z]*r"

# Match Python files anywhere in project
r".*\.py$"

# Match files outside src/
r"^(?!.*\bsrc\b).*"
```

---

### `/hookify:list`

Lists all active hooks registered in `.claude/settings.json`, with rule metadata parsed from each script's YAML frontmatter.

**Syntax:**

```
/hookify:list
```

**Output format:**

```
Active hooks (4):

[PreToolUse]  block-env-edits
              Prevent Claude from writing to .env files
              Matcher: Write → .*\.env(\..*)?
              Script: .claude/hooks/pre-tool-use-block-env-edits.py

[PostToolUse] format-python-on-edit
              Run ruff format after editing any .py file
              Matcher: Edit → .*\.py$
              Script: .claude/hooks/post-tool-use-format-python.py

[Stop]        audit-session-end
              Append session summary to audit.log on session close
              Matcher: (all)
              Script: .claude/hooks/stop-audit-session-end.py

[UserPromptSubmit] filter-sensitive-prompt
              Block prompts that include API keys or secrets
              Matcher: .*(?:sk-|api_key|secret).*
              Script: .claude/hooks/user-prompt-submit-filter-pii.py
```

---

### `/hookify:configure`

Opens an interactive configuration flow for an existing hook. Allows you to modify the pattern, action, or conditions without regenerating the entire rule.

**Syntax:**

```
/hookify:configure <rule-name>
```

**Arguments:**

| Argument | Required | Description |
|---|---|---|
| `rule-name` | Required | The slug of the rule to configure, matching the filename without extension |

**What it does:**

1. Reads the existing script and parses its YAML frontmatter
2. Presents current configuration
3. Asks what you want to change (pattern, action, event type, description)
4. Writes updated frontmatter and script logic
5. Confirms changes

**Example:**

```
/hookify:configure block-env-edits
```

---

### `/hookify:help`

Displays reference documentation for hook event types, pattern syntax, available conditions, and example configurations. Equivalent to a condensed version of this documentation rendered inline in Claude Code.

**Syntax:**

```
/hookify:help
/hookify:help <topic>
```

**Topics:**

| Topic | Description |
|---|---|
| `events` | Lists all event types with descriptions |
| `patterns` | Shows regex pattern examples and tips |
| `conditions` | Explains condition fields in frontmatter |
| `examples` | Shows complete worked examples |

---

## Event Types

hookify supports the five core Claude Code hook event types. Each maps to a different point in the Claude Code execution lifecycle.

### `PreToolUse`

Fires **before** a tool call executes. The hook can inspect the tool name and input, then either allow or block execution.

- **Use for**: Blocking dangerous commands, enforcing file access rules, requiring confirmation
- **Timeout**: 10 seconds. If the script does not exit within 10 seconds, the tool call proceeds
- **Block signal**: Exit with code `1` and write a message to stdout — Claude will receive the message and skip the tool call
- **Allow signal**: Exit with code `0`

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/pre-tool-use-block-env-edits.py",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

The hook script receives a JSON payload on stdin:

```json
{
  "tool_name": "Write",
  "tool_input": {
    "file_path": "/project/.env.production",
    "content": "..."
  }
}
```

### `PostToolUse`

Fires **after** a tool call completes successfully. The hook receives the tool name, input, and output.

- **Use for**: Auto-formatting edited files, running tests after changes, logging actions, updating indexes
- **Timeout**: 10 seconds
- **Return value**: Ignored — PostToolUse cannot block the tool result, only react to it

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/post-tool-use-format-python.py",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

The hook script receives a JSON payload on stdin:

```json
{
  "tool_name": "Edit",
  "tool_input": {
    "file_path": "/project/src/main.py",
    "old_string": "...",
    "new_string": "..."
  },
  "tool_result": "File edited successfully"
}
```

### `Stop`

Fires when Claude Code ends a session or task. No tool is involved — this event signals that Claude has finished its current work.

- **Use for**: Generating session summaries, writing audit logs, sending notifications, persisting state
- **Timeout**: 10 seconds
- **Return value**: Ignored

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/stop-audit-session-end.py",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

### `UserPromptSubmit`

Fires when the user submits a prompt, before Claude processes it. The hook can inspect the raw prompt text.

- **Use for**: Filtering prompts that contain secrets, enforcing prompt format policies, logging prompt history, auto-appending context
- **Timeout**: 10 seconds
- **Block signal**: Exit with code `1` — Claude will receive the stdout message and not process the prompt
- **Allow signal**: Exit with code `0`

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/user-prompt-submit-filter-pii.py",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

The hook script receives a JSON payload on stdin:

```json
{
  "prompt": "Can you update the file with this key: sk-abc123..."
}
```

### `all` (matcher wildcard)

When the `matcher` field is set to `"all"` or omitted entirely, the hook fires on every event of that type regardless of tool name or input content. Use this for broad logging or auditing hooks that should always run.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "all",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/post-tool-use-log-all.py",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

---

## How to Use

### Basic workflow

**Step 1:** Describe the behavior you want to prevent or automate.

You can either speak naturally in conversation and then run `/hookify` with no arguments, or provide the description inline:

```
/hookify prevent any write to files ending in .pem or .key
```

**Step 2:** Review the findings summary hookify presents before writing files.

hookify will display something like:

```
Proposed hook:

  Event:      PreToolUse
  Matcher:    Write|Edit
  Pattern:    .*\.(pem|key)$
  Action:     block
  Script:     .claude/hooks/pre-tool-use-block-key-files.py
  Config:     .claude/settings.json (hooks.PreToolUse entry)

Proceed? [yes/no]
```

**Step 3:** Confirm. hookify writes the files and reports paths.

```
Created:
  .claude/hooks/pre-tool-use-block-key-files.py
  .claude/settings.json (updated)

Hook is now active. Test it by asking Claude to edit a .pem file.
```

**Step 4:** Verify with `/hookify:list` to see all active rules.

---

### File placement

All generated scripts are placed in:

```
.claude/
└── hooks/
    ├── pre-tool-use-block-env-edits.py
    ├── post-tool-use-format-python.py
    ├── stop-audit-session-end.py
    └── user-prompt-submit-filter-pii.py
```

Hook configuration entries are written to `.claude/settings.json`:

```
.claude/
└── settings.json    ← Hook event registrations here
```

---

### Timeout behavior

Every hook script runs with a **10-second timeout**. If the script does not exit within 10 seconds:

- For `PreToolUse` and `UserPromptSubmit`: the blocked action is **allowed through** (fail-open behavior)
- For `PostToolUse` and `Stop`: the hook is simply abandoned

Write hook scripts that are fast. Avoid network calls, expensive computations, or blocking I/O inside hook scripts. If you need async work, fire it as a background subprocess and exit immediately.

---

## Use Case Examples

### Example 1: Block writes to sensitive credential files

**Goal**: Prevent Claude from ever writing to `.env`, `.env.*`, or any file ending in `.pem`, `.key`, or `credentials.json`.

**Command:**

```
/hookify block writes to .env files and private key files
```

**Generated script** — `.claude/hooks/pre-tool-use-block-sensitive-files.py`:

```python
# ---
# name: block-sensitive-files
# event: PreToolUse
# description: Prevent Claude from writing to credential and key files
# author: hookify
# created: 2026-03-09
# conditions:
#   tool: Write|Edit
#   pattern: ".*(\\.env(\\..*)?|credentials\\.json|\\.pem|\\.key)$"
#   action: block
# ---

import json
import re
import sys

BLOCKED_PATTERN = re.compile(
    r".*(\\.env(\\..*)?|credentials\.json|\.pem|\.key)$",
    re.IGNORECASE,
)

BLOCKED_TOOLS = {"Write", "Edit"}


def main():
    payload = json.load(sys.stdin)
    tool_name = payload.get("tool_name", "")
    tool_input = payload.get("tool_input", {})

    if tool_name not in BLOCKED_TOOLS:
        sys.exit(0)

    file_path = tool_input.get("file_path", "")

    if BLOCKED_PATTERN.match(file_path):
        print(
            f"[hookify] Blocked: writing to '{file_path}' is not allowed. "
            "This file may contain sensitive credentials or private keys."
        )
        sys.exit(1)

    sys.exit(0)


if __name__ == "__main__":
    main()
```

**Generated settings entry** — `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/pre-tool-use-block-sensitive-files.py",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

---

### Example 2: Auto-format Python files after every edit

**Goal**: After Claude edits any `.py` file, automatically run `ruff format` on it so code is always consistently formatted.

**Command:**

```
/hookify run ruff format after editing any Python file
```

**Generated script** — `.claude/hooks/post-tool-use-format-python.py`:

```python
# ---
# name: format-python-on-edit
# event: PostToolUse
# description: Run ruff format on any Python file after it is edited
# author: hookify
# created: 2026-03-09
# conditions:
#   tool: Write|Edit
#   pattern: ".*\\.py$"
#   action: log
# ---

import json
import re
import subprocess
import sys

PYTHON_FILE_PATTERN = re.compile(r".*\.py$")
RELEVANT_TOOLS = {"Write", "Edit"}


def main():
    payload = json.load(sys.stdin)
    tool_name = payload.get("tool_name", "")
    tool_input = payload.get("tool_input", {})

    if tool_name not in RELEVANT_TOOLS:
        sys.exit(0)

    file_path = tool_input.get("file_path", "")

    if not PYTHON_FILE_PATTERN.match(file_path):
        sys.exit(0)

    result = subprocess.run(
        ["ruff", "format", file_path],
        capture_output=True,
        text=True,
        timeout=8,
    )

    if result.returncode != 0:
        # Log the error but do not block — this is a PostToolUse hook
        print(f"[hookify] ruff format failed for '{file_path}': {result.stderr.strip()}")
    else:
        print(f"[hookify] Formatted '{file_path}' with ruff.")

    sys.exit(0)


if __name__ == "__main__":
    main()
```

**Generated settings entry** — `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/post-tool-use-format-python.py",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

---

### Example 3: Audit log — record every tool action to a daily log file

**Goal**: Write a timestamped record of every tool Claude uses (name, input summary) to a rotating daily log file for compliance auditing.

**Command:**

```
/hookify log every tool action Claude takes to an audit log
```

**Generated script** — `.claude/hooks/post-tool-use-audit-log.py`:

```python
# ---
# name: audit-log-all-tools
# event: PostToolUse
# description: Append a timestamped record of every tool call to a daily audit log
# author: hookify
# created: 2026-03-09
# conditions:
#   tool: all
#   action: log
# ---

import json
import os
import sys
from datetime import datetime, timezone

LOG_DIR = os.path.join(os.getcwd(), ".claude", "logs")
os.makedirs(LOG_DIR, exist_ok=True)


def summarize_input(tool_name: str, tool_input: dict) -> str:
    """Return a short human-readable summary of the tool input."""
    if tool_name in ("Write", "Edit", "Read"):
        return tool_input.get("file_path", "(unknown path)")
    if tool_name == "Bash":
        cmd = tool_input.get("command", "")
        return cmd[:120] + ("..." if len(cmd) > 120 else "")
    return json.dumps(tool_input)[:120]


def main():
    payload = json.load(sys.stdin)
    tool_name = payload.get("tool_name", "unknown")
    tool_input = payload.get("tool_input", {})

    now = datetime.now(tz=timezone.utc)
    log_filename = now.strftime("audit-%Y-%m-%d.log")
    log_path = os.path.join(LOG_DIR, log_filename)

    entry = (
        f"[{now.isoformat()}] "
        f"tool={tool_name} "
        f"input={summarize_input(tool_name, tool_input)}\n"
    )

    with open(log_path, "a", encoding="utf-8") as fh:
        fh.write(entry)

    sys.exit(0)


if __name__ == "__main__":
    main()
```

**Generated settings entry** — `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "all",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .claude/hooks/post-tool-use-audit-log.py",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

Log output written to `.claude/logs/audit-2026-03-09.log`:

```
[2026-03-09T14:02:11+00:00] tool=Read input=/project/src/main.py
[2026-03-09T14:02:15+00:00] tool=Edit input=/project/src/main.py
[2026-03-09T14:02:31+00:00] tool=Bash input=pytest tests/test_main.py -x
[2026-03-09T14:03:00+00:00] tool=Write input=/project/src/utils.py
```

---

### Example 4: Block prompts that appear to contain API keys or secrets

**Goal**: Intercept user prompts before Claude processes them, and block any that appear to contain API keys, tokens, or other secrets — displaying a reminder instead.

**Command:**

```
/hookify block prompts that contain what looks like an API key or secret token
```

**Generated script** — `.claude/hooks/user-prompt-submit-filter-secrets.py`:

```python
# ---
# name: filter-secrets-in-prompt
# event: UserPromptSubmit
# description: Block prompts that appear to contain API keys, tokens, or secrets
# author: hookify
# created: 2026-03-09
# conditions:
#   pattern: "(?i)(sk-[a-z0-9]{20,}|api[_-]?key\\s*[:=]\\s*\\S+|bearer\\s+[a-z0-9\\-._~+/]+=*)"
#   action: block
# ---

import json
import re
import sys

# Patterns that suggest an API key or secret token is present in the prompt
SECRET_PATTERNS = [
    re.compile(r"sk-[a-zA-Z0-9]{20,}"),            # OpenAI-style secret key
    re.compile(r"(?i)api[_-]?key\s*[:=]\s*\S+"),   # api_key = ... or api-key: ...
    re.compile(r"(?i)bearer\s+[a-zA-Z0-9\-._~+/]+=*"),  # Bearer token
    re.compile(r"(?i)secret\s*[:=]\s*\S{8,}"),     # secret = <value>
    re.compile(r"ghp_[a-zA-Z0-9]{36}"),             # GitHub personal access token
    re.compile(r"xoxb-[0-9]+-[a-zA-Z0-9]+"),        # Slack bot token
]


def contains_secret(prompt: str) -> bool:
    return any(pattern.search(prompt) for pattern in SECRET_PATTERNS)


def main():
    payload = json.load(sys.stdin)
    prompt = payload.get("prompt", "")

    if contains_secret(prompt):
        print(
            "[hookify] Your prompt appears to contain an API key or secret token. "
            "Please remove sensitive values before submitting. "
            "If you need to reference a key, describe it by name rather than pasting its value."
        )
        sys.exit(1)

    sys.exit(0)


if __name__ == "__main__":
    main()
```

---

## Requirements

| Requirement | Details |
|---|---|
| Claude Code | Any current version with hooks support |
| Python | Python 3.8 or later (used by generated hook scripts) |
| `.claude/` directory | Must be writable — hookify creates it if absent |
| `ruff` (optional) | Required only if you use the auto-format Python example |
| No other dependencies | Generated scripts use Python standard library only |

### Python version check

```bash
python3 --version
# Python 3.8+ required
```

### Verifying hooks are active

After running `/hookify`, confirm the hook is wired up by checking `.claude/settings.json`:

```bash
cat .claude/settings.json
```

You should see your new hook entry under the appropriate event key.

### Permissions

Hook scripts must be executable. hookify sets this automatically, but if you see permission errors:

```bash
chmod +x .claude/hooks/*.py
```

---

## Troubleshooting

### Hook does not appear to fire

**Symptom**: Claude edits a blocked file without the hook triggering.

**Check**:
- Confirm `.claude/settings.json` contains the hook entry
- Confirm the `matcher` field value matches the tool name exactly (case-sensitive: `Write`, not `write`)
- Run `python3 .claude/hooks/<script>.py` manually with test input to verify the script runs

```bash
echo '{"tool_name":"Write","tool_input":{"file_path":"/project/.env","content":""}}' \
  | python3 .claude/hooks/pre-tool-use-block-sensitive-files.py
echo $?   # Should print 1 for a blocked file
```

### Hook times out and fails open

**Symptom**: The hook does not block the action even though the pattern should match.

**Cause**: The script exceeds the 10-second timeout and Claude Code allows the action through (fail-open).

**Fix**: Profile the script and eliminate slow operations. Avoid synchronous network calls or running expensive subprocesses inline.

### Pattern does not match expected paths

**Symptom**: The hook fires on some files but not others.

**Check**: Test the regex directly in Python:

```python
import re
pattern = re.compile(r".*\.env(\..*)?" )
print(pattern.match("/project/.env.production"))   # Match object
print(pattern.match("/project/src/main.py"))       # None
```

Adjust the pattern in the script's `BLOCKED_PATTERN` constant and the YAML frontmatter comment.

### Multiple hooks in the same event

When multiple `PreToolUse` or `UserPromptSubmit` hooks are registered, they all run. If any one of them exits with code `1`, the tool call is blocked. Order of execution follows the order of entries in `settings.json`.

---

## Author

Anthropic (support@anthropic.com)

## Version

1.0.0
