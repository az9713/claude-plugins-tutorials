# agent-sdk-dev

**Author**: Anthropic
**Type**: Official Plugin
**Registry**: Claude Code Official Plugin Registry

---

## Overview

The `agent-sdk-dev` plugin is a comprehensive development toolkit for building and verifying Claude Agent SDK applications. It provides an interactive project scaffolding command and a pair of language-specific verification agents that inspect your codebase and surface issues before you ship.

The plugin is designed for developers who are:

- Starting a new Claude Agent SDK project from scratch and want a correctly configured environment on the first try
- Working in an existing project and want automated validation of SDK usage, configuration, and code quality
- Reviewing AI agent code for security, best practices, and correctness across Python and TypeScript stacks

Both the Python and TypeScript ecosystems are fully supported. Each language gets its own dedicated verifier agent tuned to that language's SDK patterns, tooling, and conventions.

---

## Installation

Install the plugin directly from the official Claude Code plugin registry using a single command:

```bash
claude plugin add agent-sdk-dev
```

Verify the plugin was installed successfully:

```bash
claude plugin list
```

You should see `agent-sdk-dev` in the list of active plugins with its version number.

To update the plugin to the latest version at any time:

```bash
claude plugin update agent-sdk-dev
```

To remove the plugin:

```bash
claude plugin remove agent-sdk-dev
```

---

## Commands

### `/new-sdk-app`

An interactive project setup wizard that scaffolds a fully configured Claude Agent SDK application. It walks you through a series of prompts to tailor the project to your exact requirements, then builds the project structure, installs dependencies, and auto-verifies the final setup.

**Usage**

```
/new-sdk-app
```

**Interactive Prompts**

When you run `/new-sdk-app`, the command asks the following questions in sequence:

| Prompt | Options | Description |
|---|---|---|
| Language | `Python` / `TypeScript` | Primary language for your SDK application |
| Project name | Free text | Used for the directory name, package name, and config files |
| Agent type | e.g. `conversational`, `tool-use`, `multi-agent` | Determines the starting template and boilerplate |
| Starting point | `blank`, `example`, `template` | How much scaffolding you want pre-filled |
| Tooling preferences | e.g. linter, formatter, test framework | Adds optional tooling config to the project |

**What the command does automatically**

1. Checks the official SDK registry for the latest stable version of the Python or TypeScript Claude Agent SDK and pins that version in your project's dependency file.
2. Creates the full project directory structure appropriate for your language choice.
3. Generates environment configuration files (`.env.example`, and optionally a populated `.env` if you supply an API key during setup).
4. Installs project dependencies (`pip install` for Python, `npm install` or equivalent for TypeScript).
5. Runs type checking and static analysis to validate the generated code immediately.
6. Invokes the appropriate verifier agent (`agent-sdk-verifier-py` or `agent-sdk-verifier-ts`) to do a full validation pass before returning control to you.

**Example session**

```
> /new-sdk-app

What language would you like to use?
  1. Python
  2. TypeScript
Choice: 1

Project name: my-research-agent

What type of agent are you building?
  1. Conversational (basic chat loop)
  2. Tool-use (agent with custom tools)
  3. Multi-agent (orchestrator + subagents)
Choice: 2

Starting point?
  1. Blank (minimal boilerplate)
  2. Example (annotated starter code)
  3. Template (production-ready scaffold)
Choice: 3

Tooling preferences (select all that apply):
  [x] ruff (linter)
  [x] black (formatter)
  [x] pytest (testing)
  [ ] mypy (strict type checking)
Confirm: y

Checking latest SDK version... found anthropic-sdk 1.24.0
Creating project: my-research-agent/
Installing dependencies...
Running type checks... passed
Running agent-sdk-verifier-py... all checks passed

Your project is ready at ./my-research-agent/
```

---

## Agents

### `agent-sdk-verifier-py`

A verification agent for Python-based Claude Agent SDK applications. It performs a deep inspection of your project and reports findings across multiple categories. You can invoke it directly in Claude Code by mentioning it or by pointing it at a Python SDK project directory.

**What it checks**

- **SDK Installation** - Confirms the `anthropic` (or relevant) SDK package is present in `requirements.txt`, `pyproject.toml`, or `setup.py`. Checks that the installed version is recent and not pinned to a known-vulnerable release.
- **Environment Setup** - Validates that required environment variables (e.g. `ANTHROPIC_API_KEY`) are documented in `.env.example` and loaded correctly at runtime. Warns if keys appear hardcoded in source files.
- **Usage Patterns** - Inspects how the SDK client is instantiated and used. Flags incorrect initialization, missing error handling around API calls, and deprecated API usage.
- **Code Quality** - Reviews code structure, function length, naming conventions, and overall readability against Python community standards (PEP 8 and beyond).
- **Security** - Scans for hardcoded secrets, overly broad exception handling that silences errors, insecure file operations, and other common security anti-patterns.
- **Best Practices** - Checks for proper async usage where applicable, correct streaming patterns, appropriate retry logic, and responsible rate-limit handling.
- **Functionality** - Validates that the agent loop, tool definitions, and response handling are structurally correct and will execute without obvious runtime errors.
- **Documentation** - Confirms that public functions and classes have docstrings, that the README describes how to run the project, and that environment variable requirements are documented.

