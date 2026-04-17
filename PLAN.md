# Plan: AI Tools & Technologies by Role — Website

## Context
Build a single-page dark-themed website showcasing AI tools organized by professional role (Developer, QA Tester, Solution Architect, Enterprise Architect) with categories and clickable tool cards. Based on the YouTube video screenshot and tool list provided by the user. Directory is currently empty — building from scratch.

## Recommended Approach

**Single file: `s:/My Projects/AI Tools and Tech by Role/index.html`**

Everything in one HTML file (inline CSS + JS) for simplicity and portability.

---

## Design Spec (from screenshot)

- **Background:** Near-black (`#0d0d0d` / `#111`)
- **Accent color:** Orange (`#e8550a` or `#ff6b35`) for active tab + role title
- **Tab bar:** Pill-shaped tabs with icons + role name
- **Active tab:** Orange border/fill
- **Category headers:** Small caps, letter-spaced, muted color (`#666`)
- **Tool cards:** Dark card (`#1a1a1a`), hover lift effect, border-radius
  - Favicon image (loaded from Google's favicon API: `https://www.google.com/s2/favicons?domain=<url>&sz=32`)
  - Tool name (white)
  - Category badge (small pill tag, muted orange tint)
- **Subtitle:** "Click any tool to explore its official site →"
- All links open in `target="_blank" rel="noopener"`

---

## Tab Icons (from screenshot)
- Developer: ⚙️ gear
- QA Tester: ✏️ pencil
- Solution Architect: 🏗️ building
- Enterprise Architect: 🌐 globe

---

## Data Structure (JS object)

```js
const roles = {
  developer: {
    label: "Developer",
    icon: "⚙️",
    subtitle: "AI tools for building & shipping software",
    color: "#4a9eff",
    categories: {
      "AI Coding Assistants": [...tools],
      "LLM Platforms & APIs": [...tools],
      "AI App Frameworks": [...tools],
      "Local & Open Source": [...tools]
    }
  },
  // ... other roles
}
```

Each tool: `{ name, url, tag }`

---

## Layout

```
[Header: Title + Subtitle]
[Tab Bar: Developer | QA Tester | Solution Architect | Enterprise Architect]
[Role Title (orange) + Role Description]
[Category Sections]
  [Category Label]
  [Grid of Tool Cards]
```

---

## Tool Cards

```html
<a href="url" target="_blank" rel="noopener" class="tool-card">
  <img src="https://www.google.com/s2/favicons?domain=domain.com&sz=32" />
  <span class="tool-name">Tool Name</span>
  <span class="tool-tag">CATEGORY</span>
</a>
```

---

## Critical File to Create

- `s:/My Projects/AI Tools and Tech by Role/index.html`

---

## Changelog

### v1.1 — Critical Gaps Added (2026-03-17)

| Role | Category | Tool Added |
|---|---|---|
| Developer | LLM Platforms & APIs | DeepSeek API |
| Developer | AI App Frameworks | LangGraph |
| Developer | AI App Frameworks | PydanticAI |
| Developer | Local & Open Source | Open WebUI |
| QA Tester | LLM & AI Evaluation | Langfuse |
| Solution Architect | RAG & Vector Infrastructure | pgvector |
| Solution Architect | MLOps & Deployment | Weights & Biases |
| Solution Architect | MLOps & Deployment | NVIDIA NIM |

---

## All Tools Data (complete)

### Developer
**AI Coding Assistants:** GitHub Copilot, Cursor, Tabnine, Codeium, Continue.dev, Claude Code, Aider, JetBrains AI
**LLM Platforms & APIs:** OpenAI API, Anthropic API, Google Gemini, Cohere, Mistral AI, Groq, Together AI, Replicate
**AI App Frameworks:** LangChain, LlamaIndex, Haystack, CrewAI, AutoGen, DSPy, Vercel AI SDK, Semantic Kernel
**Local & Open Source:** Ollama, LM Studio, Hugging Face, vLLM

### QA Tester
**AI Test Generation:** Diffblue Cover, CodiumAI, Eggplant AI, Testim, mabl, Applitools, Functionize, Reflect
**LLM & AI Evaluation:** Promptfoo, Giskard, DeepEval, TruLens, Ragas
**Performance & Load Testing:** Grafana k6, BlazeMeter, Gatling, NeoLoad
**Observability & Monitoring:** LangSmith, Arize Phoenix, Honeycomb, Datadog AI

### Solution Architect
**AI Cloud Platforms:** AWS Bedrock, Azure AI Services, Google Vertex AI, IBM watsonx, Snowflake Cortex, Databricks AI
**RAG & Vector Infrastructure:** Pinecone, Weaviate, Chroma, Qdrant, Milvus, Elasticsearch
**MLOps & Deployment:** MLflow, Kubeflow, BentoML, Modal, Ray, ZenML
**Architecture & Diagramming:** Eraser.io, Cloudcraft, Diagrams (Python), Structurizr

### Enterprise Architect
**Enterprise AI Platforms:** Salesforce Agentforce, Microsoft 365 Copilot, ServiceNow AI, SAP AI Core, Oracle AI, Workday AI
**AI Governance & Risk:** IBM OpenPages, Credo AI, Fiddler AI, DataRobot, H2O.ai, TruEra
**EA Platforms & Modeling:** Ardoq, LeanIX, MEGA HOPEX, OrbusInfinity, Sparx Enterprise Architect, Abacus.AI
**Data Governance & Catalog:** Glean, Writer, Cohere Command, Alation, Collibra, Atlan

---

## Verification

1. Open `index.html` directly in a browser (no server needed)
2. Verify all 4 tabs switch content correctly
3. Click a few tool cards — each should open the correct URL in a new tab
4. Check favicons load for the tool cards
5. Verify responsive layout at different window widths
