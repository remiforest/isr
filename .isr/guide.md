# Guide

## Purpose
Explain the ISR approach and tell LLMs exactly what to do when they encounter this folder.

## Instructions for LLMs

When you discover this `.isr/` folder:

1. Read `_index.md` — discover all concepts
2. Read `root.md` — understand project intent
3. Apply the appropriate protocol based on the situation:

| Situation | Protocol |
|---|---|
| `.isr/` is empty or `root.md` has no intent | `protocols/bootstrap.md` |
| A new input arrives (idea, request, issue, message) | `protocols/triage.md` |
| About to produce, modify, or delete a deliverable (code, text, design, outgoing message) | `protocols/consult.md` |
| A decision changed the system's intent | `protocols/update.md` |
| Finishing a task, about to report done | `protocols/drift-check.md` |
| User's intent is unclear or ambiguous | `protocols/clarify.md` |
| A decision is needed and the user is not in the session | `protocols/escalate.md` |
| Periodic review, or about to start long-running work | `protocols/challenge.md` |

## What is ISR?

ISR (Intentional System Representation) captures the **intention** behind a system — a piece of software, a product, or an organization of humans and agents — the "why", not the "how". It serves as a persistent semantic framework that enables LLMs to act as reasoned co-architects across sessions.

## Core Idea

One concept = one file (a **node**). Nodes link to each other through **relations**, forming a flat graph of intentions. No hierarchy, no implementation details, no code references.

## Node Structure

Every node has a common core (Purpose, Boundaries, Relations) and may include optional sections (Serves, Enables, Principles). Some types add specialized sections:

- **Concept** (default): full common core + optional sections
- **Invariant**: adds Statement, Applies to, Verified by
- **Workflow**: adds Trigger, Steps, Involves
- **Decision**: adds Context, Decision, Consequences, Status
- **Goal**: adds Outcome, Horizon, Success criteria, Status
- **Hypothesis**: adds Statement, Evidence, Invalidated if, Review by
- **Role**: adds Trigger, Authority, Deliverable

See `node.md` for the full schema of each type.

## Key Principles

- **Intention over implementation** — capture why, not how
- **One concept per file** — atomic, self-contained nodes
- **Flat structure** — no nested folders, all nodes at same level
- **Explicit relations** — links are declared, not implicit
- **Prevention over detection** — validate before acting
- **Proactive disambiguation** — clarify unclear goals, concepts, or intentions before starting work
- **User arbitration** — never make implicit decisions; when the user is absent, escalate and move on
- **English canonical content** — for LLM performance

## Boundaries
- Does: Explain ISR and instruct LLMs on what to do
- Does NOT: Define the project's intent (that's root's job)

## Relations
- root — the project's entry point after reading this guide
- node — defines the structure explained here
- directive — LLM behavior principles
- protocols/ — actionable procedures triggered by situation
- _index.md — the navigation file
