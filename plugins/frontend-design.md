# frontend-design

**Version**: 1.0.0
**Author**: Anthropic (Prithvi Rajasekaran, Alexander Bricken)
**Type**: Official Plugin (`plugins/`)
**Category**: UI/UX & Frontend Implementation
**License**: Apache 2.0

---

## Overview

`frontend-design` is an official Claude Code plugin that installs a single, always-active skill that changes how Claude approaches every frontend task. When this plugin is present, Claude no longer defaults to safe, predictable UI patterns. Instead it commits to a deliberate aesthetic direction before writing the first line of code and executes that direction with production-grade precision.

The core problem the plugin solves is what its SKILL.md calls "generic AI aesthetics" — the tendency of AI-generated frontends to converge on a small set of familiar, interchangeable patterns: Inter on a white background, purple gradient CTAs, card-heavy layouts, and predictable component structure. These outputs are technically functional but visually forgettable. They look like every other AI-generated interface because they were built from the same statistical center of the training distribution.

`frontend-design` breaks that pattern by embedding a structured design-thinking process into the skill definition. Before any code is written, Claude evaluates the purpose and audience of the interface, selects an aesthetic direction from a deliberately wide range of options, identifies what will make the result memorable, and then executes against that direction with full intentionality. The result is production-ready code that has a clear point of view.

The plugin applies to any frontend output: standalone HTML pages, React components, Vue templates, full application shells, settings panels, dashboards, marketing pages, data visualizations, and anything else rendered in a browser.

---

## Installation

```bash
claude plugin add frontend-design
```

Verify the plugin is active:

```bash
claude plugin list
```

You should see `frontend-design` in the output. Because this plugin works exclusively through a skill (not a slash command), no additional configuration is required. The skill activates automatically when Claude detects that frontend work is being requested.

Remove the plugin:

```bash
claude plugin remove frontend-design
```

---

## Skills

### `frontend-design`

**Description**: Creates distinctive, production-grade frontend interfaces with high design quality. Activates automatically when the user asks to build web components, pages, or applications. Generates creative, polished code that avoids generic AI aesthetics.

**Trigger**: Automatic. Claude applies this skill whenever the request involves frontend work — building a component, designing a page, creating an interface, implementing a UI, or writing HTML/CSS/JS output of any kind.

**What the skill does**

The skill runs a two-phase process: design thinking first, then implementation.

#### Phase 1 — Design Thinking

Before writing any code, Claude evaluates four dimensions of the request:

**Purpose**
What problem does this interface actually solve? Who is the user? What is their context when they encounter this UI — are they onboarding, working under time pressure, browsing casually, analyzing data, managing a system? The answer shapes every downstream decision.

**Tone**
Claude selects an aesthetic direction and commits to it fully. The skill specifies a wide range of options to prevent convergence on familiar defaults:

- Brutally minimal
- Maximalist chaos
- Retro-futuristic
- Organic / natural
- Luxury / refined
- Playful / toy-like
- Editorial / magazine
- Brutalist / raw
- Art deco / geometric
- Soft / pastel
- Industrial / utilitarian
- And many variations beyond these starting points

The instruction in the skill is explicit: these are inspirations, not a closed list. Claude is expected to design something true to the aesthetic direction of the specific context, not simply pick a label from the menu.

**Constraints**
Technical requirements are identified before design locks in: framework choice (React, Vue, vanilla HTML, etc.), performance requirements, accessibility standards, browser support, integration constraints, and any existing design system context that must be respected.

**Differentiation**
The skill asks a specific question: what is the one thing someone will remember about this interface? This forces a concrete, memorable focal point rather than a generically polished output that leaves no impression.

#### Phase 2 — Implementation

With the aesthetic direction defined, Claude implements working code. The output is:

- Production-grade and functional (not a mockup or skeleton)
- Visually striking and memorable
- Cohesive — every element serves the same aesthetic direction
- Meticulously refined in every detail, from spacing to interaction states

