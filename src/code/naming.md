# Naming

Consistent names make code easier to read. When names follow a pattern, the reader can
focus on what the code does, instead of working out what kind of thing each name is.

---

## Variables and functions: `camelCase`

Variables, functions, parameters, type fields, and class members should be in `camelCase`.

```ts
// ✅ DO

const paymentCode = 'ABCD'

// Acronyms follow camelCase rules. Treat them as words, not letter sequences.
// "newHTTPRequest" read letter-by-letter becomes "new H T T P Request."
const newHttpRequest = {}
const userId = 123

const performAction = (payload: Payload) => {
  // ...
}

// ❌ DON'T

const payment_code = 'ABCD'
const newHTTPRequest = {}
const USER_ID = 123

const PerformAction = (pay_LoAd: Payload) => {
  // ...
}
```

---

## Classes, types, schemas, decorators: `PascalCase`

Classes, types, schemas (such as Zod schema), and decorators should be in `PascalCase`.

```ts
// ✅ DO

class AsyncResult { ... }

type RepaymentRequest = { ... }

const UserRequestSchema = z.object({ ... })

// ❌ DON'T

class asyncResult { ... }

type repayment_request = { ... }

const userRequestSchema = z.object({ ... })
```

---

## Programming constants: `MACRO_CASE`

`MACRO_CASE` is for values that are constant in the *programming* sense: fixed numbers or
strings, and lookup objects, whose values never change while the program runs.

It does **not** apply to every variable declared with `const`.

```ts
// ✅ DO

const DELAY_IN_SECONDS = 90

const MERCHANT = {
  ecommerce: 'ecommerce',
  bank: 'bank',
} as const

// ❌ DON'T

const delayInSeconds = 90

const Merchant = {
  ecommerce: 'ecommerce',
  bank: 'bank',
} as const
```

---

## Type parameters: single letter

Type parameters, such as the `T` in `Option<T>`, are written as a single letter. Start from
`T`, then `U`, `V`, and so on.

Single letters are the usual way to write type parameters, and every TypeScript developer
knows them.

```ts
// ✅ DO

class Result<T, U> { ... }

type ProcessTransaction<T extends TransactionBase> = // ...

type SnakeToCamel<T extends string> = T extends `${infer U}_${infer V}`
  ? `${U}${Capitalize<SnakeToCamel<V>>}`
  : T

// ❌ DON'T

class Result<TSuccess, TFailure> { ... }

type ProcessTransaction<t_base extends TransactionBase> = // ...

type SnakeToCamel<theString extends string> = theString extends `${infer firstString}_${infer secondString}`
  ? `${firstString}${Capitalize<SnakeToCamel<secondString>>}`
  : theString
```

---

## No single-letter prefix

Do not add a one-letter prefix such as `T`, `I`, `o`, or `i` to a name, unless it is a type
parameter. The prefix is not needed, because your editor already shows the type. It only adds
noise.

The habit comes from older languages where the type was not visible in the code. In
TypeScript, every type is known, so the prefix is no longer useful.

```ts
// ✅ DO

type GamificationState = { ... }
const actionPayload = { ... }

// ❌ DON'T

type TGamificationState = { ... }
const oActionPayload = { ... }
```

---

## Clear and concise names

A name should say what a thing is for, without being cryptic or repeating itself. Use the
fewest words that still make the meaning clear.

Use an acronym only when everyone knows it (`http`, `sql`, `url`, `fn`) or when it is an
established term in your business. An unknown acronym makes the reader stop and look it up,
so avoid it.

```ts
// ✅ DO

type GetMonolithUserDataRequest = { ... }

// HTTP and params are well-known acronyms.
// Even anonymous function parameters should be named clearly.
const filteredHttpParams = httpParams.filter(params => params.includes(ALLOWED_PARAMS))

// ❌ DON'T

// What is MUD?
type GetMudRequest = { ... }

// Call what?
const call = () => { ... }

// Too long. The implementation already makes it obvious
// Also: what is "x"?
const filteredHttpParamsOnlyWithAllowedParams = httpParams.filter(x => x.includes(ALLOWED_PARAMS))
```

---

## Booleans: name as a yes/no question

Boolean names should read as a yes/no question. The real test is: does the name answer
"true or false?" naturally? Common prefixes that achieve this are `is`, `has`, `can`,
`should`, `was`, `had`, `will`, `needs`, and `allows`, but the list is not exhaustive.

```ts
// ✅ DO

const isActive = true
const hasPermission = false
const canSubmit = true
const needsRefresh = false
const wasSubmitted = true

// ❌ DON'T

const active = true        // reads as a noun, not a question
const permission = false   // same
const submitState = true   // vague, not a question
```

---

## Discriminated union variants: `camelCase`

A discriminated union is a type that is one of several object types. The field that tells
them apart should always be named `kind`, and its values use `camelCase`.

`kind` is used instead of `type` so it is not confused with TypeScript's `type` keyword, and
it says more clearly what the field is.

`camelCase` values match the rest of the codebase. They also make it easy for tools to build
function names from them, such as a constructor, a matcher, or a check for each variant.

```ts
// ✅ DO

type Section =
  | { kind: 'hero'; title: string }
  | { kind: 'momentCard'; photo: string }
  | { kind: 'countdown'; targetDate: string }

// ❌ DON'T

type Section =
  | { type: 'hero'; title: string }        // wrong discriminator field name
  | { kind: 'Hero'; title: string }        // PascalCase
  | { kind: 'moment-card'; photo: string } // kebab-case
  | { kind: 'COUNTDOWN'; targetDate: string } // MACRO_CASE
```

### Events: object and past-tense verb

