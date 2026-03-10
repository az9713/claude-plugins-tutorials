# playground

**Version**: 1.0.0
**Author**: Anthropic
**Type**: Official Plugin (`plugins/`)
**Category**: Interactive Tooling & Prompt Engineering

---

## Overview

`playground` is an official Claude Code plugin that generates self-contained, interactive HTML files — called playgrounds — that let you explore a topic visually before committing it to a prompt.

The core problem the plugin solves is the input-articulation gap. Many tasks are hard to describe precisely in plain text because the thing you are trying to express is inherently visual, structural, or combinatorial. You might know roughly what you want — a specific color palette, a certain SQL shape, a concept map at a particular scope — but the act of writing a plain-text prompt forces you to describe it before you have fully worked it out. A playground inverts that: you manipulate controls, see results update in real time, and only write text once you already know what you want to say.

Every playground follows the same structure:

- **Controls panel** (left or top): sliders, dropdowns, toggles, color pickers, and other inputs relevant to the topic
- **Live preview** (right or bottom): a visual output that updates as you adjust controls
- **Prompt output** (bottom): a generated natural-language prompt that captures your current selections, ready to paste back into Claude

The workflow is: install the plugin, invoke the right template, open the HTML file in a browser, explore until the output looks right, copy the generated prompt, and continue your conversation in Claude with that prompt.

---

## Installation

```bash
claude plugin add playground
```

Verify the plugin is active:

```bash
claude plugin list
```

You should see `playground` in the output. The plugin provides a single slash command, `/playground`, which accepts a template name as its argument.

Remove the plugin:

```bash
claude plugin remove playground
```

---

## Templates

The plugin ships four templates, each tuned to a specific class of exploration task.

### `design-playground`

**Use for**: Visual design decisions — component styling, layout composition, spacing systems, color palettes, typography choices.

Generates a playground where the controls expose the visual variables of a design problem: color stops, spacing scale, border radius, font size ratios, component state, and so on. The preview renders a live representation of the component or layout. The prompt output translates your selections into a concise design brief that Claude can use to write production CSS, generate a Figma spec, or implement the component in code.

Best suited for tasks where you can see the right answer but cannot easily describe it without showing it.

---

### `data-explorer`

**Use for**: Data and query building — SQL query construction, API request shaping, data pipeline configuration, regex patterns.

Generates a playground where the controls expose the structural variables of a data problem: table selection, join type, filter conditions, aggregation function, API endpoint, request parameters, or regex flags. The preview renders a live representation of the query or request — often as formatted SQL, a request stub, or a matched string. The prompt output describes the data operation you have configured so Claude can implement it, explain it, or extend it.

Best suited for tasks where the query or pipeline has many interdependent parameters that are easier to dial in than to specify upfront.

---

### `concept-map`

**Use for**: Learning and knowledge exploration — mapping a concept domain, identifying knowledge gaps, scoping what to learn, understanding relationships between ideas.

Generates a playground where the controls expose the dimensions of a knowledge space: concept selection, depth of treatment, prerequisite framing, connection type, and scope boundaries. The preview renders a visual map or structured outline of the selected concept area. The prompt output describes the learning goal you have shaped — which concepts, at what depth, with what prior knowledge assumed — so Claude can produce a targeted explanation, curriculum, or deep dive.

Best suited for tasks where you do not yet know exactly what you want to learn but can navigate toward it visually.

---

### `document-critique`

**Use for**: Document review — structured critique of writing drafts, proposals, specifications, reports, or any long-form document.

Generates a playground where individual suggestions are surfaced as cards with an approve, reject, or comment action on each. Controls expose the review focus: tone, structure, clarity, factual accuracy, audience appropriateness. The preview renders the document with inline suggestion markers. The prompt output summarizes your decisions — approved suggestions, rejected ones, comments you added — so Claude can apply the accepted edits, explain rejected ones, or revise the document according to your choices.

Best suited for tasks where a document needs review but you want to triage suggestions before handing them back to Claude.

---

## How to Use

### Invoking a template

```
/playground design-playground
```

```
/playground data-explorer
```

```
/playground concept-map
```

```
/playground document-critique
```

Claude generates a complete, self-contained HTML file and saves it to your working directory. No server, no build step, no dependencies — open the file directly in any modern browser.

### Providing context

You can describe your specific situation after the template name. Claude uses this context to pre-populate the controls and preview with relevant starting values rather than generic placeholders.

```
/playground design-playground
I'm designing a card component for a SaaS dashboard. The brand uses dark navy
backgrounds and a single teal accent. The card shows a metric with a label,
value, and trend indicator.
```