The implementation language matches what is requested or appropriate for the context: HTML/CSS/JS for standalone pages, React (with Motion library preferred for animations when available), Vue, or any other framework specified.

---

## Frontend Aesthetics Guidelines

The skill bundles a set of specific guidelines covering the five areas where AI-generated frontends most commonly produce generic output. These guidelines drive what Claude produces.

### Typography

Choose fonts that are beautiful, unique, and interesting. The skill explicitly forbids the most common AI-generated choices: Arial, Roboto, Inter, and system font stacks. These are technically safe but aesthetically inert — they communicate nothing about the interface's identity.

Instead, the skill calls for unexpected, characterful font choices: a distinctive display font paired with a refined body font. The pairing should reinforce the aesthetic direction. A brutalist interface might use a bold, compressed grotesque. An editorial layout might use a classical serif display font with a humanist sans for body copy. A retro-futuristic dashboard might use a geometric mono.

```css
/* Example: editorial / magazine aesthetic */
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,400&family=Source+Serif+4:wght@300;400&display=swap');

:root {
  --font-display: 'Playfair Display', Georgia, serif;
  --font-body: 'Source Serif 4', Georgia, serif;
}

h1 {
  font-family: var(--font-display);
  font-weight: 700;
  font-size: clamp(3rem, 8vw, 7rem);
  letter-spacing: -0.03em;
  line-height: 0.95;
}
```

```css
/* Example: industrial / utilitarian aesthetic */
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;600&family=IBM+Plex+Sans+Condensed:wght@300;700&display=swap');

:root {
  --font-display: 'IBM Plex Sans Condensed', sans-serif;
  --font-mono: 'IBM Plex Mono', monospace;
}
```

### Color and Theme

Commit to a cohesive aesthetic using CSS variables throughout. The principle is dominance: one or two colors carry the visual weight, and one sharp accent does the work that matters. Timid, evenly-distributed palettes produce visual noise. A strong, intentional palette produces clarity.

Vary between light and dark themes rather than always defaulting to dark mode. An organic / natural aesthetic might use warm off-whites, muted clay tones, and a single earthy green accent. A luxury interface might use near-black with gold and warm cream. A brutalist layout might use pure white, pure black, and a single fluorescent accent.

```css
/* Example: luxury / refined aesthetic */
:root {
  --color-bg: #0a0a0a;
  --color-surface: #141414;
  --color-border: rgba(255, 255, 255, 0.08);
  --color-text-primary: #f5f0e8;
  --color-text-secondary: rgba(245, 240, 232, 0.5);
  --color-accent: #c9a84c;
  --color-accent-dim: rgba(201, 168, 76, 0.15);
}
```

```css
/* Example: soft / pastel aesthetic */
:root {
  --color-bg: #fdf6ee;
  --color-surface: #fff8f0;
  --color-rose: #e8b4b8;
  --color-sage: #a8c5a0;
  --color-lavender: #c3b1e1;
  --color-text: #2d2624;
  --color-text-muted: #7a6e6b;
}
```

### Motion

Use animation purposefully — high-impact moments over scattered micro-interactions. The skill identifies the page load as the most important animation target: one well-orchestrated entrance with staggered reveals creates more delight than a dozen hover effects that fire individually.

For HTML/CSS, prefer CSS-only animation solutions. For React, use the Motion library when available.

Key animation patterns:

- Staggered reveals on load using `animation-delay`
- Scroll-triggered transitions
- Hover states that surprise — not just opacity change, but something that reinforces the aesthetic
- Entrance animations that establish the layout before the user interacts

```css
/* Example: staggered entrance animation */
.hero-element {
  opacity: 0;
  transform: translateY(24px);
  animation: reveal 0.6s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

.hero-title   { animation-delay: 0ms;   }
.hero-subtitle{ animation-delay: 120ms; }
.hero-cta     { animation-delay: 240ms; }
.hero-image   { animation-delay: 80ms;  }

@keyframes reveal {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
```

