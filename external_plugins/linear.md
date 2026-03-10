# Linear

| Field   | Value                                                                                                           |
|---------|-----------------------------------------------------------------------------------------------------------------|
| Name    | linear                                                                                                          |
| Author  | Linear                                                                                                          |
| Type    | External Plugin                                                                                                 |

## Overview

The Linear plugin integrates Claude Code with Linear's modern issue tracking platform. It lets you create and manage issues, organise projects and cycles, update statuses, assign work, and search across your entire workspace - all from the terminal without switching to the Linear app. Whether you are triaging bugs, planning a sprint, or tracking feature work, Claude can handle Linear interactions in natural language as part of your coding workflow.

---

## Installation

Install the plugin with the Claude Code CLI:

```bash
claude plugin add linear
```

---

## Configuration

### MCP Connection

The plugin connects via an HTTP-type MCP server hosted by Linear:

| Setting | Value                        |
|---------|------------------------------|
| Type    | HTTP                         |
| URL     | https://mcp.linear.app/mcp   |
| Auth    | Handled via Linear OAuth     |

The `.mcp.json` configuration looks like this:

```json
{
  "linear": {
    "type": "http",
    "url": "https://mcp.linear.app/mcp"
  }
}
```

### Authentication

Linear's MCP server uses OAuth for authentication. On first use, Claude Code will prompt you to authorise access to your Linear workspace through the browser-based OAuth flow. No manual API key setup is required.

---

## Available Capabilities

### Issue Management

- Create new issues with title, description, priority, labels, and assignee
- Update existing issues: change status, priority, assignee, estimate, or description
- Close, archive, or delete issues
- Add comments to issues
- Link issues as dependencies, duplicates, or related work

### Project and Cycle Management

- Create and update projects with goals and target dates
- Add issues to projects or cycles
- View project progress and completion metrics
- Manage cycle (sprint) planning and backlog

### Status and Workflow

- Move issues through workflow states (Backlog, In Progress, In Review, Done, etc.)
- Assign and reassign issues to team members
- Set and update issue priorities (Urgent, High, Medium, Low, No Priority)
- Apply and remove labels

### Search and Discovery

- Search issues by keyword, status, label, assignee, or team
- List issues assigned to you or a specific team member
- Filter by project, cycle, or priority
- Retrieve issue details including history and comments

---

## How to Use

After installation and OAuth authorisation, Claude can interact with Linear whenever you mention issues, projects, or tasks in conversation. Claude resolves your intent and calls the appropriate Linear tools without requiring you to remember specific commands.

General pattern:
1. Install the plugin and complete the OAuth flow on first use.
2. Reference Linear work naturally in your conversation ("the auth bug", "the current sprint", "issues assigned to me").
3. Claude retrieves or modifies the relevant Linear data and confirms the action.

---

## Use Case Examples

### Example 1: Create an Issue While Fixing a Bug

```
"I just found a race condition in the payment processing code. Create a Linear issue for it with high priority, assign it to the backend team, and label it as a bug."
```

Claude creates the issue with the title, description, priority, assignee, and label set in a single call, then returns the issue URL so you can reference it in your PR description.

### Example 2: Update Sprint Status During Standup Prep

```
"Show me all the issues assigned to me in the current cycle and update any that are still In Progress to In Review."
```

Claude lists your in-flight cycle issues, identifies which ones are still marked In Progress, and bulk-updates their status to In Review, saving you from clicking through the Linear board one by one.

### Example 3: Search for Related Issues Before Starting Work

```
"Before I implement the notification system, search Linear for any existing issues about emails, push notifications, or user alerts to avoid duplicating work."
```

Claude runs targeted searches across your workspace for each topic, returns matching issues with their status and assignees, and summarises which ones are active so you can coordinate or link your new work appropriately.

### Example 4: Plan a Feature as a Set of Issues

```
"Break down the user onboarding redesign into Linear issues: one for the welcome screen, one for the profile setup flow, one for the email verification step, and one parent issue that links them all."
```

Claude creates all four issues with appropriate titles and descriptions, then sets up the parent-child relationships between the sub-issues and the parent tracking issue.

---

## Requirements

| Requirement       | Detail                                                             |
|-------------------|--------------------------------------------------------------------|
| Linear account    | An active Linear workspace is required                             |
| OAuth authorisation | Complete the browser OAuth flow on first use                     |
| Network access    | Outbound HTTPS access to mcp.linear.app required                   |
| Workspace access  | The authorised account must have permission to the relevant teams  |
