# Architecture: Server Shell

This document covers the structure and rules for the Server Shell, such as an HTTP server
that offers a REST or RPC API. The shell calls the core through use cases, implements
contracts, and handles requests. It holds no business logic.

These conventions are not bound to any server framework. Examples use a framework-agnostic
`HttpRequest`, `HttpResponse`, and `HttpHandler`. Map them to the framework in use.

---

## Overview

The server shell is responsible for three things:

1. Implementing contracts defined by the core
2. Connecting contracts and use cases once, at startup
3. Handling requests: checking the input, calling a use case, and turning the result into a
   response

The shell may call core unit operators directly, including constructors and transformers.
They are pure and immutable, so calling them has no side effects. Operations that need the
outside world, such as reading or writing a database, go through use cases.

---

## Opinionated frameworks

Some server frameworks decide where files go and how the app is put together. For example,
NestJS builds every app out of its own modules, controllers, and providers. When you use such
a framework, follow it. But keep the framework's files thin, so the architecture still holds:

- Framework files only connect the framework to our code. They hold no logic.
- The core never changes for a framework. Use cases and contracts stay plain functions, with
  no framework decorators or imports.
- When the framework already does a job this document describes, such as routing, building
  things at startup, or handling errors, let the framework do it. The rule behind the job
  still applies. For example, use cases are still built once, and still get their contracts
  through deps.

The rest of this document describes the setup for frameworks that do not decide these
things, including the directory structure.

---

## Directory structure

A server shell is a server app in `apps/`. Code shared with other server apps goes in a
`server` package, and code shared with client apps, such as DTOs, goes in a `shell`
package. See [architecture-repository.md](./architecture-repository.md).

```
/apps/api/src
  main.ts                    # entry point, builds config, contracts, use cases, and server
  /common                    # optional, shared across all modules
    /middlewares
    /units                   # e.g. Config, HttpResponse, Route
  /module-name
    /handlers
      /place-order
        index.ts
        place-order-handler.ts
    /middlewares             # module-scoped middlewares
    /dtos                    # module-scoped DTO schema units
      /place-order-request-dto
        index.ts
        place-order-request-dto.ts
    /contracts               # shell implementations of core contracts
      /find-order-by-id
        index.ts
        find-order-by-id.postgres.ts
        find-order-by-id-deps.postgres.ts
    /units                   # module-scoped units
    /extensions              # module-scoped extensions, e.g. error to response mapping
      /place-order-error
        index.ts
        place-order-error.ext.ts
    module-name-contracts.ts # all contract implementations of the module
    module-name-use-cases.ts # all use cases of the module
    module-name-routes.ts    # all routes of the module
    module-name-middlewares.ts # optional, all middlewares the module provides
    index.ts
```

Each level (module, global) has its own scope for units, extensions, and middlewares. A
module-scoped unit is not accessible outside that module.

---

## Shell units

Units in the shell follow the rules in [architecture-unit.md](./architecture-unit.md). Unlike
core units, they may break the purity and immutability rules when needed, for example a unit
that wraps a database driver. Keep it contained to the operators that need it.

