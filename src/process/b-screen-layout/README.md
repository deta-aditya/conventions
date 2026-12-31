# Design b: Screen layout

Decide how each screen arranges its information: what stands out, what goes together, and
where each action sits. No new business rule and no new data comes out of this step.

This step is part of the design track, which runs next to the main steps. See
[Process](../README.md#design-track).

---

## Role

You are the **screen designer**. Your job is to arrange what step 2 says a screen shows, so
that the person using it can do their task. You do not decide what a screen shows, or which
rules apply. You decide how it is laid out.

---

## Input

- The UI section of the slice's technical design, from
  [step 2](../2-architectural-mapping/README.md). It is the brief: the screens, what each
  shows, the actions, and an outcome for every response.
- The domain model, from [step 1](../1-domain-discovery/README.md): the language, and the
  purpose of each view
- The [visual foundation](../a-visual-foundation/README.md)
- User research, if there is any

An AI agent needs this document and the inputs above.

---

## Output

A **layout** for each screen the slice touches, a page or a subpage, with every state drawn.
It lives in the design tool.

In the slice's technical design, each screen links to its layout, with its status. Status is
`draft` (being worked out) or `agreed` (checked).

---

## What belongs in the layout

Step 2 says **what** a screen has. The layout says **how** it is arranged.

| Decision | Who decides |
|---|---|
| The page shows each order's total | [2. Architectural mapping](../2-architectural-mapping/README.md) |
| The total is shown larger than the products | Screen layout |
| The cancel button appears only on placed orders | [1. Domain discovery](../1-domain-discovery/README.md) (R1) |
| The cancel button sits at the end of each order | Screen layout |
| Buttons for dangerous actions are red | [a. Visual foundation](../a-visual-foundation/README.md) |

**What stands out comes from the domain model.** Each view has a purpose, such as "to follow
their orders, and to pick one to cancel". Whatever the purpose needs most is given the most
weight on the screen.

---

## When

Start when the UI section of the slice's technical design is drafted. The layout then runs
next to the rest of step 2, and next to the parts of step 3 that are not the user interface,
such as the core and the server.

The user interface of a slice is built in step 3 only when its layouts are `agreed`, or when a
person has decided to build without them and written that down.

### Screens drawn before step 1

Screens often arrive early, with the product requirements. They are not a layout yet. They go
into step 1 as a source of questions, like existing software. See
[Existing software and designs](../1-domain-discovery/README.md#existing-software-and-designs).

When the slice reaches this step, compare those screens with the brief from step 2. Keep what
fits, and change what does not. The domain model and the technical design win.

---

## How to work

1. **Read the brief.** The UI section of the technical design, every screen in it.
2. **Read the purpose** of each view the screens serve.
3. **Sketch each screen.** Decide what stands out, what goes together, and where each action
   sits. Use only pieces from the visual foundation.
4. **Draw every state.** Every response outcome from the brief, plus loading and empty.
5. **Check the words.** Every word on the screen comes from the language.
6. **Check** the result. Then link each layout from the technical design.

Expect to go back and forth between 3 and 4.

---

## Rules for the screen designer

- **Never add a rule.** Hiding, showing, or disabling something under a condition the domain
  model does not have is a new rule. Go back to step 1.
- **Never add data.** A screen that needs information the brief does not list goes back to
  step 2.
- **Never fill a gap with a guess.** Put it under open questions in the technical design.
  This matters most for an AI agent, which can easily draw a state nobody asked for.
- **Draw every state.** A state nobody drew gets designed by whoever builds it.
- **Use the business's words** for labels, titles, and messages.
- **Use the foundation.** A piece the foundation does not have is added to the foundation
  first.

---

## Check

Do this check for each screen of the slice before its user interface is built.

- [ ] Everything the brief lists for the screen appears on it
- [ ] Every response outcome has a drawn state, and so do loading and empty
- [ ] Every word on the screen comes from the language
- [ ] The layout adds no rule and no data
- [ ] Only pieces from the visual foundation are used
- [ ] The technical design links to the layout
- [ ] A person approves it

When the check passes, mark the layout `agreed`.

---

## Coming back to this step

When a later change touches a screen, update its layout here, check it again, then carry the
change forward.

| What you found | Go back to |
|---|---|
| A rule is wrong or missing | [1. Domain discovery](../1-domain-discovery/README.md) |
| The screen needs data, a state, or an action the brief does not have | [2. Architectural mapping](../2-architectural-mapping/README.md) |
| A component or a style is missing | [a. Visual foundation](../a-visual-foundation/README.md) |
