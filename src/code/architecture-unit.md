# Architecture: Unit

This document covers units and extensions, the building blocks used in every layer of the
codebase.

---

## Overview

A unit is one exported type plus all the functions that work on it. These functions are
called operators. There are three kinds: constructors, selectors, and transformers.

The operators form a wall around the type, called an abstraction barrier. Code outside the
unit only uses the operators. It never reaches into the type's fields directly. So the unit
can change what is inside the type without breaking the code that uses it.

Units are not specific to the core. They exist wherever there is a concept worth naming.
Core units model the domain, such as `User`, `Email`, or `Order`. Shell units model things
like page state, actions, commands, or a wrapper around a third-party API.

The rules in this document apply to every unit, wherever it lives, unless a section says
otherwise.

---

## Framework units

Framework units are the building blocks a framework defines, such as React components,
hooks, contexts, providers, and stores. They are not units in the sense of this document.
They follow the framework's own best practices, not the unit rules here. For React, see
[react.md](./react.md).

Keep framework units thin. Any logic they need belongs in a unit, where it can be tested on
its own.

---

## One unit per file

Each file exports exactly one unit. The filename matches the exported type name in
kebab-case. Never put multiple exported units in one file.

```
/units
  /user
    index.ts
    user.ts           # User type
    user-error.ts     # UserError type
```

---

## Exports

A unit file exports only the unit's type and its operators. When the type comes from a
schema, the schema may be exported too, since it is the same type in a form that exists
while the code runs. Everything else, such as helpers, in-between types, and constants that
are not operators, stays inside the file.

If something else needs to be exported, it belongs to another unit, in its own file.

---

## Functions live with their type

Functions that work on a type live next to it, in the same file. A type with no functions
of its own, whose logic is spread around elsewhere, is called anemic. Units are never
anemic.

There are no `utils/` or `helpers/` folders, and no loose functions. Every function belongs
to a unit, or is a framework unit.

---

## Type

Every operator of the unit works on its type. The type is always exported, written in
`PascalCase`, and named after its file. It lives in the `Unit` block.

Choose the form of the type in this order:

1. Custom type, the default for most units
2. Discriminated union, when the concept comes in several kinds
3. Branded type, when a plain value such as a `string` must not be mixed up with other
   strings
4. Class, only when you need to hide fields, need several classes that share the same
   methods, or need methods that chain
5. Schema, when data from outside must be checked, and the type comes from the schema

### Custom type

A `type`, usually an object. Its fields use other units where they exist, instead of plain
`string` or `number`.

```ts
// --- Unit ---

export type User = {
  id: UserId
  email: Email
  name: string
  status: UserStatus
}
```

### Discriminated union