```
/playground data-explorer
I need to query a PostgreSQL database with tables: orders, customers, products.
I'm trying to find monthly revenue broken down by product category for the
last 12 months.
```

```
/playground concept-map
I want to understand distributed systems well enough to reason about eventual
consistency. I know basic networking and have used Redis, but I haven't read
about CAP theorem or consensus protocols yet.
```

```
/playground document-critique
Here's a product requirements document for a new onboarding flow:
[paste document]
Review it for clarity, internal consistency, and whether the acceptance
criteria are testable.
```

### Using the generated file

1. Open the `.html` file Claude creates in your browser
2. Adjust the controls in the left or top panel
3. Watch the preview update in real time
4. When the output looks right, read the prompt that appears at the bottom
5. Click the copy button next to the prompt
6. Paste the copied prompt back into your Claude conversation and continue

The copy button writes the current generated prompt to your clipboard. The prompt is always kept in sync with your current control state — it updates as you move sliders and change dropdowns, so what you copy always reflects exactly what you are looking at.

---

## Use Case Examples

### Example 1 — design-playground: Designing a Data Visualization Color Palette

**Situation**: You are building a dashboard that displays multiple data series on the same chart. You need a color palette that is visually distinct across series, works on both light and dark backgrounds, and passes WCAG contrast minimums.

**Request**:

```
/playground design-playground
I need a color palette for a multi-series line chart. Up to 8 series.
Must work on white and on #1a1a2e. WCAG AA contrast required.
The product has a scientific, precise aesthetic.
```

**What the playground provides**:

Claude generates an HTML file with:

- A control panel with sliders for hue spread, saturation, lightness base, and number of active series
- Toggles for light/dark background preview and colorblind simulation mode
- A live preview panel showing a sample line chart rendered with the current palette
- Contrast ratio indicators next to each color swatch
- A prompt output that describes the palette as a list of hex values with usage guidance

You adjust the hue spread until the series are visually distinct, reduce saturation slightly until contrast ratios pass on both backgrounds, then switch on the colorblind simulation to verify distinguishability. When the preview looks correct, you copy the generated prompt.

**Copied prompt example**:

```
Create a data visualization color palette for up to 8 series on a line chart.
Use these hex values: #3b82f6, #10b981, #f59e0b, #ef4444, #8b5cf6, #06b6d4,
#f97316, #84cc16. Background: works on both #ffffff and #1a1a2e.
All colors pass WCAG AA contrast on both backgrounds.
Colorblind-safe (deuteranopia and protanopia tested).
Aesthetic: precise, scientific. Provide CSS custom properties.
```

---

### Example 2 — data-explorer: Building a SQL Query for Cohort Analysis

**Situation**: You need a SQL query that groups users into weekly signup cohorts and calculates retention at 7, 14, and 30 days for each cohort. You have a `users` table and an `events` table. You are not certain which join strategy to use or how to express the retention logic cleanly.

**Request**:

```
/playground data-explorer
PostgreSQL. Tables: users (id, created_at, plan), events (user_id, type, occurred_at).
I need weekly cohort retention at 7/14/30 days. Not sure whether to use
self-joins or window functions.
```

**What the playground provides**:

Claude generates an HTML file with:

- Dropdowns for join strategy (self-join, window function, lateral join), cohort granularity (daily, weekly, monthly), and retention window (7d, 14d, 30d, custom)
- Checkboxes for filtering by plan type or event type
- A live preview panel showing the rendered SQL, formatted and syntax-highlighted, updating as you change options
- A secondary panel showing an annotated explanation of the current query shape
- A prompt output that describes the query requirements in plain language

You switch between the self-join and window function options, read the rendered SQL in the preview, and choose the approach whose shape you understand better. You add a filter for `plan = 'paid'`. The prompt output updates to describe exactly what you have configured.

**Copied prompt example**:

```
Write a PostgreSQL query for weekly cohort retention analysis.
Schema: users (id, created_at, plan), events (user_id, type, occurred_at).
Approach: window functions (not self-joins).
Cohort granularity: weekly (DATE_TRUNC('week', created_at)).
Retention windows: 7 days, 14 days, 30 days.
Filter: plan = 'paid' users only.
Output columns: cohort_week, cohort_size, retained_7d, retained_14d,
retained_30d, pct_7d, pct_14d, pct_30d.
```

---

### Example 3 — concept-map: Scoping a Machine Learning Curriculum

**Situation**: You have a solid Python background and understand statistics at a college level. You want to learn enough about machine learning to implement a recommendation system from scratch. You are not sure which concepts are prerequisite, which are optional, and where to start.

**Request**:

