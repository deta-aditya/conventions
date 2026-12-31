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

One section per unit the slice adds or changes. Describe records and unions with tables, and
operators with signatures. See [How detailed](./README.md#how-detailed) for the notation.

### Order

**Fields,** shared by every variant:

| Field | Type | Meaning |
|---|---|---|
| `id` | `OrderId` | |
| `customerId` | `CustomerId` | Who placed it |
| `items` | `List OrderItem` | At least one (R2) |
| `version` | `Int` | Catches changes made at the same time |

**Variants,** one for each state in the domain model:

| Variant | Extra fields | State |
|---|---|---|
| `placed` | | placed |
| `shipped` | `shippedAt : Date` | shipped |
| `cancelled` | `cancelledAt : Date` | cancelled |

**Operators:**

| Operator | Kind | Signature | Rule |
|---|---|---|---|
| `cancel` | Transformer | `PlacedOrder -> Date -> CancelledOrder` | R1, only a placed order can be cancelled |
| `canBeCancelled` | Selector | `Order -> Bool` | R1 |
| `isOwnedBy` | Selector | `Order -> CustomerId -> Bool` | R4 |

---

## Use case

```
cancelOrder : CancelOrderRequest -> Async (Result CancelledOrder CancelOrderError)
```

**Request:**

| Field | Type | Meaning |
|---|---|---|
| `actor` | `Actor` | Who is asking |
| `orderId` | `OrderId` | The order to cancel |
| `eventId` | `EventId` | The id of the `orderCancelled` event |
| `now` | `Date` | When it is cancelled |

**Responses:**

| Response | Carries | When | Rule |
|---|---|---|---|
| `cancelled` | `CancelledOrder` | The order was cancelled | R1, R4 |
| `orderNotFound` | | No order has this id | Not a business rule |
| `forbidden` | | The order belongs to another customer | R4 |
| `alreadyShipped` | | The order has shipped | R1 |
| `alreadyCancelled` | | The order is already cancelled | Not a business rule, see Decisions |
| `conflict` | | The order changed while it was being cancelled | Not a business rule |

---

## Contracts

| Contract | Does | Signature |
|---|---|---|
| `findOrderById` | Finds an order by its id | `OrderId -> Async (Option Order)` |
| `saveCancelledOrder` | Saves the cancelled order and its events together, if the order's version has not changed | `CancelledOrder -> List OrderEvent -> Async (Result Unit SaveError)` |

### Must happen together *(workflows only)*

The cancelled order and the `orderCancelled` event, in one call to `saveCancelledOrder`. The
`version` field catches a change made at the same time, such as the warehouse shipping the
order.

---

## Events *(workflows only)*

| Event | Triggered by | What follows |
|---|---|---|
| `orderCancelled` | The order is cancelled | The warehouse is told not to pack it. How it reacts is designed with the slice that packs orders |

**Fields of `orderCancelled`:**

| Field | Type | Meaning |
|---|---|---|
| `id` | `EventId` | Lets readers spot an event they have already handled |
| `occurredAt` | `Date` | When the order was cancelled |
| `orderId` | `OrderId` | |
| `orderVersion` | `Int` | Lets readers spot an event that arrives after a newer one |

---

## Shell

Fill in only the variants this slice needs. Remove the rest.

### UI

**Screens:**

| Screen | Kind | Opens from | First designed in | Layout |
|---|---|---|---|---|
| My orders | Page, at `/orders` | Navigation | The view My orders, in `my-orders.md` | Link to the design tool, `agreed` |

A subpage, such as a modal or a panel, is a screen of its own. List it here with the kind
`Subpage of {page}`, say which action opens it, and give it its own section.

The layout column links each screen to its layout from
[b. Screen layout](../b-screen-layout/README.md), with its status: `draft` or `agreed`. Leave
it empty until the layout is started.

#### My orders

This slice adds to the screen.

**Shows:** A cancel button on each order where `canBeCancelled` is true.

**Actions:**

| Action | Changes on the screen | Command |
|---|---|---|
| `cancelPressed` | Marks the order as being cancelled | `cancelOrder` |
| `cancelFinished` | Shows the outcome of the response | None |

**Commands:**

| Command | Handled by |
|---|---|
| `cancelOrder` | The `cancelOrder` use case |

**Responses:**

| Response | Outcome on the screen |
|---|---|
| `cancelled` | Show the order as cancelled, without a cancel button |
| `orderNotFound` | Remove the order from the list, and say it no longer exists |
| `forbidden` | Say the order cannot be cancelled. This should not happen, since the screen shows only the customer's own orders (R3) |
| `alreadyShipped` | Show the order as shipped, and say it can no longer be cancelled |
| `alreadyCancelled` | Show the order as cancelled |
| `conflict` | Reload the order, and let the customer try again |

**Screen behavior:**

| From "Left for step 2" | Where |
|---|---|
| The cancel button is disabled while the order is being cancelled | Screen state holds the order being cancelled, and a selector tells the button |

**Where data comes from:**

| Data | Comes from | Parsed |
|---|---|---|
| `orderId` | Screen state | Already parsed, when My orders was loaded |

### Server

| Route | Use case | Who may call |
|---|---|---|
| `POST /orders/:orderId/cancel` | `cancelOrder` | A signed-in customer |

| Response | HTTP response |
|---|---|
| `cancelled` | 200, with the order |
| `orderNotFound` | 404 |
| `forbidden` | 403 |
| `alreadyShipped` | 409 |
| `alreadyCancelled` | 409 |
| `conflict` | 409 |

**Where data comes from:**

| Data | Comes from | Parsed |
|---|---|---|
| `orderId` | The route path | With `parseOrderId`, in the handler |
| `actor` | The session | By the authentication middleware, which calls the `authenticate` use case |
| `eventId` | Made by the handler | Not needed, the shell makes it |
| `now` | Made by the handler | Not needed, the shell makes it |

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
| Cancelling a cancelled order gives `alreadyCancelled`, not `cancelled` | The customer is told the order was already cancelled, for example by another tab |
| The route is `POST .../cancel`, not `DELETE` | The order is kept. Only its state changes |

---

## Open questions

| Question | Blocks | Who can answer |
|---|---|---|
| Does the warehouse system read our events, or do we call its API? | Not this slice, only the slice that packs orders | Owner of the warehouse system |
