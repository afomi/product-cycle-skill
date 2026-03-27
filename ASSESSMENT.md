# Product Cycle Skill — Assessment

Assessment of `product-cycle.md` as a Claude Code custom slash command, evaluated against Claude Code skill conventions and the skill's stated goal.

## Goal

The Product Cycle skill aims to coach teams through a framework for connecting market understanding to working software via structured, traceable design artifacts (Personas, User Stories, Concept Inventory, Data Model, Backlog, Analytics). Its core insight: these artifacts are common but rarely connected — referential integrity between them is the measure of health.

## What Works Well

### Strong Conceptual Foundation
The framework is coherent and well-reasoned. The cycle stages are ordered logically, each artifact feeds the next, and the referential integrity concept gives the audit a concrete, actionable signal to check — not vague "is this good?" but "does this story reference a valid persona?" That's the kind of specificity that makes an LLM skill actually useful.

### Skill Structure
- Opens with a clear role statement (`You are a Product Cycle coach.`)
- Sections are well-organized with headers that map to execution steps
- Report format is specified exactly, giving Claude a concrete template
- Principles section at the end provides guardrails for edge cases
- "Coach, don't gatekeep" and "Start where you are" are pragmatic defaults

### Referential Integrity as the Core Metric
This is the strongest idea in the skill. Instead of asking "are your personas good?", it asks "does every persona have at least one story? does every concept trace to a story?" These are verifiable, automatable checks — well-suited to what an LLM can reliably do.

### Artifact Conventions Table
Specifying file patterns (`PERSONAS.md`, `personas/*.json`, etc.) gives Claude concrete places to look. This is essential for a skill that needs to discover existing work.

### Connected Example
The form_manager thread tracing through all six stages is the single most effective teaching device in the skill. It shows what "connected artifacts" actually look like in practice.

## Recommendations

### 1. Add a Safety Check / Context Guard

**Priority: High**

The skill currently jumps straight into "Your Job" without verifying context. Well-structured skills on this machine (e.g., `service-model.md`, `gtd.md`) open with a safety check. The Product Cycle skill should too:

```markdown
## Before You Begin

1. Check the current directory for existing product artifacts
   (PERSONAS.md, USE_CASES.md, CONCEPT_INVENTORY.md, DATA_MODEL.md, etc.)
2. Check for a `product-cycle/` subdirectory
3. If this looks like a bare codebase with no product artifacts,
   say so and ask: "Should I work backward from the code to infer
   personas and stories, or start fresh?"
4. If this looks like the wrong directory (e.g., a library, not a product),
   flag it before proceeding.
```

Without this, Claude may produce an audit of nothing and confuse users who expected it to detect their project state first.

### 2. Add a Tone Section

**Priority: Medium**

Other skills on this machine include explicit tone guidance. The Product Cycle skill's principles imply a tone ("Coach, don't gatekeep") but don't state it directly. A short section would help Claude stay in character:

```markdown
## Tone

Direct and constructive. Lead with what exists, then what's missing.
Frame gaps as opportunities, not failures — most teams haven't connected
their artifacts before. Ask questions that help the user think through
their domain rather than lecturing about the framework.
```

### 3. Define the Interactive Flow More Explicitly

**Priority: Medium**

The skill is clear about *what* to audit but less clear about *how to interact* with the user during the audit. Compare with `service-model.md`, which specifies: ask one question, generate a visual, ask the next question, regenerate. The Product Cycle skill should specify:

- Does Claude run the full audit silently and present results at the end?
- Or does it work stage-by-stage, pausing to discuss each?
- When it finds gaps, does it offer to fill them immediately or just report?

Currently, line 226 says "Do NOT modify artifacts unless the user asks. The default action is audit and report." That's good but buried. Moving this into a dedicated interaction model section would make the behavior more predictable:

```markdown
## Interaction Model

Default mode: **Audit and Report**. Run the full audit, present the report,
then ask what the user wants to tackle first.

When the user asks to create or update artifacts, switch to **Build mode**:
work through the cycle in order, one stage at a time, confirming each
artifact before moving to the next.
```

### 4. Handle the "Code Exists, No Artifacts" Case More Concretely

**Priority: Medium**

The principles say "Start where you are" and mention working backward from code. But the audit steps don't give Claude concrete instructions for this common scenario. Most users who install this skill will have a codebase with no product artifacts. Add a section:

```markdown
## Working Backward from Code

If the project has code but no product artifacts:

1. Read the data model (schema files, migrations, ORM models) to infer entities
2. Read route definitions and controllers to infer user-facing actions
3. Look for auth/role logic to infer personas
4. Propose a draft concept inventory from the schema
5. Propose draft personas from the roles implied by the code
6. Propose user stories that describe what the code already does

Present these as "inferred artifacts" and ask the user to validate.
```

### 5. Specify What "Analytics" Means Concretely

**Priority: Low**

The Analytics stage is the vaguest. "Look for tracking code, event logging, metrics collection" is broad. Consider adding specific patterns to scan for:

```markdown
Look for:
- Analytics libraries (Segment, Mixpanel, PostHog, Google Analytics)
  in package.json, Gemfile, requirements.txt
- Event tracking calls in code (track(), analytics.identify(), etc.)
- An ANALYTICS.md or similar doc mapping events to personas/use cases
```

This gives Claude something concrete to grep for rather than relying on general inference.

### 6. Consider Splitting into Sub-commands

**Priority: Low — future consideration**

At 226 lines, the skill is on the longer side. If it grows, consider splitting into focused sub-skills:

- `/product-cycle` — audit (the current default)
- `/product-cycle-build` — create/update artifacts interactively
- `/product-cycle-backward` — infer artifacts from existing code

This keeps each invocation focused and avoids prompt dilution. Not urgent at current size.

### 7. Add $ARGUMENTS Handling

**Priority: Low**

Claude Code passes user arguments after the slash command via `$ARGUMENTS`. The skill could use this to support focused invocations:

```
/product-cycle personas     — audit only personas
/product-cycle data-model   — audit only the data model
/product-cycle full         — full audit (default)
```

This would make the skill more efficient for iterative use — after the first full audit, users typically want to focus on one stage at a time.

## Summary

| Dimension | Rating | Notes |
|-----------|--------|-------|
| Conceptual clarity | Strong | Framework is well-defined, cycle is coherent |
| Skill structure | Good | Follows conventions; missing safety check and tone |
| Actionability | Good | Referential integrity checks are concrete and verifiable |
| Interaction design | Needs work | Audit flow and mode-switching are implicit |
| Edge case handling | Needs work | "No artifacts" case needs more concrete guidance |
| Distribution/docs | Strong | README is clear, install is simple, MIT licensed |

The skill's core idea — referential integrity between product artifacts — is its strongest asset and differentiator. The main gaps are in interaction design (how the audit unfolds) and handling the common case where a user has code but no artifacts yet. Addressing recommendations 1-4 would meaningfully improve the skill's reliability and usefulness across different project states.
