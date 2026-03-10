# Greptile

| Field       | Value                                    |
|-------------|------------------------------------------|
| Name        | greptile                                 |
| Author      | Greptile                                 |
| Type        | External Plugin                          |
| Homepage    | https://greptile.com/docs                |
| Keywords    | code-review, pull-requests, github, gitlab, ai |

## Overview

Greptile is an AI-powered code review agent that automatically reviews pull requests on GitHub and GitLab. The Claude Code plugin connects your Greptile account directly to your terminal, allowing you to view, search, and resolve Greptile's PR review comments without leaving your development environment. It also exposes custom context management tools so teams can enforce coding standards and patterns through Greptile's review rules.

---

## Installation

Install the plugin with the Claude Code CLI:

```bash
claude plugin add greptile
```

---

## Configuration

### MCP Connection

The plugin connects via an HTTP-type MCP server:

| Setting | Value                          |
|---------|--------------------------------|
| Type    | HTTP                           |
| URL     | https://api.greptile.com/mcp   |
| Auth    | Bearer token via `Authorization` header |

The `.mcp.json` configuration looks like this:

```json
{
  "greptile": {
    "type": "http",
    "url": "https://api.greptile.com/mcp",
    "headers": {
      "Authorization": "Bearer ${GREPTILE_API_KEY}"
    }
  }
}
```

### API Key Setup

1. Sign up at [greptile.com](https://greptile.com) and connect your GitHub or GitLab repositories.
2. Navigate to [API Settings](https://app.greptile.com/settings/api) and generate a new API key.
3. Add the key to your shell profile (`.bashrc`, `.zshrc`, etc.):

```bash
export GREPTILE_API_KEY="your-api-key-here"
```

4. Reload your shell:

```bash
source ~/.zshrc
# or
source ~/.bashrc
```

---

## Available Tools

### Pull Request Tools

| Tool                        | Description                                                              |
|-----------------------------|--------------------------------------------------------------------------|
| `list_pull_requests`        | List pull requests with optional filtering by repo, branch, author, or state |
| `get_merge_request`         | Get detailed PR information including Greptile's review analysis         |
| `list_merge_request_comments` | Retrieve all comments on a specific PR with filtering options          |

### Code Review Tools

| Tool                  | Description                                            |
|-----------------------|--------------------------------------------------------|
| `list_code_reviews`   | List code reviews with optional filtering              |
| `get_code_review`     | Get full details for a specific code review            |
| `trigger_code_review` | Start a new Greptile AI review on a pull request       |

### Comment Search

| Tool                      | Description                                           |
|---------------------------|-------------------------------------------------------|
| `search_greptile_comments` | Search across all Greptile review comments by keyword |

### Custom Context Tools

| Tool                   | Description                                                  |
|------------------------|--------------------------------------------------------------|
| `list_custom_context`  | List your organization's coding patterns and review rules    |
| `get_custom_context`   | Get details for a specific coding pattern                    |
| `search_custom_context`| Search patterns by content or description                    |
| `create_custom_context`| Create a new coding pattern or rule for Greptile to enforce  |

---

## How to Use

Once installed and configured, invoke tools by chatting naturally with Claude Code. Claude will call the appropriate Greptile MCP tools behind the scenes.

General pattern:
1. Reference a PR number, branch, or repository.
2. Ask Claude what you need - Greptile's review comments, a summary of findings, or to kick off a new review.
3. Claude fetches the data via the MCP connection and presents the results inline.

---

## Use Case Examples

### Example 1: Review and Resolve PR Comments

```
"Show me all of Greptile's comments on PR #214 and help me understand what needs fixing."
```

Claude will call `get_merge_request` to fetch the PR details, then `list_merge_request_comments` to pull all review comments, and walk you through each one with explanations and suggested fixes.

### Example 2: Trigger a Code Review on the Current Branch

```
"Trigger a Greptile review on my current branch and tell me what it finds."
```

Claude calls `trigger_code_review` on the detected branch, waits for results, and then summarises Greptile's findings so you can act on them immediately.

### Example 3: Search for Security-Related Review Comments

```
"Search all Greptile comments in this repo for anything related to SQL injection or input validation."
```

Claude uses `search_greptile_comments` to scan across all historical review comments and returns every match, giving you a consolidated view of recurring security patterns flagged by Greptile.

### Example 4: Create a Custom Coding Pattern

```
"Add a Greptile rule that flags any use of raw string concatenation to build SQL queries."
```

Claude calls `create_custom_context` to save a new rule to your organisation's Greptile configuration, which will then be enforced on all future PR reviews.

---

## Requirements

| Requirement             | Detail                                                     |
|-------------------------|------------------------------------------------------------|
| Greptile account        | Sign up at greptile.com and connect at least one repository |
| GREPTILE_API_KEY        | Environment variable must be set before running Claude Code |
| GitHub or GitLab access | Repositories must be connected to your Greptile account    |
| Network access          | Outbound HTTPS access to api.greptile.com required         |
