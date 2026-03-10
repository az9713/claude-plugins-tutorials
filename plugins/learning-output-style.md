# learning-output-style Plugin

> **Author**: Anthropic (support@anthropic.com)
> **Type**: Official Plugin (`plugins/`)
> **Category**: Output Style / Interactive Learning

---

## Overview

The `learning-output-style` plugin transforms every Claude Code session into an active, collaborative learning experience. Rather than silently implementing everything for you, Claude engages you at meaningful decision points — asking you to write the code that matters most — while handling the mechanical scaffolding itself.

This plugin combines the unshipped **Learning output style** with the explanatory functionality found in the `explanatory-output-style` plugin. The result is a mode that bridges the gap between passive observation ("Claude writes everything") and total independence ("write it all yourself"). It is purpose-built for developers who want to grow alongside their AI assistant.

**Core premise**: Learning is deepened when you write the code, not just read it. At decision points involving business logic, error handling, and algorithms, Claude will pause, explain the requirements, share context from the codebase, and ask you to implement — then review what you wrote and continue from there.

> **WARNING**: Do not install this plugin unless you are comfortable with the additional token cost and the interactive rhythm it introduces. Sessions will take longer than standard Claude Code sessions because they are structured around back-and-forth contribution rather than fully automated output.

---

## Installation

Install from the Claude Code plugin marketplace:

```bash
/plugin install learning-output-style@claude-plugin-directory
```

Or browse via the plugin discovery interface:

```bash
/plugins > Discover > search "learning-output-style"
```

Once installed, the plugin activates automatically at the start of every session via a `SessionStart` hook. No additional configuration or slash commands are required to enable learning mode.

To temporarily disable without uninstalling:

```bash
/plugins > learning-output-style > Disable
```

To remove entirely:

```bash
/plugins > learning-output-style > Uninstall
```

---

## How It Works

### Session Activation

When your session starts, the plugin injects instructions into Claude's context via a `SessionStart` hook. This is functionally similar to a persistent `CLAUDE.md` entry, but distributed through the plugin system so it is portable across projects and teams.

The hook runs a shell script that outputs additional context as `additionalContext` in the `hookSpecificOutput` payload:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "SessionStart",
    "additionalContext": "You are in 'learning' output style mode..."
  }
}
```

This context modifies Claude's behaviour for the entire session without altering the default system prompt — it extends it.

### Plugin File Structure

```
plugins/learning-output-style/
├── .claude-plugin/
│   └── plugin.json              # Plugin metadata
├── hooks/
│   └── hooks.json               # SessionStart hook registration
├── hooks-handlers/
│   └── session-start.sh         # Hook logic and injected context
├── LICENSE
└── README.md
```

### The Decision Point System

During a session, Claude continuously evaluates every planned implementation step against two questions:

1. Is this a meaningful learning opportunity for the user?
2. Does this code contain business logic, custom algorithms, or non-obvious error handling?

If yes to either, Claude stops, presents a **Contribution Request** — a structured prompt containing context, requirements, and a code scaffold — and waits for your implementation before continuing.

If no (the code is boilerplate, configuration, or obvious utility logic), Claude implements it directly and explains what it wrote and why.

### Contribution Request Format

When Claude reaches a decision point, it presents output in this format:

```
`? Your Turn ────────────────────────────────────`
[Context about what needs to be written]
[Relevant codebase patterns to follow]
[Specific requirements for this piece]

Scaffold:
[Partial code with blanks to fill in]
`─────────────────────────────────────────────────`
```

After you submit your implementation, Claude responds with:

```
`★ Insight ───────────────────────────────────────`
[Review of your approach]
[Alternative approaches considered]
[Codebase-specific notes about your implementation]
`─────────────────────────────────────────────────`
```

Claude then integrates your code into the broader implementation and continues.

---

## When You Write Code vs When Claude Writes Code

The division of responsibility is deliberate and consistent. Understanding it helps you predict the rhythm of a learning mode session.

### You Write Code When:

**Business logic**
Code that encodes domain rules specific to your application. This is where misunderstandings are most costly and where writing the code yourself builds the deepest understanding.

```python
# Claude will ask you to implement this:
def calculate_subscription_price(user: User, plan: Plan, coupon: Coupon | None) -> Decimal:
    # Business rules: pro-rated billing, coupon stacking rules,
    # grandfathered pricing for legacy users, tax calculation
    ...