```jsx
/* Example: Motion library in React */
import { motion } from 'motion/react';

const containerVariants = {
  hidden: {},
  visible: {
    transition: { staggerChildren: 0.1, delayChildren: 0.2 }
  }
};

const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.5, ease: [0.16, 1, 0.3, 1] } }
};

function HeroSection() {
  return (
    <motion.div variants={containerVariants} initial="hidden" animate="visible">
      <motion.h1 variants={itemVariants}>Headline</motion.h1>
      <motion.p variants={itemVariants}>Supporting copy</motion.p>
      <motion.button variants={itemVariants}>Call to action</motion.button>
    </motion.div>
  );
}
```

### Spatial Composition

Break the grid where it serves the design. The skill calls for unexpected layouts: asymmetry, overlap, diagonal flow, grid-breaking elements. The choice between generous negative space and controlled density is deliberate — both are valid, but neither should happen by accident.

Specific techniques:

- Overlapping elements that create depth without a third dimension
- Asymmetric column layouts that create visual rhythm
- Text that bleeds across layout boundaries
- Elements positioned at angles to break orthogonal monotony
- Deliberately uneven spacing that creates tension and release

```css
/* Example: overlapping card layout */
.feature-grid {
  display: grid;
  grid-template-columns: repeat(12, 1fr);
  grid-template-rows: auto;
}

.feature-card:nth-child(1) {
  grid-column: 1 / 8;
  grid-row: 1 / 3;
}

.feature-card:nth-child(2) {
  grid-column: 6 / 13;  /* overlaps first card by 2 columns */
  grid-row: 2 / 4;
  z-index: 1;
}
```

### Backgrounds and Visual Details

Create atmosphere. Solid background colors are almost never the right answer — they flatten an interface and make it look unfinished. The skill specifies a range of alternatives matched to the aesthetic direction:

- Gradient meshes
- Noise textures (SVG-based or CSS filter-generated)
- Geometric patterns
- Layered transparencies
- Dramatic shadows (long shadows, colored shadows, shadow layers)
- Decorative borders
- Custom cursor behavior
- Grain overlays

These details are not decoration added after the fact — they are part of the aesthetic direction established in Phase 1 and implemented with the same intentionality as layout and typography.

```css
/* Example: noise texture overlay */
.page-bg {
  background-color: #0f0e17;
  position: relative;
}

.page-bg::before {
  content: '';
  position: fixed;
  inset: 0;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
  pointer-events: none;
  z-index: 1000;
}
```

```css
/* Example: gradient mesh background */
.page-bg {
  background-color: #fafafa;
  background-image:
    radial-gradient(ellipse at 20% 20%, rgba(168, 85, 247, 0.12) 0%, transparent 60%),
    radial-gradient(ellipse at 80% 70%, rgba(59, 130, 246, 0.10) 0%, transparent 55%),
    radial-gradient(ellipse at 50% 50%, rgba(236, 72, 153, 0.06) 0%, transparent 70%);
}
```

---

## Design Philosophy

### The problem with generic AI aesthetics

The skill documentation is explicit about what it prohibits and why. Generic AI-generated frontends share a recognizable fingerprint:

- **Typefaces**: Inter, Roboto, Arial, or the OS system font stack
- **Color**: Purple-to-blue gradients on white or near-white backgrounds
- **Layout**: Centered hero, three-column feature cards, alternating text-image rows
- **Components**: Pill buttons with drop shadows, rounded cards with border-radius 8–12px, subtle hover states

These choices are not wrong in isolation — they are wrong because they are chosen by default rather than by design. They are the statistical average of trained output, not the result of thinking about the specific context, purpose, and audience of the interface being built.

An interface designed this way says nothing. It could belong to any product in any industry. It leaves no impression and creates no association with the brand or product it represents.

### Intentionality over intensity

The skill makes an important distinction: being different is not the goal, being intentional is. A brutally minimal interface with careful spacing, a distinctive typeface, and a single accent color can be just as striking as a maximalist layout with elaborate animations. The key is that every decision — including the decision to strip things back — is made deliberately.

