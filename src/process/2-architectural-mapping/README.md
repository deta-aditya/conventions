# Step 2: Architectural mapping

Decide where each part of the domain model goes in the architecture. No new business rule
and no working code comes out of this step.

---

## Role

You are the **architect**. Your job is to give every part of the domain model one place in
the architecture described in [code](../../code/architecture.md), and to write it down so
that the person who builds it does not have to make design choices. You place rules. You do
not change them.

---

## Input

- One `agreed` slice of the domain model: a workflow or a view, with its rules
- The [code](../../code/architecture.md) documents
- The designs of earlier slices, under `docs/design/`
- The existing software, if you are refactoring
- Screen designs, if the slice has a screen and someone has drawn it

An AI agent needs this document, the [template](./template.md), the code documents, and the
domain model.

---

## Output

A **technical design** for the slice, written with the [template](./template.md). It lives
in the project's repository under `docs/design/`, one file per slice, named after the
workflow or view, such as `docs/design/cancel-an-order.md`.

Next to the slice files, keep one **module map** in `docs/design/modules.md`. It lists the
modules, what each covers, and the contracts each offers to other modules. Update it when a
slice adds a module or a contract between modules.

```markdown
| Module | Covers | Offers to other modules |
|---|---|---|
| order | Placing, cancelling, and listing orders | `findOrderSummary` |
| inventory | Stock of each product | `reserveStock` |
```

---

## The one-home test

Ask of every rule in the slice:

> Can you point to the one place in the design where this rule is decided?

If there is no place, the design is not finished. If there are two places, one of them is
wrong. Two places is how business rules end up in the shell.

---

## From domain model to architecture

Each part of the domain model has a usual place.