```
/playground concept-map
I want to learn ML well enough to build a collaborative filtering recommender
from scratch. I know Python and college stats. I have never used NumPy,
scikit-learn, or any ML library.
```

**What the playground provides**:

Claude generates an HTML file with:

- A visual concept graph rendered in the preview area, with nodes for ML concepts and directed edges showing prerequisite relationships
- A control panel with toggles for concept inclusion (linear algebra depth, gradient descent variants, matrix factorization approaches, evaluation metrics) and sliders for depth of treatment per concept
- A "knowledge boundary" marker that you can drag to indicate what you already know — concepts inside the boundary are marked as prior knowledge, those outside are the learning target
- A prompt output that describes your learning scope as a structured curriculum specification

You place the knowledge boundary to include basic statistics and Python but exclude NumPy. You toggle off deep-learning concepts that are not relevant to collaborative filtering. You set the linear algebra depth to "practical only" since you need matrix operations but not proofs. The preview updates the concept graph to highlight your direct learning path.

**Copied prompt example**:

```
Create a focused curriculum for building a collaborative filtering
recommender system from scratch.

Prior knowledge: Python (intermediate), statistics (probability,
distributions, correlation), no ML library experience.

Topics to cover in order:
1. NumPy arrays and matrix operations (practical, not theoretical)
2. User-item matrix construction and sparsity
3. Cosine similarity and dot-product similarity
4. Memory-based collaborative filtering (user-user, item-item)
5. Matrix factorization with SVD
6. Gradient descent for latent factor models
7. Evaluation: RMSE, precision@k, recall@k

Exclude: neural networks, content-based filtering, deep learning approaches.
Target: able to implement from scratch in NumPy within 4 weeks of study.
```

---

### Example 4 — document-critique: Reviewing an API Design Specification

**Situation**: You have written a first draft of an API specification for a new internal service. Before you share it with the team, you want structured feedback on clarity, consistency, and whether the error handling section is complete. You want to triage the suggestions yourself rather than having Claude apply all of them automatically.

**Request**:

```
/playground document-critique
Review this API spec for an internal payments service. Focus on:
clarity of endpoint descriptions, consistency of naming conventions,
completeness of error codes, and whether auth requirements are
explicitly stated for each endpoint.

[paste API specification]
```

**What the playground provides**:

Claude generates an HTML file with:

- A document panel showing the specification with inline suggestion markers (numbered callouts)
- A suggestions panel listing each identified issue as a card with: the quoted excerpt, the category (clarity, consistency, completeness, auth), the suggestion text, and three action buttons: Approve, Reject, Comment
- Filter controls to show only suggestions in a specific category or above a certain severity
- A prompt output at the bottom that tracks your decisions — approved suggestions become edit instructions, rejected ones are noted with your implicit reasoning, comments are included verbatim

You work through the suggestion cards. You approve six suggestions about inconsistent naming. You reject two suggestions about error code granularity because the spec is intentionally simplified for MVP. You add a comment to one auth-related suggestion asking Claude to propose two options rather than applying one. When you are done triaging, you copy the prompt.

**Copied prompt example**:

```
Apply the following edits to the attached API specification:

APPROVED EDITS (apply directly):
1. Rename all `user_id` parameters to `userId` for camelCase consistency
2. Add "Returns 404 if resource not found" to GET /payments/{id}
3. Clarify that POST /payments is idempotent with a note on the request body
4. Standardize all date fields to ISO 8601 format in descriptions
5. Add explicit "Requires Bearer token" note to DELETE /payments/{id}
6. Fix the typo "autentication" -> "authentication" in section 3

REJECTED EDITS (do not apply):
- Do not expand error code granularity beyond 400/401/403/404/500 for MVP

OPEN QUESTION (provide two options, do not apply either):
- For the webhook auth section: propose both HMAC signature verification
  and shared secret header approaches so I can choose one
```

---

## Requirements

**Claude Code version**: 1.0.0 or later

**Browser**: Any modern browser that supports CSS Grid, CSS custom properties, and the Clipboard API. Chrome 90+, Firefox 88+, Safari 14+, and Edge 90+ all work without configuration.

**Output**: The plugin generates a single `.html` file per invocation. The file is fully self-contained — all styles and scripts are inlined. No internet connection is required to use the generated playground after it is created.

**No build tooling**: The generated files have no external dependencies, no npm packages, and no build step. Open the file directly with `File > Open` or `open filename.html` from the terminal.

**Working directory**: Claude saves the generated file to the current working directory of your Claude Code session. The filename follows the pattern `playground-[template]-[timestamp].html`.

**License**: Apache 2.0. See the `LICENSE` file in the `plugins/playground/` directory of the official plugins repository for full terms.
