# Laravel Boost

| Field   | Value                                                                |
|---------|----------------------------------------------------------------------|
| Name    | laravel-boost                                                        |
| Author  | Laravel                                                              |
| Type    | External Plugin                                                      |

## Overview

Laravel Boost is a Laravel development toolkit MCP server that integrates directly with your Laravel application. It gives Claude Code deep, framework-aware intelligence for Laravel projects: running Artisan commands, generating Eloquent queries, managing routes, creating and running migrations, and producing framework-specific code scaffolding. Rather than relying on generic PHP knowledge, Claude can interact with your actual application context through the `boost:mcp` Artisan command.

---

## Installation

Install the plugin with the Claude Code CLI:

```bash
claude plugin add laravel-boost
```

---

## Configuration

### MCP Connection

The plugin uses a command-type MCP server that runs inside your Laravel project:

| Setting | Value                        |
|---------|------------------------------|
| Type    | Command (local process)      |
| Command | `php artisan boost:mcp`      |

The `.mcp.json` configuration looks like this:

```json
{
  "laravel-boost": {
    "command": "php",
    "args": ["artisan", "boost:mcp"]
  }
}
```

### Laravel Project Setup

The plugin requires the Laravel Boost package to be installed in your project. From your Laravel project root:

```bash
composer require laravel/boost
```

Then publish the configuration if needed:

```bash
php artisan vendor:publish --provider="Laravel\Boost\BoostServiceProvider"
```

Claude Code must be run from within the Laravel project directory so that `php artisan boost:mcp` can be resolved correctly.

---

## Available Capabilities

Laravel Boost exposes the following categories of functionality through the MCP server:

### Artisan Commands

- Run any registered Artisan command with arguments and options
- List all available Artisan commands in the current project
- Inspect command signatures and help text

### Eloquent Queries

- Build and execute Eloquent queries against application models
- Inspect model relationships, fillable fields, and casts
- Preview query SQL before execution

### Routing

- List all registered routes with methods, URIs, controllers, and middleware
- Inspect named routes and route parameters
- Identify route conflicts or missing route definitions

### Migrations

- Create new migration files with appropriate schema syntax
- Run pending migrations or rollback specific batches
- Inspect migration status and history

### Code Generation

- Generate controllers, models, form requests, jobs, events, listeners, and more
- Scaffold CRUD resources with proper Laravel conventions
- Generate test files aligned with the project's testing setup

---

## How to Use

Open Claude Code from within your Laravel project directory. Claude will start the `php artisan boost:mcp` process to establish the MCP connection. From there, make requests in natural language and Claude will handle the appropriate Artisan interactions.

General pattern:
1. Navigate to your Laravel project root.
2. Start Claude Code - the MCP server starts automatically.
3. Describe what you want to build, run, or inspect.
4. Claude uses the boost MCP tools to interact with your application directly.

---

## Use Case Examples

### Example 1: Generate a Full CRUD Resource

```
"Create a full CRUD resource for a BlogPost model with title, body, published_at, and author_id fields. Include migration, model, controller, form requests, and routes."
```

Claude scaffolds the migration with the correct column types, generates the Eloquent model with fillable fields and casts, creates a resource controller with all seven methods, writes form request validation classes for store and update, and adds the resource route to `routes/web.php`.

### Example 2: Debug a Slow Eloquent Query

```
"The dashboard is slow. The UserController@index method loads users with their posts. Can you inspect that query and suggest eager loading improvements?"
```

Claude uses the Eloquent tools to analyse the relationship chain, identifies N+1 query issues, and rewrites the query using `with()` eager loading with the correct relationship names from your actual model definitions.

### Example 3: Run and Inspect Migrations

```
"Show me which migrations are pending and then run them. If any fail, explain why."
```

Claude calls the migration status tool to list pending migrations, runs them, and if an error occurs, reads the exception output and explains the schema conflict or missing dependency in plain language.

### Example 4: Scaffold an Artisan Command

```
"Create a custom Artisan command called send:weekly-digest that queues a WeeklyDigestJob for each active user."
```

Claude generates the command class with the correct signature, handle method, and job dispatch logic, wiring it to the existing `WeeklyDigestJob` and `User` model in your project.

---

## Requirements

| Requirement           | Detail                                                         |
|-----------------------|----------------------------------------------------------------|
| Laravel project       | Must be run from within a Laravel application directory        |
| laravel/boost package | Must be installed via Composer in the target project           |
| PHP                   | PHP must be available in the system PATH                       |
| Artisan               | `php artisan` must be executable from the project root         |
| Composer              | Required to install and manage the boost package               |