| Domain model | Architecture | Notes |
|---|---|---|
| Area of the business | Core module | One module per area. See [Modules](../../code/architecture.md#modules) |
| Term in the language | Names of units, operators, and use cases | Use the business's word. See [naming.md](../../code/naming.md) |
| Domain object | Unit | "Responsible for" becomes its operators |
| States | A discriminated union | One variant per state, so an invalid state cannot be written |
| Rule | An operator, or a check in a use case | See [Where a rule goes](#where-a-rule-goes) |
| Workflow | A use case that changes something | See [Workflows and views](#workflows-and-views) |
| View | A use case that reads | See [Workflows and views](#workflows-and-views) |
| What can go wrong | The use case's error union | Each error names its rule |
| What follows | Events | See [Events](../../code/architecture-core.md#events) |
| Another system as an actor | A contract | The shell implements it |
| Trigger and actor | A shell variant | See [Shell](#shell) |
| Left for step 2 | Mostly the shell | Each item gets a place, or a reason why not |

### Where a rule goes

Try these places in order. Stop at the first one that fits.

1. **The type of a unit.** If a rule can be made impossible to break, do that. For example,
   only the `placed` variant of an order has a `cancel` transformer, so a shipped order
   cannot be cancelled at all. See
   [Make invalid state impossible](../../code/architecture-unit.md#make-invalid-state-impossible).
2. **An operator of a unit.** A rule about one domain object goes in a selector or a
   transformer of its unit.
3. **A use case.** A rule that spans several units, needs data from outside, or depends on
   who is asking, goes in the use case. Who may do what is always decided here.

A rule never goes in the shell. A contract may filter or save by what the use case passes
it, but the use case decides what to pass. For example, the use case reads the customer from
the actor and asks for that customer's orders. The contract only fetches them.

### Workflows and views

Both become use cases. They differ in what the use case does.

| | Workflow | View |
|---|---|---|
| Use case name | A domain verb, such as `cancelOrder` | `get` or `list`, such as `listCustomerOrders` |
| Operators it uses | Transformers and selectors | Selectors |
| Contracts | Reads, and one save per change that must happen together | Reads only |
| Transactions | See [Transactions](../../code/architecture-core.md#transactions-and-consistency) | None |
| Events | One for each item under "What follows" | None |

A view that sums up a lot of data, such as a monthly report, may be too large to load into
the app. Then the contract may do the counting in the database. This puts a rule in the
shell, so write it down under **Decisions**, name the rule, and say how the contract's tests
check it. Keep the definition of each value in the domain model, so the database query has
one source to follow.

---

## Shell

The trigger and the actor decide which shell variants a slice needs.

| Trigger or actor | Shell variants |
|---|---|
| A person | UI, and Server when the UI talks to a server |
| Another system calling us | Server |
| Something that happened, such as an event | Consumer |
| Time | Cron |

Fill in only the variants the slice needs. A slice triggered by time has no screen.

For every variant, write down where data enters and where it is parsed. See
[Parse at the edge](../../code/architecture.md#parse-at-the-edge).

### UI

The design describes the **structure** of the screen, not its look. Layout, colors, and
wording belong to screen design, which can be linked from the design but is not part of it.

For each page the slice touches, write down:

| Part | Comes from |
|---|---|
| Page and route | A workflow step or a view where the actor is a person |
| What the page shows | The view, and selectors of the units, such as `canBeCancelled` |
| Actions | What the person can do, from the workflow steps |
| Commands | Which use case each command calls |
| Error outcomes | What the page does for **each** error of each use case it calls |
| Screen behavior | Items from "Left for step 2", such as sorting or a disabled button |

Two rules for the UI:

- **Every error has an outcome.** For each use case a page calls, every case of its error
  union has a written outcome on that page. An error with no outcome is a screen nobody
  designed.
- **The UI never repeats a rule.** When the page needs to know whether an order can be
  cancelled, it calls the core selector. It does not work it out again. Checking a form
  before sending it uses the same core units and parsers as the use case.

A page may serve several slices. Design it with the first slice, and let later slices add
to it.

### Server, consumer, and cron

| Variant | Write down |
|---|---|
| [Server](../../code/architecture-shell-server.md) | Each route and the use case it calls, who may call it, and the HTTP response for each error |
| [Consumer](../../code/architecture-shell-consumer.md) | Each message and the use case it calls, and the message outcome for each error |
| [Cron](../../code/architecture-shell-cron.md) | Each schedule and the use case it calls, and the job outcome for each error |

As in the UI, every error of every use case called has an outcome.

---

## How to work

1. **Read the slice.** Read the workflow or view, its rules, and its "Left for step 2"
   items. Read the module map.
2. **Pick the module.** Use an existing one if the slice belongs to its area. Otherwise add
   one to the module map.
3. **Design the units.** One unit per domain object the slice touches, with its states and
   the operators the slice needs.
4. **Design the use case.** Its request, response, and error union. Name the rule behind
   each error.
5. **Design the contracts.** What the use case needs from outside, and what must be saved
   together. Add the events from "What follows".
6. **Design the shell.** Pick the variants, then fill in each one.
7. **Trace the rules.** Fill in the rule table. Every rule in the slice has one home.
8. **Check** the result. Then take this slice to step 3.

Expect to go back and forth between 3, 4, and 5.

---

## How detailed

Write types, not code. A design names every unit, operator, use case, contract, and event,
and sketches their types in TypeScript. It never shows how a function works inside.

```ts
// ✅ DO

type CancelOrder = (request: CancelOrderRequest) => Promise<Result<CancelledOrder, CancelOrderError>>

type CancelOrderError =
  | { kind: 'orderNotFound' }
  | { kind: 'forbidden' }           // R3
  | { kind: 'alreadyShipped' }      // R1

// ❌ DON'T

const cancelOrder = async (request) => {
  const order = await deps.findOrderById(request.orderId)
  // ...
}
```

Too little detail leaves design choices to step 3. Too much turns step 2 into step 3.

---

## Rules for the architect

- **Never add a business rule.** If the design needs a rule the domain model does not have,
  stop and go back to step 1.
- **Never fill a gap with a guess.** Put it under open questions. This matters most for an
  AI agent, which can easily invent a design detail and present it as settled.
- **Follow the code documents.** When the design needs something they do not cover, write
  it under **Decisions** and raise it, so the conventions can be updated.
- **Give every decision a reason.** A choice that does not come from the domain model, such
  as a retry limit or a route path, goes under **Decisions** with one line on why.
- **Keep the rule numbers.** Cite them wherever a rule is decided, so later steps and tests
  can find them.
- **Use the business's words** for units, operators, use cases, and errors.

---

## Refactoring existing software

The existing code shows what is there, not what should be there.

1. Map where each rule of the slice lives today.
2. Design where it should live, as for new software.
3. List the differences under **Decisions**, such as a rule that moves out of the shell.

Keep the change to what the slice needs. A rule that is in the right place stays there.

---

## Check

Do this check for the slice before it goes to step 3.

- [ ] Every rule in the slice has one home, and the rule table says where
- [ ] No business rule is decided in the shell, except under **Decisions** with a reason
- [ ] The slice has a use case, with its request, response, and error union
- [ ] Every error names the rule behind it, or says it is not a business rule
- [ ] Every item under "What follows" has an event
- [ ] Modules reach each other only through contracts, and the module map is up to date
- [ ] Every shell variant the slice needs is filled in, with where data is parsed
- [ ] Every error of every use case called has an outcome in each shell that calls it
- [ ] Every "Left for step 2" item of the slice has a place, or a reason why not
- [ ] No open question blocks this slice
- [ ] A person has read it and agrees

When the check passes, mark the design `agreed`.

---

## Coming back to this step

Step 3 may find that a design does not work. Update the design first, check the changed slice
again, then carry the change forward.

If the problem is a rule that is wrong or missing, go back to step 1 instead. Never fix a
business rule only in the design or the code.
