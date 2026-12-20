# Domain model: {name}

Copy this file into the project, under `docs/domain/`. Replace the example content, which is
about orders. See [Step 1: Domain discovery](./README.md) for how to fill it in.

---

## Context

**What it is for:** Customers order products online, and the warehouse ships them.

**In scope:** Placing, cancelling, and shipping orders.

**Out of scope:** Payments, which another system handles.

---

## Language

The words everyone uses, in conversation, in documents, and later in code.

| Term | Meaning |
|---|---|
| Order | A customer's request to buy one or more products |
| Cancel | Stop an order before it ships |

---

## Actors

Who takes part. An actor can be a person, a team, another system, or time.

| Actor | Responsible for |
|---|---|
| Customer | Placing and cancelling their own orders |
| Warehouse | Packing and shipping orders |

---

## Domain objects

The things the business talks about and has rules for.

### Order

**What it is:** A customer's request to buy one or more products.

**Responsible for:** Knowing whether it can still be cancelled, and what it costs in total.

**States:** `placed` to `shipped`, or `placed` to `cancelled`.

**Relates to:** One customer, one or more products.

---

## Rules

Each rule is one sentence. Numbers are unique across the whole domain model. Never reuse or
renumber them, since later steps refer to them.

Status is `found` (seen in existing software, not yet confirmed) or `confirmed`.

| Number | Rule | Example | Status |
|---|---|---|---|
| R1 | An order cannot be cancelled after it has shipped | An order shipped on Monday cannot be cancelled on Tuesday | confirmed |
| R2 | An order needs at least one product | An order with no products cannot be placed | confirmed |

---

## Workflows

Status is `listed` (only named), `draft` (being worked out), or `agreed` (checked).

| Workflow | Status |
|---|---|
| Cancel an order | agreed |
| Place an order | listed |

### Cancel an order

**Trigger:** The customer no longer wants the order.

**Actor:** Customer.

**Outcome:** The order is cancelled and will not be shipped.

**Steps:**

1. The customer picks one of their orders.
2. The customer asks to cancel it.
3. The order is marked as cancelled.

**What can go wrong:**

- The order has already shipped, so it cannot be cancelled (R1).

**What follows:** The warehouse is told not to pack it.

**Rules:** R1.

---

## Open questions

| Question | Blocks | Who can answer |
|---|---|---|
| Can a customer cancel part of an order? | Cancel an order, if the answer is yes | Warehouse lead |

---

## Left for step 2

Things noticed during discovery that are not business rules, such as screen behavior or
technical limits.

- The order list shows 20 orders per page.
