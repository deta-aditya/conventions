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

## Design track

The design track decides how the product looks. Its steps are lettered, since they run next
to the numbered steps instead of after them.

| Step | Question | Output |
|---|---|---|
| [a. Visual foundation](./a-visual-foundation/README.md) | How does the product look everywhere? | Tokens and components |
| [b. Screen layout](./b-screen-layout/README.md) | How is each screen arranged? | A layout for each screen |

```
1. Domain discovery ──► 2. Architectural mapping ──► 3. Software development
   ▲                         │ UI section: the brief          ▲
   │ screens drawn early     ▼                                │ the user interface waits
   │ are questions      b. Screen layout ─────────────────────┤ for agreed layouts
   │                                                          │
a. Visual foundation (once, at any time) ─────────────────────┘
```

- **a. Visual foundation** does not depend on the domain. Do it once, at any time before the
  user interface of the first slice is built.
- **b. Screen layout** starts when step 2 has drafted the UI section of a slice. It runs next
  to the rest of step 2, and next to the parts of step 3 that are not the user interface.
- **Screens drawn before step 1**, such as those that come with the product requirements, go
  into step 1 as questions, and come back in b to be checked against step 2.

The domain model is the source. Screens follow it, never the other way around.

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
| A screen needs a component or a style that does not exist | a. Visual foundation |
| The screen has everything it needs, but it is arranged badly | b. Screen layout |

This applies after release too. A new feature or a bug goes through the same steps,
starting where the problem is.

---

## Existing software

A refactor goes through the same steps. Run each step as far as the change needs it.
