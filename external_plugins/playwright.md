# Playwright

| Field   | Value                                                                                                                                            |
|---------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Name    | playwright                                                                                                                                       |
| Author  | Microsoft                                                                                                                                        |
| Type    | External Plugin                                                                                                                                  |

## Overview

The Playwright plugin integrates Microsoft's Playwright browser automation framework with Claude Code via an MCP server. It enables Claude to directly control a browser: navigate to URLs, interact with page elements, fill and submit forms, click buttons, take screenshots, read page content, and execute end-to-end testing workflows. This makes Claude a hands-on collaborator for web testing, scraping, UI verification, and browser-based debugging - all driven by natural language instructions.

---

## Installation

Install the plugin with the Claude Code CLI:

```bash
claude plugin add playwright
```

No separate Playwright installation is required. The plugin launches the MCP server on demand via `npx`, which downloads and runs the latest version automatically.

---

## Configuration

### MCP Connection

The plugin uses a command-type MCP server launched through `npx`:

| Setting | Value                        |
|---------|------------------------------|
| Type    | Command (local process)      |
| Command | `npx @playwright/mcp@latest` |

The `.mcp.json` configuration looks like this:

```json
{
  "playwright": {
    "command": "npx",
    "args": ["@playwright/mcp@latest"]
  }
}
```

### Prerequisites

- Node.js and `npx` must be available in your system PATH.
- On first use, `npx` will download the `@playwright/mcp` package and the required browser binaries automatically.
- If Playwright browsers are not yet installed, run:

```bash
npx playwright install
```

---

## Available Capabilities

### Navigation

- Navigate to any URL
- Go back and forward in browser history
- Reload the current page
- Wait for page load or specific network states

### Element Interaction

- Click buttons, links, checkboxes, and any clickable element
- Fill text inputs, textareas, and rich text editors
- Select values from dropdowns and multi-select elements
- Hover over elements to trigger tooltips or menus
- Drag and drop elements

### Page Inspection

- Read visible page text and structured content
- Query the DOM for specific elements by selector, text, or role
- Inspect element attributes, computed styles, and ARIA roles
- Read console logs and JavaScript errors from the page

### Screenshots and Media

- Take full-page or viewport screenshots
- Capture screenshots of specific elements
- Record page state at key workflow steps

### Forms and Authentication

- Fill and submit multi-step forms
- Handle login flows with username and password fields
- Upload files through file input elements
- Handle browser dialogs (alerts, confirms, prompts)

### Testing Workflows

- Execute sequences of actions that mirror E2E test scenarios
- Assert expected page states, text content, or element visibility
- Identify broken UI flows and accessibility issues

---

## How to Use

Once installed, Claude can open a browser and interact with any web page you describe. Describe what you want to test, check, or automate and Claude will translate your intent into Playwright actions.

General pattern:
1. Tell Claude the URL or application you want to interact with.
2. Describe the workflow or verification you need.
3. Claude drives the browser step by step and reports results, including screenshots where helpful.

---

## Use Case Examples

### Example 1: Verify a UI Feature After Deployment

```
"Open https://staging.myapp.com, log in with the test credentials, navigate to the settings page, and take a screenshot to confirm the new billing section is rendering correctly."
```

Claude navigates to the staging URL, fills the login form, clicks through to settings, and captures a screenshot so you can visually confirm the deployment looks right without opening a browser manually.

### Example 2: Debug a Broken Form Submission

```
"Go to the signup page at localhost:3000/register, fill in all the required fields with test data, submit the form, and tell me what happens - including any console errors."
```

Claude fills the form field by field, submits it, captures any error messages on the page, and reads the browser console to surface JavaScript errors or failed network requests.

### Example 3: Write and Validate an E2E Test Scenario

```
"Test the checkout flow on localhost:3000. Add the first product to the cart, proceed to checkout, enter the test card number 4242 4242 4242 4242, and confirm the order success page appears."
```

Claude walks through each step of the checkout flow, interacting with every page element in sequence, and confirms whether the success page appears or reports exactly where the flow breaks down.

### Example 4: Scrape and Summarise Page Content

```
"Go to https://news.ycombinator.com, read the current front page, and give me a summary of the top 10 stories with their titles and point counts."
```

Claude navigates to the page, reads the structured content, and returns a clean summary - useful for quickly pulling structured data from any publicly accessible page.

---

## Requirements

| Requirement   | Detail                                                                 |
|---------------|------------------------------------------------------------------------|
| Node.js       | Must be installed and available in the system PATH                     |
| npx           | Included with Node.js; used to run the MCP server package on demand    |
| Browser binaries | Downloaded automatically by Playwright on first run                 |
| Network access | Required for navigating to external URLs and downloading packages     |
| Disk space    | Playwright browser binaries require several hundred MB of disk space   |