```

**Error handling and recovery**
Non-obvious failure modes, retry logic, partial failure handling, and degraded-mode behaviour. These decisions reveal assumptions about reliability that only the developer can make.

```typescript
// Claude will ask you to implement this:
async function syncUserData(userId: string): Promise<SyncResult> {
    // What happens if the remote is unreachable?
    // What if partial data arrives?
    // When do we retry vs fail fast?
    ...
}
```

**Algorithms and data transformations**
Custom sorting, filtering, ranking, scoring, or transformation logic where the exact implementation affects correctness, not just style.

```go
// Claude will ask you to implement this:
func rankSearchResults(results []Result, query Query, userHistory []Event) []Result {
    // Recency weighting, personalisation signals,
    // penalty for low-engagement results
    ...
}
```

**Architectural decisions at code level**
When the task requires choosing between meaningful trade-offs that will affect the shape of the codebase (e.g., whether to use an interface or a concrete type, whether to inline or extract).

### Claude Writes Code When:

**Boilerplate and scaffolding**

```python
# Claude implements this directly:
class UserRepository:
    def __init__(self, db: Database):
        self.db = db
    # Standard CRUD method signatures...
```

**Obvious utility implementations**

```typescript
// Claude implements this directly:
function formatCurrency(amount: number, currency: string): string {
    return new Intl.NumberFormat('en-US', { style: 'currency', currency }).format(amount);
}
```

**Configuration and wiring**

```json
{
  "database": {
    "host": "localhost",
    "port": 5432,
    "pool": { "min": 2, "max": 10 }
  }
}
```

**Test setup and teardown**

```python
# Claude implements this directly:
@pytest.fixture
def test_db():
    db = create_test_database()
    yield db
    db.drop_all_tables()
```

**Standard library wrapping**

```go
// Claude implements this directly:
func readJSONFile(path string, v any) error {
    data, err := os.ReadFile(path)
    if err != nil {
        return fmt.Errorf("reading file: %w", err)
    }
    return json.Unmarshal(data, v)
}
```

---

## How to Use

### Starting a Session

Simply start Claude Code normally. Learning mode activates automatically:

```bash
claude
```

You will see a session-start acknowledgement:

```
Learning mode active. I'll ask for your contributions at meaningful decision points
and provide insights after each step. Sessions take longer but build deeper understanding.
```

### Responding to Contribution Requests

When Claude presents a `? Your Turn` block:

1. Read the context and requirements carefully
2. Write your implementation in the chat (or paste from your editor)
3. Optionally explain your reasoning — Claude will factor it into the review

You can also:

- **Ask for a hint**: Type `hint` and Claude will narrow the requirements without writing the solution
- **Ask for an example**: Type `example` and Claude will show a parallel implementation from elsewhere in the codebase
- **Skip a contribution**: Type `skip` and Claude will implement it directly (no penalty, just noted)
- **Ask Claude to take over entirely**: Type `take over` and Claude will finish the session in standard mode

### Working with Hints

```
You: hint

Claude:
`? Hint ──────────────────────────────────────────`
Think about what happens when the cache is cold vs warm.
The existing CacheService (src/cache/cache.service.ts:34) uses
the stale-while-revalidate pattern — your implementation should
be consistent with that contract.
`─────────────────────────────────────────────────`
```

### Navigating Insights

After Claude reviews your contribution, the `★ Insight` block contains three parts:

- **Review**: An honest assessment of your approach, including what works well and what could be strengthened
- **Alternatives**: One or two other valid approaches and the trade-offs between them
- **Codebase note**: How your implementation fits the patterns already established in the project

You can ask follow-up questions about any insight before Claude continues.

---

## Use Case Examples

### Example 1: Building an Authentication Middleware

**Scenario**: You ask Claude to add JWT authentication to an Express API.

**What Claude does first** (implements directly):

- Installs and imports the `jsonwebtoken` package
- Creates the middleware file with the function signature and exports
- Wires the middleware into the router registration

**What Claude asks you to implement**:

```
`? Your Turn ────────────────────────────────────`
The core token verification logic is yours to write.

