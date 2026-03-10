# commit-commands

**Author**: Anthropic (support@anthropic.com)
**Type**: Official Plugin
**Source**: `plugins/commit-commands`

---

## Overview

`commit-commands` is an official Claude Code plugin that streamlines your git workflow by reducing multi-step terminal operations into a single slash command. Instead of manually running `git status`, `git add`, `git commit`, `git push`, and `gh pr create` in sequence, you invoke one command and Claude handles the entire operation in a single coordinated message.

The plugin ships three commands that cover the full development lifecycle: committing work in progress, publishing a complete feature as a pull request, and cleaning up stale local branches after remote branches are deleted.

**Key design principle**: each command is designed to execute all its git operations in a single Claude response, so there is no back-and-forth prompting during the workflow. You run the command and Claude acts immediately.

---

## Installation

Install the plugin using the Claude Code plugin manager:

```bash
claude plugin add commit-commands
```

After installation the three slash commands become available in any Claude Code session. No additional configuration is required beyond having `git` and (for `/commit-push-pr`) the GitHub CLI `gh` available on your `PATH`.

To confirm the plugin is active:

```bash
claude plugin list
```

You should see `commit-commands` in the output.

---

## Commands

### `/commit`

**Description**: Creates a git commit by inspecting the current working state, reviewing recent commit history to learn the repository's message style, then staging and committing all relevant changes in one operation.

**Allowed tools**: `git add`, `git status`, `git commit`

#### What Claude does internally

1. Runs `git status` to see which files are modified, untracked, or already staged.
2. Runs `git diff HEAD` to read both staged and unstaged changes in full.
3. Runs `git branch --show-current` to understand the current branch context.
4. Runs `git log --oneline -10` to read the last ten commit messages and infer the repository's commit style (conventional commits, imperative mood, ticket prefix, etc.).
5. Drafts a commit message that matches the style observed in step 4.
6. Calls `git add` on the relevant files and `git commit` with the drafted message, all within the same response.

#### Usage

```
/commit
```

No arguments required.

#### Example session

```
You: /commit

Claude: [calls git status, git diff HEAD, git branch --show-current, git log --oneline -10]
        [calls git add src/auth/login.ts src/auth/logout.ts]
        [calls git commit -m "feat(auth): add logout endpoint and clear session cookie"]
```

Claude does not ask you to confirm the message before committing. If you want to review the message first, run `git log -1` immediately after to inspect it, and amend with `git commit --amend` if needed.

#### Commit message style matching

The command reads the ten most recent commits before drafting a message. Common patterns it will detect and follow:

| Repo uses | Claude will produce |
|---|---|
| Conventional Commits (`feat:`, `fix:`, `chore:`) | `feat(scope): description` |
| Imperative mood (`Add`, `Fix`, `Remove`) | `Add pagination to user list endpoint` |
| Ticket prefix (`PROJ-123`) | `PROJ-456 Fix null pointer in payment service` |
| Plain sentences | `Updated configuration to use environment variables` |

#### Security behaviour

The command respects the Claude Code safety protocol and will not commit files that appear to contain secrets, such as `.env`, `credentials.json`, or private key files. If Claude skips a file it considers sensitive, it will note this in its output. You can stage the file manually before running `/commit` if the skip was incorrect.

---

### `/commit-push-pr`

**Description**: Runs the complete feature-shipping workflow in a single command: optionally creates a feature branch, commits all changes, pushes to origin, and opens a pull request via the GitHub CLI. Everything happens in one Claude response.

**Allowed tools**: `git checkout --branch`, `git add`, `git status`, `git push`, `git commit`, `gh pr create`

#### What Claude does internally

1. Runs `git status` and `git diff HEAD` to understand current changes.
2. Runs `git branch --show-current` to check the current branch.
3. If the current branch is `main` (or `master`), creates a new feature branch with a descriptive name derived from the changes (e.g., `feat/add-user-avatar-upload`).
4. Stages and commits the changes with an appropriate message.
5. Pushes the branch to `origin` with `git push -u origin <branch>`.
6. Creates a pull request using `gh pr create` with a title and a body that includes:
   - A short summary section with 1-3 bullet points describing the changes
   - A test plan section as a markdown checklist
   - A Claude Code attribution footer
