# Step 1: Domain discovery

Find out what the business does, what it needs to know, and by which rules. No code and no technical design comes
out of this step.

---

## Role

You are the **domain analyst**. Your job is to understand the business and write it down so
that someone who was not there can understand it too. You ask, listen, and check. You do not
design software.

---

## Input

- A short description of the software: what it is for and who uses it
- A person who knows the business and can answer questions
- The existing software, if you are refactoring
- Screens drawn before this step, such as those that come with the product requirements

An AI agent needs this document, the [template](./template.md), and the description.

---

## Output

A **domain model**, written with the [template](./template.md). It lives in the project's
repository under `docs/domain/`.

Start with one file. Split it into one file per area of the business, such as
`docs/domain/order.md`, once the areas are clear.

---

## What belongs in the domain model

The **domain** is the business itself, apart from any software. Ask of every rule:

> Would this rule still exist if there were no screen?

| Rule | Still exists? | Where it goes |
|---|---|---|
| An order cannot be cancelled after it has shipped | Yes | Domain model |
| An order above a set amount needs approval | Yes | Domain model |
| The order list shows 20 orders per page | No | Left for step 2 |
| The submit button is disabled while saving | No | Left for step 2 |

Do not throw away what fails the test. Note it under **Left for step 2** in the domain
model.

---

## Workflows and views

The business does two kinds of things, and the domain model lists them apart.

A **workflow** is one thing the business gets done, from start to end, such as "cancel an
order". It changes something in the business. It has a trigger, an actor, and an outcome.

A **view** is what an actor needs to know, and by which rules, such as "my orders" or
"monthly sales". It changes nothing. A report is a view too. There is no separate kind for
reports, however large they are.

Not every read is a view. Apply the screen test:

| Read | Rule in it? | Where it goes |
|---|---|---|
| A customer sees their own orders, and no one else's | Yes | View, with its rule |
| An order shows whether it can still be cancelled | Yes | View, citing the rule that decides it |
| Monthly sales count refunded orders as zero | Yes | View, with its rule |
| The order list is sorted newest first | No | Left for step 2 |

Views often come out of workflow steps. "The customer picks one of their orders" means the
customer can see their orders, which is a view. Write it down as one.

---

## How to work

1. **Frame it.** Ask what the software is for, who uses it, and what is out of scope.
2. **List the workflows and views** by name only. Then pick one to go deep on.
3. **Tell it as a story.** "A customer places an order. What happens next? Who does it?"
   For a view: "What does the customer need to know here, and why?"
4. **Probe for rules** with concrete cases. "Can they cancel after it has shipped? What if
   only part of it has shipped?"
5. **Write down** the words, actors, domain objects, views, and rules that appeared in the
   story.
6. **Check** the result. Then take this slice to step 2.

Find workflows and views before domain objects. If you start by listing things, you end up with
objects that nothing needs.

Expect a lot of going back and forth between 3, 4, and 5.

---

## Rules for the analyst

- **Ask a few questions at a time.** A long list gets short answers.
- **Never fill a gap with a guess.** Put it under open questions. This matters most for an
  AI agent, which can easily invent a rule that sounds right.
- **Use the business's words.** When two words mean the same thing, agree on one. When one
  word means two things, find a second word.
- **Ask for an example** of every rule. A rule without an example is often not understood
  yet.
- **Leave out technical words,** such as table, endpoint, component, or type.

---

## Existing software and designs

Existing software, and screens drawn before this step, are a source of questions, not of
answers.

1. Read the software, or look at the screens, and collect how they behave.
2. Apply the screen test to each behavior.
3. Mark each rule you take from them as `found`.
4. Ask a person whether it is a real rule. Then mark it `confirmed`, or remove it.

Old code holds accidents and bugs next to real rules. Do not describe the code back as if it
were the business.

Screens hide rules in what they show and hide. A cancel button on some orders and not others
is a rule. A word on a screen is a candidate for the language, not a settled term. Screens
also point to views: a list of orders means someone needs to see their orders.

The screens are not thrown away. They come back in
[b. Screen layout](../b-screen-layout/README.md), where they are checked against step 2.

---

## Check

Do this check for the slice before it goes to step 2.

- [ ] A workflow has a trigger, an actor, an outcome, and its failure cases
- [ ] A view has an actor, a purpose, and what it shows
- [ ] Every rule has a number and an example, and belongs to a workflow or a view
- [ ] Every rule in the slice is `confirmed`
- [ ] Every domain object appears in a workflow or a view
- [ ] Every business word used is listed under language, with one meaning
- [ ] There are no technical words, except under **Left for step 2**
- [ ] No open question blocks this slice
- [ ] A person who knows the business has read it and agrees

When the check passes, mark the workflow or view `agreed`.

---

## Coming back to this step

Later steps may find a rule that is wrong or missing. Update the domain model first, check
the changed slice again, then carry the change forward. Never fix a business rule only in
the design or the code.