Context:
- Tokens are signed with RS256 (public key at config/keys/public.pem)
- The existing AuthService (src/auth/auth.service.ts) exposes
  `getUserFromToken(token: string): Promise<User | null>`
- Failed auth should return 401, not throw
- Expired tokens and invalid tokens need distinct error messages
  (see existing error codes in src/errors/codes.ts)

Requirements:
1. Extract the Bearer token from the Authorization header
2. Verify the token using AuthService
3. Attach the user to req.user on success
4. Return appropriate error responses on failure

Scaffold:
async function authMiddleware(req: Request, res: Response, next: NextFunction) {
    // your implementation here
}
`─────────────────────────────────────────────────`
```

**After you submit**, Claude reviews:

```
`★ Insight ───────────────────────────────────────`
Your implementation correctly separates the missing-token case (400)
from the invalid-token case (401) — that distinction matters for
clients that need to know whether to refresh vs re-authenticate.

One alternative worth knowing: some teams skip the Bearer prefix
check entirely and try to verify whatever arrives, letting the JWT
library reject non-tokens. That approach is slightly more permissive
but reduces surface area for prefix-format bugs.

Codebase note: Your error response shape matches the existing
ErrorResponseDTO pattern used in src/errors/http.ts — good
consistency. Claude will continue wiring this into the route guards.
`─────────────────────────────────────────────────`
```

---

### Example 2: Implementing a Retry Queue

**Scenario**: You ask Claude to add a retry queue for failed webhook deliveries.

**What Claude does first** (implements directly):

- The `WebhookQueue` class shell with constructor and property declarations
- The database schema migration for the queue table
- The scheduler registration that calls the queue processor

**What Claude asks you to implement**:

```
`? Your Turn ────────────────────────────────────`
The retry scheduling algorithm is yours to write.

Context:
- Failed webhooks are retried up to MAX_RETRIES (currently 5, see config/webhooks.ts)
- The existing queue uses exponential backoff for email notifications
  (see src/notifications/email-queue.ts:67 for the pattern)
- Webhook payloads can be large — avoid storing them in memory between retries
- The `WebhookAttempt` model (src/models/webhook-attempt.model.ts) tracks
  attempt_number, last_attempted_at, and next_attempt_at

Requirements:
1. Calculate the next retry time using exponential backoff with jitter
2. Update the WebhookAttempt record
3. Decide when a webhook has permanently failed (not just transiently)
4. Return a ProcessResult indicating outcome

Scaffold:
async function scheduleRetry(attempt: WebhookAttempt): Promise<ProcessResult> {
    // your implementation here
}
`─────────────────────────────────────────────────`
```

---

### Example 3: Writing a Data Normalisation Function

**Scenario**: You ask Claude to add normalisation for user-submitted product data before saving to the database.

**What Claude does first** (implements directly):

- The `NormalisationService` class and its dependency injection registration
- Calls to the normalisation service in the product controller
- Unit test file scaffolding with describe blocks and mock setup

**What Claude asks you to implement**:

```
`? Your Turn ────────────────────────────────────`
The normalisation rules are yours to write — they encode business
decisions that only your team can make.

Context:
- Product names come from three sources: manual entry, CSV import,
  API integration. Each has different quality characteristics.
- The existing CategoryNormaliser (src/normalisers/category.normaliser.ts)
  shows the pattern: pure function, returns a NormalisationResult with
  value and a list of applied transformations for audit logging
- Marketing requires that all transformation steps are logged for
  compliance (see src/audit/audit.service.ts)

Requirements:
1. Trim and collapse internal whitespace
2. Normalise Unicode to NFC form
3. Strip leading catalogue codes (format: [A-Z]{2,4}-\d{4,6})
4. Truncate to 200 characters, breaking only on word boundaries
5. Flag names that are suspiciously short (<3 chars after normalisation)
6. Return a NormalisationResult with the cleaned value and transformation log

