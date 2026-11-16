# TypeScript

Rules for writing TypeScript that is type-safe and consistent across the codebase.

---

## Primitive types, not wrapper types

Use the primitive types `string`, `number`, and `boolean`. Do not use their wrapper types
`String`, `Number`, and `Boolean`. The wrapper types are objects, so they behave in
surprising ways when you compare or check them.

```ts
// ✅ DO

const name: string = 'Deta'
const count: number = 42
const isActive: boolean = true

// ❌ DON'T

const name: String = 'Deta'
const count: Number = 42
const isActive: Boolean = true
```

---

## `T[]` over `Array<T>`

Write array types as `T[]`. It is shorter and easier to read.

The exception is an array type inside another generic type, such as `Option<...>`. There,
use `Array<T>`, because a `[]` at the end is easy to miss.

```ts
// ✅ DO

const names: string[] = []
const counts: number[] = []

type MaybeNames = Option<Array<string>>
const result: Result<Array<User>, Error>

// ❌ DON'T

const names: Array<string> = []

type MaybeNames = Option<string[]>
```

---

## `type` over `interface`

TypeScript has two ways to define a type: `type` and `interface`. They are almost the same.
The one real difference is that an `interface` can be declared again somewhere else, and
TypeScript merges the two declarations into one. This is called declaration merging.

Declaration merging is rarely needed. The usual case is adding fields to a global type that
a library or the environment defines. Most of the time it only causes surprises, because a
type can change from a file you are not looking at. A `type` cannot be merged, so what you
see is all there is.

```ts
// ✅ DO

type SearchHotelListResponse = {
  // ...
}

// ❌ DON'T

interface SearchHotelListResponse {
  // ...
}
```

---

## Constant object over `enum`

Use a constant object with `as const` instead of an `enum`. Both give you a fixed set of
named values. But an `enum` with number values has a trap: `Object.values` returns both its
names and its values, not just the values.

A constant object also keeps the value you use at runtime and the type you use in type
checks clearly apart, the same way the rest of the codebase does.

```ts
// ✅ DO

const STATUS_FLAGS = {
  ok: 'ok',
  created: 'created',
  clientError: 'clientError',
  serverError: 'serverError',
} as const

type StatusFlag = typeof STATUS_FLAGS[keyof typeof STATUS_FLAGS]
// Result: 'ok' | 'created' | 'clientError' | 'serverError'

// ❌ DON'T

enum StatusFlag {
  ok = 'ok',
  created = 'created',
  clientError = 'clientError',
  serverError = 'serverError',
}
```

The trap with number values:

```ts
enum StatusCode {
  success = 200,
  error = 400,
}

Object.values(StatusCode) // ["success", "error", 200, 400], not what you want

const STATUS_CODE = {
  success: 200,
  error: 400,
} as const

Object.values(STATUS_CODE) // [200, 400], correct
```

---

## Arrow function over traditional function

Write functions as arrow functions, not with the `function` keyword. A `function` has its
own `this`, which depends on how the function is called. That is a common source of bugs,
and most code never needs it.

Use the `function` keyword only when the code really needs its own `this`.

```ts
// ✅ DO

const reduce = (state: State, action: Action) => {
  // ...
}

// ✅ DO

// `this` is needed here
descriptor.value = async function (...args: unknown[]) {
  // ...
}

// ❌ DON'T

function reduce(state: State, action: Action) {
  // ...
}
```

---

## No more than 3 arguments

When a function needs more than 3 arguments, pass one object instead. Each value then has a
name at the call site, and the order no longer matters.

```ts
// ✅ DO

type QueryPayload = {
  url: string
  headers: Record<string, string>
  queryParams: Record<string, unknown>
  body: Record<string, unknown>
}

const query = (params: QueryPayload) => {
  // ...
}

// ❌ DON'T

const query = (
  url: string,
  headers: Record<string, string>,
  queryParams: Record<string, unknown>,
  body: Record<string, unknown>,
) => {
  // ...
}
```

---

## Classes should be immutable

Reach for functions first. Use a class only when chaining its methods reads much better than
nesting function calls. Good examples are `Result` and `Option`, where
`result.map(...).unwrapOr(...)` reads better than `unwrapOr(map(result, ...), ...)`.

A class must never change after it is created. Mark its properties `readonly`. A method that
would change the object returns a new object instead.

```ts
// ✅ DO

class App implements Interactor {
  constructor(readonly config: Config) {}

  // Returns a new instance instead of changing this one
  combineConfig(newConfig: Config) {
    return new App(this.config.combine(newConfig))
  }

  interact() {
    // ...
  }
}

// ❌ DON'T

class App {
  constructor(private config: Config) {}

  combineConfig(newConfig: Config) {
    this.config = this.config.combine(newConfig) // changes this object
  }
}
```

