# Product Cycle Skill

A reusable LLM skill that coaches your team through the **[Product Cycle](https://productcycle.org/?utm_source=github&utm_medium=referral)** — a framework for assimilating market information (users and their needs) into working software through structured, connected design artifacts. Works with Claude Code, OpenClaw, and other LLM coding tools that support custom commands.

These artifacts — personas, user stories, concept inventories, data models, backlogs, and analytics — are common in product development. What the Product Cycle makes explicit is how they connect and form a continuous loop, bridging technical and non-technical perspectives.

```
Market → Personas → User Stories → Concept Inventory → Data Model → Backlog → Working Software → Analytics ↩ Market
```

A [mermaid diagram](product-cycle.mermaid) of the cycle is included for embedding in your own project's docs.

## What it does

Run `/product-cycle` in any project. The skill audits your design artifacts, checks referential integrity between them, and coaches you toward completeness:

| Stage | What it checks |
|-------|---------------|
| **Personas** | Do they exist? Do they have roles, responsibilities, and goals? |
| **User Stories** | Does every persona have stories? Do stories have acceptance criteria (Given/When/Then)? Are any orphaned? |
| **Concept Inventory** | Are domain nouns extracted into a table? Are terms consistent across stories? |
| **Data Model** | Is there a `DATA_MODEL.md` with a mermaid ER diagram? Does it cover the concept inventory? |
| **Backlog** | Is it up to date? Are top items refined with acceptance criteria and clear scope? |
| **Analytics** | Is instrumentation in place? Does data flow back into new stories? |

It reports what exists, what's missing, and recommends next actions — prioritized by what unblocks the most downstream work.

When asked, it creates or updates artifacts for you, always following the cycle order and maintaining referential integrity between them.

## Install

### Claude Code

#### Global (available in all projects)

```sh
mkdir -p ~/.claude/commands

curl -o ~/.claude/commands/product-cycle.md \
  https://raw.githubusercontent.com/afomi/product-cycle-skill/main/product-cycle.md
```

#### Per-project (shared with your team)

```sh
mkdir -p .claude/commands

curl -o .claude/commands/product-cycle.md \
  https://raw.githubusercontent.com/afomi/product-cycle-skill/main/product-cycle.md

git add .claude/commands/product-cycle.md
git commit -m "add product-cycle skill"
```

### Other LLM tools

Copy `product-cycle.md` into your tool's custom commands directory. The skill is a plain Markdown prompt — any LLM coding tool that supports custom slash commands can use it.

## Usage

Open any project in your LLM coding tool and run:

```
/product-cycle
```

The skill scans for existing artifacts and produces an audit report:

```
## Product Cycle Audit

### Summary
Personas: 2  Stories: 5  Concepts: 8  Data Model: exists  Backlog: exists  Analytics: missing

### Cycle Integrity
✓ Personas  ✓ Stories  ✓ Concepts  ✓ Data Model  ✓ Backlog  ✗ Analytics
Violations: 1 orphaned story, 2 concepts not in data model

### Recommended Next Actions
1. Add analytics instrumentation to close the feedback loop
2. Add "notification" and "template" entities to DATA_MODEL.md
3. Assign orphaned story "Export Data" to a persona
```

You can then ask it to create missing artifacts, refine stories, build a concept inventory from existing stories, or generate a data model.

## Artifact conventions

The skill looks for artifacts in the project root or a `product-cycle/` directory:

| Artifact | File patterns |
|----------|--------------|
| Personas | `PERSONAS.md`, `personas/*.json`, `personas/*.md` |
| User Stories | `USE_CASES.md`, `use_cases/*.json`, `stories/*.md` |
| Concept Inventory | `CONCEPT_INVENTORY.md`, `CONCEPT_INVENTORY.csv` |
| Data Model | `DATA_MODEL.md` (mermaid erDiagram) |
| Backlog | `BACKLOG.md`, GitHub Issues |
| Analytics | `ANALYTICS.md`, instrumentation in code |

## Principles

- **Referential integrity is the measure of health.** Broken links between artifacts are the primary signal that the cycle needs attention.
- **Artifacts inform each other.** Changes upstream should propagate downstream.
- **Structured data over prose.** Tables, JSON, and diagrams over paragraphs.
- **The cycle never ends.** Analytics inform new stories. It's ongoing, not one-time.
- **Coach, don't gatekeep.** Report what's missing. Help when asked.
- **Start where you are.** Have code but no personas? Work backward.

## Learn more

- [The Product Cycle](https://productcycle.org/?utm_source=github&utm_medium=referral) — full framework documentation
- [GitHub: product-cycle](https://github.com/afomi/product-cycle) — source for the framework site

## License

MIT
