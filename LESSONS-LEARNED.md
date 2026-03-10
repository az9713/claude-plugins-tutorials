# Lessons Learned: Avoiding Missed Items in Batch Documentation Tasks

## Incident Summary

When documenting all plugins in `claude-plugins-official-main/`, the first pass produced docs for only 17 of 29 plugins (59%), missing 12 entirely. The gap was only caught when the user manually compared source directory count against doc count.

---

## Root Cause Analysis

### Cause 1: Truncated Glob Output (Primary)

**What happened**: The `Glob` tool was called with a broad pattern (`**/*`) that matched hundreds of files. The output was truncated with the message:

```
(Results are truncated. Consider using a more specific path or pattern.)
```

Files appearing alphabetically after `frontend-design/` were missing from the results. This truncated list became the basis for all downstream work.

**Why it matters**: Glob truncation is silent data loss. The tool returns partial results without an error, so it's easy to treat them as complete.

### Cause 2: Hardcoded List Passed to Subagent

**What happened**: The Explore agent was given an explicit list of plugin names extracted from the truncated Glob output:

```
"The plugins I can see are:
- agent-sdk-dev
- clangd-lsp
- ...
- frontend-design"
```

The agent found a few more by exploring further, but started from an incomplete seed list and didn't perform an exhaustive directory enumeration.

**Why it matters**: When you pass an incomplete list to a subagent, the subagent has no way to know items are missing. It will dutifully process what you gave it and report success.

### Cause 3: No Verification Before Dispatching Work

**What happened**: No one ran `ls plugins/` to get the definitive directory listing before launching 16 parallel documentation agents. A 2-second command would have revealed 29 entries, not 17.

**Why it matters**: The cost of verification is trivial compared to the cost of redoing missed work. In this case, the missing 12 plugins required a second round of research + 7 more agents + ~15 minutes of additional elapsed time.

---

## Prevention Checklist

Use this checklist when performing batch operations across a directory of items (documenting, reviewing, migrating, etc.):

### Before Starting

- [ ] **Use `ls` for enumeration, not `Glob`**. When you need a list of subdirectories, `ls -1 <dir>/` gives you the complete, untruncated list. `Glob` is for finding files by pattern, not for exhaustive directory enumeration.
- [ ] **Count items explicitly**. Run `ls -1 <dir>/ | wc -l` and state the count out loud: "There are N items to process." This creates an auditable checkpoint.
- [ ] **Never hardcode a list you derived from truncated output**. If any tool output says "truncated" or "results limited", treat the data as incomplete and re-query with a narrower scope.

### When Delegating to Subagents

- [ ] **Give agents a discovery task, not a fixed list**. Instead of "process these 12 items", say "enumerate ALL subdirectories in X and process each one." Let the agent discover the work, don't pre-filter it.
- [ ] **Or verify the list first, then delegate**. Get the definitive list yourself via `ls`, confirm the count, then pass the verified list to agents.

### After Completing

- [ ] **Cross-check source vs output**. Compare the source directory listing against the output files:
  ```bash
  # Source items
  ls -1 source_dir/ | sort > /tmp/source.txt
  # Output items (strip .md extension)
  ls -1 output_dir/ | sed 's/.md$//' | sort > /tmp/output.txt
  # Find missing
  diff /tmp/source.txt /tmp/output.txt
  ```
- [ ] **Report the count**. Always state "Created N of M docs" so discrepancies are immediately visible.

---

## Quick Reference: Tool Selection for Enumeration

| Goal | Right Tool | Wrong Tool | Why |
|------|-----------|------------|-----|
| List all subdirectories | `ls -1 dir/` | `Glob("dir/*/")` | ls never truncates |
| Count items | `ls -1 dir/ \| wc -l` | Counting Glob results | Glob may truncate |
| Find files by pattern | `Glob("**/*.md")` | `ls` + `grep` | Glob handles recursion well |
| Search file contents | `Grep` | `Glob` | Different purposes |
| Exhaustive file tree | `find` or `ls -R` | `Glob("**/*")` | Glob truncates on large trees |

---

## Anti-Patterns to Avoid

### 1. "I can see these items, so these are all the items"
Truncated output looks like complete output. Always verify the count independently.

### 2. "The agent said it found everything"
Agents work with the information they're given. If you seed them with an incomplete list, they'll return incomplete results and report success.

### 3. "I'll check for gaps later"
Later often means after the user catches it. Build verification into the workflow, not after it.

### 4. "Glob with **/* will get everything"
It will get everything *up to the truncation limit*. For broad enumeration, use `ls` first to get the list, then use `Glob` or `Read` for specific files within each item.

---

## Applied Example

### Bad Workflow (What Happened)
```
1. Glob("plugins/**/*")           → truncated, got ~60% of files
2. Extract plugin names from output → incomplete list of 12
3. Send list to agent              → agent found 17, missed 12
4. Launch 16 doc agents            → 17 docs created
5. User catches the gap            → redo with 7 more agents
```

### Good Workflow (What Should Have Happened)
```
1. ls -1 plugins/                  → complete list of 29 directories
2. ls -1 plugins/ | wc -l          → "29 plugins to document"
3. For each: read key files        → targeted Glob/Read per plugin
4. Launch doc agents with full list → 29 docs created
5. Cross-check: 29 source = 29 docs → confirmed complete
```

Time saved: ~15 minutes of redo + user frustration.