---

## Prefer composition over inheritance

Do not extend a class that has real code in it. When a child class extends a parent, the two
become tightly tied together. A change in the parent can break the child, and to understand
the child you have to read the parent too.

Instead, build the class out of other objects it receives, which is called composition.

Extending an **abstract class** is fine. An abstract class has no code of its own to
inherit. It only lists the methods a class must have, so extending it is a promise to
provide them.

```ts
// ✅ DO

abstract class Interactor {
  abstract interact(): void
}

class App extends Interactor {
  interact() {
    // ...
  }
}

// ✅ DO

// build behavior out of other objects instead of inheriting it
class App {
  constructor(
    readonly config: Config,
    readonly logger: Logger,
  ) {}
}

// ❌ DON'T

// extending a class that has real code in it
class SpecialApp extends App {
  // ...
}
```

---

## Prefer parsing over casting

A cast such as `as T` tells TypeScript to trust you, without checking anything. If you are
wrong, the error only shows up when the code runs. So use `as T` only when the value has
already been checked, and you know more than TypeScript does.

For a value whose type you truly do not know, use `unknown`, not `any`. `unknown` makes you
check the value before you use it, which is what parsing is. `any` turns type checking off
for that value, so avoid it.

```ts
// ✅ DO

const parseLocation = (value: string) => {
  if (LOCATIONS.map(String).includes(value)) {
    // Safe to cast here, already checked above
    return Option.some(value as Location)
  }
  return Option.none()
}

// ✅ DO

// use unknown for truly unknown values
const handleError = (error: unknown) => {
  if (error instanceof Error) {
    // Now safe to use
    console.error(error.message)
  }
}

// ❌ DON'T

const location = request.data.location as Location // not checked

// 🚫 NEVER

const location = request as unknown as Location // double cast
const handleError = (error: any) => { ... } // any turns type checking off
```

You can also parse with a Zod schema. The type then comes straight from the schema, so the
two never disagree:

```ts
// ✅ DO

const GetAllPaymentMethodsRequestSchema = z.object({
  amount: z.number(),
  bankId: z.string(),
})

type GetAllPaymentMethodsRequest = z.infer<typeof GetAllPaymentMethodsRequestSchema>

GetAllPaymentMethodsRequestSchema.safeParse(unknownData)
```

---

## Let TypeScript work out the types

TypeScript can often work out a type from the value on its own. This is called type
inference. Write a type yourself only when TypeScript gets it wrong. Extra type annotations
add noise and repeat what is already known.

Check the type TypeScript worked out first. If it is right, leave it. If not, write the type
yourself.

```ts
// ✅ DO

// TypeScript gets this right, no annotation needed
const validPaymentMethods = paymentMethods.filter(method => method.isActive)

// ✅ DO

// TypeScript gets this wrong, so the type is written out
// without it, TypeScript treats [] as never[]
const [checkedIds, setCheckedIds] = useState<Array<number>>([])

// ❌ DON'T

// the annotation repeats what TypeScript already knows
const validPaymentMethods: Array<PaymentMethod> = paymentMethods.filter(
  (method: PaymentMethod) => method.isActive
)
```

---

## Edge cases

These rules may be broken at the **edge of the codebase**, where a third party leaves no
other choice. For example, a library that requires extending one of its classes, or an
external API that forces the use of `any`. Break the rule only right at that edge. Once the
data moves further in, the rules apply as usual.

---

## Summary

| Rule | Do | Don't |
|---|---|---|
| Primitive types | `string`, `number`, `boolean` | `String`, `Number`, `Boolean` |
| Array types | `T[]` in general, `Array<T>` inside generics | `Array<T>` everywhere |
| Type vs interface | Use `type` | Use `interface` |
| Constant object vs enum | Use constant object with `as const` | Use `enum` |
| Arrow vs traditional function | Use arrow function | Use `function` unless `this` is needed |
| Number of arguments | 3 or fewer, one object beyond that | More than 3 arguments in a row |
| Classes | Immutable, `readonly` properties, return new instances | Properties changed after creation |
| Inheritance | Extend abstract classes only | Extend classes that have real code |
| Casting | Parse and check first, cast only after | Unchecked `as T`, double cast |
| `any` vs `unknown` | Use `unknown` for unknown values | Use `any` |
| Type inference | Let TypeScript work out the type when it gets it right | Write every type out |
