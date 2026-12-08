# Node

## Purpose
The atomic unit of intention representation — one concept, one file.

## Serves
Both humans and LLMs who need to understand a specific concept.

## Enables
- Granular navigation through the project's intent
- Isolated updates without affecting unrelated concepts
- Loading only relevant context for a given task

## Principles
- Self-contained — a node has all info needed to understand the concept
- Uniform structure — every node follows the same template
- Explicit relations — links to other nodes are declared, not implicit
- Flat storage — all nodes at same directory level (no nested folders)

## Structure

### Common core (all nodes)
```markdown
# [Name]

## Purpose
Why this exists — one sentence.

## Boundaries
- Does: [responsibilities]
- Does NOT: [anti-responsibilities]

## Relations
- other_concept — nature of the link
```

### Common optional (most nodes)
```markdown
## Serves
Who or what benefits from this.

## Enables
What becomes possible because of this.

## Principles
Rules specific to this concept.
```

### Type-specific sections

**Invariant** — a rule that must always hold:
```markdown
## Statement
The rule in plain language.

## Applies to
Which concepts this rule constrains.

## Verified by
How this is checked — a check script or test reference. Use "semantic" only when no executable check is possible.
```

**Workflow** — a sequence of actions:
```markdown
## Trigger
What initiates this workflow.

## Steps
Ordered sequence of actions.

## Involves
Which concepts participate.
```

**Decision** — an architectural choice:
```markdown
## Context
What prompted this decision.

## Decision
What was decided.

## Consequences
What follows from this choice.

## Status
Active | Superseded by [ref]
```

**Goal** — an outcome being pursued:
```markdown
## Outcome
What will be true when this is achieved.

## Horizon
When this is expected, or when it will be reviewed.

## Success criteria
Observable conditions that tell the goal is met.

## Status
Active | Achieved | Dropped
```

**Hypothesis** — an unverified bet that a goal or decision rests on:
```markdown
## Statement
What is assumed to be true.

## Evidence
What supports or weakens it so far.

## Invalidated if
The observation that would prove it wrong.

## Review by
Date or event at which it must be re-examined.
```

**Role** — an actor, human or agent, with a bounded mandate:
```markdown
## Trigger
What makes this role act.

## Authority
What it decides, what it only prepares, what it only flags.

## Deliverable
What it hands over, and to whom.
```

## Boundaries
- Does: Represent one concept's intention completely
- Does NOT: Contain implementation details, code references, or specs

## Relations
- index — registers this node for discovery
- relation — links this node to others