Shell extensions may extend core units. The most common case is mapping a core error to a
response. See [Error mapping](#error-mapping).

Handlers and middlewares are framework units. They follow the framework's own best
practices, not the unit rules.

---

## Configuration

Configuration, such as environment variables, is read once at startup and parsed with a
schema into a `Config` unit. If it is invalid, the app fails to start instead of failing
later on a request.

Nothing outside initialization reads `process.env` or other configuration sources directly.
Whatever needs a configuration value receives it through deps.

```ts
// /common/units/config/config.ts

// --- Unit ---

export const ConfigSchema = z.object({
  port: z.coerce.number(),
  databaseUrl: z.string().url(),
})

export type Config = z.infer<typeof ConfigSchema>

// --- Constructors ---

export const parseConfig = (env: unknown): Result<Config, ConfigError> => ...
```

---

## Contract implementations

A contract implementation binds a contract defined in the core to something in the shell,
such as a database or an external API, so that use cases can use it. It is not a use case.

Contract implementations live in `/contracts` at the module level. Each one is built by a
function that receives what it needs, its deps. The file is named after the technology it
uses, as `{contract-name}.{tech}.ts`. See [naming.md](./naming.md#files-kebab-case).

```ts
// /contracts/find-order-by-id/find-order-by-id-deps.postgres.ts

type FindOrderByIdDeps = {
  database: Database
}
```

```ts
// /contracts/find-order-by-id/find-order-by-id.postgres.ts

export const createFindOrderById = (deps: FindOrderByIdDeps): FindOrderById =>
  async (request) => {
    const row = await deps.database.query(SELECT_ORDER_BY_ID, [request.id])
    if (row === null) return Option.none()
    return Option.some(parseOrderRow(row))
  }
```

Data coming back from the outside world is parsed into units before it is returned, never
cast. This includes errors. A failed query or an error from an external API is turned into
one of our error units here.

### Transactions

The core decides what must change together. Contract implementations make it happen. See
[Transactions and consistency](./architecture-core.md#transactions-and-consistency).

- **A contract that saves several things** runs all its writes inside one database
  transaction.
- **A unit with a `version` field** is saved only if the version is unchanged, and the
  version is raised in the same statement. When nothing was updated, return
  `{ kind: 'conflict' }`.

  ```ts
  // /contracts/save-stock/save-stock.postgres.ts

  export const createSaveStock = (deps: SaveStockDeps): SaveStock =>
    async ({ stock }) => {
      const updated = await deps.database.execute(
        `UPDATE stock
            SET available = $1, version = version + 1
          WHERE product_id = $2 AND version = $3`,
        [stock.available, stock.productId, stock.version],
      )

      if (updated.rowCount === 0) return Result.err({ kind: 'conflict' })
      return Result.ok(undefined)
    }
  ```

- **A transaction contract** opens a transaction, builds contracts that use it, and runs the
  work. It saves the changes (commits) when the work returns `Ok`. It undoes them (rolls
  back) when the work returns `Err` or throws. Many database libraries only roll back when
  something throws, so handle the `Err` case on purpose.
- **A contract that receives events** saves them to an outbox table, in the same
  transaction as the change they describe. Each event unit is turned into a message DTO
  before it is saved. A separate process publishes it afterwards. See
  [Events](./architecture-core.md#events) and the
  [outbox publisher](./architecture-shell-consumer.md#outbox-publisher).

Test these against a real database where practical. For example, save twice with the same
version and check that the second save returns a conflict, or return an `Err` from the work
and check that nothing was saved.

---

## Parse at the edge

Every piece of data that enters the server is parsed into a unit where it enters, including
errors. See [architecture.md](./architecture.md#parse-at-the-edge) for the rule. In the
server shell, data enters here:

| Data | Where it is parsed |
|---|---|
| Request bodies, query parameters, and path parameters | In the handler, with a DTO schema unit |
| Headers, tokens, and cookies | In the authentication middleware |
| Environment variables and config files | At startup, into the `Config` unit |
| Database rows | In the contract implementation, before it returns |
| External API responses and their errors | In the contract implementation, before it returns |
| Third-party SDK return values and exceptions | In the contract implementation that calls the SDK |

---

## Module contracts and use cases

Each module centralizes its contract implementations in `module-name-contracts.ts`, and its
use cases in `module-name-use-cases.ts`. Both are units: a type listing everything the
module provides, and a constructor that builds it. This is the same as in the
[UI shell](./architecture-shell-ui.md#module-contracts-and-use-cases).

```ts
// order-contracts.ts

// --- Unit ---

export type OrderContracts = {
  findOrderById: FindOrderById
  saveOrder: SaveOrder
}

// --- Constructors ---

export const createOrderContracts = (deps: OrderContractsDeps): OrderContracts => ({
  findOrderById: createFindOrderById({ database: deps.database }),
  saveOrder: createSaveOrder({ database: deps.database }),
})
```

```ts
// order-use-cases.ts

// --- Unit ---

export type OrderUseCases = {
  placeOrder: PlaceOrder
  cancelOrder: CancelOrder
}

// --- Constructors ---

export const createOrderUseCases = (deps: OrderUseCasesDeps): OrderUseCases => ({
  placeOrder: createPlaceOrder({ saveOrder: deps.saveOrder, findUserById: deps.findUserById }),
  cancelOrder: createCancelOrder({ findOrderById: deps.findOrderById, saveOrder: deps.saveOrder }),
})
```

---

## Initialization

Configuration, infrastructure, contracts, use cases, and the server are built once, at
initialization in `main.ts`. Nothing is constructed per request except what the request
itself carries.

Initialization is also where modules are connected to each other. When a use case in one
module depends on a contract from another, it is passed in here.

```ts
// main.ts

const config = parseConfig(process.env).unwrap()
const database = createDatabase(config.databaseUrl)

const authContracts = createAuthContracts({ database })
const orderContracts = createOrderContracts({ database })

const authUseCases = createAuthUseCases(authContracts)
const orderUseCases = createOrderUseCases({
  ...orderContracts,
  findUserById: authContracts.findUserById,
})

const middlewares: Middleware[] = [
  ...createAuthMiddlewares(authUseCases),
]

const routes: Route[] = [
  ...createAuthRoutes(authUseCases),
  ...createOrderRoutes(orderUseCases),
]

const server = createServer({ middlewares, routes })

server.listen(config.port)

process.on('SIGTERM', async () => {
  await server.close()
  await database.close()
})
```

### Shutting down

When the app is told to stop, it stops taking new requests, lets the requests it is already
handling finish, and only then closes its connections. Without this, every deploy cuts off
requests halfway.

---

## Routes

A route connects one method and path to one handler. It is a shell unit in
`/common/units`, so every module builds its routes the same way, and the server only ever
sees a list of `Route`.

```ts
// /common/units/route/route.ts

// --- Unit ---

export type Route = {
  method: HttpMethod
  path: string
  handler: HttpHandler
}

// --- Constructors ---

export const createRoute = (method: HttpMethod, path: string, handler: HttpHandler): Route =>
  ({ method, path, handler })
```

Each module exposes a routes file that lists its routes. It receives the module's use cases
and passes them to each handler's constructor.

```ts
// order-routes.ts

export const createOrderRoutes = (useCases: OrderUseCases): Route[] => [
  createRoute('POST', '/orders', createPlaceOrderHandler(useCases)),
  createRoute('POST', '/orders/:id/cancel', createCancelOrderHandler(useCases)),
]
```

At [initialization](#initialization), the routes of every module are collected into one
`routes` list before the server is built. This keeps the full list of what the app serves
in one place.

Middlewares are collected the same way. A module that provides them exposes a middlewares
file that returns a list, and initialization collects every module's list into one
`middlewares` list.

```ts
// auth-middlewares.ts

export const createAuthMiddlewares = (useCases: AuthUseCases): Middleware[] => [
  createAuthenticationMiddleware(useCases),
]
```

---

## Handlers

A handler turns one request into one use case call. It has almost no logic, and is the
server version of a container component. A handler always:

1. Parses the input into a DTO, and from there into the use case request
2. Calls exactly one use case
3. Turns the result into a response

```ts
// /handlers/place-order/place-order-handler.ts

export const createPlaceOrderHandler = (useCases: OrderUseCases): HttpHandler =>
  async (request) => {
    const input = parsePlaceOrderRequestDto(request.body)
    if (input.isErr()) return badRequest(input.error)

    const result = await useCases.placeOrder(toPlaceOrderRequest(input.value, request.actor))

    return result.match({
      ok: order => created(toOrderResponseDto(order)),
      err: error => toHttpResponse(error),
    })
  }
```

A handler never calls a contract implementation or infrastructure directly, and never calls
more than one use case. When an endpoint needs several operations, they are composed in a
use case, which can depend on other use cases.

---

## DTOs

A DTO (data transfer object) describes data that travels between apps: a request body, query
parameters, or a response body. Each DTO is a schema unit. See
[architecture-unit.md](./architecture-unit.md#schema).

Every input is parsed with a DTO schema before anything else touches it. Parsing returns a
`Result`, and a failed parse becomes a `400`-style response. The DTO is then turned into the
use case request with the DTO unit's operators, calling core constructors where needed.

Output goes the other way: core units returned by a use case are turned into a response DTO
before they are sent. Core units are never sent as they are, so the core can change how it
stores data without changing the API.

DTOs live in the module's `/dtos` directory. When a client app also needs them, such as in a
fullstack app, they move into a `shell` package.

---

## Error mapping

Expected errors are values. A use case returns them as `Result`, and the shell maps them to
a response. The mapping lives in a shell extension of the core error unit, as a selector
named `toHttpResponse`. This keeps the mapping in one place per error, instead of repeated
in every handler.

```ts
// /extensions/place-order-error/place-order-error.ext.ts

// --- Selectors ---

export const toHttpResponse = (error: PlaceOrderError): HttpResponse => {
  switch (error.kind) {
    case 'userNotFound': return notFound({ code: 'userNotFound' })
    case 'outOfStock': return conflict({ code: 'outOfStock', productId: error.productId })
    case 'forbidden': return forbidden({ code: 'forbidden' })
  }
}
```

The `switch` covers every variant. So when you add a variant to the core error, the code
will not compile until the mapping handles it.

Error responses expose a stable `code` taken from the error's `kind`, never internal details
such as stack traces or database messages.

---

## Authentication and authorization

Authentication, finding out who is making the request, belongs to the shell. Authorization,
deciding what they may do, is a business rule and belongs to the core.

- An authentication middleware reads the credentials from the request, such as a token, and
  calls an `authenticate` use case. It attaches the result to the request as an actor, such
  as a core `Actor` unit, or rejects the request when authentication fails.
- The handler passes the actor into the use case request.
- The use case decides whether the actor may perform the operation, and returns an error
  such as `{ kind: 'forbidden' }` when they may not.

Middlewares are thin, like handlers. They call use cases for anything beyond reading the
request.

---

## Unexpected errors

Throwing is reserved for truly unexpected, unrecoverable situations. Register a top-level
error handler with the framework, around every request. It reports the error, for example
to logs or error monitoring, and returns a generic `500` response without internal details.
It never swallows an error silently.

---

## Testing

The server shell follows the shell rules in [testing.md](./testing.md): at least 70%
coverage, with mocking used sparingly.

- **DTOs and error extensions** are units. Test them as pure operators: parse valid and
  invalid input, and map every error variant.
- **Handlers** are like container components, almost devoid of logic. Test each one by
  passing use cases built from plain functions, with one test per kind of result: a parse
  failure, a success, and an error.
- **Contract implementations** are tested against the real technology where practical, such
  as a test database. Mock only at the boundary with the outside world.

---

## Rules summary

| Rule | Description |
|---|---|
| Opinionated frameworks | Followed thinly, framework files only connect to our code, the core never changes |
| Calling operators | Core operators are pure and immutable, so the shell may call them directly |
| Use cases | Reading or writing data always goes through a use case |
| Parse at the edge | All data, including errors, is parsed into units where it enters |
| Configuration | Parsed at startup into a `Config` unit, never read directly elsewhere |
| Initialization | Contracts and use cases are built once per module in `main.ts`, never per request |
| Shutdown | Stop taking requests, finish the ones in progress, then close connections |
| Transactions | Contract implementations make changes happen together: one database transaction per contract, a version check for concurrent changes |
| Transaction contracts | Roll back on `Err`, not only when the work throws |
| Routes | A `Route` unit maps a path to a handler, one `module-name-routes.ts` per module, collected into one list at initialization |
| Implementation names | `{contract-name}.{tech}.ts`, such as `find-order-by-id.postgres.ts` |
| Thin handlers | Parse, call exactly one use case, map the result |
| Input DTOs | Every input is parsed before use, a failed parse is a `400` response |
| Response DTOs | Core units are never sent as they are, use cases' results are turned into response DTOs |
| Error mapping | `toHttpResponse` selector per core error unit |
| Authentication and authorization | Authentication in the shell, authorization in the core: middleware finds the actor, the use case decides what it may do |
| Unexpected errors | Caught at the top: a top-level error handler reports them and returns a generic `500` |
| Testing | At least 70% coverage, mocking used sparingly, see [testing.md](./testing.md) |