This is why the design thinking phase exists as a prerequisite. Maximalist designs need elaborate animations and visual effects. Minimalist designs need restraint, precision in spacing, and careful micro-typography. Elegance in both cases comes from executing the vision well, not from intensity of visual complexity.

### No two outputs should look the same

The skill instructs Claude to vary aesthetic direction across requests. The same prompt submitted twice should not produce the same typeface, the same color palette, the same layout approach. This is enforced by:

- Explicit prohibition of convergence on common choices (Space Grotesk is called out by name as an example of a font that became overused across AI-generated UIs)
- The instruction to vary between light and dark themes
- The instruction to derive differentiation from the specific context of each request, not from a template

---

## How to Use

### Natural language requests

The skill activates automatically. Describe what you want to build in plain language. You do not need to invoke a command or use special syntax.

```
Create a dashboard for a music streaming app
```

```
Build a landing page for an AI security startup
```

```
Design a settings panel with dark mode
```

```
Make a pricing page for a B2B SaaS product
```

Claude will determine the aesthetic direction based on context — the product type, the implied audience, the use case — and commit to that direction before generating code.

### Providing aesthetic direction

If you have preferences or constraints, state them. The skill incorporates user direction into its design thinking rather than overriding it.

```
Build a personal portfolio site. I want something editorial and magazine-like,
with a strong typographic presence. I write long-form essays so the reading
experience matters as much as the presentation.
```

```
Create a data dashboard for a fintech product. The users are traders who
check it under pressure. Needs to be information-dense without being chaotic.
Dark theme, utilitarian, nothing decorative that competes with the data.
```

```
Design a landing page for a children's educational app. Parents are the
buyers but children are the users. The aesthetic should feel playful and
safe without looking cheap.
```

### Providing technical constraints

State framework requirements, existing design system context, or performance constraints upfront. The skill factors these into the implementation while preserving the aesthetic direction.

```
Build a product card component in React. We use Tailwind CSS and the Motion
library is already installed. The card is used on a luxury goods marketplace.
```

```
Create a hero section in vanilla HTML and CSS. No build tools, no frameworks.
Must work without JavaScript. The product is a meditation app.
```

```
Design a sidebar navigation in Vue 3 with Composition API. We have an existing
CSS variables theme in place — I'll paste it below. Match the system's aesthetic
rather than introducing new patterns.
```

### Iterating on output

The skill produces a complete, production-ready implementation on the first pass. If you want to adjust the direction:

```
This is good but make the typography more aggressive — I want the headline
to feel confrontational, not refined.
```

```
The color palette is too warm. Shift it toward cooler, more technical tones.
```

```
The animation is subtle — add something more dramatic to the page load.
A full-bleed reveal or a text scramble effect would fit the brand better.
```

---

## Use Case Examples

### Example 1 — SaaS Marketing Landing Page

**Request**:
```
Build a landing page for a developer tool that does automated security scanning
of codebases. The users are senior engineers and security teams at mid-to-large
companies. It's a serious product.
```

**What Claude does**:

Design thinking produces: purpose is converting technical evaluators who are skeptical of marketing language, tone is chosen as industrial/utilitarian with precise technical credibility, differentiation is a layout that treats code and terminal output as first-class visual elements rather than screenshot embeds.

Implementation produces a dark-themed page with:
- A monospace display font (e.g., JetBrains Mono or Fira Code) for headlines and callouts
- A neutral sans-serif for body copy
- Deep navy and charcoal backgrounds with electric green terminal-style accents
- Syntax-highlighted code blocks integrated into the layout structure, not isolated as images
- Staggered entrance animation that renders a mock scan result line-by-line in the hero
- Grid-breaking section where a vulnerability report card overlaps a code panel