7. Returns the PR URL so you can open it immediately.

All six steps run inside a single Claude response.

#### Usage

```
/commit-push-pr
```

No arguments required.

#### Example session

```
You: /commit-push-pr

Claude: [calls git status, git diff HEAD, git branch --show-current]
        [calls git checkout -b feat/stripe-webhook-validation]
        [calls git add src/webhooks/stripe.ts tests/webhooks/stripe.test.ts]
        [calls git commit -m "feat(webhooks): validate Stripe signature before processing events"]
        [calls git push -u origin feat/stripe-webhook-validation]
        [calls gh pr create --title "feat(webhooks): validate Stripe signature before processing events"
                            --body "## Summary
        - Add HMAC signature verification for incoming Stripe webhook events
        - Return 400 on invalid or missing signature header
        - Add unit tests covering valid, invalid, and missing signature cases

        ## Test plan
        - [ ] Run `npm test` and confirm all webhook tests pass
        - [ ] Send a test webhook from the Stripe dashboard and verify it is accepted
        - [ ] Manually send a request with a wrong signature and verify 400 response

        Generated with Claude Code"]

        PR created: https://github.com/your-org/your-repo/pull/142
```

#### Branch naming

When creating a branch from `main`, Claude derives the name from the nature of the changes. Examples:

| Changes | Generated branch name |
|---|---|
| Adding a new API endpoint | `feat/add-payments-endpoint` |
| Fixing a bug in authentication | `fix/auth-token-expiry` |
| Updating dependencies | `chore/update-dependencies` |
| Refactoring database layer | `refactor/db-connection-pool` |

If you are already on a feature branch, Claude will commit and push on the current branch without creating a new one.

#### PR description structure

The generated pull request body always follows this structure:

```markdown
## Summary
- <change bullet 1>
- <change bullet 2>
- <change bullet 3 if needed>

## Test plan
- [ ] <test step 1>
- [ ] <test step 2>
- [ ] <test step 3>

Generated with [Claude Code](https://claude.com/claude-code)
```

---

### `/clean_gone`

**Description**: Identifies all local git branches whose upstream has been deleted (marked `[gone]` in `git branch -v`), removes any associated git worktrees, and then deletes the branches. This keeps your local branch list clean after pull requests are merged and their remote branches are deleted.

**Allowed tools**: Bash (unrestricted for git commands in this command)

#### What Claude does internally

The command runs three sequential git operations:

**Step 1 — List and identify gone branches**

```bash
git branch -v
```

Branches marked `[gone]` have no corresponding remote branch. Branches with a `+` prefix have an associated worktree and require extra handling.

**Step 2 — Identify associated worktrees**

```bash
git worktree list
```

For every `[gone]` branch that also has a `+` marker, Claude maps the branch name to its worktree path so it can remove the worktree first.

**Step 3 — Remove worktrees and delete branches**

```bash
git branch -v | grep '\[gone\]' | sed 's/^[+* ]//' | awk '{print $1}' | while read branch; do
  echo "Processing branch: $branch"
  worktree=$(git worktree list | grep "\\[$branch\\]" | awk '{print $1}')
  if [ ! -z "$worktree" ] && [ "$worktree" != "$(git rev-parse --show-toplevel)" ]; then
    echo "  Removing worktree: $worktree"
    git worktree remove --force "$worktree"
  fi
  echo "  Deleting branch: $branch"
  git branch -D "$branch"
done
```

The loop safely strips the `+` or `*` prefix before processing, removes worktrees that are not the main repository root, and then force-deletes the branch.

#### Usage

```
/clean_gone
```

No arguments required.

#### Example session

```
You: /clean_gone

Claude: [calls git branch -v]

        Output:
          feat/add-login          abc1234 Add login page
        + feat/user-avatar        def5678 [gone] Add user avatar upload
          fix/payment-null-ptr    ghi9012 [gone] Fix null pointer in payment flow
        * main                    jkl3456 Merge pull request #141

        [calls git worktree list]

        Output:
          /home/dev/myproject             jkl3456 [main]
          /home/dev/myproject-avatar      def5678 [feat/user-avatar]

        [calls cleanup script]

        Processing branch: feat/user-avatar
          Removing worktree: /home/dev/myproject-avatar
          Deleting branch: feat/user-avatar
        Processing branch: fix/payment-null-ptr
          Deleting branch: fix/payment-null-ptr

        Cleanup complete. Removed 2 branches (1 with worktree).
```

