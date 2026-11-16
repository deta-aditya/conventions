# Architecture: Consumer Shell

This document covers the structure and rules for the Consumer Shell: an app that reads
messages from a queue and reacts to them. Examples are a worker that reacts to `orderPlaced`
events, or one that processes jobs from a job queue. The shell calls the core through use
cases, implements contracts, and handles messages. It holds no business logic.

A broker is the system that stores and delivers the messages, such as RabbitMQ, Kafka, or a
cloud queue. These conventions are not tied to any broker or queue library. Examples use a
`Message`, `MessageHandler`, and `MessageOutcome` that work with any of them. Map them to the
library you use.

The consumer shell works a lot like the [server shell](./architecture-shell-server.md). A
message is handled like a request. This document repeats the shared rules briefly, and goes
into detail on what is different about messages.

---

## Overview

The consumer shell is responsible for three things:

1. Implementing contracts defined by the core
2. Connecting contracts and use cases once, at startup
3. Handling messages: checking the message, calling a use case, and telling the broker what
   to do with the message next

The shell may call core unit operators directly, including constructors and transformers.
Operations that need the outside world go through use cases.

What makes messages different from requests:

- **A message can arrive more than once.** Most brokers promise that a message arrives *at
  least* once, not *exactly* once. Handling the same message twice must be safe.
- **A message can arrive out of order.** A later event can be handled before an earlier one.
- **Nobody is waiting for an answer.** There is no response to send back. Instead, the
  handler tells the broker whether the message is done, should be tried again, or should be
  put aside.

---

## Opinionated frameworks

