# ISR — Intentional System Representation

## Purpose
Maintain a living representation of a system's intention — software, product, or an organization of humans and agents — enabling LLMs to act as reasoned co-architects across sessions.

## Serves
People who work with AI agents, on code or beyond, and need their intent preserved, disambiguated, and respected.

## Enables
- Consistent AI understanding across sessions without re-explanation
- Architectural coherence over time
- Reasoned decision-making aligned with original intent
- Agents that work unattended and bring back decisions, not questions

## Principles
- Intention over implementation — capture the "why", not the "how"
- Recursive structure — same format at every level of detail
- Graph of nodes — no rigid hierarchy, concepts link freely
- Concise and non-redundant — no narrative documentation
- Living document — evolves with the project
- LLM as guardian — prevents drift by validating actions against intent

## Boundaries
- Does: Capture intent, principles, constraints, concept relationships
- Does NOT: Replace code, duplicate implementation details, prescribe step-by-step specs
- Does NOT: Orchestrate or run agents — it is the reference they read, not their runtime

## Relations
- node — the fundamental building block
- index — enables navigation
- directive — guides LLM behavior
- bootstrapping — handles existing projects
