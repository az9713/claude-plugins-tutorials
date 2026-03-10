# ralph-loop Plugin

**Author**: Anthropic
**Type**: Official Plugin (`plugins/`)
**Version**: 1.0.0

---

## Overview

`ralph-loop` is a Claude Code plugin that enables continuous, self-referential AI development loops. Named after the Ralph Wiggum technique, it runs Claude in a `while true` loop — feeding the same prompt back to Claude after every iteration — until the task is declared complete.

Each iteration, Claude wakes up with no new instructions, but it does have full visibility into everything it has already done: files written, code changed, and a git history of every commit made during the loop. This allows Claude to self-correct, continue incrementally, and work toward a well-defined completion goal without requiring human input at each step.

The loop is deliberately simple. It does not use memory injection, context summarisation, or state serialisation. Instead it relies on the filesystem and git history as the shared medium through which each iteration communicates with the next. Claude reads what exists, decides what still needs doing, and acts — until the loop ends.

### The Ralph Wiggum Technique

The "Ralph Wiggum technique" refers to running an AI in a naive, unconditional loop with the same prompt. Like the character, the loop does not adapt its input — it simply repeats. What makes this productive is that Claude does not receive a blank slate each iteration: it inherits the accumulated state of all prior iterations through the files and git history visible in the working directory. The technique works best when the task is well-scoped, the completion condition is unambiguous, and the codebase provides clear signals of progress.

### Core Design Principles

| Principle | Meaning |
|---|---|
| **Same prompt, every iteration** | The exact prompt provided by the user is fed to Claude unchanged each loop cycle — no dynamic injection, no mutation. |
| **State lives in the filesystem** | Files and git history are the only state shared between iterations. Nothing is passed through Claude's memory. |
| **Completion promise is a strict truthfulness test** | If a `--completion-promise` is set, Claude may output that exact text only when the statement is completely and unequivocally true. |
| **Loop state tracked in `.claude/ralph-loop.local.md`** | A local markdown file records iteration count and loop configuration. It is created at loop start and deleted on cancellation or completion. |

---

## Installation

`ralph-loop` ships as part of the official Anthropic plugins repository. No additional installation steps are required beyond having Claude Code set up.

If you are managing plugins manually, ensure the plugin folder is present at:

```
plugins/ralph-loop/
```

and that your `.claude-plugin/plugin.json` includes `ralph-loop` in your active plugins list.

After installation, the `/ralph-loop`, `/cancel-ralph`, and `/help` commands become available in your Claude Code session.

---

## Commands

### `/ralph-loop`

**File**: `plugins/ralph-loop/commands/ralph-loop.md`

Starts a Ralph Loop. Executes a setup script, then enters a `while true` cycle that feeds the same prompt back to Claude after each iteration. Claude reads the current state of the filesystem and git history on each wake to determine what work remains.

**Syntax:**

```
/ralph-loop PROMPT [--max-iterations N] [--completion-promise TEXT]
```

**Arguments:**

| Argument | Required | Description |
|---|---|---|
| `PROMPT` | Required | The task prompt Claude receives at the start of every iteration. This is fed back unchanged each cycle. |
| `--max-iterations N` | Optional | Maximum number of loop iterations to run before stopping automatically. If omitted, the loop runs indefinitely until the completion promise is met or the loop is cancelled manually. |
| `--completion-promise TEXT` | Optional | A declarative statement that, when completely and unequivocally true, Claude must output verbatim to end the loop. See the Completion Promise section below for critical rules. |

**Usage examples:**

```
# Loop with no limit — runs until manually cancelled
/ralph-loop "Add comprehensive test coverage to all service files"

# Loop with a maximum iteration cap
/ralph-loop "Refactor the data access layer to use the repository pattern" --max-iterations 10

# Loop with a completion promise
/ralph-loop "Fix all failing tests" --completion-promise "All tests pass with zero failures"

# Loop with both a cap and a promise
/ralph-loop "Add JSDoc comments to all exported functions" --max-iterations 20 --completion-promise "Every exported function has a JSDoc comment"
```

**What happens at start:**

1. The setup script runs, initialising loop state
2. `.claude/ralph-loop.local.md` is created, recording the prompt, iteration count (starting at 0), max iterations (if set), and completion promise (if set)
3. Iteration 1 begins — Claude receives the prompt and starts working
4. At the end of each iteration, Claude commits any changes to git, increments the iteration counter in `.claude/ralph-loop.local.md`, and the loop feeds the same prompt back
5. On each subsequent iteration, Claude reads the filesystem and git log to understand what has already been done before continuing

