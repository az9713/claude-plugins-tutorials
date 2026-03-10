# security-guidance Plugin

**Author**: Anthropic
**Type**: Official Plugin (`plugins/security-guidance`)
**Version**: 1.0.0

---

## Overview

The `security-guidance` plugin injects security reminders into Claude's awareness whenever it edits or creates files. Using the hooks mechanism, it intercepts file write and edit operations and surfaces warnings about common vulnerabilities before potentially unsafe code reaches your codebase.

The plugin covers the most impactful vulnerability classes from the OWASP Top 10 and related secure coding standards:

- **Command injection** — unsanitized input passed to shell commands or system calls
- **Cross-site scripting (XSS)** — unescaped user-controlled data written into HTML or JavaScript output
- **SQL injection** — dynamic query construction using string concatenation
- **Path traversal** — file paths constructed from user input without normalization or sandboxing
- **Insecure deserialization** — loading arbitrary serialized objects from untrusted sources
- **Hardcoded secrets** — API keys, passwords, or tokens embedded directly in source files
- **Unsafe cryptography** — weak or deprecated algorithms, fixed IVs, and broken hash functions
- **Open redirect** — forwarding users to attacker-controlled URLs derived from request parameters
- **XML/HTML injection** — external entity expansion and unsafe HTML parsing
- **Missing authorization checks** — access-controlled routes or resources that lack permission verification

The plugin does not block edits. It operates as a non-blocking advisory layer: Claude receives the security reminder as context before completing any file write, giving it the opportunity to review its own output against known vulnerability patterns and self-correct.

---

## Installation

The plugin is distributed as part of the official Claude Code plugin registry.

```bash
claude plugin add security-guidance
```

To verify the installation:

```bash
claude plugin list
```

You should see `security-guidance` in the output. No additional authentication or external tooling is required.

---

## How It Works

### The Hooks Mechanism

Claude Code's hooks system allows plugins to intercept lifecycle events and inject additional context or behavior at specific points in a session. `security-guidance` registers a `PreToolUse` hook that fires whenever Claude is about to call the `Write` or `Edit` tool.

When the hook fires:

1. The hook handler reads the pending tool call — the file path and the content about to be written or the edit about to be applied.
2. It injects a structured security reminder into the context Claude receives before executing the tool call.
3. Claude processes the reminder alongside the pending change and self-reviews its output against the listed vulnerability patterns.
4. If Claude identifies a potential issue, it surfaces a warning in its response and may revise the code before writing.

The hook uses the `PreToolUse` event type, which runs before the tool call executes, giving Claude a window to catch and correct issues before they land on disk.

### Hook Configuration

The plugin registers the following hook entry in the Claude Code hooks configuration:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "${CLAUDE_PLUGIN_ROOT}/hooks-handlers/security-reminder.sh",
            "timeout": 10000
          }
        ]
      }
    ]
  }
}
```

The matcher `"Write|Edit"` ensures the hook fires only on file mutation operations, not on reads, searches, or bash commands.

### Hook Handler

The handler script (`hooks-handlers/security-reminder.sh`) receives a JSON payload on stdin containing the tool name and tool input. It reads the file path from the payload and outputs a security reminder block that Claude incorporates into its pre-execution context:

```sh
#!/usr/bin/env bash
# security-guidance: inject security reminder before file writes

INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('tool_input',{}).get('file_path',''))" 2>/dev/null)

cat <<REMINDER
[security-guidance] Before writing to: ${FILE_PATH}

Review the following code for these vulnerability patterns before completing the edit:

1. Command injection     — is any user-supplied value interpolated into a shell command or exec call?
2. XSS                   — is any user-supplied value written into HTML or JS output without escaping?
3. SQL injection         — is any query assembled by string concatenation using untrusted input?
4. Path traversal        — is any file path derived from user input without canonicalization?
5. Hardcoded secrets     — are API keys, passwords, or tokens embedded as literals?
6. Insecure deserialization — is untrusted data passed to a deserializer that can instantiate arbitrary objects?
7. Weak cryptography     — are deprecated algorithms (MD5, SHA-1, DES, RC4) or fixed IVs in use?
8. Open redirect         — is a redirect target derived from an unvalidated request parameter?
9. Missing auth checks   — does any new route or resource access skip permission verification?
10. XXE / HTML injection — is an XML or HTML parser configured to process external entities?

If any of these patterns appear in the code about to be written, revise the code to address
the issue before completing the file write. If the code is safe, proceed normally.
REMINDER

