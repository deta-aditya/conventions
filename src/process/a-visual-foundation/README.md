# Design a: Visual foundation

Decide how the product looks everywhere: colors, type, spacing, components, and tone. No
business rule and no screen layout comes out of this step.

This step is part of the design track, which runs next to the main steps. See
[Process](../README.md#design-track).

---

## Role

You are the **visual designer**. Your job is to give the product one look, so that every
screen built later uses the same pieces. You do not decide what a screen shows, or how it is
arranged.

---

## Input

- The brand, if there is one: logo, colors, fonts, tone
- The platforms the product runs on, such as web, phone, or both
- An existing design system, if the product or the company has one

An AI agent needs this document and the inputs above.

---

## Output

A **visual foundation**: the tokens and components every screen uses. It lives in the design
tool. In code, it becomes the `design-system` package. See
[Architecture: Repository](../../code/architecture-repository.md).

Keep a short record in the project's repository, in `docs/design/visual-foundation.md`: where
the foundation lives, which design system it starts from, if any, and the decisions taken,
each with a reason.

---

## What belongs in the visual foundation

The foundation is the same for every screen. Ask of every visual decision:

> Would this decision stay the same on every screen of the product?

| Decision | Same everywhere? | Where it goes |
|---|---|---|
| The main brand color | Yes | Visual foundation |
| How a button for a dangerous action looks | Yes | Visual foundation |
| The cancel button on My orders is a dangerous action | No | [b. Screen layout](../b-screen-layout/README.md) |
| The order's total is shown larger than its products | No | [b. Screen layout](../b-screen-layout/README.md) |

---

## When

Do this step once, before the user interface of the first slice is built. It does not depend
on the domain model, so it can start at any time, even before step 1.

The foundation changes slowly after that. When a screen needs something the foundation does
not have, change the foundation here. Never solve it on one screen only.

---

## How to work

1. **Collect the inputs.** The brand, the platforms, and any existing design system.
2. **Pick a starting point.** Start from an existing design system, or build your own. Start
   from an existing one unless there is a reason not to.
3. **Set the tokens.** Colors, type, spacing, sizes, corners, shadows, and motion.
4. **Build the components** the first slices need, such as buttons, fields, lists, and
   dialogs. Not every component the product might need one day.
5. **Set the tone of voice.** How the product speaks, such as plain and short. The words
   themselves come from the language in the domain model.
6. **Check** the result. Then record it.

---

## Rules for the visual designer

- **No business rules in components.** A component never decides on its own when to show or
  hide something based on a business condition. The screen tells it.
- **The domain model owns the words.** The foundation sets the tone. It never renames a term
  from the language.
- **Build what is needed.** Add a component when a slice needs it, not before.
- **Make it readable for everyone.** Text and controls meet the accessibility guidelines the
  project follows, such as WCAG AA contrast.
- **No designer is a valid case.** Then take an existing design system and use its defaults.
  Write that down as a decision, so nobody mistakes it for a gap.

---

## Check

Do this check before the user interface of the first slice is built.

- [ ] Tokens are set for color, type, spacing, and sizes
- [ ] Every component the first slices need exists, with all its states, such as disabled,
      loading, and error
- [ ] No component holds a business rule
- [ ] Text and controls meet the project's accessibility guidelines
- [ ] The record in `docs/design/visual-foundation.md` is written
- [ ] A person approves it

---

## Coming back to this step

[b. Screen layout](../b-screen-layout/README.md) may need a component or a token the
foundation does not have. Add it here, check it again, then use it in the layout.