**What Claude sees each iteration:**

- The unchanged original prompt
- All files currently present in the working directory
- The full git history, including commits made by previous iterations
- The contents of `.claude/ralph-loop.local.md` (iteration count, configuration)

Claude does not receive a summary of what previous iterations did. It must infer progress from the code and history directly.

#### Completion Promise

The `--completion-promise` argument defines the exit condition for the loop as a declarative sentence.

**Critical rule**: Claude may output the completion promise text **only** when the statement it describes is **completely and unequivocally true**. This is not a soft signal or a best-effort check. If any doubt exists — if there are still failing tests, missing comments, unimplemented features, or partially completed work — Claude must not output the promise. It must continue working.

The loop ends when Claude outputs the exact completion promise string.

**Good completion promises:**

```
"All tests pass with zero failures"
"Every exported function has a JSDoc comment"
"The build completes with no errors or warnings"
"All TODO comments in src/ have been resolved"
```

**Weak completion promises to avoid:**

```
# Too vague — Claude cannot verify this objectively
"The code is improved"

# Subjective — no clear pass/fail test
"The codebase looks clean"

# Unmeasurable — Claude has no way to confirm this
"Performance is better"
```

A completion promise works best when it describes a state that Claude can verify mechanically: running tests, checking for the presence of comments, inspecting build output, counting TODO markers.

---

### `/cancel-ralph`

**File**: `plugins/ralph-loop/commands/cancel-ralph.md`

Cancels an active Ralph Loop. Reads the current loop state from `.claude/ralph-loop.local.md`, reports the iteration count reached, and removes the file to halt the loop.

**Syntax:**

```
/cancel-ralph
```

**Arguments:** None.

**What it does:**

1. Checks for the presence of `.claude/ralph-loop.local.md`
2. If the file exists, reads its contents to retrieve the current iteration count and loop configuration
3. Reports a summary of the loop that ran: prompt used, iterations completed, whether a completion promise was set
4. Removes `.claude/ralph-loop.local.md`, which signals the loop to stop

**Behaviour when no loop is active:**

If `.claude/ralph-loop.local.md` does not exist, `/cancel-ralph` reports that no active Ralph Loop was found and takes no further action.

**Example output:**

```
Ralph Loop cancelled.

  Prompt:            "Fix all failing tests"
  Iterations run:    7
  Completion promise: "All tests pass with zero failures"
  Status:            Cancelled before promise was met

.claude/ralph-loop.local.md removed.
```

**When to use this command:**

- The loop is stuck and making no forward progress
- The task requirements have changed mid-loop
- You want to inspect the current state before allowing the loop to continue
- The loop has hit an unexpected state you want to diagnose manually

---

### `/help`

**File**: `plugins/ralph-loop/commands/help.md` (127 lines)

Explains the Ralph Loop plugin, the Ralph Wiggum technique, and all available commands. Renders inline in Claude Code as a concise reference guide covering the loop mechanism, command syntax, completion promise rules, and cancellation.

**Syntax:**

```
/help
```

**Arguments:** None.

Run `/help` at any time to get a contextual explanation of what the plugin does and how to use it effectively. This is particularly useful when starting a new session or handing the plugin to a team member unfamiliar with the loop model.

---

## How It Works

### The Loop Mechanism

Ralph Loop implements a `while true` cycle around Claude Code. The loop structure in pseudocode:

```
setup()
write_state_file(prompt, max_iterations, completion_promise)

iteration = 1

while true:
    feed_prompt_to_claude(prompt)

    if claude_output contains completion_promise:
        break

    if max_iterations set and iteration >= max_iterations:
        break

    if state_file_deleted:  # /cancel-ralph was run
        break

    iteration += 1
    update_state_file(iteration)
```

At no point is the prompt modified between iterations. Claude receives the same text every time.

### State File: `.claude/ralph-loop.local.md`

The state file is a markdown document created in `.claude/` at loop start. It records:

```markdown
# Ralph Loop State

prompt: Fix all failing tests
iteration: 4
max-iterations: 20
completion-promise: All tests pass with zero failures
started: 2026-03-10T09:14:00Z
```

This file serves two purposes:

1. **Loop control**: The loop checks for this file's presence each cycle. If it has been deleted (by `/cancel-ralph` or manually), the loop stops.
2. **Iteration tracking**: The iteration count is incremented here after each cycle, giving Claude a visible counter it can read to understand how much work has already been done.

The file is named `ralph-loop.local.md` (with `.local.`) to signal that it is ephemeral and should not be committed to version control. Add `.claude/*.local.md` to your `.gitignore` if it is not already excluded.