Scaffold:
function normaliseProductName(raw: string, source: DataSource): NormalisationResult {
    const transformations: string[] = [];
    // your implementation here
    return { value: /* cleaned name */, transformations, flagged: false };
}
`─────────────────────────────────────────────────`
```

---

## Requirements

- **Claude Code** installed and authenticated
- A project with an existing codebase (the plugin tailors contribution requests to patterns it finds in your code — it works best with context to draw from)
- Willingness to engage interactively — learning mode sessions require more back-and-forth than standard sessions
- Acceptance of higher token usage per session due to the injected context, contribution reviews, and insight blocks

No additional tools, MCP servers, or configuration files are required beyond the plugin itself.

---

## Comparison with explanatory-output-style

Both `learning-output-style` and `explanatory-output-style` inject educational content into sessions via `SessionStart` hooks and share the same `★ Insight` visual format. They serve different needs.

| Dimension | `explanatory-output-style` | `learning-output-style` |
|---|---|---|
| **Core mode** | Passive observation with explanation | Active contribution with guidance |
| **Who writes business logic** | Claude | You |
| **Who writes boilerplate** | Claude | Claude |
| **Insight timing** | Before and after code blocks | After your contributions |
| **Session pacing** | Continuous (Claude drives) | Interactive (you and Claude alternate) |
| **Best for** | Understanding unfamiliar codebases | Building skills and ownership |
| **Can skip contributions** | N/A | Yes, via `skip` command |
| **Hint system** | No | Yes |
| **Token cost** | Moderate increase over default | Higher increase over default |
| **Suitable for urgent tasks** | Yes | No — too slow for time-sensitive work |
| **Recommended experience level** | Any | Intermediate — requires enough knowledge to attempt implementations |

### Choosing between them

Use `explanatory-output-style` when:
- You are new to a codebase and need to understand it quickly
- You want explanations without slowing down delivery
- Time pressure is real

Use `learning-output-style` when:
- You want to deepen your own skills, not just ship faster
- You are onboarding to a codebase and want to write code, not just read it
- You are pair-programming with Claude as the navigator
- You are practising implementation patterns in an unfamiliar language or framework

Both plugins can be installed simultaneously but only one should be enabled at a time, as they both inject session-level context that will conflict if combined.

---

## Migration Guide from Deprecated Output Styles

If you previously configured an output style via the now-deprecated `outputStyle` setting:

**Deprecated configuration (no longer works):**

```json
{
  "outputStyle": "Learning"
}
```

```json
{
  "outputStyle": "Explanatory"
}
```

**Replacement:**

| Deprecated style | Replacement plugin |
|---|---|
| `"Learning"` | `learning-output-style` |
| `"Explanatory"` | `explanatory-output-style` |
| `"Concise"` | No direct replacement — use `CLAUDE.md` to request concise responses |
| `"Auto"` (default) | No plugin needed — this is Claude's baseline behaviour |

**Migration steps:**

1. Remove the `outputStyle` key from your configuration file
2. Install the corresponding plugin:
   ```bash
   /plugin install learning-output-style@claude-plugin-directory
   ```
3. Verify the plugin is active:
   ```bash
   /plugins
   ```
   The plugin should appear in your installed plugins list with status `enabled`.

**Note on portability**: Unlike the old `outputStyle` setting, which was tied to a single Claude Code installation, plugins are distributable. You can share the same learning mode behaviour across a team by having all members install the same plugin, or by forking and customising it for your organisation's specific learning goals.

To personalise the plugin (for example, to adjust which types of code trigger contribution requests), create a local copy:

```bash
# Ask Claude to help you fork and customise the plugin
"Read https://docs.claude.com/en/docs/claude-code/plugins.md and create a
local copy of learning-output-style that I can modify"
```

---

## Managing the Plugin

| Action | How |
|---|---|
| Disable (keep installed) | `/plugins > learning-output-style > Disable` |
| Re-enable | `/plugins > learning-output-style > Enable` |
| Uninstall (remove from device) | `/plugins > learning-output-style > Uninstall` |
| Update | `/plugin update learning-output-style` |
| Create a personalised fork | Ask Claude to copy and modify the plugin files |

More information on the plugin system is available in the [official Claude Code plugin documentation](https://docs.claude.com/en/docs/claude-code/plugins.md).