If no branches are `[gone]`, Claude reports that no cleanup was needed.

#### When to use `/clean_gone`

- After a sprint where multiple feature branches were merged and deleted on GitHub
- Before starting new work to get a clear picture of active branches with `git branch`
- As part of a weekly repository maintenance habit
- When `git branch` output is cluttered with branches you know no longer exist remotely

#### Prerequisite: update remote tracking

The `[gone]` marker only appears after your local git has fetched the latest remote state. If branches were recently deleted on the remote, run:

```bash
git fetch --prune
```

before running `/clean_gone`. Without `--prune`, deleted remote branches may still appear as active tracking branches locally, and `git branch -v` will not show `[gone]`.

---

## How to Use

### Basic usage pattern

1. Make changes to your code in your editor.
2. Do not run any git commands manually.
3. Run the appropriate slash command in Claude Code.
4. Claude handles all git operations and reports back.

### Choosing the right command

| You want to... | Use |
|---|---|
| Save a work-in-progress checkpoint | `/commit` |
| Commit and keep working on the same branch | `/commit` |
| Publish finished work as a GitHub pull request | `/commit-push-pr` |
| Remove stale local branches after merging PRs | `/clean_gone` |

### Working with existing staged files

If you have already run `git add` on specific files before invoking `/commit` or `/commit-push-pr`, Claude will see those staged files in `git status` and include them in the commit. Claude may also stage additional unstaged files it considers relevant. If you want Claude to commit only what you have explicitly staged, note this when invoking the command:

```
/commit - only commit the files I have already staged
```

### Running on a non-main branch

`/commit-push-pr` checks whether you are on `main` before creating a new branch. If you are already on a feature branch:

