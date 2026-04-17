# AI Tools & Technologies by Role

A dark-themed, single-page reference website showcasing **80+ AI tools** organized by professional role — built for AI builders in 2026.

![Static HTML](https://img.shields.io/badge/static-HTML-orange) ![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

## What's Inside

Four role-based tabs, each with categorized, clickable tool cards:

| Role | Categories |
|---|---|
| ⚙️ **Developer** | AI Coding Assistants, LLM Platforms & APIs, AI App Frameworks, Local & Open Source |
| ✏️ **QA Tester** | AI Test Generation, LLM & AI Evaluation, Performance & Load Testing, Observability & Monitoring |
| 🏗️ **Solution Architect** | AI Cloud Platforms, RAG & Vector Infrastructure, MLOps & Deployment, Architecture & Diagramming |
| 🌐 **Enterprise Architect** | Enterprise AI Platforms, AI Governance & Risk, EA Platforms & Modeling, Data Governance & Catalog |

Each card shows the tool's favicon, name, and category — clicking opens the official site in a new tab.

## Usage

No install, no build step. Just open `index.html` in any modern browser.

```bash
# Optional: local dev server with live reload
python -m http.server 8080
```

Then visit `http://localhost:8080`.

## Adding a Tool

In `index.html`, find the relevant role's `categories` object in the `roles` array and add an entry:

```js
{ name: "Tool Name", url: "https://tool.com", tag: "Category Tag" }
```

Favicons are fetched automatically via the Google Favicon API.

## Tech Stack

Pure HTML + CSS + Vanilla JS — no frameworks, no bundler, no runtime dependencies. The entire app is ~520 lines in a single file.
