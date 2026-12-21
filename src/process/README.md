# Process

The documents in [code](../code/architecture.md) say how code should look. These documents
say how to decide what to build before writing it.

Anyone can follow them: a person, an AI agent with any tool, or both together.

---

## Steps

| Step | Question | Output |
|---|---|---|
| [1. Domain discovery](./1-domain-discovery/README.md) | What does the business do, and by which rules? | Domain model |
| [2. Architectural mapping](./2-architectural-mapping/README.md) | Where does each part of the domain model go in the architecture? | Technical design |
| 3. Software development (not written yet) | How do we build the technical design? | Working software |

Each step takes the output of the step before it. The outputs live in the project's own
repository, next to the code they describe.

---

## Work in slices

Do not finish one step for the whole system before starting the next. Pick one slice, such
as one workflow or one view, and take it through all three steps. Then pick the next one. Mistakes show
up early this way.

---

## Check every step

Each step ends with a check. Do the check before the next step builds on the result. A
person approves it, even when a person did not do the work.

---

## Going back

The steps are not a straight line. When you find a problem, go back to the step that owns
it, fix it there, then carry the fix forward.

| What you found | Go back to |
|---|---|
| A rule is wrong or missing | 1. Domain discovery |
| The rule is right, but it is in the wrong place | 2. Architectural mapping |
| The design is right, but the code does not follow it | 3. Software development |

This applies after release too. A new feature or a bug goes through the same steps,
starting where the problem is.

---

## Existing software

A refactor goes through the same steps. Run each step as far as the change needs it.