A type that is one of several object types, told apart by a `kind` field with `camelCase`
values. See
[naming.md](./naming.md#discriminated-union-variants-camelcase).

```ts
// --- Unit ---

export type UserStatus =
  | { kind: 'active' }
  | { kind: 'suspended'; reason: string }
```

### Branded type

A plain value, such as a `string`, with a label, called a brand, added to its type. The
value is still a string while the code runs, but TypeScript treats it as its own type. A
plain `string`, or a string with a different brand, is not accepted in its place.

Only the unit's constructor can make a branded value, and it checks the value first. The
`as` cast happens only inside that constructor.

```ts
// --- Unit ---

export type Email = string & { readonly __brand: 'Email' }

// --- Constructors ---

export const createEmail = (value: string): Result<Email, EmailError> => {
  if (!EMAIL_REGEX.test(value)) return Result.err({ kind: 'invalidFormat' })
  return Result.ok(value as Email)
}
```

### Class

A class whose methods are its operators. See [Class units](#class-units).

### Schema

A validation schema, such as a Zod schema, still counts as a unit. The schema checks data
while the code runs, and the type is worked out from the schema. Both live in the `Unit`
block, and the schema may be exported next to the type.

Prefer a constructor that parses with the schema and returns a `Result`. Code using the unit
then does not need to know which schema library is used.

```ts
// --- Unit ---

export const SignUpRequestSchema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
})

export type SignUpRequest = z.infer<typeof SignUpRequestSchema>

// --- Constructors ---

export const parseSignUpRequest = (value: unknown): Result<SignUpRequest, SignUpRequestError> => {
  const parsed = SignUpRequestSchema.safeParse(value)
  if (!parsed.success) return Result.err({ kind: 'invalid', issues: parsed.error.issues })
  return Result.ok(parsed.data)
}
```

---

## Operators

Every exported function of a unit is one of three operators.

| Operator | Parameters | Return value | Type signature | Usage |
|---|---|---|---|---|
| Constructor | Anything except the unit | The unit, optionally wrapped in a generic type | `(...params) => U` or `(...params) => W<U>` | Create or produce the unit |
| Selector | The unit first, other parameters after | A derived value, never the unit | `(unit: U, ...params) => V` or `Record<U, V>` | Query the unit |
| Transformer | The unit first, other parameters after | The unit, optionally wrapped in a generic type | `(unit: U, ...params) => U` or `(unit: U, ...params) => W<U>` | Produce a changed unit |

`U` is the unit's type, `V` is any other type, and `W` is a generic wrapper such as
`Result`, `Option`, `Promise`, or `Array`. `...params` stands for zero or more parameters.

A tuple also counts as a generic wrapper. A reducer returning `[State, Command[]]` is a
transformer, since that return type is `Tuple2<State, Array<Command>>`.

An operator either asks a question about the unit or produces a changed unit, never both.
This idea is called command-query separation, or CQS.

### The unit is always the first parameter

Selectors and transformers take the unit as their first parameter. Every operator then has
the same shape, and it reads in the same order as a method call: first the thing, then the
arguments, like `user.updateEmail(email)`.

### The unit parameter is never wrapped

Constructors and transformers may return the unit wrapped in a generic type, such as
`Result<User, UserError>`. But the unit parameter of a selector or transformer is never
wrapped. To work on a wrapped unit, open the wrapper with its own operators, such as
`Option.map`, instead of making the operator accept the wrapper.

```ts
// ✅ DO
export const getFullName = (user: User): string => ...
export const updateEmail = (user: User, email: Email): Result<User, UserError> => ...

// ❌ DON'T
export const getFullName = (user: Option<User>): string => ...                         // wrapped unit parameter
export const updateEmail = (email: Email, user: User): Result<User, UserError> => ...  // unit is not first
```

### Class units

When a unit is a class, its methods are its operators. Every method already works on
`this`, which acts as a hidden first parameter, so the unit-first rule holds by itself.
Constructors are `static` methods that create the class. Transformers return a new object
instead of changing `this`. Methods are grouped in the same blocks as in any other unit.

```ts
// --- Unit ---

export class Money {
  private constructor(readonly amount: number, readonly currency: Currency) {}

  // --- Constructors ---

  static create(amount: number, currency: Currency): Result<Money, MoneyError> { ... }

  // --- Selectors ---

  isZero(): boolean { ... }

  // --- Transformers ---

  add(other: Money): Result<Money, MoneyError> { ... }
}
```

### `Record` as a selector

A `Record<U, V>` keyed by the unit is also a valid selector. It looks up a value for each
possible value of the unit, without a function. This works when the unit can be used as an
object key, such as a union of strings like `'admin' | 'member'`.

```ts
// --- Unit ---

export type UserRole = 'admin' | 'member'

// --- Selectors ---

export const USER_ROLE_LABEL: Record<UserRole, string> = {
  admin: 'Administrator',
  member: 'Member',
}
```

---

## Block structure

Every unit file follows this block structure:

```ts
// --- Unit ---

export type User = {
  id: UserId
  email: Email
  name: string
}

// --- Private ---

const isValidName = (name: string): boolean => name.trim().length > 0

// --- Constructors ---

export const createUser = (params: CreateUserParams): Result<User, UserError> => ...

// --- Selectors ---

export const getFullName = (user: User): string => ...
export const isEligible = (user: User): boolean => ...

// --- Transformers ---

export const updateEmail = (user: User, email: Email): Result<User, UserError> => ...
```

---

## Private block

Private items are helpers the operators use, which are not exported. When a unit has many
of them, part of it probably wants to be a unit of its own.

Other signs that a new unit should be pulled out:

- An operator's code gets too long
- One field of the unit is often worked on by itself

---

## Make invalid state impossible

Shape types so that wrong values cannot be written at all. When a type cannot express a
rule, the constructor checks it while the code runs.

Use discriminated unions instead of several `true`/`false` fields:

```ts
// ✅ DO
type UserStatus =
  | { kind: 'active' }
  | { kind: 'suspended'; reason: string }

// ❌ DON'T
type UserStatus = {
  isActive: boolean
  isSuspended: boolean
  suspensionReason?: string  // only meaningful when isSuspended is true
}
```

Use [branded types](#branded-type) for plain values that must not be mixed up:

```ts
// ✅ DO
const findUser = (id: UserId): Option<User> => ...

// ❌ DON'T
const findUser = (id: string): Option<User> => ...  // any string is accepted, even an email
```

Use constructor functions that return `Result` or `Option` instead of throwing:

```ts
// ✅ DO
export const createEmail = (value: string): Result<Email, EmailError> => {
  if (!EMAIL_REGEX.test(value)) return Result.err({ kind: 'invalidFormat' })
  return Result.ok(value as Email)
}

// ❌ DON'T
export const createEmail = (value: string): Email => {
  if (!EMAIL_REGEX.test(value)) throw new Error('Invalid email')
  return value as Email
}
```

---

## Avoid exceptions

Do not throw for errors you expect, or to jump around in the code. Return `Option` or
`Result` instead.

`Option<T>` is for a value that may be missing. `Result<T, E>` is for an operation that can
fail, and says why it failed. For async code, use `Promise<Option<T>>` or
`Promise<Result<T, E>>`.

Choosing between them is not strict. When in doubt, use `Result`. It always gives clearer
data, since it says what went wrong instead of only that something is missing.

Throwing is reserved for truly unexpected, unrecoverable situations.

---

## Purity and immutability

### In the core

Core units must be pure and immutable, with no exceptions. Immutable means a value never
changes after it is created. Pure means an operator gives the same result for the same
input, and does nothing else.

- No field is ever changed after the unit is created. Transformers always return a new one.
- Operators are pure functions. No reading or writing to the outside world, no changing
  values, no randomness, and no global state.
- `Promise` is allowed. It is only a value that arrives later, and does nothing by itself.

### In the shell

Shell units follow the same rules by default. They may break them when needed, for example
a unit that wraps a third-party SDK that keeps its own state, or an operator that has to
call a browser API.

When a shell unit breaks the rules, keep it contained:

- Only the operators that need to be impure or change values do. The rest stay pure.
- Business logic does not move into the shell unit to sit next to the impure code. It stays
  in the core.

---

## Stratified design

Units are stacked in layers, called strata (one layer is a stratum). This is called
stratified design. The lowest layers are small, simple units close to the language, such as
`Email`, `UserId`, and `Money`. Higher layers are built from lower ones. For example, `User`
uses `Email` and `UserId`, and `Order` uses `User` and `Money`.

A unit in a lower layer never depends on a unit in a higher layer.

### Use cases are at the top

A use case sits in the top layer. It is a very specific unit: its type is a function for one
operation, and its constructor puts together units and contracts from every layer below it.
Nothing in the core depends on a use case except another use case.

```
use cases               specific    fluid       tests are less valuable
  ^
Order
  ^
User
  ^
Email, UserId, Money
  ^
extensions, language    generic     brittle     tests are more valuable
```

### Bottom versus top

Code at the bottom is generic. Many units above use it, so it is brittle: a change there
spreads to everything that depends on it. Keep it stable, and change it with care.

Code at the top is specific. Few things depend on it, so it is fluid: it can change often,
as the product changes, without affecting much else.

For the same reason, unit tests are worth more at the bottom than at the top. A bug at the
bottom spreads to every unit that uses it, and a test there protects all of them. A test at
the top protects one operation, and is more likely to change along with it. This decides
where to spend testing effort, not the coverage target. See
[testing.md](./testing.md#coverage).

### Reaching too deep

When a unit or use case uses many operators from a much lower layer, a unit may be missing
in between. That missing unit would group those operators under one name, so the higher
layer can use it instead.

This is a hint, not a strict rule. Using a lower layer directly is allowed.

---

## Extensions

An extension adds operators to an existing unit without changing the unit's own file. It is
for a unit that belongs to someone else, outside the current scope:

- A type built into the language, such as `Array<T>` or `Date`, treated as a unit
- A polyfill or library type, such as `Option<T>` or `Result<T, E>`
- A unit from `common`
- In the shell, a unit from the core

A unit the current scope owns never needs an extension. Add the operator to the unit's own
file instead.

An extension file is named `{unit-name}.ext.ts`, after the unit it extends in kebab-case.
The `.ext` suffix tells it apart from the file that defines the unit. It follows the unit
block structure, without the `Unit` block, since the type is defined elsewhere. Its
operators follow the same rules as any other operator, with the extended unit as the first
parameter.

```
/extensions
  /array
    index.ts
    array.ext.ts    # extends Array<T>
  /user
    index.ts
    user.ext.ts     # extends the core User unit (shell only)
```

When one unit has many extensions, it is probably time for a new unit of your own instead.

---

## Testing

Every unit is tested through its exported operators. Core units should ideally reach 100%
coverage without mocks, and shell units at least 70%. See [testing.md](./testing.md) for
how tests are written.

---

## Summary

| Rule | Description |
|---|---|
| Abstraction barrier | Code outside the unit uses it only through its operators |
| Framework units | Components, hooks, contexts, and stores follow the framework, not these rules |
| Class units | Methods are operators, `this` is the implicit first parameter |
| One unit per file | Filename matches the type name in kebab-case |
| Exports | Only the unit's type and its operators |
| Functions live with their type | Operators live next to their type, no `utils/` or `helpers/` |
| Operators | Constructors, selectors, and transformers |
| Ask or change, never both | Selectors return other values, transformers return the unit |
| Unit parameter | Always first, never wrapped |
| Return value | Constructors and transformers may wrap the unit in a generic type |
| Block structure | Unit, Private, Constructors, Selectors, Transformers |
| Type | Custom type first, then union, branded, `class`, schema |
| Invalid state impossible | Discriminated unions, branded types, validating constructors |
| Avoid exceptions | `Option` and `Result` for expected failures |
| Purity and immutability | Required in the core, default in the shell with contained deviations |
| Stratified design | Lower layers never depend on higher layers, use cases at the top |
| Bottom versus top | Generic and brittle at the bottom, specific and fluid at the top |
| Reaching too deep | Many operators used from a much lower layer may mean a unit is missing |
| Extensions | Extend a unit the current scope does not own, in `{unit-name}.ext.ts` |
| Testing | Through exported operators, see [testing.md](./testing.md) |