An event describes something that already happened, so its `kind` is the object followed by
a verb in the past tense, such as `orderPlaced` or `paymentRefunded`. Never name an event
like a command, such as `placeOrder`. See
[architecture-core.md](./architecture-core.md#events).

---

## Use cases and contracts: verb and object

Use cases and contracts are named with a verb followed by an object, such as `placeOrder` or
`findUserById`. The type uses `PascalCase`, the function that does the work uses
`camelCase`, and the function that builds it starts with `create`.

```ts
type FindUserById = (request: FindUserByIdRequest) => Promise<Option<FindUserByIdResponse>>

const findUserById = createFindUserById(deps)
```

### Contracts

A contract is named after the operation it performs on the outside world, such as
`findUserById`, `saveOrder`, or `sendEmail`. Any verb that describes the operation clearly
is fine.

### Use cases

A use case is named after the business operation, as the user or the domain would describe
it, not after the data it touches.

- Prefer a domain verb over a generic one: `placeOrder` over `createOrder` or `saveOrder`,
  `changeShippingAddress` over `updateOrder`.
- Queries may use `get` or `list`: `getUserProfile`, `listOrderHistory`.
- Do not name a use case after a contract it calls. A use case named `findUserById` is a
  sign it only forwards the contract.

```ts
// ✅ DO

type PlaceOrder = ...
type CancelSubscription = ...
type SendWelcomeEmail = ...
type GetUserProfile = ...

// ❌ DON'T

type CreateOrder = ...     // generic, the domain says "place"
type UpdateOrder = ...     // which change? say what it is
type SaveUser = ...        // a data operation, belongs to a contract
type HandleCheckout = ...  // "handle" says nothing about the operation
```

---

## Files: `kebab-case`

File and directory names are written in `kebab-case`. A file is named after the type or
framework unit it exports, so `UserError` lives in `user-error.ts` and `useLoginEffect`
lives in `use-login-effect.ts`. Files that contain JSX use `.tsx`.

A file name has two kinds of suffix:

- A **hyphen suffix** is part of the name. It names a separate thing that belongs to the
  same concept, such as the deps type of a use case.
- A **dot suffix** describes the role of the file, such as an extension, an implementation
  for a given technology, or a test. Dot suffixes come after the name and before the file
  extension, with `.test` last.

| Pattern | Holds | Example |
|---|---|---|
| `{unit-name}.ts` | A unit | `user.ts` |
| `{name}-deps.ts` | The deps type of a use case or contract implementation | `send-welcome-email-deps.ts` |
| `{name}-request.ts` | The request type of a use case or contract | `find-user-by-id-request.ts` |
| `{name}-response.ts` | The response type of a use case or contract | `find-user-by-id-response.ts` |
| `{unit-name}.ext.ts` | An extension of a unit the scope does not own | `array.ext.ts` |
| `{contract-name}.{tech}.ts` | A contract implementation for one technology | `find-user-by-id.http.ts` |
| `{name}-deps.{tech}.ts` | The deps type of a contract implementation | `find-user-by-id-deps.http.ts` |
| `{module-name}-contracts.ts` | All contract implementations of a module | `auth-contracts.ts` |
| `{module-name}-use-cases.ts` | All use cases of a module | `auth-use-cases.ts` |
| `{module-name}-routes.ts` | The routes of a module | `auth-routes.ts` |
| `{module-name}-middlewares.ts` | The middlewares a module provides | `auth-middlewares.ts` |
| `{module-name}-schedules.ts` | The job schedules of a module | `order-schedules.ts` |
| `{module-name}-subscriptions.ts` | The message subscriptions of a module | `inventory-subscriptions.ts` |
| `{name}-store.ts` | A store | `login-store.ts` |
| `{subpage-name}-route.tsx` | The route entry of a navigable subpage | `order-detail-route.tsx` |
| `{component-name}-styles.ts` | The styles of a component | `text-input-styles.ts` |
| `use-{name}.ts` | A hook | `use-login-effect.ts` |
| `{name}-handler.ts` | A server request handler or a message handler | `place-order-handler.ts` |
| `{name}-job.ts` | A scheduled job | `expire-orders-job.ts` |
| `{name}-middleware.ts` | A server middleware | `authentication-middleware.ts` |
| `{name}-dto.ts` | A DTO schema unit, including message DTOs | `place-order-request-dto.ts` |
| `{file-name}.test.ts` | Tests for the file of the same name | `find-user-by-id.http.test.ts` |
| `{unit-name}.fixture.ts` | Test fixtures shared across test files | `user.fixture.ts` |
| `index.ts` | The entry point of a directory, re-exporting its public parts | `index.ts` |

---

## Edge cases

These rules may be broken at the **edge of the codebase** where a third party requires it.
For example, a backend response in `snake_case`, or a library that expects `kebab-case` field
names. Once data crosses that boundary inward, the rules apply normally.

---

## Summary

| Target | Convention |
|---|---|
| Variables | `camelCase` |
| Functions | `camelCase` |
| Type fields | `camelCase` |
| Class members | `camelCase` |
| Classes | `PascalCase` |
| Types | `PascalCase` |
| Zod schemas | `PascalCase` |
| Decorators | `PascalCase` |
| Programming constants | `MACRO_CASE` |
| Type parameters | Single letter (`T`, `U`, `V`, ...) |
| Booleans | Reads as yes/no question (`is`, `has`, `can`, ...) |
| Union variant `kind` field | `camelCase` |
| Events | Object and past-tense verb (`orderPlaced`) |
| Contracts | Verb and object, named after the operation on the outside world |
| Use cases | Domain verb and object, named after the business operation |
| Files and directories | `kebab-case`, hyphen suffix for a related thing, dot suffix for a role |