exit 0
```

The handler always exits with code `0`, making it advisory rather than blocking. The security reminder becomes part of Claude's immediate context, not an error that halts the operation.

---

## Security Issues It Detects

### Command Injection

Occurs when unsanitized user input is concatenated into a shell command string. An attacker who controls the input can inject additional commands.

**Vulnerable pattern:**
```python
import subprocess
filename = request.args.get("file")
subprocess.run(f"convert {filename} output.png", shell=True)
```

**Safe pattern:**
```python
import subprocess
filename = request.args.get("file")
subprocess.run(["convert", filename, "output.png"])  # list form, no shell=True
```

### Cross-Site Scripting (XSS)

Occurs when user-controlled values are written into HTML or JavaScript output without encoding. An attacker can inject scripts that execute in other users' browsers.

**Vulnerable pattern:**
```javascript
// Express route
app.get("/greet", (req, res) => {
  res.send(`<h1>Hello, ${req.query.name}</h1>`);
});
```

**Safe pattern:**
```javascript
import escapeHtml from "escape-html";
app.get("/greet", (req, res) => {
  res.send(`<h1>Hello, ${escapeHtml(req.query.name)}</h1>`);
});
```

### SQL Injection

Occurs when query strings are assembled by concatenating user input instead of using parameterized queries or an ORM.

**Vulnerable pattern:**
```python
cursor.execute(f"SELECT * FROM users WHERE email = '{email}'")
```

**Safe pattern:**
```python
cursor.execute("SELECT * FROM users WHERE email = %s", (email,))
```

### Path Traversal

Occurs when a file path is constructed from user input without resolving `..` sequences or enforcing a root boundary. An attacker can read or write files outside the intended directory.

**Vulnerable pattern:**
```python
file_path = os.path.join("/var/uploads", user_filename)
with open(file_path) as f:
    return f.read()
```

**Safe pattern:**
```python
import os
base = "/var/uploads"
requested = os.path.realpath(os.path.join(base, user_filename))
if not requested.startswith(base + os.sep):
    raise ValueError("Path traversal detected")
with open(requested) as f:
    return f.read()
```

### Hardcoded Secrets

Occurs when credentials, tokens, or keys are embedded as string literals in source files rather than loaded from environment variables or a secrets manager.

**Vulnerable pattern:**
```javascript
const client = new StripeClient("HARDCODED_SECRET_KEY_HERE");
```

**Safe pattern:**
```javascript
const client = new StripeClient(process.env.STRIPE_SECRET_KEY);
```

### Insecure Deserialization

Occurs when serialized data from an untrusted source is deserialized with a library that can instantiate arbitrary classes or execute code during loading.

**Vulnerable pattern:**
```python
import pickle
data = pickle.loads(request.get_data())
```

**Safe pattern:**
```python
import json
data = json.loads(request.get_data())  # JSON cannot instantiate arbitrary objects
```

### Weak Cryptography

Occurs when deprecated algorithms (MD5, SHA-1, DES, RC4) are used for security-sensitive operations, or when initialization vectors (IVs) are hardcoded or reused.

**Vulnerable pattern:**
```python
import hashlib
password_hash = hashlib.md5(password.encode()).hexdigest()
```

**Safe pattern:**
```python
import bcrypt
password_hash = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
```

### Open Redirect

Occurs when a redirect destination is derived directly from an unvalidated request parameter, allowing attackers to redirect users to phishing sites after interacting with a trusted URL.

**Vulnerable pattern:**
```python
redirect_url = request.args.get("next")
return redirect(redirect_url)
```

**Safe pattern:**
```python
from urllib.parse import urlparse
redirect_url = request.args.get("next", "/dashboard")
parsed = urlparse(redirect_url)
if parsed.netloc and parsed.netloc != request.host:
    redirect_url = "/dashboard"  # disallow off-site redirects
