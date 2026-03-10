# Claude Code Plugins Tutorials

Detailed documentation and tutorials for every plugin in the [official Claude Code plugins registry](https://github.com/anthropics/claude-code-plugins).

Each plugin has its own markdown file covering what it does, how to install it, how to use it, and real-world use-case examples.

## What's Inside

### Official Plugins (29)

Maintained by Anthropic. Install with `claude plugin add <name>`.

| Plugin | Category | Description |
|--------|----------|-------------|
| [agent-sdk-dev](plugins/agent-sdk-dev.md) | Development | Create and verify Claude Agent SDK applications |
| [clangd-lsp](plugins/clangd-lsp.md) | Language Server | C/C++ code intelligence via clangd |
| [claude-code-setup](plugins/claude-code-setup.md) | Setup | Analyze codebases and recommend Claude Code automations |
| [claude-md-management](plugins/claude-md-management.md) | Maintenance | Audit and improve CLAUDE.md files |
| [code-review](plugins/code-review.md) | Code Quality | Automated PR review with confidence-based scoring |
| [code-simplifier](plugins/code-simplifier.md) | Code Quality | Simplify and refine code for clarity and maintainability |
| [commit-commands](plugins/commit-commands.md) | Git Workflow | Streamlined commit, push, and PR creation |
| [csharp-lsp](plugins/csharp-lsp.md) | Language Server | C# code intelligence |
| [example-plugin](plugins/example-plugin.md) | Reference | Template demonstrating all plugin extension options |
| [explanatory-output-style](plugins/explanatory-output-style.md) | Output Style | Educational insights about implementation choices |
| [feature-dev](plugins/feature-dev.md) | Development | 7-phase feature development with specialized agents |
| [frontend-design](plugins/frontend-design.md) | Design | Distinctive, production-grade frontend interfaces |
| [gopls-lsp](plugins/gopls-lsp.md) | Language Server | Go code intelligence via gopls |
| [hookify](plugins/hookify.md) | Automation | Create hooks to prevent unwanted behaviors |
| [jdtls-lsp](plugins/jdtls-lsp.md) | Language Server | Java code intelligence via Eclipse JDT.LS |
| [kotlin-lsp](plugins/kotlin-lsp.md) | Language Server | Kotlin code intelligence |
| [learning-output-style](plugins/learning-output-style.md) | Output Style | Interactive learning mode with code contribution requests |
| [lua-lsp](plugins/lua-lsp.md) | Language Server | Lua code intelligence via LuaLS |
| [php-lsp](plugins/php-lsp.md) | Language Server | PHP code intelligence via Intelephense |
| [playground](plugins/playground.md) | Development | Interactive HTML playgrounds with live preview |
| [plugin-dev](plugins/plugin-dev.md) | Development | Toolkit for creating and validating plugins |
| [pr-review-toolkit](plugins/pr-review-toolkit.md) | Code Quality | Comprehensive PR review with 6 specialized agents |
| [pyright-lsp](plugins/pyright-lsp.md) | Language Server | Python static type checking via Pyright |
| [ralph-loop](plugins/ralph-loop.md) | Automation | Continuous self-referential AI loops for iterative development |
| [rust-analyzer-lsp](plugins/rust-analyzer-lsp.md) | Language Server | Rust code intelligence via rust-analyzer |
| [security-guidance](plugins/security-guidance.md) | Security | Warns about potential security issues when editing files |
| [skill-creator](plugins/skill-creator.md) | Development | Create, improve, and benchmark skills |
| [swift-lsp](plugins/swift-lsp.md) | Language Server | Swift code intelligence via SourceKit-LSP |
| [typescript-lsp](plugins/typescript-lsp.md) | Language Server | TypeScript/JavaScript code intelligence |

### External Plugins (13)

Third-party integrations from service providers. Install with `claude plugin add <name>`.

| Plugin | Author | Description |
|--------|--------|-------------|
| [asana](external_plugins/asana.md) | Asana | Project management - tasks, projects, assignments |
| [context7](external_plugins/context7.md) | Upstash | Up-to-date documentation lookup from source repos |
| [firebase](external_plugins/firebase.md) | Google | Firestore, auth, cloud functions, hosting, storage |
| [github](external_plugins/github.md) | GitHub | Issues, PRs, code review, repository management |
| [gitlab](external_plugins/gitlab.md) | GitLab | Repos, merge requests, CI/CD, issues, wikis |
| [greptile](external_plugins/greptile.md) | Greptile | AI code review agent for GitHub and GitLab |
| [laravel-boost](external_plugins/laravel-boost.md) | Laravel | Artisan, Eloquent, routing, migrations |
| [linear](external_plugins/linear.md) | Linear | Issue tracking, projects, status management |
| [playwright](external_plugins/playwright.md) | Microsoft | Browser automation and end-to-end testing |
| [serena](external_plugins/serena.md) | Oraios | Semantic code analysis and refactoring suggestions |
| [slack](external_plugins/slack.md) | Slack | Search messages, access channels, read threads |
| [stripe](external_plugins/stripe.md) | Stripe | Payments, checkout, subscriptions, webhooks |
| [supabase](external_plugins/supabase.md) | Supabase | Database, auth, storage, real-time subscriptions |

## Each Doc Includes

- **Overview** - what the plugin does and who it's for
- **Installation** - step-by-step setup instructions
- **Commands / Skills / Agents** - every component explained
- **How to Use** - practical workflow guidance
- **Use Case Examples** - real-world scenarios with example prompts
- **Requirements** - dependencies and prerequisites

## Quick Start

```bash
# Install any plugin
claude plugin add <plugin-name>

# Verify installation
claude plugin list

# Remove a plugin
claude plugin remove <plugin-name>
```

## Source

These docs are based on the [official Claude Code plugins repository](https://github.com/anthropics/claude-code-plugins) by Anthropic.

## Also See

- [LESSONS-LEARNED.md](LESSONS-LEARNED.md) - Best practices for batch enumeration tasks (avoiding missed items when processing directories at scale)
