# Supabase

## Overview

| Field       | Value           |
|-------------|-----------------|
| Name        | supabase        |
| Author      | Supabase        |
| Type        | External Plugin |

The Supabase plugin connects Claude Code to your Supabase projects through an official HTTP MCP integration. It gives Claude direct access to your database, authentication configuration, storage buckets, and real-time subscription setup. You can run SQL queries, inspect schema, manage project settings, and interact with all major Supabase services without leaving your development workflow.

This plugin is particularly useful during active backend development, database migrations, debugging data issues, and setting up Row Level Security policies.

---

## Installation

Run the following command inside Claude Code:

```
claude plugin add supabase
```

On first use, you will be prompted to authenticate with your Supabase account.

---

## Configuration

Supabase uses an HTTP-based MCP server hosted by Supabase. Authentication is handled via your Supabase account credentials or access token.

**MCP server definition (.mcp.json):**

```json
{
  "supabase": {
    "type": "http",
    "url": "https://mcp.supabase.com/mcp"
  }
}
```

**Transport type:** HTTP (remote server)

**Authentication:** Supabase account credentials or personal access token. You will be prompted to log in or provide a token when the plugin first connects. Tokens can be created in your Supabase dashboard under Account Settings > Access Tokens.

### Setting Up Authentication

1. Go to [app.supabase.com](https://app.supabase.com) and sign in.
2. Navigate to Account Settings > Access Tokens.
3. Create a new token with an appropriate description.
4. When prompted by Claude Code, provide the token.

Alternatively, Claude Code may redirect you to a Supabase OAuth authorization page for browser-based login.

---

## Commands / Skills / Tools

The Supabase plugin exposes MCP tools automatically. There are no registered slash commands or skills. Claude uses these tools based on your natural language requests.

**Available tool capabilities:**

| Capability                   | Description                                                          |
|------------------------------|----------------------------------------------------------------------|
| Project management           | List projects, get project details, check status                     |
| SQL execution                | Run arbitrary SQL queries against your database                      |
| Schema inspection            | List tables, columns, indexes, constraints, and foreign keys         |
| Row Level Security           | View and help write RLS policies                                     |
| Authentication config        | Inspect auth providers, JWT settings, and user management            |
| Storage management           | List and manage storage buckets and objects                          |
| Real-time subscriptions      | Inspect real-time configuration and enabled tables                   |
| Edge Functions               | View deployed edge functions and their configuration                 |
| Database migrations          | Review migration history and current schema state                    |

---

## How to Use

Once installed and authenticated, mention Supabase operations in your requests and Claude will use the MCP tools to interact with your project directly.

**Example natural language prompts:**

- "Show me all tables in my Supabase project and their row counts."
- "Write and run a migration to add a `last_login` column to the `users` table."
- "What RLS policies are currently on the `posts` table?"
- "Check if real-time is enabled for the `messages` table."
- "List all storage buckets and tell me which ones are public."
- "Run a query to find all users who signed up in the last 7 days."

---

## Use Case Examples

### 1. Schema exploration and SQL development

You are joining an existing project and need to understand the data model:

> "Give me an overview of all tables in the database, their columns, and how they relate to each other."

Claude queries the Supabase schema and produces a structured summary of your data model, including foreign key relationships, without requiring you to open the Supabase dashboard or write any SQL.

### 2. Writing and verifying Row Level Security policies

You are adding RLS to a multi-tenant application:

> "Show me the current RLS policies on the `documents` table and suggest policies that ensure users can only read documents belonging to their organization."

Claude inspects the current policies, reviews the table structure, and writes new RLS policy SQL that you can review and apply — explaining the logic of each policy in plain English.

### 3. Debugging a data issue in development

A bug report says users are seeing each other's private data. You want to investigate quickly:

> "Run a query that checks whether any rows in the `notes` table have a `user_id` that does not match the owner of the linked `folder_id` in the `folders` table."

Claude constructs and executes the diagnostic SQL against your Supabase project and reports the results, helping you identify the data integrity issue without switching to the SQL editor.

---

## Requirements

| Requirement         | Detail                                                       |
|---------------------|--------------------------------------------------------------|
| Claude Code version | Latest recommended                                           |
| Supabase account    | Required — free tier is sufficient                           |
| Access token        | Personal access token from Supabase dashboard                |
| Network             | Outbound HTTPS access to `mcp.supabase.com`                  |
| Project             | At least one active Supabase project to interact with        |

**Note:** All database operations performed through the plugin run as your Supabase account. Be cautious with destructive SQL (e.g., `DROP TABLE`, `DELETE` without `WHERE`) in production projects. It is recommended to test against a development project first.

**Supabase dashboard:** https://app.supabase.com
**Supabase documentation:** https://supabase.com/docs
