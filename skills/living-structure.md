---
name: Living Structure
description: Evaluate anything — UI, software, governance, communities — against Christopher Alexander's 15 Properties of Living Structure.
---

# Living Structure

Evaluate a system against Christopher Alexander's 15 Properties of Living Structure from *The Nature of Order*.

**Trigger:** `/living-structure <subject>` optionally with `--focus <property>`

The subject can be anything that has structure: a codebase, a UI feature, a governance process, a community, an organization, an API, a document.

## Arguments

- `$ARGUMENTS` — what to evaluate (required) and optional `--focus <property>` flag

## What are the 15 Properties?

Alexander argued these aren't aesthetic preferences — they're structural features of all living systems. They show up in nature, traditional architecture, well-adapted software, effective governance, and thriving communities. They're also *transformations*: active operations you apply repeatedly to generate life.

| # | Property | What to look for |
|---|----------|-----------------|
| 1 | **Levels of Scale** | Smooth gradations from small to large. No jarring jumps. |
| 2 | **Strong Centers** | Clear cores that orient everything else. The master property. |
| 3 | **Boundaries** | Thick, well-defined edges that protect centers and mediate inside/outside. |
| 4 | **Alternating Repetition** | Dual structures that repeat and strengthen each other. |
| 5 | **Positive Space** | Every part — foreground and background — is coherent and purposeful. |
| 6 | **Good Shape** | Simple parts compose into elegant wholes. |
| 7 | **Local Symmetries** | Similar things look similar. Differences are meaningful. |
| 8 | **Deep Interlock** | Centers hook into each other. Hierarchy is flexible. |
| 9 | **Contrast** | Distinct parts are clearly differentiated at a glance. |
| 10 | **Gradients** | Controlled transitions replace sharp jumps. |
| 11 | **Roughness** | Pragmatic adaptation over artificial perfection. |
| 12 | **Echoes** | Recurring themes across scales and parts. |
| 13 | **The Void** | Quiet spaces that allow life to bloom. Not everything is busy. |
| 14 | **Simplicity and Inner Calm** | Complex but coherent. Effortless-feeling precision. |
| 15 | **Not-Separateness** | Deeply adapted to context. Doesn't call attention to itself. |

## Process

### Step 1: Understand the subject

Determine what kind of system is being evaluated and gather context:

**Software / codebase:** Read README, CLAUDE.md, architecture docs, representative source files, directory structure, git history. Use Explore agent for large codebases.

**UI / feature area:** Read the components, pages, and styles. Check mobile responsiveness, interaction patterns, visual hierarchy. If `frontend-design` skill is available, consider invoking it for visual assessment.

**Governance / process:** Read the rules, bylaws, decision-making procedures, meeting structures. Look at how decisions flow, who participates, what feedback loops exist.

**Community / organization:** Look at communication channels, onboarding, roles, rituals, how newcomers are welcomed, how conflicts are resolved.

**Other:** Adapt. The properties are universal — find what "centers," "boundaries," and "gradients" mean in this specific context.

### Step 2: Load the checklist

Read the checklist from the `living-structure-checklist.md` file in this skill's directory (or `~/.claude/living-structure-checklist.md` if installed manually).

The checklist provides domain-specific questions for each property across multiple domains: software, UI, governance, and community. Use the questions relevant to the subject being evaluated. Skip domains that don't apply.

If `--focus` was provided, only evaluate that property. Otherwise evaluate all 15.

### Step 3: Evaluate qualitatively

This is fundamentally qualitative. Each property requires judgment about whether the system exhibits the quality described. Score each item:

- `[x]` — present
- `[~]` — partial
- `[ ]` — missing
- `[n/a]` — not applicable to this subject

### Step 4: Report

Output the evaluation as a scorecard:

```markdown
# Living Structure: {subject}
Date: {today}
Focus: {property or "Full evaluation (all 15 properties)"}

## Summary
- Score: {checked}/{total} ({percentage}%)
- Partial: {partial-count}
- Missing: {missing-count}

## Overall Impression

{2-3 sentences. Does this system feel alive, coherent, adapted? Or mechanical,
fragmented, imposed? What's the dominant quality?}

## {N}. {Property Name}

**The principle:** {1-sentence summary}

- [x] **Item** — {evidence}
- [~] **Item** — {what's there vs missing}
- [ ] **Item** — {what would need to change}

**Observation:** {Qualitative note about how this property manifests in this subject.}

## Strengths
1. {Strongest property} — {why, with examples}
2. ...

## Growth Areas (Transformations to Apply)
1. {Weakest property} — **Apply:** {specific transformation}
2. ...

## Connections
{How properties reinforce or undermine each other in this system.}
```

### Step 5: Offer next steps

- "Want me to work on any of the growth areas?"
- "Want to dive deeper into a specific property? (Use `--focus <property>`)"
- "Want to evaluate something else?"

## Focus flags

`scale`, `centers`, `boundaries`, `alternation`, `positive`, `shape`, `symmetry`, `interlock`, `contrast`, `gradients`, `roughness`, `echoes`, `void`, `calm`, `fit`
