# Technical design: {slice}

Copy this file into the project, under `docs/design/`, one file per slice. Replace the
example content, which designs the "Cancel an order" workflow from the
[domain model template](../1-domain-discovery/template.md). See
[Step 2: Architectural mapping](./README.md) for how to fill it in.

Sections marked *workflows only* are left out of the design of a view.

**Status:** `draft` (being worked out) or `agreed` (checked).

---

## Slice

**Kind:** Workflow.

**Domain model:** [Cancel an order](../domain/order.md#cancel-an-order).

**Rules:** R1, R4.

**Module:** `order`.

---

## Units

One section per unit the slice adds or changes. Write types, not code.

### Order

Each state from the domain model is one variant.

```ts
type Order = PlacedOrder | ShippedOrder | CancelledOrder

type PlacedOrder = { kind: 'placed'; id: OrderId; customerId: CustomerId; items: OrderItem[]; version: number }
type ShippedOrder = { kind: 'shipped'; id: OrderId; customerId: CustomerId; items: OrderItem[]; version: number }
type CancelledOrder = { kind: 'cancelled'; id: OrderId; customerId: CustomerId; items: OrderItem[]; version: number }
```

| Operator | Kind | Type | Rule |
|---|---|---|---|
| `cancel` | Transformer | `(order: PlacedOrder) => CancelledOrder` | R1, only a placed order can be cancelled |
| `canBeCancelled` | Selector | `(order: Order) => order is PlacedOrder` | R1 |
| `isOwnedBy` | Selector | `(order: Order, customerId: CustomerId) => boolean` | R4 |

---

## Use case

```ts
type CancelOrder = (request: CancelOrderRequest) => Promise<Result<CancelledOrder, CancelOrderError>>

type CancelOrderRequest = { actor: Actor; orderId: OrderId; eventId: EventId; now: Date }
```

| Error | When | Rule |
|---|---|---|
| `orderNotFound` | No order has this id | Not a business rule |
| `forbidden` | The order belongs to another customer | R4 |
| `alreadyShipped` | The order has shipped | R1 |
| `alreadyCancelled` | The order is already cancelled | Not a business rule, see Decisions |
| `conflict` | The order changed while it was being cancelled | Not a business rule |

---

## Contracts

| Contract | Does | Type |
|---|---|---|
| `findOrderById` | Finds an order by its id | `(request: { orderId: OrderId }) => Promise<Option<Order>>` |
| `saveCancelledOrder` | Saves the cancelled order and its events together, if the order's version has not changed | `(request: { order: CancelledOrder; events: OrderEvent[] }) => Promise<Result<void, SaveError>>` |

### Must happen together *(workflows only)*

The cancelled order and the `orderCancelled` event, in one call to `saveCancelledOrder`. The `version` field catches a change made at the
same time, such as the warehouse shipping the order.

---

## Events *(workflows only)*

| Event | From "What follows" | Who reacts |
|---|---|---|
| `orderCancelled` | The warehouse is told not to pack it | The warehouse, designed with the slice that packs orders |

---

## Shell

Fill in only the variants this slice needs. Remove the rest.

### UI

**Page:** My orders, at `/orders`. First designed with the view
[My orders](./my-orders.md). This slice adds to it.

**Shows:** A cancel button on each order where `canBeCancelled` is true.

| Action | Command | Use case |
|---|---|---|
| `cancelPressed` | `cancelOrder` | `cancelOrder` |

| Error | Outcome on the page |
|---|---|
| `orderNotFound` | Remove the order from the list, and say it no longer exists |
| `forbidden` | Say the order cannot be cancelled. This should not happen, since the page shows only the customer's own orders (R3) |
| `alreadyShipped` | Show the order as shipped, and say it can no longer be cancelled |
| `alreadyCancelled` | Show the order as cancelled |
| `conflict` | Reload the order, and let the customer try again |

**Screen behavior:**

| From "Left for step 2" | Where |
|---|---|
| The cancel button is disabled while the order is being cancelled | Page state holds the order being cancelled, and a selector tells the button |

**Data entering:** None. The order id comes from page state, which was parsed when the list
was loaded.

### Server

| Route | Use case | Who may call |
|---|---|---|
| `POST /orders/:orderId/cancel` | `cancelOrder` | A signed-in customer |

| Error | Response |
|---|---|
| `orderNotFound` | 404 |
| `forbidden` | 403 |
| `alreadyShipped` | 409 |
| `alreadyCancelled` | 409 |
| `conflict` | 409 |

**Data entering:** `orderId` from the path, parsed with `parseOrderId` in the handler. The
handler makes `eventId` and `now`.

---

## Rules

Every rule of the slice, and its one home.

| Rule | Decided in | How |
|---|---|---|
| R1 | `Order` unit | Only `PlacedOrder` has `cancel`, and `canBeCancelled` tells which orders are placed |
| R4 | `cancelOrder` use case | Checks `isOwnedBy` with the customer from the actor |

---

## Decisions

Choices that do not come from the domain model, each with a reason.

| Decision | Why |
|---|---|
| Cancelling a cancelled order is the error `alreadyCancelled`, not a success | The customer is told the order was already cancelled, for example by another tab |
| The route is `POST .../cancel`, not `DELETE` | The order is kept. Only its state changes |

---

## Open questions

| Question | Blocks | Who can answer |
|---|---|---|
| Does the warehouse system read our events, or do we call its API? | Not this slice, only the slice that packs orders | Owner of the warehouse system |