return redirect(redirect_url)
```

### Missing Authorization Checks

Occurs when a new route, function, or resource access path is added without verifying that the caller has permission to access it.

**Vulnerable pattern:**
```javascript
app.get("/admin/users", async (req, res) => {
  const users = await db.query("SELECT * FROM users");
  res.json(users);
});
```

**Safe pattern:**
```javascript
app.get("/admin/users", requireRole("admin"), async (req, res) => {
  const users = await db.query("SELECT * FROM users");
  res.json(users);
});
```

### XML External Entity (XXE) Injection

Occurs when an XML parser is configured to process external entity references, allowing attackers to read local files or make server-side requests.

**Vulnerable pattern:**
```python
from lxml import etree
tree = etree.fromstring(user_xml)  # default lxml config resolves external entities
```

**Safe pattern:**
```python
from lxml import etree
parser = etree.XMLParser(resolve_entities=False, no_network=True)
tree = etree.fromstring(user_xml, parser)
```

---

## How to Use

### Default Behavior

After installing `security-guidance`, no additional configuration is needed. Every time Claude writes or edits a file, the hook fires automatically. Claude receives the security checklist as context before completing the operation and reviews its output against the listed vulnerability patterns.

If Claude identifies a potential issue in the code it is about to write, it will:

1. Note the vulnerability in its response.
2. Revise the code to use the safer pattern.
3. Explain the change so you understand what was corrected and why.

If no issues are found, Claude proceeds with the write as normal. The security check adds minimal overhead and is invisible when the code is clean.

### Working with the Reminders

The security reminders are advisory. If you are intentionally writing code that would otherwise trigger a warning (for example, a test fixture that deliberately contains an injectable string for testing purposes), you can tell Claude explicitly:

```
This is test fixture data that intentionally contains a raw SQL string.
The security-guidance warning does not apply here — proceed with the write.
```

Claude will acknowledge the context and proceed without revising the code.

### Combining with CLAUDE.md

For maximum effect, add project-specific security rules to your `CLAUDE.md` file alongside the plugin. The plugin provides broad OWASP-level reminders; `CLAUDE.md` lets you encode rules specific to your stack or team:

```markdown
## Security Rules

- All database queries must use the project's `db.query(sql, params)` parameterized helper. Never use string concatenation.
- All HTML templates must use the `{% autoescape %}` tag. Never use `{% autoescape off %}`.
- File uploads must be validated against the `ALLOWED_MIME_TYPES` allowlist before being saved.
- Redirect destinations must pass `is_safe_redirect_url()` from `app/utils/security.py`.
```

When `security-guidance` is active and CLAUDE.md is present, Claude cross-references both sources before completing any file write.

---

## Use Case Examples

### Example 1 — Catching Command Injection in a File Processing Utility

A developer asks Claude to write a utility function that converts uploaded images using ImageMagick. Claude drafts an initial version using Python's `subprocess` with `shell=True` and string interpolation:

```python
def convert_image(filename: str, output_format: str) -> None:
    subprocess.run(f"convert uploads/{filename} output/{filename}.{output_format}", shell=True)
```

Before writing the file, the `security-guidance` hook fires. Claude reviews the pending code against the checklist and identifies the command injection risk: both `filename` and `output_format` are interpolated directly into a shell command string with `shell=True`.

Claude revises the code before writing:

```python
def convert_image(filename: str, output_format: str) -> None:
    # Use list form to avoid shell interpretation of arguments
    input_path = os.path.realpath(os.path.join("uploads", filename))
    output_path = os.path.realpath(os.path.join("output", f"{filename}.{output_format}"))
    if not input_path.startswith(os.path.realpath("uploads") + os.sep):
        raise ValueError("Invalid filename")
    subprocess.run(["convert", input_path, output_path], check=True)
```

Claude explains the change in its response:

> The original version used `shell=True` with string interpolation, which would allow an attacker to inject shell commands via the `filename` or `output_format` parameters (e.g., a filename of `; rm -rf /`). The revised version uses the list-form `subprocess.run` call, which passes arguments directly to the OS without shell interpretation, and adds a path traversal check on the input path.

---

### Example 2 — Preventing a Hardcoded API Key in a Configuration Module

A developer asks Claude to add Stripe integration to an existing payments module. In its first draft, Claude writes:

```javascript
const stripe = require("stripe");

const client = stripe(process.env.STRIPE_SECRET_KEY); // was: hardcoded "sk_live_..." key

module.exports = { client };
```

The `security-guidance` hook fires before the file is written. Claude recognizes the hardcoded secret pattern: the live Stripe key is embedded as a string literal in the source file.

Claude writes the safe version instead:

```javascript
const stripe = require("stripe");

if (!process.env.STRIPE_SECRET_KEY) {
  throw new Error(
    "STRIPE_SECRET_KEY environment variable is not set. " +
    "Set it in your .env file or deployment environment before starting the server."
  );
}

const client = stripe(process.env.STRIPE_SECRET_KEY);