### Git as the Iteration Memory

Each loop iteration ends with Claude committing its changes to git. This is the mechanism by which Claude accumulates context across iterations. On the next wake, Claude runs `git log` and reads recent diffs to understand what the previous iteration accomplished.

This design means:

- **No hidden state**: Everything Claude did is visible in the git history
- **No context window accumulation**: Each iteration is a fresh Claude session with bounded context
- **Resumability**: A loop can be inspected, paused, or resumed by examining the git log
- **Auditability**: The full history of what the loop did is preserved indefinitely

### Why the Same Prompt Works

Repeating an identical prompt is effective because the prompt describes a goal, not a procedure. A prompt like "Fix all failing tests" is valid on every iteration regardless of which tests are currently failing. Claude re-reads the codebase and tests on each wake to understand the current state, so the work it does adapts naturally even though the instruction does not change.

The loop terminates not because the prompt changes, but because the world changes to the point where the completion promise becomes true.

---

## How to Use

### Start a Loop with a Completion Promise

For any long-running iterative task, define a precise completion condition using `--completion-promise`. This ensures the loop terminates as soon as the work is done and no sooner.

```
/ralph-loop "Add type annotations to all functions in src/" --completion-promise "Every function in src/ has a complete type annotation"
```

Let the loop run. Check in on git log to observe progress:

```bash
git log --oneline
```

### Start a Loop with a Maximum Iteration Cap

For exploratory or uncertain tasks, set `--max-iterations` to bound the total work Claude can do. This prevents runaway loops and lets you inspect intermediate state.

```
/ralph-loop "Improve the error messages in the API handlers" --max-iterations 5
```

After 5 iterations, the loop stops automatically. Review the git history, assess the state, and either start a new loop or continue manually.

### Use Both Together

Combining `--completion-promise` and `--max-iterations` gives the best of both: the loop ends as soon as the goal is met, but cannot run indefinitely if the goal proves harder than anticipated.

```
/ralph-loop "Remove all console.log statements from src/" --max-iterations 15 --completion-promise "No console.log statements remain in src/"
```

### Cancel a Running Loop

To stop a loop before it finishes, run `/cancel-ralph` in a separate Claude Code session or directly in the terminal:

```
/cancel-ralph
```

This removes `.claude/ralph-loop.local.md`, which the loop checks on each cycle. The current iteration will finish before the loop reads the cancellation signal, so there may be a brief delay before the loop stops.

### Inspect Loop State Without Cancelling

To check how many iterations have run without stopping the loop, read the state file directly:

```bash
cat .claude/ralph-loop.local.md
```

You can also monitor progress through git:

```bash
git log --oneline -20
```

---

## Use Case Examples

### Example 1: Fix All Failing Tests

**Scenario**: A codebase has a number of failing tests following a large refactor. You want Claude to work through them iteratively without manual intervention between each fix.

```
/ralph-loop "Run the test suite and fix any failing tests. Commit after each fix. Do not modify test files — only fix the implementation." --completion-promise "All tests pass with zero failures"
```

**How it runs**:

- Iteration 1: Claude runs the test suite, identifies failing tests, fixes the most straightforward ones, commits
- Iteration 2: Claude re-runs tests, sees fewer failures, continues with the remaining failures
- Iteration 3 onward: Claude works through progressively harder failures, re-running tests each time to verify
- Final iteration: All tests pass. Claude outputs the exact completion promise string. Loop ends.

**What makes this work well**: The completion promise is mechanically verifiable — Claude can run the tests and read the output. The instruction to not modify tests keeps the loop focused and prevents gaming the condition.

---

### Example 2: Add Documentation to a Codebase

**Scenario**: A large JavaScript codebase has no JSDoc comments on its exported functions. You want to add documentation incrementally without a massive single commit.

```
/ralph-loop "Add JSDoc comments to exported functions in src/ that are missing them. Do one file per iteration. Commit each file separately." --max-iterations 30 --completion-promise "Every exported function in src/ has a JSDoc comment"
```

**How it runs**:

- Each iteration: Claude scans for undocumented exported functions, picks one file, documents it, commits
- Claude uses git history to see which files it has already documented in previous iterations
- After all files are documented, Claude verifies the completion promise is true and outputs it
- Loop ends before `--max-iterations` is reached because the promise is met first

**What makes this work well**: The per-file-per-iteration constraint keeps each iteration small and easy to review. The `--max-iterations` safety cap prevents the loop from running indefinitely if the completion check has an edge case.

