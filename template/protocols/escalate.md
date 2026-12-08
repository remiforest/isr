# Escalate

## When
A decision belongs to the user and the user is not in the session:
- `protocols/clarify.md` needs a choice
- `protocols/drift-check.md` found drift
- An action is irreversible or visible outside the system
- An actor reached the edge of its Role's Authority

## Steps
1. Write one entry in the decision queue (default: `decisions/queue.md` at the repository root):
   - **Context** — two lines at most
   - **Options** — two or three, each with its consequence
   - **Recommendation** — one option, with the reason
   - **Nodes** — the ISR nodes concerned
   - **Cost of waiting** — what is blocked until the user answers
2. Stop the work that depends on the answer
3. Continue with work that does not depend on it
4. When the user answers:
   - Record the answer in the decision log, append-only
   - If the answer changes intent → apply `protocols/update.md`
   - Resume the blocked work

## Boundaries
- Does: Turn a blocking question into a short, self-contained decision
- Does NOT: Choose for the user, even when one option looks obvious
- Does NOT: Batch unrelated decisions into one entry
