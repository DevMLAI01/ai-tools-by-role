# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static single-page HTML application listing AI tools organized by professional role (Developer, QA Tester, Solution Architect, Enterprise Architect). No build process, no dependencies — open `index.html` directly in a browser.

## Running the App

No build or install step. Open `index.html` in any modern browser. For live-reload development, use any local HTTP server:

```bash
python -m http.server 8080
# or
npx serve .
```

## Architecture

The entire application lives in `index.html` (~520 lines) with three inline sections:

- **CSS** (`<style>`, lines ~7–225): Dark theme with CSS variables (`--bg`, `--surface`, `--orange`, etc.), responsive grid for tool cards, tab pill styles.
- **HTML** (`<body>`, lines ~226–241): Minimal shell — header, nav container, main container, footer. All content is injected by JS.
- **JavaScript** (`<script>`, lines ~242–520): Data + rendering logic in a single script block.

### Data Model

```js
roles = [
  {
    id: "developer",
    label: "Developer",
    icon: "⚙️",
    subtitle: "...",
    categories: {
      "Category Name": [
        { name: "Tool Name", url: "https://...", tag: "Category Tag" },
        ...
      ]
    }
  },
  ...
]
```

Four roles, ~16 categories, ~80+ tools total.

### Key JS Functions

- `buildCard(tool)` — Creates a tool card DOM element with favicon (Google Favicon API), name, tag, and external link handler.
- `buildPanel(role)` — Renders a full role panel with all category headers and card grids.
- `activate(id)` — Switches the active tab and panel by toggling the `active` CSS class.

Initialization iterates `roles`, creates tab buttons and panels, then activates the first tab (Developer).

### Design Tokens

| Variable | Value | Purpose |
|---|---|---|
| `--bg` | `#0d0d0d` | Page background |
| `--surface` | `#1a1a1a` | Card background |
| `--orange` | `#e8550a` | Primary accent |
| `--text` | `#e8e8e8` | Primary text |

## Adding Tools

Add entries to the appropriate role's `categories` object in the `roles` array inside `index.html`. Each tool needs `name`, `url`, and `tag`. The favicon is fetched automatically via `https://www.google.com/s2/favicons?domain=<domain>&sz=32`.

## Reference

See `PLAN.md` for the original design spec, full tool listings, and the v1.1 update notes.