**Sample output structure**:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>CodeSentinel — Security Scanning for Serious Teams</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&family=DM+Sans:wght@300;400;600&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-deep: #080d14;
      --bg-surface: #0d1520;
      --bg-elevated: #121d2e;
      --border: rgba(99, 202, 145, 0.12);
      --text-primary: #e8edf5;
      --text-secondary: rgba(232, 237, 245, 0.55);
      --accent-green: #63ca91;
      --accent-red: #ff6b6b;
      --font-mono: 'JetBrains Mono', 'Courier New', monospace;
      --font-body: 'DM Sans', system-ui, sans-serif;
    }

    /* ... full implementation continues ... */
  </style>
</head>
<body>
  <!-- Terminal-style hero with animated scan output -->
  <section class="hero">
    <div class="scan-terminal" aria-label="Security scan output demo">
      <div class="terminal-header">
        <span class="dot dot--red"></span>
        <span class="dot dot--yellow"></span>
        <span class="dot dot--green"></span>
        <span class="terminal-title">codesent scan ./src</span>
      </div>
      <div class="scan-output" id="scan-output">
        <!-- Lines rendered by JS with staggered timing -->
      </div>
    </div>
    <div class="hero-copy">
      <h1>Find what hides in your codebase</h1>
      <p>Deep static analysis and dependency auditing for teams that
         cannot afford surprises in production.</p>
      <a href="#" class="cta-primary">Run a free scan</a>
    </div>
  </section>
  <!-- ... -->
</body>
</html>
```

---

### Example 2 — Music Streaming Dashboard

**Request**:
```
Create a dashboard for a music streaming app. Show currently playing,
recent tracks, stats for the week, and a playlist sidebar.
```

**What Claude does**:

Design thinking produces: purpose is ambient consumption — users glance rather than scrutinize, tone is chosen as retro-futuristic / synthwave (music UI carries emotional weight, cold utility would conflict), differentiation is treating album art as the dominant visual element that reshapes the rest of the layout dynamically.

Implementation produces a React component with:
- A distinctive display font for track names (e.g., Bebas Neue or Syne)
- A monospace companion for BPM, duration, and statistical data
- Dark background that shifts subtly based on the dominant color extracted from album art
- Radial progress indicator for track position
- Waveform visualization rendered on a canvas element
- Sidebar with a staggered-entry playlist on load
- Motion library animations for track transitions

```jsx
import { useState, useEffect, useRef } from 'react';
import { motion, AnimatePresence } from 'motion/react';

// Color extraction from album art to drive dynamic theming
function extractDominantColor(imageUrl) {
  return new Promise((resolve) => {
    const img = new Image();
    img.crossOrigin = 'anonymous';
    img.onload = () => {
      const canvas = document.createElement('canvas');
      canvas.width = 1;
      canvas.height = 1;
      const ctx = canvas.getContext('2d');
      ctx.drawImage(img, 0, 0, 1, 1);
      const [r, g, b] = ctx.getImageData(0, 0, 1, 1).data;
      resolve(`${r}, ${g}, ${b}`);
    };
    img.src = imageUrl;
  });
}

