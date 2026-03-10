# Asana Plugin

## Overview

| Field       | Value                        |
|-------------|------------------------------|
| Name        | asana                        |
| Author      | Asana                        |
| Type        | External Plugin              |
| MCP Type    | SSE                          |
| MCP URL     | https://mcp.asana.com/sse    |

The Asana plugin integrates Claude with Asana's project management platform. It gives Claude the ability to create and manage tasks, search across projects and workspaces, update task assignments and due dates, and track overall project progress — all through natural language conversation.

---

## Installation

```bash
claude plugin add asana
```

After installing, authenticate by visiting the Asana MCP authorization page or by providing your Asana Personal Access Token as an environment variable (see Configuration below).

---

## Configuration

### Environment Variables

| Variable              | Required | Description                                               |
|-----------------------|----------|-----------------------------------------------------------|
| `ASANA_ACCESS_TOKEN`  | Yes      | Personal Access Token from Asana's developer console      |

### Obtaining a Personal Access Token

1. Log in to [Asana](https://app.asana.com).
2. Navigate to **Profile Settings** > **Apps** > **Manage Developer Apps**.
3. Click **New Access Token**, give it a name, and copy the token.
4. Set the token in your environment:

```bash
export ASANA_ACCESS_TOKEN="your_token_here"
```

Or add it to your shell profile (`~/.bashrc`, `~/.zshrc`) to persist across sessions.

---

## Available Tools

| Tool                    | Description                                               |
|-------------------------|-----------------------------------------------------------|
| `create_task`           | Create a new task in a specified project                  |
| `get_task`              | Retrieve details for a specific task by ID or name        |
| `update_task`           | Update task fields: name, due date, assignee, status      |
| `delete_task`           | Remove a task from a project                              |
| `list_tasks`            | List tasks in a project, optionally filtered by assignee  |
| `search_tasks`          | Full-text search across tasks in a workspace              |
| `create_project`        | Create a new project within a workspace                   |
| `list_projects`         | List all projects in a workspace                          |
| `get_project`           | Retrieve project details and metadata                     |
| `add_comment`           | Add a comment to an existing task                         |
| `list_workspaces`       | List all workspaces accessible to the authenticated user  |

---

## How to Use

Once installed and configured, reference Asana tasks or projects directly in your conversation with Claude:

- "Create a task called 'Write release notes' in the Q2 Launch project, due Friday."
- "What tasks are assigned to me in the Backend project?"
- "Mark the 'Update API docs' task as complete."
- "Search for any tasks mentioning 'onboarding' across all projects."

Claude will use the appropriate Asana tool, execute the action, and summarize the result.

---

## Use Case Examples

### Example 1: Sprint Planning

During a sprint planning session, ask Claude to create a batch of tasks across multiple projects:

> "Create the following tasks in the 'Sprint 14' project: 'Fix login bug' assigned to Alex due Monday, 'Write unit tests for auth module' assigned to Jamie due Wednesday, and 'Deploy staging environment' assigned to Riley due Friday."

Claude creates all three tasks in sequence, confirming each one with its task ID and a link.

### Example 2: Status Check

Get a quick overview of outstanding work across your team:

> "List all incomplete tasks in the 'Website Redesign' project that are past their due date."

Claude queries the project, filters by status and due date, and returns a formatted summary of overdue items with assignee names.

### Example 3: Task Updates After a Meeting

After a standup or review meeting, apply updates in bulk:

> "The following tasks are now complete: 'Finalize mockups', 'Review copy', and 'Set up CI pipeline'. Please mark them all done in Asana."

Claude locates each task by name and updates their completion status, then confirms the changes.

---

## Requirements

- An active Asana account (free or paid tier)
- A Personal Access Token with access to the relevant workspaces and projects
- Claude Code with plugin support enabled
- Node.js 18+ (if running any local MCP tooling alongside this plugin)
- Network access to `https://mcp.asana.com/sse`