- Claude commits and pushes on the current branch.
- Claude creates a PR from the current branch to `main` (or the repository's default base branch as detected by `gh`).

---

## Use Case Examples

### Example 1: Iterative development with periodic commits

You are building a new feature across several hours. You want to commit regularly without interrupting your flow.

```
# After implementing the data model
/commit
# Claude commits: "feat(models): add Order and OrderItem entities"

# After writing the service layer
/commit
# Claude commits: "feat(services): add OrderService with create and cancel methods"

# After writing the API endpoint
/commit
# Claude commits: "feat(api): expose POST /orders endpoint"

# Ready to open a PR
/commit-push-pr
# Claude creates branch, pushes, and opens PR with full summary
```

### Example 2: Quick bug fix shipped directly to PR

You have identified and fixed a bug. You want to go from fix to PR with a single command.

```
# You edited src/auth/token.ts to fix an expiry calculation bug
/commit-push-pr
```

Claude will:
- Create branch `fix/token-expiry-calculation` (or similar) from `main`
- Commit the change with a message like `fix(auth): correct token expiry offset calculation`
- Push the branch
- Open a PR titled `fix(auth): correct token expiry offset calculation` with a test plan

### Example 3: Post-sprint branch cleanup

After a two-week sprint, seven pull requests were merged and their remote branches were deleted by GitHub's auto-delete setting. Your local `git branch` shows all seven branches plus your current work.

```bash
# First, sync with remote
git fetch --prune

# Then clean up in Claude Code
/clean_gone
```

Claude identifies all seven `[gone]` branches, checks each for worktrees, removes any worktrees found, and deletes the branches. Output will list every branch removed so you have an audit trail.

### Example 4: Working with git worktrees

You use `git worktree` to work on multiple branches simultaneously in separate directories. When a branch in a worktree gets merged and deleted remotely, `/clean_gone` handles the extra step of removing the worktree directory before deleting the branch, which is required by git's safety rules.

```bash
# Your worktree layout:
# /projects/myapp           -> main
# /projects/myapp-payments  -> feat/payments  [gone]
# /projects/myapp-dashboard -> feat/dashboard [gone]

/clean_gone
# Claude removes /projects/myapp-payments worktree, then deletes feat/payments branch
# Claude removes /projects/myapp-dashboard worktree, then deletes feat/dashboard branch
```

Without `/clean_gone`, you would need to manually run `git worktree remove` before `git branch -D` for each branch, and in the right order.

### Example 5: Enforcing conventional commit style

Your repository uses the Conventional Commits specification. Claude reads your last ten commits, sees that every message starts with `feat:`, `fix:`, `chore:`, or `docs:`, and produces messages in the same format automatically.

```
# Your recent git log:
# fix(cart): remove duplicate item check on add
# feat(cart): add quantity selector to line items
# chore(deps): upgrade React to 18.3
# docs(api): add JSDoc to CartService methods

/commit
# Claude produces: "feat(checkout): add address validation step"
```

---

## Requirements

### Required for all commands

| Requirement | Notes |
|---|---|
| `git` installed | Any modern version (2.x+) |
| Repository initialized | Must be inside a `git init` directory |
| Remote configured | A remote named `origin` should exist for push/PR commands |

### Required for `/commit-push-pr` only

| Requirement | How to satisfy |
|---|---|
| GitHub CLI (`gh`) installed | `brew install gh` on macOS, `winget install GitHub.cli` on Windows, or see [cli.github.com](https://cli.github.com) |
| `gh` authenticated | Run `gh auth login` and follow the prompts |
| Repository hosted on GitHub | `gh pr create` only works with GitHub remotes |

Verify your `gh` setup before using `/commit-push-pr`:

```bash
gh auth status
# Should show: Logged in to github.com as <your-username>
```

### Not required

- No special Claude Code configuration
- No environment variables
- No API keys beyond what `gh auth login` handles

---

## Troubleshooting

### `/commit` produces an empty commit or fails

**Symptom**: Claude reports there is nothing to commit, or the commit contains no file changes.

**Cause**: No modified, untracked, or staged files exist in the working tree.

**Resolution**:
```bash
git status
# If output shows "nothing to commit, working tree clean", there is genuinely nothing to commit.
# Make sure you saved your files in the editor.
```

### `/commit-push-pr` fails at `gh pr create`

**Symptom**: All git steps succeed but the PR creation step errors.

**Common causes and fixes**:

```bash
# Cause 1: gh is not installed
gh --version
# If not found, install it: https://cli.github.com

# Cause 2: gh is not authenticated
gh auth status
# If not logged in:
gh auth login

# Cause 3: no GitHub remote configured
git remote -v
# Should show an origin pointing to github.com
# If missing: git remote add origin https://github.com/your-org/your-repo.git

# Cause 4: PR already exists for this branch
gh pr list
# If a PR already exists, /commit-push-pr will error; push the commit manually instead
git push
```

### `/clean_gone` finds no branches to clean

**Symptom**: Claude reports no `[gone]` branches even though you know remote branches were deleted.

**Cause**: Local git does not yet know that the remote branches are gone.

**Resolution**:
```bash
git fetch --prune
# Then retry:
/clean_gone
```

The `--prune` flag removes remote-tracking references that no longer exist on the remote. Without it, your local git still thinks the branches are alive.

### `/clean_gone` fails to delete a branch with a worktree

**Symptom**: `git branch -D` errors with "cannot delete branch checked out at...".

**Cause**: The worktree removal step did not complete for some reason, or the worktree is the main repository root.

**Resolution**:
```bash
git worktree list
# Identify the path of the stuck worktree
git worktree remove --force /path/to/stuck/worktree
git branch -D branch-name
```

---

## Plugin File Structure

For reference, the plugin's files are located at:

```
plugins/commit-commands/
├── .claude-plugin/
│   └── plugin.json          # Plugin metadata (name, author, description)
├── commands/
│   ├── commit.md            # /commit command definition
│   ├── commit-push-pr.md    # /commit-push-pr command definition
│   └── clean_gone.md        # /clean_gone command definition
├── LICENSE
└── README.md
```

Each file in `commands/` is a markdown document with a YAML frontmatter block that declares which tools the command is permitted to use, followed by the prompt that Claude executes when the slash command is invoked.

---

## Related Plugins

- **code-review** - Run a structured code review before committing
- **feature-dev** - Multi-agent workflow for planning and implementing features end-to-end
- **claude-md-management** - Keep your `CLAUDE.md` project context file up to date
