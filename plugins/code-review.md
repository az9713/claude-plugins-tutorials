# code-review Plugin

**Author**: Anthropic (`support@anthropic.com`)
**Type**: Official Plugin (`plugins/code-review`)
**Version**: 1.0.0

---

## Overview

The `code-review` plugin provides fully automated pull request review inside Claude Code. It orchestrates a pipeline of specialized AI agents that independently analyze a PR from multiple angles — CLAUDE.md compliance, bug detection, historical context, prior PR comments, and in-code commentary — then applies a confidence-scoring layer to discard false positives before posting a concise, citation-rich review comment directly on GitHub.

Key design goals:

- **High signal, low noise.** Only issues that score 80 or above on a 0–100 confidence scale are surfaced.
- **Multi-perspective analysis.** Five parallel agents each own a distinct review concern, preventing blind spots.
- **Project-aware.** Reviews are grounded in the repository's own CLAUDE.md guidelines, not generic rules.
- **Automation-safe.** Duplicate reviews, draft PRs, and trivial automated PRs are silently skipped.

---

## Installation

The plugin is distributed as part of the official Claude Code plugin registry.

```bash
claude plugin add code-review
```

To verify the installation:

```bash
claude plugin list
```

You should see `code-review` in the output. No additional configuration file is required beyond having the GitHub CLI authenticated (see [Requirements](#requirements)).

---

## Commands

### `/code-review`

Runs the full 8-step automated review pipeline against the current pull request.

**Syntax**

```
/code-review
```

The command takes no arguments. Claude infers the active repository and open PR from the current working directory and the `gh` CLI context.

**Allowed tools (sandboxed)**

The command is restricted to a tightly scoped set of `gh` sub-commands:

| Tool | Purpose |
|---|---|
| `gh pr view` | Fetch PR metadata (state, title, author, existing comments) |
| `gh pr diff` | Retrieve the full unified diff of the PR |
| `gh pr list` | List open PRs in the repo |
| `gh pr comment` | Post the final review comment |
| `gh issue view` | Read linked issue context |
| `gh issue list` | List issues referenced in the PR |
| `gh search` | Search for prior PR history on affected files |

No write access beyond `gh pr comment` is granted, and no build steps or test runners are invoked.

---

## How It Works: The 8-Step Pipeline

### Step 1 — Eligibility Check

A lightweight Haiku agent reads the PR and immediately aborts if any of the following are true:

- The PR is **closed** or **merged**
- The PR is in **draft** state
- The PR is **trivial or automated** (e.g., dependency bumps, auto-generated changelogs, single-line typo fixes)
- A code review **from Claude already exists** on this PR

This prevents duplicate or wasted reviews before any expensive work begins.

```
Agent type : Haiku (fast, cheap)
Decision   : proceed | abort
```

### Step 2 — CLAUDE.md Gathering

A second Haiku agent walks the repository tree and returns the **file paths** (not the contents) of every CLAUDE.md that is relevant to the PR:

- The root-level `CLAUDE.md` (if present)
- Any `CLAUDE.md` files found in subdirectories containing files that the PR touched

These paths are passed to every downstream agent so that compliance checks are scoped correctly and links in the final comment resolve to the right file.

```
Agent type : Haiku
Output     : list of CLAUDE.md file paths
```

### Step 3 — PR Summary

A third Haiku agent fetches the PR diff and produces a plain-English summary of what the change does. This summary is injected as context for all five parallel review agents in Step 4, giving each one a shared understanding of intent.

```
Agent type : Haiku
Output     : short prose summary of the PR
```

### Step 4 — 5 Parallel Review Agents

Five Sonnet agents run concurrently. Each focuses on a distinct review lens and returns a structured list of issues along with a short reason for each flag.

| Agent | Focus | Tools used |
|---|---|---|
| **#1 — CLAUDE.md Compliance (A)** | Checks that the changes follow all instructions in the gathered CLAUDE.md files. Skips CLAUDE.md rules that are guidance for code-writing only and do not apply to a review. | `gh pr diff`, file reads via `gh` |
| **#2 — CLAUDE.md Compliance (B)** | Independent second pass of CLAUDE.md compliance. Two agents provide redundancy and cross-check each other's findings. | `gh pr diff`, file reads |
| **#3 — Bug Detector** | Shallow scan of the diff for obvious bugs. Deliberately avoids reading code outside the changed lines. Focuses on high-impact issues; skips nitpicks. | `gh pr diff` |
| **#4 — History Analyzer** | Reads git blame and commit history for the files touched by the PR to surface bugs that only become apparent with historical context (e.g., reverted patterns, known fragile areas). | `gh pr diff`, `gh search` |
| **#5 — Code Comment Analyzer** | Reads inline code comments in the modified files and checks whether the PR changes violate any guidance encoded in those comments. | `gh pr diff`, file reads |

```
Agent type : Sonnet (capable, thorough)
Output     : list of { issue_description, reason, agent_id }
```

### Step 5 — Confidence Scoring

For every issue collected from Step 4, a dedicated Haiku agent is launched in parallel. Each scorer receives:

- The full PR diff
- The issue description
- The relevant CLAUDE.md file paths (for cross-verification)

The scorer assigns a single integer from 0 to 100 according to the following rubric (passed verbatim):

| Score | Meaning |
|---|---|
| **0** | Not confident at all. This is a false positive that does not stand up to light scrutiny, or is a pre-existing issue. |
| **25** | Somewhat confident. This might be a real issue, but may also be a false positive. The agent was not able to verify it. Stylistic issues at this level were not explicitly called out in CLAUDE.md. |
| **50** | Moderately confident. The agent verified this is a real issue, but it might be a nitpick or rarely hit in practice. Relative to the rest of the PR it is not very important. |
| **75** | Highly confident. The agent double-checked and verified the issue is very likely real and will be hit in practice. The existing approach is insufficient. The issue is important and will directly impact functionality, or is directly mentioned in CLAUDE.md. |
| **100** | Absolutely certain. The agent confirmed the issue is definitely real, happens frequently in practice, and the evidence directly supports it. |

For CLAUDE.md-flagged issues, the scorer re-reads the relevant CLAUDE.md file to verify the guideline explicitly covers the issue before assigning a score above 50.

```
Agent type : Haiku (one per issue, all parallel)
Output     : { issue_id, score: 0|25|50|75|100 }
```

### Step 6 — Filtering

Issues with a confidence score **below 80** are discarded. If no issues remain after filtering, the pipeline stops here and no comment is posted. Silence is a valid, signal-carrying result.

```
threshold : 80
action if empty : stop, no comment posted
```

### Step 7 — Re-eligibility Check

Before writing anything to GitHub, a final Haiku agent repeats the check from Step 1. This guards against race conditions where the PR was closed, merged, or already reviewed by a human in the time the analysis took to run.

```
Agent type : Haiku
Decision   : proceed | abort
```

### Step 8 — GitHub Comment

Claude posts a review comment via `gh pr comment`. The comment is formatted precisely as shown below.

**When issues are found:**

```markdown
### Code review

Found 3 issues:

1. Missing null check before dereferencing `user.profile` (CLAUDE.md says "Always validate API response shapes before use")

https://github.com/owner/repo/blob/1d54823877c4de72b2316a64032a54afc404e619/src/api/users.ts#L42-L47

2. Memory leak: event listener added in `componentDidMount` but never removed (bug due to missing cleanup in `useEffect` return)

https://github.com/owner/repo/blob/1d54823877c4de72b2316a64032a54afc404e619/src/components/UserCard.tsx#L88-L96

3. Inconsistent naming: function uses `snake_case` (src/conventions/CLAUDE.md says "All functions must use camelCase")

https://github.com/owner/repo/blob/1d54823877c4de72b2316a64032a54afc404e619/src/utils/format_helpers.ts#L14-L19

Generated with [Claude Code](https://claude.ai/code)

<sub>- If this code review was useful, please react with 👍. Otherwise, react with 👎.</sub>
```

**When no issues are found:**

```markdown
### Code review

No issues found. Checked for bugs and CLAUDE.md compliance.

Generated with [Claude Code](https://claude.ai/code)
```

**Comment rules enforced internally:**

- Output is kept brief
- No emojis in the review body
- Every cited issue links to the exact code location using:
  - The full commit SHA (not an abbreviated hash or `HEAD`)
  - The repository name matching the reviewed repo
  - `#L<start>-L<end>` line range notation
  - At least one line of surrounding context on each side of the flagged code

---

## Use Case Examples

### Example 1 — Catching a CLAUDE.md Violation

Your project has a root `CLAUDE.md` that says:

```markdown
All public API endpoints must validate request payloads with Zod schemas before processing.
```

A developer opens a PR adding a new `POST /users` endpoint without a Zod schema. The two CLAUDE.md compliance agents flag it, the confidence scorer verifies the CLAUDE.md explicitly mentions this requirement and assigns a score of 100, and the review comment is posted:

```markdown
### Code review

Found 1 issue:

1. New endpoint `POST /users` does not validate the request body with a Zod schema
   (CLAUDE.md says "All public API endpoints must validate request payloads with Zod schemas before processing")

https://github.com/owner/repo/blob/a3f92c1.../src/routes/users.ts#L55-L72
```

The developer adds the schema, pushes, and re-runs `/code-review`. The second run finds no issues and posts a clean result.

---

### Example 2 — Detecting a Bug Introduced by a Refactor

A PR moves authentication logic into a new shared helper. The bug detector agent notices that the error path in the new helper does not call `res.end()`, meaning HTTP connections will hang on auth failures. No CLAUDE.md rule covers this — it is a pure logic bug.

The confidence scorer assigns 75 (highly confident, real and impactful). The issue clears the 80 threshold? No — 75 is below 80, so it is filtered. However, a second issue found by the history analyzer — the same helper already had a similar hanging-connection bug reverted six months ago, making the pattern well-established — scores 100. That issue is posted:

```markdown
### Code review

Found 1 issue:

1. `authMiddleware` does not call `res.end()` on the error path, causing connections to hang
   (bug due to missing `res.end()` — a previous version of this pattern was reverted in commit a1b2c3d)

https://github.com/owner/repo/blob/9e8d7f6.../src/middleware/auth.ts#L31-L45
```

---

### Example 3 — Clean PR, No Comment Needed

A developer opens a PR that fixes a typo in a config value and updates a corresponding test. All five agents run. The only candidate issues are:

- A pre-existing unused import in a nearby file (pre-existing, scored 0)
- A comment suggesting the test name could be more descriptive (nitpick, scored 25)

Both fall below 80. No comment is posted. The absence of a comment is itself a positive signal — it means no high-confidence issues were found.

---

### Example 4 — Draft PR Skipped Automatically

A developer pushes a work-in-progress branch and marks it as a draft PR while running `/code-review` out of curiosity. Step 1 detects the draft state and the pipeline aborts immediately. No agents spin up, no comment appears, and Claude reports that the review was skipped because the PR is a draft.

---

### Example 5 — Large Feature PR with Multiple Issues

A 400-line PR touches the authentication system, a shared data-access layer, and two React components. The five agents find eleven candidate issues in total. After confidence scoring:

- 4 issues score below 80 (pre-existing problem, two nitpicks, one linter-catchable type mismatch)
- 7 issues score 80 or above

The posted comment lists all 7, each with a citation and a GitHub permalink to the exact lines. The review takes approximately 90 seconds end-to-end due to the parallel agent architecture.

---

## Requirements

### GitHub CLI (`gh`)

The plugin uses the `gh` CLI exclusively for all GitHub interactions. It must be installed and authenticated before running `/code-review`.

**Install:**

```bash
# macOS (Homebrew)
brew install gh

# Windows (winget)
winget install --id GitHub.cli

# Linux (apt)
sudo apt install gh

# Or download directly from https://cli.github.com/
```

**Authenticate:**

```bash
gh auth login
```

Follow the prompts to log in via browser or token. Verify authentication:

```bash
gh auth status
```

Required `gh` scopes: `repo` (to read PR diffs and post comments).

### GitHub Repository Access

The repository being reviewed must be hosted on GitHub (not GitLab, Bitbucket, or a self-hosted Git server). The authenticated `gh` user must have at least **read access** to the repository to fetch diffs and **write access** (or "Can comment" on a fork) to post review comments.

### CLAUDE.md Files (Optional but Recommended)

CLAUDE.md files are not required for the plugin to run, but they are the primary source of project-specific guidelines. Without them, only bug detection and historical analysis run. With them, the two CLAUDE.md compliance agents have concrete, verifiable rules to check against.

Recommended structure:

```
repo-root/
  CLAUDE.md                  # Top-level project guidelines
  src/
    CLAUDE.md                # Guidelines specific to src/
    api/
      CLAUDE.md              # Guidelines specific to the API layer
```

Each CLAUDE.md can contain coding standards, naming conventions, required patterns, security rules, or any guidance you want Claude to enforce during review.

### Claude Code Version

Use the latest release of Claude Code. The plugin relies on the parallel sub-agent capability introduced in the Claude Code Agent SDK.

---

## False Positive Filtering Reference

The following categories of issues are explicitly excluded during Steps 4 and 5, regardless of how plausible they appear:

| Category | Example |
|---|---|
| Pre-existing issues | A bug on a line the PR did not touch |
| Apparent bugs that are not bugs | Code that looks wrong but is intentional by design |
| Pedantic nitpicks | Issues a senior engineer would not raise in a review |
| Linter / compiler / type-checker concerns | Missing imports, type errors, formatting, test failures — CI covers these |
| General quality issues | Lack of test coverage, broad security posture, poor docs — unless CLAUDE.md explicitly requires them |
| Silenced lint rules | Issues that are suppressed with a `// eslint-disable`, `# noqa`, or equivalent comment |
| Intentional behavioral changes | Changes in functionality that are clearly part of the stated PR goal |
| Issues outside the PR diff | Real problems, but on lines the PR did not modify |

---

## Configuration

### Adjusting the Confidence Threshold

The default threshold is **80**. To change it, edit the command definition at:

```
plugins/code-review/commands/code-review.md
```

Find the line:

```
Filter out any issues with a score less than 80.
```

Replace `80` with your preferred value. Setting a lower threshold (e.g., `60`) will surface more issues at the cost of more false positives. Setting a higher threshold (e.g., `90`) will produce fewer, higher-certainty comments.

### Adding Custom Review Agents

To extend the pipeline with domain-specific agents (e.g., security, accessibility, performance), add new agent definitions in `commands/code-review.md` under Step 4. Follow the same pattern as the existing agents:

```markdown
f. Agent #6: Check all database queries in the diff for missing indexes or N+1 patterns,
   using the schema files as reference. Return any performance issues found.
```

The confidence scoring step in Step 5 automatically applies to any new issues returned by added agents — no additional changes are needed.

### Adjusting Agent Model Tiers

The pipeline uses Haiku for fast, cheap triage tasks (Steps 1, 2, 3, 5, 7) and Sonnet for the substantive review work (Step 4). These tiers are set in the command definition and can be changed to match your cost and quality preferences.

---

## Troubleshooting

### No comment is posted after running `/code-review`

This is expected behavior in several legitimate cases:

1. **PR is closed, draft, or automated** — Step 1 aborts the pipeline.
2. **PR was already reviewed** — Step 1 detects the existing review and skips.
3. **All issues scored below 80** — Step 6 filtered everything; the PR passed review.
4. **PR changed state during review** — Step 7 re-eligibility check aborted the pipeline.

To disambiguate, check Claude's session output for which step terminated.

### `gh` command errors

```
Error: gh: command not found
```

Install the GitHub CLI following the instructions in [Requirements](#requirements).

```
Error: HTTP 401: Must have push access to create a comment
```

The authenticated GitHub user does not have comment access on this repository. Authenticate with a token that has `repo` scope:

```bash
gh auth login --scopes repo
```

### Code links are broken in GitHub

GitHub renders Markdown links to code only when all of the following are true:

- The SHA is the **full 40-character commit hash** (not `HEAD`, not a 7-character abbreviation)
- The **repository name** in the URL matches the repo being reviewed
- The path uses `#L<start>-L<end>` notation (e.g., `#L42-L47`)
- The line range includes at least one line of context around the flagged code

Correct format:

```
https://github.com/owner/repo/blob/1d54823877c4de72b2316a64032a54afc404e619/src/file.ts#L42-L47
```

### Review flags issues from outside the PR diff

This indicates a false positive that should have been filtered. The bug detector agent is instructed to stay within the changed lines, but edge cases exist. You can lower the threshold further or add a note to your CLAUDE.md explicitly stating:

```markdown
During code review, only flag issues introduced in the current PR, not pre-existing issues.
```

### Reviews are slow on large PRs

The five parallel Sonnet agents are the primary time cost. For a large PR (200+ lines changed), expect 60–120 seconds total. This is normal. Consider splitting very large PRs to reduce review time and improve the precision of each review.

---

## Related Plugins

| Plugin | Description |
|---|---|
| `feature-dev` | Multi-agent feature implementation with built-in code architect and reviewer agents |
| `claude-md-management` | Tools for creating and maintaining CLAUDE.md files that the code-review plugin relies on |
| `commit-commands` | Commit, push, and PR creation helpers that pair naturally with automated code review |
