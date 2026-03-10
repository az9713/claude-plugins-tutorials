# GitLab Plugin

## Overview

| Field       | Value                                  |
|-------------|----------------------------------------|
| Name        | gitlab                                 |
| Author      | GitLab                                 |
| Type        | External Plugin                        |
| MCP Type    | HTTP                                   |
| MCP URL     | https://gitlab.com/api/v4/mcp          |

The GitLab plugin integrates Claude with GitLab's complete DevOps platform. Through natural language, Claude can manage repositories and branches, create and review merge requests, track issues, interact with CI/CD pipelines, manage wikis, and access the full GitLab API. It supports both GitLab.com and self-hosted GitLab instances.

---

## Installation

```bash
claude plugin add gitlab
```

After installing, configure your Personal Access Token as described below. The plugin communicates with GitLab's MCP endpoint over HTTP and requires no local tooling beyond Claude Code itself.

---

## Configuration

### Required Environment Variable

| Variable                   | Required | Description                                             |
|----------------------------|----------|---------------------------------------------------------|
| `GITLAB_PERSONAL_ACCESS_TOKEN` | Yes  | A GitLab PAT with scopes matching your intended usage   |

```bash
export GITLAB_PERSONAL_ACCESS_TOKEN="glpat-your_token_here"
```

For self-hosted GitLab instances, also set the base URL:

| Variable         | Required | Description                                                   |
|------------------|----------|---------------------------------------------------------------|
| `GITLAB_BASE_URL`| No       | Base URL for self-hosted instances (default: `https://gitlab.com`) |

```bash
export GITLAB_BASE_URL="https://gitlab.your-company.com"
```

### Creating a Personal Access Token

1. Log in to [GitLab](https://gitlab.com) (or your self-hosted instance).
2. Go to **User Settings** > **Access Tokens**.
3. Click **Add new token**, give it a name, set an expiry, and select scopes.
4. Copy the generated token and export it as the environment variable above.

### Recommended Token Scopes

| Scope        | Purpose                                                  |
|--------------|----------------------------------------------------------|
| `api`        | Full API access (issues, MRs, repos, pipelines, etc.)    |
| `read_user`  | Read your user profile information                        |
| `read_api`   | Read-only API access (use instead of `api` for safety)   |

For most workflows, the `api` scope is recommended for full functionality.

---

## Available Tools

### Repositories

| Tool                      | Description                                              |
|---------------------------|----------------------------------------------------------|
| `get_project`             | Retrieve project/repository metadata                     |
| `list_projects`           | List accessible projects, optionally filtered by group   |
| `create_project`          | Create a new GitLab project/repository                   |
| `get_file`                | Read the contents of a file in a repository              |
| `create_or_update_file`   | Create or update a repository file                       |
| `list_branches`           | List branches in a project                               |
| `create_branch`           | Create a new branch                                      |
| `get_commit`              | Get details about a specific commit                      |
| `list_commits`            | List commits in a branch or date range                   |

### Merge Requests

| Tool                        | Description                                            |
|-----------------------------|--------------------------------------------------------|
| `create_merge_request`      | Open a new merge request                               |
| `get_merge_request`         | Get MR details including diff and approval status      |
| `list_merge_requests`       | List MRs filtered by state, author, or label           |
| `update_merge_request`      | Update MR title, description, assignee, or labels      |
| `merge_merge_request`       | Accept and merge a merge request                       |
| `add_mr_comment`            | Post a comment on a merge request                      |
| `create_mr_review`          | Submit an MR review with comments                      |

### Issues

| Tool                    | Description                                               |
|-------------------------|-----------------------------------------------------------|
| `create_issue`          | Open a new issue in a project                             |
| `get_issue`             | Retrieve issue details by IID                             |
| `update_issue`          | Edit title, description, labels, assignees, or state      |
| `list_issues`           | List project issues with filter options                   |
| `close_issue`           | Close an issue                                            |
| `add_issue_comment`     | Add a comment (note) to an issue                          |

### CI/CD Pipelines

| Tool                      | Description                                              |
|---------------------------|----------------------------------------------------------|
| `list_pipelines`          | List recent pipelines for a project                      |
| `get_pipeline`            | Get detailed pipeline status and job information          |
| `trigger_pipeline`        | Trigger a new pipeline run on a branch or tag             |
| `get_pipeline_jobs`       | List jobs within a pipeline                               |
| `get_job_logs`            | Retrieve the log output from a specific pipeline job      |
| `retry_pipeline`          | Re-trigger a failed pipeline                              |
| `cancel_pipeline`         | Cancel a running pipeline                                 |

### Wikis

| Tool                    | Description                                               |
|-------------------------|-----------------------------------------------------------|
| `list_wiki_pages`       | List all wiki pages in a project                          |
| `get_wiki_page`         | Read the content of a specific wiki page                  |
| `create_wiki_page`      | Create a new wiki page                                    |
| `update_wiki_page`      | Edit an existing wiki page                                |

---

## How to Use

Reference GitLab projects using namespace paths in the format `group/project` or `group/subgroup/project`. Claude selects the correct tool based on your request:

- "Create a merge request in `mygroup/backend` from branch `feature/auth-refactor` to `main`."
- "List all open issues in `mygroup/frontend` with the label 'needs-review'."
- "What is the current status of the latest pipeline for the `main` branch of `mygroup/api`?"
- "Show me the contents of `config/database.yml` in the `develop` branch of `mygroup/app`."
- "Get the job logs for the failed `build` job in pipeline #1042."

---

## Use Case Examples

### Example 1: Merge Request Workflow

After pushing a feature branch, set up a merge request with a full description:

> "Create a merge request in `mygroup/backend` from `feature/payment-webhooks` to `main`. Title it 'Add Stripe webhook handler', set me as the assignee, add the label 'feature', and write a description summarizing that this adds endpoint handling for Stripe payment events with signature verification."

Claude creates the MR with all specified metadata and returns the MR URL.

### Example 2: Pipeline Failure Investigation

A CI pipeline has failed and you need to diagnose it quickly:

> "Show me the latest failed pipeline for the `main` branch of `mygroup/api`. Which jobs failed, and what do the logs say?"

Claude fetches the pipeline, identifies failing jobs, retrieves their logs, and summarizes the root cause — for example, a failing test or a missing environment variable.

### Example 3: Issue-Driven Release Notes

Before a release, compile a summary of completed work:

> "List all issues in `mygroup/app` that were closed in the last two weeks and have the label 'release-candidate'. Organize them by label into categories: bug fixes, new features, and improvements."

Claude queries the closed issues, groups them by secondary labels, and produces a formatted changelog-ready summary.

---

## Requirements

- A GitLab.com account (or access to a self-hosted GitLab instance)
- A Personal Access Token with the `api` scope (or `read_api` for read-only use)
- Claude Code with plugin support enabled
- Network access to `https://gitlab.com/api/v4/mcp` (or your self-hosted equivalent)
- No local Node.js or additional CLI tooling required