export function StreamingDashboard({ currentTrack, recentTracks, playlist, weeklyStats }) {
  const [accentColor, setAccentColor] = useState('168, 85, 247');

  useEffect(() => {
    if (currentTrack?.albumArt) {
      extractDominantColor(currentTrack.albumArt)
        .then(setAccentColor);
    }
  }, [currentTrack?.albumArt]);

  return (
    <div
      className="dashboard"
      style={{ '--accent': accentColor }}
    >
      <aside className="sidebar">
        <PlaylistPanel
          tracks={playlist}
          currentId={currentTrack?.id}
        />
      </aside>
      <main className="main-panel">
        <NowPlaying track={currentTrack} />
        <WeeklyStats stats={weeklyStats} />
        <RecentTracks tracks={recentTracks} />
      </main>
    </div>
  );
}
```

---

### Example 3 — Minimalist Personal Blog Reading Experience

**Request**:
```
Design a reading view for a personal blog that publishes long essays.
The author writes about philosophy and design. The reading experience
should be the whole point.
```

**What Claude does**:

Design thinking produces: purpose is sustained, distraction-free reading of dense, argumentative text, tone is chosen as editorial / typographic luxury — the page should recede completely and let the text breathe, differentiation is typographic control so refined that the reader notices the quality without being able to name what creates it.

Implementation produces a static HTML page with:
- A classical serif display font (e.g., Cormorant Garamond) for titles and drop caps
- A companion reading serif (e.g., Lora or Source Serif 4) for body copy at a carefully calculated reading measure (65–75 characters per line)
- Off-white parchment-like background — not pure white, which creates harsh contrast
- Drop cap on first paragraph, small-caps for section subheadings
- Pull quotes styled as margin notes on wider viewports
- Progress indicator that is present but invisible until scrolled — a thin line at the very top, not a large floating element
- Reading time and word count in a muted, small typographic treatment
- Near-invisible color palette: the page is designed so a visitor could not easily name a color other than "off-white and dark"

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>On the Phenomenology of Good Design</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,600;1,300;1,400&family=Lora:ital,wght@0,400;1,400&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #faf7f2;
      --ink: #1a1714;
      --ink-light: #6b6560;
      --ink-faint: rgba(26, 23, 20, 0.12);
      --accent: #8b6f4e;
      --font-display: 'Cormorant Garamond', Georgia, serif;
      --font-body: 'Lora', Georgia, serif;
      --measure: 68ch;
      --leading: 1.8;
    }

    body {
      background: var(--bg);
      color: var(--ink);
      font-family: var(--font-body);
      font-size: clamp(1rem, 1.1vw + 0.5rem, 1.2rem);
      line-height: var(--leading);
      margin: 0;
    }

    article {
      max-width: var(--measure);
      margin: 0 auto;
      padding: clamp(2rem, 8vw, 6rem) clamp(1.5rem, 5vw, 3rem);
    }

    h1 {
      font-family: var(--font-display);
      font-weight: 300;
      font-size: clamp(2.5rem, 5vw, 4.5rem);
      line-height: 1.1;
      letter-spacing: -0.02em;
      margin-bottom: 0.5em;
    }

    /* Drop cap on first paragraph */
    article > p:first-of-type::first-letter {
      font-family: var(--font-display);
      font-size: 4.5em;
      font-weight: 600;
      line-height: 0.8;
      float: left;
      margin: 0.05em 0.1em 0 0;
      color: var(--accent);
    }

    /* Small caps for subheadings */
    h2 {
      font-family: var(--font-body);
      font-weight: 400;
      font-size: 0.75rem;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--ink-light);
      margin-top: 3em;
    }

    /* Reading progress — nearly invisible */
    .progress-bar {
      position: fixed;
      top: 0;
      left: 0;
      height: 2px;
      background: var(--accent);
      width: 0%;
      transition: width 0.1s linear;
      opacity: 0.6;
    }

    /* ... continues ... */
  </style>
</head>
<!-- ... -->
```

---

### Example 4 — Settings Panel with Dark Mode

**Request**:
```
Design a settings panel with dark mode. It should cover account settings,
notification preferences, and appearance options including the theme toggle.
```

**What Claude does**:

Design thinking produces: purpose is configuration — users arrive with intent and want to find, change, and leave, tone is chosen as refined / systematic — the interface should feel precise and considered without visual noise competing with controls, differentiation is a sidebar navigation that uses progressive disclosure so the panel feels light despite containing many options.

Implementation produces a React component with:
- A sharp geometric sans-serif for labels and section titles (e.g., Geist or Outfit)
- Monospace type for values and toggles that display current state
- True dark mode colors — not dark gray, actual near-black with carefully chosen surface elevations
- Smooth theme transition using CSS custom property animation on `:root`
- Toggle controls with spring animations via Motion
- Section navigation that highlights active anchor without page reload
- Keyboard-accessible focus states that are visible but not jarring

