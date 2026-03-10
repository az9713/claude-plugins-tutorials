# Slack

## Overview

| Field       | Value           |
|-------------|-----------------|
| Name        | slack           |
| Author      | Slack           |
| Type        | External Plugin |

The Slack plugin connects Claude Code to your Slack workspace through an official HTTP MCP integration maintained by Slack. While you code, Claude can search message history, read channel threads, look up discussions around specific topics, and surface relevant context from your team's conversations without leaving your terminal. This bridges the gap between written code and the team knowledge that explains decisions and requirements.

---

## Installation

Run the following command inside Claude Code:

```
claude plugin add slack
```

On first use, Claude will open an OAuth authorization flow in your browser so you can grant the plugin access to your Slack workspace.

---

## Configuration

Slack uses an HTTP-based MCP server hosted by Slack. Authentication is handled via OAuth 2.0.

**MCP server definition (.mcp.json):**

```json
{
  "slack": {
    "type": "http",
    "url": "https://mcp.slack.com/mcp",
    "oauth": {
      "clientId": "1601185624273.8899143856786",
      "callbackPort": 3118
    }
  }
}
```

**Transport type:** HTTP (remote server)

**Authentication:** OAuth 2.0 — Claude Code will launch a local server on port `3118` to receive the OAuth callback. Make sure this port is not blocked by a firewall on your machine.

### OAuth Authorization Steps

1. Run `claude plugin add slack` to install.
2. On first use, a browser window opens to `slack.com/oauth/authorize`.
3. Select the workspace and grant the requested permissions.
4. The browser redirects to `localhost:3118` to complete the handshake.
5. Claude Code stores the token securely for future sessions.

---

## Commands / Skills / Tools

The Slack plugin exposes MCP tools that Claude uses automatically based on your requests. There are no registered slash commands. Available tool capabilities include:

| Capability              | Description                                                   |
|-------------------------|---------------------------------------------------------------|
| Message search          | Full-text search across channels and DMs you have access to   |
| Channel listing         | List available channels and their descriptions                |
| Thread reading          | Read full threads including replies                           |
| User lookup             | Look up a user's profile or activity                          |
| Conversation history    | Retrieve recent messages from a specific channel              |

---

## How to Use

Once installed and authorized, mention Slack context in your requests and Claude will query your workspace automatically.

**Example natural language prompts:**

- "Search Slack for any discussion about the new rate limiting approach."
- "What was decided in #backend about the database migration?"
- "Find the thread where we discussed the API versioning policy."
- "Who was the last person to mention `AuthService` in Slack?"
- "Summarize recent messages in #frontend-team from this week."

You do not need to copy and paste Slack links. Claude handles the search and retrieval.

---

## Use Case Examples

### 1. Recovering decision context

You are implementing a feature and a comment says "see Slack discussion." Instead of hunting through Slack:

> "Search Slack for the discussion about why we chose Redis over Memcached for session storage."

Claude searches your workspace and returns the relevant thread with context, saving you the context switch.

### 2. Requirements clarification during development

A ticket references a Slack conversation that has since been archived. Ask:

> "Find the Slack thread from #product where the checkout confirmation email requirements were defined."

Claude retrieves the thread so you can read the original intent without interrupting a product manager.

### 3. Incident retrospective assistance

After an outage you are writing a post-mortem and need the timeline:

> "Find all messages in #incidents from last Tuesday that mention the payment service being down. Summarize the timeline."

Claude scans the incident channel and produces a chronological summary to help you draft the report.

---

## Requirements

| Requirement         | Detail                                               |
|---------------------|------------------------------------------------------|
| Claude Code version | Latest recommended                                   |
| Slack plan          | Any plan with API access (Free, Pro, Business+, Enterprise) |
| OAuth callback port | Port `3118` must be available on localhost            |
| Network             | Outbound HTTPS access to `mcp.slack.com`             |
| Workspace access    | You must be a member of the Slack workspace          |

**Note:** The plugin only accesses channels and messages that your Slack account has permission to view. It respects Slack's existing permission model.