**How to invoke**

Ask Claude Code to run the verifier against your project:

```
Use agent-sdk-verifier-py to check my Python agent project at ./my-research-agent
```

Or, after running `/new-sdk-app`, it is called automatically.

---

### `agent-sdk-verifier-ts`

A verification agent for TypeScript-based Claude Agent SDK applications. It covers the same broad categories as the Python verifier but is tuned specifically to the TypeScript and Node.js ecosystem.

**What it checks**

- **SDK Installation** - Validates that `@anthropic-ai/sdk` (or the relevant package) appears in `package.json` dependencies at an acceptable version. Checks `node_modules` presence and warns if `package-lock.json` or `yarn.lock` is out of sync.
- **TypeScript Configuration** - Inspects `tsconfig.json` for settings that are important for SDK compatibility: `strict` mode, correct `moduleResolution`, `target`, `lib`, and `esModuleInterop` settings.
- **Usage Patterns** - Reviews how the Anthropic client is imported and instantiated, checks for correct async/await usage, and validates that streaming and non-streaming responses are handled according to SDK documentation.
- **Type Safety** - Looks for `any` type usage, missing return types on public functions, unchecked type assertions, and other patterns that undermine TypeScript's type guarantees.
- **Security** - Checks for API keys or secrets in source files, `console.log` of sensitive data, and dependency vulnerabilities in `package.json`.
- **Best Practices** - Validates error handling around SDK calls, proper use of TypeScript `interface` vs `type`, module export conventions, and adherence to the project's configured ESLint rules if present.
- **Functionality** - Confirms the agent entry point, tool call handling, and response parsing logic are structurally sound and match expected SDK patterns.
- **Documentation** - Checks for JSDoc comments on exported functions and types, a populated README, and documented environment variable requirements.

**How to invoke**

```
Use agent-sdk-verifier-ts to review the TypeScript agent in ./my-ts-agent
```

---

## How to Use

### Starting a new project (recommended path)

This is the fastest way to get a working Claude Agent SDK project with zero manual configuration.

**Step 1 - Install the plugin**

```bash
claude plugin add agent-sdk-dev
```

**Step 2 - Open Claude Code in your projects directory**

```bash
cd ~/projects
claude
```

**Step 3 - Run the setup command**

```
/new-sdk-app
```

Answer the interactive prompts. The command handles dependency installation, environment file creation, and runs a verification pass automatically.

**Step 4 - Add your API key**

The generated `.env.example` documents all required variables. Copy it and fill in your key:

```bash
cp my-project/.env.example my-project/.env
# Edit .env and set ANTHROPIC_API_KEY=your_key_here
```

**Step 5 - Run the project**

For Python:

```bash
cd my-project
python main.py
```

For TypeScript:

```bash
cd my-project
npm run dev
```

---

### Verifying an existing project

If you already have a Claude Agent SDK project and want to audit it:

**Step 1 - Install the plugin** (if not already installed)

```bash
claude plugin add agent-sdk-dev
```

**Step 2 - Open Claude Code at your project root**

```bash
cd ~/projects/my-existing-agent
claude
```

**Step 3 - Invoke the appropriate verifier**

For a Python project:

```
Use agent-sdk-verifier-py to audit this project and give me a detailed report
```

For a TypeScript project:

```
Use agent-sdk-verifier-ts to audit this project and give me a detailed report
```

**Step 4 - Review and act on findings**

The verifier returns a structured report grouped by category (Security, SDK Usage, Code Quality, etc.). Each finding includes the file, line reference where applicable, a description of the issue, and a suggested fix.

**Step 5 - Re-run after fixes**

Once you have addressed the reported issues, run the verifier again to confirm all findings are resolved:

```
Run agent-sdk-verifier-py again and confirm all previous issues are fixed
```

---

## Use Case Examples

### Example 1 - Building a research assistant with web tools

A developer wants to build a Claude-powered research agent that can search the web, summarize articles, and compile reports. They want a production-ready Python scaffold with testing and linting set up from the start.

**Workflow**

```
> /new-sdk-app

Language: Python
Project name: research-assistant
Agent type: Tool-use (agent with custom tools)
Starting point: Template (production-ready scaffold)
Tooling: ruff, black, pytest
```

The command creates a project with pre-wired tool definition boilerplate, a working agent loop, and a test suite skeleton. The developer then opens `tools/search.py` and implements the actual web search logic, with the structure and error handling patterns already in place.

After implementing the tools:

```
Use agent-sdk-verifier-py to check my tool implementations in research-assistant/ before I push to staging
```

The verifier catches that one tool definition is missing a `description` field (required for the model to use it correctly) and that the API key is referenced directly in a config file rather than via an environment variable. Both are fixed before deployment.

---

### Example 2 - Auditing an inherited TypeScript agent codebase

A developer joins a team that has an existing Claude Agent SDK TypeScript application. The original author left no documentation and the codebase has never been formally reviewed. The developer wants a structured audit before making changes.