```jsx
import { useState } from 'react';
import { motion } from 'motion/react';

const SECTIONS = [
  { id: 'account', label: 'Account' },
  { id: 'notifications', label: 'Notifications' },
  { id: 'appearance', label: 'Appearance' },
  { id: 'security', label: 'Security' },
];

function Toggle({ checked, onChange, label }) {
  return (
    <label className="toggle-wrapper">
      <span className="toggle-label">{label}</span>
      <button
        role="switch"
        aria-checked={checked}
        onClick={() => onChange(!checked)}
        className={`toggle ${checked ? 'toggle--on' : ''}`}
      >
        <motion.span
          className="toggle-thumb"
          layout
          transition={{ type: 'spring', stiffness: 700, damping: 30 }}
        />
      </button>
    </label>
  );
}

export function SettingsPanel() {
  const [activeSection, setActiveSection] = useState('account');
  const [darkMode, setDarkMode] = useState(true);
  const [notifications, setNotifications] = useState({
    email: true,
    push: false,
    digest: true,
  });

  return (
    <div className={`settings ${darkMode ? 'theme--dark' : 'theme--light'}`}>
      <nav className="settings-nav">
        {SECTIONS.map(({ id, label }) => (
          <button
            key={id}
            className={`nav-item ${activeSection === id ? 'nav-item--active' : ''}`}
            onClick={() => setActiveSection(id)}
          >
            {label}
            {activeSection === id && (
              <motion.span
                className="nav-indicator"
                layoutId="nav-indicator"
                transition={{ type: 'spring', stiffness: 500, damping: 35 }}
              />
            )}
          </button>
        ))}
      </nav>

      <main className="settings-content">
        {/* Section panels rendered based on activeSection */}
        {activeSection === 'appearance' && (
          <section>
            <h2>Appearance</h2>
            <Toggle
              checked={darkMode}
              onChange={setDarkMode}
              label="Dark mode"
            />
          </section>
        )}
        {activeSection === 'notifications' && (
          <section>
            <h2>Notifications</h2>
            {Object.entries(notifications).map(([key, value]) => (
              <Toggle
                key={key}
                checked={value}
                onChange={(v) => setNotifications(prev => ({ ...prev, [key]: v }))}
                label={key.charAt(0).toUpperCase() + key.slice(1) + ' notifications'}
              />
            ))}
          </section>
        )}
      </main>
    </div>
  );
}
```

---

## Requirements

**Claude Code version**: 1.0.0 or later

**Framework support**: The skill is framework-agnostic. It produces output in whatever format is appropriate for the request:
- Vanilla HTML/CSS/JS (no build tools required)
- React (JSX, with optional Tailwind CSS and Motion library)
- Vue 3 (Composition API preferred)
- Any other framework specified in the request

**Motion library**: When building React interfaces with animations, the skill prefers the Motion library (`motion/react`). This does not need to be installed in advance — the skill produces import statements appropriate to the project. If Motion is not available, it falls back to CSS animations.

**Fonts**: The skill uses Google Fonts by default for distinctive typeface choices, loaded via `@import` or `<link>` tags. For projects with strict CSP rules or no external font access, specify this constraint in your request and the skill will use locally available or system font alternatives that still maintain character.

**Accessibility**: The skill produces accessible markup — semantic HTML, ARIA attributes where appropriate, keyboard-navigable interactive elements, and focus states that are visually present. Accessibility is treated as a constraint that shapes implementation, not a post-processing pass.

**License**: Apache 2.0. See the `LICENSE` file in the `plugins/frontend-design/` directory of the official plugins repository for full terms.

---

## Further Reading

- [Frontend Aesthetics Cookbook](https://github.com/anthropics/claude-cookbooks/blob/main/coding/prompting_for_frontend_aesthetics.ipynb) — Detailed guidance from Anthropic on prompting strategies for high-quality frontend aesthetic output, with worked examples across multiple aesthetic directions and frameworks.
- [SKILL.md source](https://github.com/anthropics/claude-code-plugins/blob/main/plugins/frontend-design/skills/frontend-design/SKILL.md) — The raw skill definition that drives this plugin's behavior.

---

## Authors

Prithvi Rajasekaran (prithvi@anthropic.com)
Alexander Bricken (alexander@anthropic.com)