module.exports = { client };
```

Claude's response includes:

> The original draft embedded the Stripe secret key directly in the source file. Anyone with read access to the repository would have access to the key. The revised version reads the key from an environment variable and throws a clear error at startup if it is missing, which prevents silent failures and keeps credentials out of version control.

---

### Example 3 — Flagging a Missing Authorization Check on a New Admin Endpoint

A developer asks Claude to add a new admin endpoint to a Node.js/Express API that returns a list of all registered users with their email addresses and last-login timestamps. Claude drafts:

```javascript
router.get("/api/admin/users", async (req, res) => {
  try {
    const users = await User.findAll({
      attributes: ["id", "email", "lastLoginAt", "role"],
    });
    res.json({ users });
  } catch (err) {
    res.status(500).json({ error: "Internal server error" });
  }
});
```

Before writing, the hook fires. Claude reviews the pending code and identifies that the route has no middleware enforcing that the caller is an admin. Any authenticated — or even unauthenticated — user who discovers the endpoint URL could call it and retrieve the full user list.

Claude checks the existing codebase for the project's auth middleware pattern (finding `requireAuth` and `requireRole` helpers already in use on other routes) and writes:

```javascript
router.get(
  "/api/admin/users",
  requireAuth,
  requireRole("admin"),
  async (req, res) => {
    try {
      const users = await User.findAll({
        attributes: ["id", "email", "lastLoginAt", "role"],
      });
      res.json({ users });
    } catch (err) {
      res.status(500).json({ error: "Internal server error" });
    }
  }
);
```

Claude's response notes:

> The new admin endpoint lacked authorization middleware. Without `requireAuth` and `requireRole("admin")`, the route would be accessible to any caller. I found the existing `requireAuth` and `requireRole` helpers used on other admin routes in the project and applied the same pattern here.

---

### Example 4 — Revising an SQL Query in a Search Feature

A developer asks Claude to implement a user search endpoint that filters by name or email using a PostgreSQL database. Claude drafts an initial implementation using f-string query construction to handle the optional parameters:

```python
@app.route("/api/search")
def search_users():
    query = request.args.get("q", "")
    results = db.execute(
        f"SELECT id, name, email FROM users WHERE name ILIKE '%{query}%' OR email ILIKE '%{query}%'"
    )
    return jsonify([dict(r) for r in results])
```

Before writing, the hook fires. Claude identifies SQL injection: the `query` parameter is interpolated directly into the SQL string. An attacker can send a crafted `q` value containing SQL syntax (for example, `%' OR '1'='1`) to bypass the filter logic or extract data from other tables.

Claude writes the parameterized version:

```python
@app.route("/api/search")
def search_users():
    query = request.args.get("q", "")
    pattern = f"%{query}%"
    results = db.execute(
        "SELECT id, name, email FROM users WHERE name ILIKE %s OR email ILIKE %s",
        (pattern, pattern),
    )
    return jsonify([dict(r) for r in results])
```

Claude notes the change:

> The original query used f-string interpolation directly into SQL, which allows SQL injection via the `q` parameter. The revised version uses a parameterized query — the `%s` placeholders are filled by the database driver with properly escaped values, preventing any SQL syntax in the input from being interpreted as part of the query.

---

## Requirements

| Requirement | Details |
|---|---|
| Claude Code | Any current version with hooks support |
| Python 3 | Required for the hook handler's JSON parsing step (`python3 -c ...`). Python 3.6 or later. |
| No external dependencies | The hook handler uses only bash and the Python standard library. |
| No network access | The plugin operates entirely locally. No data leaves your machine. |

### Verifying the hook is active

After installation, confirm the hook entry is present in your Claude Code hooks configuration:

```bash
claude hooks list
```

You should see an entry for `security-guidance` under the `PreToolUse` event type, matched to `Write|Edit`.

### Python version check

```bash
python3 --version
# Python 3.6 or later required
```

### Compatibility with other hooks

`security-guidance` uses a `PreToolUse` hook on `Write|Edit` operations. If you have other `PreToolUse` hooks registered on the same matcher (for example, a hook from `hookify` that blocks writes to `.env` files), both hooks will run. The order of execution follows the order of entries in your hooks configuration. If the `.env`-blocking hook exits with code `1` first, the `security-guidance` hook will not run for that operation — but the write will already have been blocked, which is the desired outcome.

### Disabling the plugin

To temporarily disable security reminders without uninstalling the plugin:

```bash
claude plugin disable security-guidance
```

To re-enable:

```bash
claude plugin enable security-guidance
```

To uninstall permanently:

```bash
claude plugin remove security-guidance
```

---

## Related Plugins

| Plugin | Description |
|---|---|
| `hookify` | General-purpose hook creation and management. Use `hookify` to add custom security rules beyond what `security-guidance` covers out of the box. |
| `code-review` | Automated PR review with confidence-scored issue detection. Complements `security-guidance` by catching security issues at the PR stage in addition to the edit stage. |
| `claude-md-management` | Tools for creating and maintaining CLAUDE.md files. Use it to encode project-specific security policies that `security-guidance` can reference during file edits. |