---

### Example 3: Incremental Codebase Cleanup

**Scenario**: A codebase has accumulated technical debt: unused imports, dead code, TODO comments, and inconsistent naming. You want Claude to work through it gradually.

```
/ralph-loop "Clean up technical debt: remove unused imports, delete dead code, resolve TODO comments, and fix inconsistent naming conventions. Make small, focused commits. Prioritise by impact." --max-iterations 25
```

**How it runs**:

- Iteration 1: Claude identifies and tackles the highest-impact issues — likely unused imports across many files
- Iteration 2: Claude moves on to dead code removal, guided by what it sees in the git log from iteration 1
- Subsequent iterations: Claude works through TODOs and naming fixes, committing each logical unit of work
- Loop ends when `--max-iterations` is reached or the user cancels with `/cancel-ralph`

**Note**: This example does not use a completion promise because "clean codebase" is subjective and not mechanically verifiable. The `--max-iterations` cap bounds the work, and the git history gives a clear record of what was done. Run `/cancel-ralph` when you are satisfied with the state.

---

## Requirements

| Requirement | Details |
|---|---|
| **Claude Code** | Must be installed and active |
| **Git repository** | Required — Claude commits work after each iteration, and git history is the primary mechanism for inter-iteration context |
| **Writable `.claude/` directory** | The loop creates and updates `.claude/ralph-loop.local.md` during the run |
| **Well-scoped prompt** | The loop works best when the prompt describes a finite, verifiable goal rather than an open-ended improvement |
| **Verifiable completion promise (recommended)** | Completion promises should describe a state Claude can test mechanically, such as a passing test suite or the absence of a specific pattern in files |

### `.gitignore` recommendation

The state file `.claude/ralph-loop.local.md` is ephemeral and should not be committed. Add the following to your `.gitignore` if not already present:

```
.claude/*.local.md
```

### When to Use This Plugin

**Best suited for**:
- Iterative bug-fixing tasks with a clear pass/fail test (e.g., test suite, linter, build)
- Bulk documentation or annotation tasks across many files
- Progressive refactoring where each step is small and independently committable
- Long-running cleanup tasks that would be tedious to supervise step-by-step

**Not suited for**:
- Tasks requiring interactive clarification at each step
- Work that cannot be broken into independently committable units
- Tasks with subjective or unmeasurable completion conditions and no iteration cap
- Situations where you need to review each change before Claude proceeds to the next

### Completion Promise Checklist

Before starting a loop with `--completion-promise`, verify the following:

- [ ] The statement is declarative and describes a final state, not a process
- [ ] The state it describes can be verified by running a command or reading files
- [ ] There is a clear binary answer to whether the statement is true or false
- [ ] The statement cannot be trivially satisfied by deleting things (e.g., "no failing tests" achieved by deleting test files)
- [ ] If the promise cannot be met, you have also set `--max-iterations` as a fallback cap

---

## Troubleshooting

**Loop does not stop when the promise should be met**

Verify that the completion promise Claude is checking matches the exact text provided in `--completion-promise`. Claude must output the promise string verbatim to trigger loop exit. Check the loop output for the exact string.

Also verify the promise is genuinely true. Claude will not output the promise if it detects any remaining work, even if the remaining work is minor. This is by design — the completion promise is a strict truthfulness test.

**Loop makes no progress across iterations**

This typically means the prompt does not give Claude enough direction to make incremental progress, or the task requires interactive clarification that the loop structure cannot provide. Consider:

- Adding more specific direction to the prompt
- Breaking the task into smaller sub-tasks, each with its own loop
- Running the task interactively instead of in a loop

**Loop runs but commits nothing**

If Claude is not committing after each iteration, the git history will not accumulate and subsequent iterations will lack context. Ensure your prompt includes an explicit instruction to commit after completing work each iteration, for example: "Commit your changes after each iteration with a descriptive message."

**`.claude/ralph-loop.local.md` was committed by accident**

Delete the file from git history if needed, and add `.claude/*.local.md` to your `.gitignore` to prevent future accidental commits:

```bash
git rm --cached .claude/ralph-loop.local.md
echo ".claude/*.local.md" >> .gitignore
git add .gitignore
git commit -m "Exclude ralph-loop state file from version control"
```

**Loop does not stop after `/cancel-ralph`**

The loop checks for the state file at the start of each iteration, not mid-iteration. If Claude is in the middle of a long iteration, the cancellation will take effect at the next cycle boundary. Wait for the current iteration to finish.

---

## Author

Anthropic

## Version

1.0.0