**Workflow**

```
Use agent-sdk-verifier-ts to do a full audit of this TypeScript project and organize findings by severity
```

The verifier returns a report showing:

- **High**: API key is set as a hardcoded string in `src/config.ts` rather than read from environment
- **High**: No error handling around streaming response consumption - unhandled promise rejections in production
- **Medium**: `tsconfig.json` has `strict: false`, allowing implicit `any` throughout the codebase
- **Medium**: SDK client is instantiated inside a loop, creating a new client on every iteration
- **Low**: Several exported functions have no JSDoc comments
- **Low**: `package-lock.json` is gitignored, making dependency versions non-deterministic

The developer now has a prioritized checklist and can address critical security and reliability issues first.

---

### Example 3 - Scaffolding a multi-agent orchestration system in TypeScript

An engineering team is building a system where a primary orchestrator agent delegates subtasks to specialized subagents (one for data analysis, one for report writing, one for code generation). They want a TypeScript project structured to support this pattern cleanly.

**Workflow**

```
> /new-sdk-app

Language: TypeScript
Project name: multi-agent-pipeline
Agent type: Multi-agent (orchestrator + subagents)
Starting point: Template (production-ready scaffold)
Tooling: ESLint, Prettier, Jest, strict TypeScript
```

The scaffold creates:

```
multi-agent-pipeline/
  src/
    orchestrator/
      index.ts          # Main orchestrator agent
      router.ts         # Task routing logic
    agents/
      analyst.ts        # Data analysis subagent stub
      writer.ts         # Report writing subagent stub
      coder.ts          # Code generation subagent stub
    shared/
      types.ts          # Shared TypeScript interfaces
      client.ts         # Singleton SDK client
  tests/
    orchestrator.test.ts
    agents/
  tsconfig.json
  .eslintrc.json
  .env.example
```

After implementing the business logic in each agent file, the team runs:

```
Use agent-sdk-verifier-ts to review multi-agent-pipeline/ with focus on the inter-agent communication patterns and type safety
```

The verifier flags that messages passed between agents are typed as `any` in `router.ts` and recommends defining a `AgentMessage` discriminated union in `shared/types.ts` to make the routing logic fully type-safe.

---

## Requirements

### General

- **Claude Code** - The plugin runs inside Claude Code. Install it from [claude.ai/code](https://claude.ai/code) if you have not already.
- **Internet access** - The `/new-sdk-app` command checks the SDK registry for the latest version on first run. Subsequent operations are local.
- **ANTHROPIC_API_KEY** - Required at runtime by any application you build with this plugin. Obtain one from [console.anthropic.com](https://console.anthropic.com).

### Python projects

| Requirement | Minimum version | Notes |
|---|---|---|
| Python | 3.9 | 3.11+ recommended |
| pip | 22.0+ | Used for dependency installation |
| anthropic SDK | latest stable | Installed automatically by `/new-sdk-app` |

Optional tooling (installed if selected during `/new-sdk-app`):

- `ruff` - linter
- `black` - formatter
- `pytest` - test runner
- `mypy` - static type checker

### TypeScript projects

| Requirement | Minimum version | Notes |
|---|---|---|
| Node.js | 18.0 | 20 LTS or 22 LTS recommended |
| npm | 9.0+ | yarn and pnpm are also supported |
| TypeScript | 5.0+ | Installed as a dev dependency automatically |
| @anthropic-ai/sdk | latest stable | Installed automatically by `/new-sdk-app` |

Optional tooling (installed if selected during `/new-sdk-app`):

- `eslint` - linter
- `prettier` - formatter
- `jest` or `vitest` - test runner

### Operating system

The plugin and the projects it creates run on:

- macOS (Intel and Apple Silicon)
- Linux (x86-64 and ARM64)
- Windows (via WSL2 recommended; native PowerShell is supported but not the primary test environment)

---

## Troubleshooting

**`/new-sdk-app` fails during dependency installation**

Ensure the relevant package manager (`pip` or `npm`) is available on your system PATH and that you have write access to the target directory. For Python, using a virtual environment before running the command is recommended:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
claude
```

Then run `/new-sdk-app` inside the activated virtual environment session.

**Verifier agent reports false positives**

If a finding does not apply to your project (e.g., you deliberately load credentials from a secrets manager rather than `.env`), you can ask Claude Code to re-evaluate with that context:

```
Run agent-sdk-verifier-py again. Note that we use AWS Secrets Manager for API keys, not .env files - please adjust your security findings accordingly.
```

**Plugin not found after installation**

Restart Claude Code after installing a new plugin. If the plugin still does not appear, confirm your Claude Code version supports the official plugin registry:

```bash
claude --version
```

Plugin registry support was introduced in Claude Code 1.10.0.

---

## Related Resources

- [Claude Agent SDK - Python documentation](https://docs.anthropic.com/sdk/python)
- [Claude Agent SDK - TypeScript documentation](https://docs.anthropic.com/sdk/typescript)
- [Anthropic API reference](https://docs.anthropic.com/api)
- [Claude Code plugin development guide](https://docs.anthropic.com/claude-code/plugins)