Some consumer frameworks decide where files go and how the app is put together, such as
NestJS microservices. Follow them the same way as in the
[server shell](./architecture-shell-server.md#opinionated-frameworks): framework files only
connect the framework to our code, the core never changes for a framework, and when the
framework does a job this document describes, such as retrying, the rule behind the job
still applies.

The rest of this document describes the setup for frameworks and libraries that do not
decide these things.

---

## Directory structure

A consumer shell is a server app in `apps/`. Code shared with other server apps, such as the
message DTOs a server app publishes and a consumer app reads, goes in a `server` package. See
[architecture-repository.md](./architecture-repository.md).

```
/apps/worker/src
  main.ts                         # entry point, builds config, contracts, use cases, and consumer
  /common                         # optional, shared across all modules
    /units                        # e.g. Config, MessageOutcome, Subscription
  /module-name
    /handlers
      /reserve-stock
        index.ts
        reserve-stock-handler.ts
    /dtos                         # module-scoped message DTO schema units
      /order-placed-message-dto
        index.ts
        order-placed-message-dto.ts
    /contracts                    # shell implementations of core contracts
      /save-stock
        index.ts
        save-stock.postgres.ts
        save-stock-deps.postgres.ts
    /units                        # module-scoped units
    /extensions                   # module-scoped extensions, e.g. error to outcome mapping
      /reserve-stock-error
        index.ts
        reserve-stock-error.ext.ts
    module-name-contracts.ts      # all contract implementations of the module
    module-name-use-cases.ts      # all use cases of the module
    module-name-subscriptions.ts  # all subscriptions of the module
    index.ts
```

Each level (module, global) has its own scope for units and extensions. A module-scoped unit
is not accessible outside that module.

A small project may run consumers inside the server app instead of a separate app. The
rules in this document still apply to that code.

---

## Shell units

Units in the shell follow the rules in [architecture-unit.md](./architecture-unit.md). They
may deviate from purity and immutability when needed, such as a unit that wraps a broker
client. Keep the deviation contained to the operators that need it.

Handlers are framework units. They follow the library's own best practices, not the unit
rules.

---

## Configuration

Configuration is read once at startup and parsed into a `Config` unit, the same as in the
[server shell](./architecture-shell-server.md#configuration). If it is invalid, the app
fails to start. Nothing outside initialization reads `process.env` directly.

---

## Contract implementations

Contract implementations bind core contracts to the outside world, such as a database. They
follow the [server shell rules](./architecture-shell-server.md#contract-implementations):
they live in `/contracts`, get their dependencies through deps, are named
`{contract-name}.{tech}.ts`, and parse what they read before returning it. Their
[transaction rules](./architecture-shell-server.md#transactions) apply too.

---

## Parse at the edge

Every piece of data that enters the consumer is parsed into a unit where it enters,
including errors. See [architecture.md](./architecture.md#parse-at-the-edge) for the rule. In
the consumer shell, data enters here:

| Data | Where it is parsed |
|---|---|
| Message bodies | In the handler, with a message DTO schema unit |
| Message metadata, such as the message id and attempt count | In the handler, before calling the use case |
| Environment variables and config files | At startup, into the `Config` unit |
| Database rows | In the contract implementation, before it returns |
| External API responses and their errors | In the contract implementation, before it returns |
| Third-party SDK return values and exceptions | In the contract implementation that calls the SDK |

---

## Module contracts and use cases

Each module centralizes its contract implementations in `module-name-contracts.ts`, and its
use cases in `module-name-use-cases.ts`. This is the same as in the
[server shell](./architecture-shell-server.md#module-contracts-and-use-cases).

---

## Initialization

Configuration, infrastructure, contracts, use cases, and the consumer are built once, at
initialization in `main.ts`. Nothing is constructed per message except what the message
itself carries. Initialization is also where modules are connected to each other.

```ts
// main.ts

const config = parseConfig(process.env).unwrap()
const database = createDatabase(config.databaseUrl)
const broker = createBroker(config.brokerUrl)

const inventoryContracts = createInventoryContracts({ database })
const orderContracts = createOrderContracts({ database })

const inventoryUseCases = createInventoryUseCases(inventoryContracts)
const orderUseCases = createOrderUseCases(orderContracts)

const subscriptions: Subscription[] = [
  ...createInventorySubscriptions(inventoryUseCases),
  ...createOrderSubscriptions(orderUseCases),
]

const consumer = createConsumer({ broker, subscriptions })

consumer.start()

process.on('SIGTERM', async () => {
  await consumer.stop()
  await database.close()
})
```

### Shutting down

When the app is told to stop, it stops taking new messages, lets the messages it is already
handling finish, and only then closes its connections. A message that is cut off halfway is
not lost, since the broker sends it again. But it costs a retry, and it can leave work half
done if that work was not inside a transaction.

---

## Subscriptions

A subscription connects one topic or queue to one handler. It is a shell unit in
`/common/units`, so every module builds its subscriptions the same way, and the consumer
only ever sees a list of `Subscription`.

```ts
// /common/units/subscription/subscription.ts

// --- Unit ---

export type Subscription = {
  topic: Topic
  handler: MessageHandler
}

// --- Constructors ---

export const createSubscription = (topic: Topic, handler: MessageHandler): Subscription =>
  ({ topic, handler })
```

Each module exposes a subscriptions file that lists its subscriptions. It is the consumer
equivalent of the server shell's routes file. It receives the module's use cases and passes
them to each handler's constructor.

```ts
// inventory-subscriptions.ts

export const createInventorySubscriptions = (useCases: InventoryUseCases): Subscription[] => [
  createSubscription('order.placed', createReserveStockHandler(useCases)),
  createSubscription('order.cancelled', createReleaseStockHandler(useCases)),
]
```

At [initialization](#initialization), the subscriptions of every module are collected into
one `subscriptions` list before the consumer is built. This keeps the full list of what the
app listens to in one place.

A handler is named after the use case it calls, such as `reserve-stock-handler.ts`, not
after the message it reads. The subscription says which message it reads.

---

## Handlers

A handler turns one message into one use case call. It has almost no logic, like a server
handler. A handler always:

1. Parses the message into a DTO, and from there into the use case request
2. Calls exactly one use case
3. Turns the result into a message outcome

```ts
// /handlers/reserve-stock/reserve-stock-handler.ts

export const createReserveStockHandler = (useCases: InventoryUseCases): MessageHandler =>
  async (message) => {
    const input = parseOrderPlacedMessageDto(message.body)
    if (input.isErr()) return deadLetter(input.error)

    const result = await useCases.reserveStock(toReserveStockRequest(input.value, message.id))

    return result.match({
      ok: () => ack(),
      err: error => toMessageOutcome(error),
    })
  }
```

A handler never calls a contract implementation or infrastructure directly, and never calls
more than one use case.

### Message DTOs

A message DTO describes the body of a message. Like any DTO, it is a schema unit, and core
units are never sent as they are. See
[DTOs in the server shell](./architecture-shell-server.md#dtos).

A message DTO is a promise between the app that publishes the message and every app that
reads it. Change it the way you would change a public API: you may add optional fields, but
never remove or rename a field while a reader still uses it. When the change cannot be made
safely, publish a new message, such as `order.placed.v2`, next to the old one.

---

## Message outcomes

The handler returns a `MessageOutcome` unit. It tells the broker what to do with the
message next:

| Outcome | Meaning | When |
|---|---|---|
| `ack` | The message is done. Remove it from the queue. ("Ack" is short for "acknowledge".) | The use case succeeded, or the message was already handled |
| `retry` | Try the message again later. | A temporary problem that may go away, such as a version conflict or a service that is down |
| `deadLetter` | Move the message to a separate "dead letter" queue, for a person to look at. | A problem that will never go away by retrying, such as a message that cannot be parsed |

```ts
// /common/units/message-outcome/message-outcome.ts

// --- Unit ---

export type MessageOutcome =
  | { kind: 'ack' }
  | { kind: 'retry' }
  | { kind: 'deadLetter'; reason: string }
```

A message that cannot be parsed always goes to the dead letter queue and is never retried.
It would fail the same way every time, and retrying it forever would block the messages
behind it.

### Error mapping

Expected errors are values. Each one is turned into an outcome by a selector named
`toMessageOutcome`, kept in a shell extension of the core error unit. This is the consumer
version of the server shell's `toHttpResponse`.

```ts
// /extensions/reserve-stock-error/reserve-stock-error.ext.ts

// --- Selectors ---

export const toMessageOutcome = (error: ReserveStockError): MessageOutcome => {
  switch (error.kind) {
    case 'alreadyHandled': return ack()
    case 'conflict': return retry()
    case 'productNotFound': return deadLetter('productNotFound')
  }
}
```

Think about each error on its own. Some business errors are a normal answer, not a failure.
For example, if stock runs out, the use case may publish an `outOfStock` event and succeed.
Then the message is acked.

### Retries

Retries are limited. After a set number of attempts, a message that keeps asking for a retry
goes to the dead letter queue instead. Wait longer between each attempt, so a service that is
down has time to come back. Most brokers can do both. Let the broker do it where you can, and
set the limit in `Config`.

---

## Duplicate messages

A message can arrive more than once, so handling it twice must have the same effect as
handling it once. This is called being idempotent. There are two ways to get there. Prefer
the first one.

1. **Make the change safe to repeat.** Set a value instead of adding to it, such as
   "status is `shipped`" instead of "add one to the shipped count". Running it twice changes
   nothing the second time.
2. **Remember which messages were handled.** When the change cannot be made safe to repeat,
   the use case request carries the message id. The contract that saves the change also
   saves the message id, in the same transaction. When the id was already saved, the
   contract returns `{ kind: 'alreadyHandled' }`, and the handler acks the message.

```ts
// core: /inventory/contracts/save-stock-reservation/save-stock-reservation.ts

export type SaveStockReservation = (request: {
  stock: Stock
  messageId: MessageId
}) => Promise<Result<void, SaveStockReservationError>>

export type SaveStockReservationError =
  | { kind: 'conflict' }
  | { kind: 'alreadyHandled' }
```

The message id is part of the contract, so the use case can see it. This follows the rule
against [hidden transactions](./architecture-core.md#5-never-use-hidden-transactions): the
check is never done quietly in a wrapper around the handler.

---

## Message order

Do not count on messages arriving in the order they were sent. Some brokers keep the order
for messages with the same key, but a retry can still change it.

When order matters, use the `version` field from
[Transactions and consistency](./architecture-core.md#2-concurrent-changes-a-version-field).
The message carries the version of the thing it describes. A message with an older version
than the one already saved is out of date. The use case returns `{ kind: 'alreadyHandled' }`
for it, and the handler acks it.

---

## Outbox publisher

Events for other modules are saved in an outbox table, in the same transaction as the change
they describe. See [Transactions and consistency](./architecture-core.md#4-across-modules-no-shared-transactions).
A separate process, the outbox publisher, reads the outbox table, publishes each event to
the broker, and marks it as published.

- It is shell code with no business logic. It lives in the consumer app, or in its own app.
  The outbox table and the message DTOs live in a `server` package, shared with the apps that
  write to it.
- It may publish an event more than once, such as when it stops after publishing but before
  marking the event as published. This is one more reason every handler must be safe to
  repeat.
- It publishes the message DTO exactly as it was saved. It never reads core units back to
  rebuild a message.

---

## Unexpected errors

Throwing is reserved for truly unexpected, unrecoverable situations. Register a top-level
error handler around every message. It reports the error, for example to logs or error
monitoring, and returns `retry`, so the message counts toward the retry limit. It never
swallows an error silently, and it never acks a message that threw.

---

## Testing

The consumer shell follows the shell rules in [testing.md](./testing.md): at least 70%
coverage, with mocking used sparingly.

- **Message DTOs, `MessageOutcome`, and error extensions** are units. Test them as pure
  operators: parse valid and invalid messages, and map every error variant to an outcome.
- **Handlers** are tested like server handlers. Pass use cases built from plain functions,
  with one test per kind of result: a parse failure, a success, and an error.
- **Contract implementations** are tested against the real technology where practical. For
  a contract that remembers handled messages, save the same message id twice and check that
  the second save returns `alreadyHandled`.

---

## Rules summary

| Rule | Description |
|---|---|
| Opinionated frameworks | Followed thinly, framework files only connect to our code, the core never changes |
| Calling operators | Core operators are pure and immutable, so the shell may call them directly |
| Use cases | Reading or writing data always goes through a use case |
| Parse at the edge | All data, including errors, is parsed into units where it enters |
| Configuration | Parsed at startup into a `Config` unit, never read directly elsewhere |
| Initialization | Contracts and use cases are built once per module in `main.ts`, never per message |
| Shutdown | Stop taking messages, finish the ones in progress, then close connections |
| Subscriptions | A `Subscription` unit maps a topic to a handler, one `module-name-subscriptions.ts` per module, collected into one list at initialization |
| Thin handlers | Parse, call exactly one use case, map the result to an outcome |
| Message DTOs | A public promise: never remove or rename a field a reader still uses |
| Message outcomes | Every message ends in one: `ack`, `retry`, or `deadLetter` |
| Unparsable messages | Go to the dead letter queue, never retried |
| Error mapping | `toMessageOutcome` selector per core error unit |
| Retries | Limited, with a longer wait between attempts, then the dead letter queue |
| Duplicate messages | Handling a message twice is safe, make the change safe to repeat, or remember the message id in the same transaction |
| Message order | Never rely on it, use the `version` field to spot stale messages |
| Outbox publisher | Has no logic, publishes saved message DTOs, may publish more than once |
| Unexpected errors | Retried: a top-level error handler reports them and returns `retry` |
| Testing | At least 70% coverage, mocking used sparingly, see [testing.md](./testing.md) |
