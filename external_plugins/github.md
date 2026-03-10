# GitHub Plugin

## Overview

| Field       | Value                                        |
|-------------|----------------------------------------------|
| Name        | github                                       |
| Author      | GitHub                                       |
| Type        | External Plugin                              |
| MCP Type    | HTTP                                         |
| MCP URL     | https://api.githubcopilot.com/mcp/           |
| Auth        | Requires `GITHUB_PERSONAL_ACCESS_TOKEN`      |

The GitHub plugin is the official GitHub MCP integration. It gives Claude access to the full GitHub API surface: creating and managing issues, opening and reviewing pull requests, browsing repository contents, searching code, managing branches and commits, and interacting with GitHub Actions. Everything you can do through the GitHub web interface or REST API is accessible through natural language with this plugin.

---

## Installation

```bash
claude plugin add github
```

After installing, set your Personal Access Token as described in the Configuration section below. The token is required — the plugin will not connect without it.

---

## Configuration

### Required Environment Variable

| Variable                        | Required | Description                                          |
|---------------------------------|----------|------------------------------------------------------|
| `GITHUB_PERSONAL_ACCESS_TOKEN`  | Yes      | A GitHub PAT with scopes appropriate to your usage   |

```bash
export GITHUB_PERSONAL_ACCESS_TOKEN="ghp_your_token_here"
```

Add this to your shell profile (`~/.bashrc` or `~/.zshrc`) to persist it.

### Creating a Personal Access Token

1. Go to [github.com/settings/tokens](https://github.com/settings/tokens).
2. Click **Generate new token (classic)** or use a **Fine-grained token**.
3. Select the required scopes (see below).
4. Copy the generated token and export it as the environment variable above.

### Recommended Token Scopes

| Scope            | Purpose                                               |
|------------------|-------------------------------------------------------|
| `repo`           | Full access to public and private repositories        |
| `read:org`       | Read organization membership and teams                |
| `workflow`       | Manage GitHub Actions workflows                       |
| `read:user`      | Read user profile data                                |
| `gist`           | Create and manage Gists (optional)                    |

For read-only usage, `public_repo` and `read:org` are sufficient for public repositories.

---

## Available Tools

### Issues

| Tool                    | Description                                               |
|-------------------------|-----------------------------------------------------------|
| `create_issue`          | Open a new issue in a repository                          |
| `get_issue`             | Retrieve issue details by number                          |
| `update_issue`          | Edit title, body, labels, assignees, or state             |
| `list_issues`           | List issues with filters (state, label, assignee, etc.)   |
| `add_issue_comment`     | Post a comment on an issue                                |
| `close_issue`           | Close an issue                                            |

### Pull Requests

| Tool                      | Description                                             |
|---------------------------|---------------------------------------------------------|
| `create_pull_request`     | Open a new pull request                                 |
| `get_pull_request`        | Get PR details including diff and review status         |
| `list_pull_requests`      | List PRs filtered by state, author, or label            |
| `merge_pull_request`      | Merge a pull request (merge, squash, or rebase)         |
| `create_review`           | Submit a PR review with approve, request changes, or comment |
| `add_pr_comment`          | Add a comment to a pull request                         |

### Repository

| Tool                      | Description                                             |
|---------------------------|---------------------------------------------------------|
| `get_repository`          | Fetch repository metadata                               |
| `list_repositories`       | List repos for a user or organization                   |
| `create_repository`       | Create a new repository                                 |
| `get_file_contents`       | Read the contents of a file in a repository             |
| `create_or_update_file`   | Create or update a file in a repository via the API     |
| `list_branches`           | List branches in a repository                           |
| `create_branch`           | Create a new branch                                     |

### Search

| Tool                    | Description                                               |
|-------------------------|-----------------------------------------------------------|
| `search_repositories`   | Search GitHub for repositories matching a query           |
| `search_code`           | Search for code across GitHub                             |
| `search_issues`         | Search issues and PRs across GitHub                       |
| `search_users`          | Search GitHub user accounts                               |

### Actions

| Tool                    | Description                                               |
|-------------------------|-----------------------------------------------------------|
| `list_workflow_runs`    | List recent workflow runs for a repository                |
| `get_workflow_run`      | Get details and status of a specific workflow run         |
| `trigger_workflow`      | Manually trigger a workflow dispatch event                |

---

## How to Use

Reference repositories using the `owner/repo` format. Claude will use the appropriate tools based on your request:

- "Create an issue in `myorg/backend` titled 'Fix null pointer in auth middleware' with the label 'bug'."
- "List all open PRs in `myorg/frontend` assigned to me."
- "What is the content of `src/config.ts` in the `main` branch of `myorg/backend`?"
- "Search GitHub for repositories related to 'MCP server typescript'."
- "Show me the last 5 workflow runs for `myorg/backend`."

---

## Use Case Examples

### Example 1: Issue Triage and Labeling

After a release, your repo has accumulated many unlabeled issues:

> "List all open issues in `myorg/app` that have no labels and were created in the last 30 days."

Claude retrieves the list. You then follow up:

> "For each of those issues, read the title and apply either 'bug', 'feature-request', or 'question' as appropriate."

Claude reads each issue title and assigns the most fitting label, confirming each update.

### Example 2: Pull Request Review Preparation

Before a code review, get a structured summary:

> "Get the diff and description for PR #247 in `myorg/backend`. Summarize what changed, which files were touched, and flag any potential issues I should pay attention to."

Claude fetches the PR metadata and diff, then produces a structured review summary broken down by concern area.

### Example 3: Cross-Repository Search

You need to find all places a deprecated internal API is still in use:

> "Search GitHub code across the `myorg` organization for calls to `legacyAuthClient.verify`. List the file paths and repositories where it appears."

Claude runs a `search_code` query scoped to the organization and returns a table of file paths, repository names, and matching line snippets.

---

## Requirements

- A GitHub account with access to the repositories you want to manage
- A Personal Access Token with appropriate scopes (see Configuration)
- Claude Code with plugin support enabled
- Network access to `https://api.githubcopilot.com/mcp/`
- No local Node.js installation required (HTTP-based MCP, no local command)
