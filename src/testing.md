# Testing

This document covers how unit tests are written and how much of the code they must cover.

Examples use the Vitest and Jest API (`describe`, `it`, `expect`). Any test runner with the
same shape works.

---

## Coverage

| Code | Target |
|---|---|
| `core` and `polyfill` packages | Ideally 100% |
| Apps, and `shell`, `client`, and `server` packages | At least 70% |
| `tooling` packages | No target |

Reaching 100% in the core is easy, because everything there is pure and immutable. A test
gives an operator its input and checks its output. There are no mocks, no setup, and no
cleanup.

The target is the same for every layer, but the effort is not. Spend the most testing effort
on the bottom layers, where code is generic and a bug spreads to every unit above it. Test
the bottom thoroughly first, including unusual inputs, then cover the top. See
[stratified design](./architecture-unit.md#bottom-versus-top).

---

## File placement and naming

A test file lives next to the file it tests and is named after it, with `.test` before the
extension.

```
/units
  /user
    index.ts
    user.ts
    user.test.ts
/extensions
  /array
    index.ts
    array.ext.ts
    array.ext.test.ts
/components
  /auth-error-panel
    index.ts
    auth-error-panel.tsx
    auth-error-panel.test.tsx
```

---

## Test through the abstraction barrier

Test a unit only through its exported operators. Private items get covered by the operators
that use them. Never export something just so you can test it.

If a private item is hard to cover through the operators, it probably should be its own unit.

---

## Structure

Each test file has one `describe` at the top, named after the unit. Inside it, each operator
gets its own `describe`, named after the operator. Each `it` covers one behavior.

```ts
describe('User', () => {
  describe('updateEmail', () => {
    it('returns the user with the new email', () => { ... })
    it('fails when the user is suspended', () => { ... })
  })

  describe('getFullName', () => {
    it('joins the first and last name with a space', () => { ... })
  })
})
```

---

## Test names

An `it` name describes the behavior in the present tense, so that `it` and the name read as
one sentence. Do not start with "should".

```ts
// ✅ DO
it('returns none when the list is empty', () => { ... })
it('fails when the email has no domain', () => { ... })

// ❌ DON'T
it('should return none', () => { ... })   // "should" adds nothing
it('works', () => { ... })                // does not say what behavior
it('updateEmail', () => { ... })          // names the operator, not the behavior
```

---

## Arrange, act, assert

Each test has three parts, in this order, with a blank line between them:

1. **Arrange**: set up the input.
2. **Act**: call the operator you are testing, once.
3. **Assert**: check the result.

```ts
it('returns the user with the new email', () => {
  const user = makeUser()
  const email = makeEmail('new@example.com')

  const result = updateEmail(user, email)

  expect(result).toEqual(Result.ok({ ...user, email }))
})
```

---

## No logic in tests

Tests contain no `if`, no loops, and no `try`/`catch`. A test with logic can be wrong
itself. When the same behavior needs several inputs, use `it.each`.

```ts
// ✅ DO
it.each([
  ['missing domain', 'user@'],
  ['missing at sign', 'user.example.com'],
])('fails when the email has a %s', (_, value) => {
  expect(createEmail(value).isErr()).toBe(true)
})

// ❌ DON'T
it('fails for invalid emails', () => {
  for (const value of ['user@', 'user.example.com']) {
    expect(createEmail(value).isErr()).toBe(true)
  }
})
```

---

## Test data

Build test data with the unit's own constructors where you can. Then a test never uses a
unit in an invalid state.

When many tests need a valid unit, write a helper function named `make{Unit}`, called a
fixture. It returns a valid unit, and lets a test replace any field it cares about. Keep it
in the test file. When several test files share it, put it in `{unit-name}.fixture.ts` next
to the unit.

```ts
const makeUser = (overrides: Partial<CreateUserParams> = {}): User =>
  createUser({ id: 'user-1', email: 'user@example.com', name: 'Deta', ...overrides }).unwrap()
```

---

## Assert on values

Check what an operator returns, not how it got there. Compare whole values with `toEqual`
instead of checking fields one by one. For `Result` and `Option`, check which variant it is
and what it holds.

---

## Predictable tests

A test gives the same result every time it runs. It never depends on the current time,
random numbers, the network, or the order the tests run in. In the core, these things
already come in as parameters. In the shell, pass them in through deps, so a test can give
fixed values.

---

## Mocking

### In the core

Never mock in the core. A mock is a fake that replaces real code, usually made with a
mocking library. A use case receives its contracts through its deps, so a test can pass plain
functions in their place. No mocking library is needed.

```ts
describe('SendWelcomeEmail', () => {
  it('fails when the user does not exist', async () => {
    const sendWelcomeEmail = createSendWelcomeEmail({
      findUserById: async () => Option.none(),
      // ...
    })

    const result = await sendWelcomeEmail({ userId })

    expect(result.isErr()).toBe(true)
  })
})
```

### In the shell

Mocking is allowed when the code talks to something that cannot run in a test, such as a
third-party SDK or a browser API. Use it sparingly.

- Prefer passing plain functions through deps, as in the core.
- Mock only where your code meets the outside world. Never mock the code you are testing, the
  core, or other units of your own.

---

## Testing framework units

Framework units, such as components and hooks, have their own test rules. Each test file has
one `describe` at the top, named after the component or hook.

Reducers are not framework units. They are pure transformers, so test them like any other
unit: give a state and an action, and check the state and commands that come back.

### Presentational components

A presentational component gets everything through props and shows it. Test it like a pure
function: give it props, then check what it renders and which `on` props it calls. Do not
check its internal state or which hooks it called.

```tsx
describe('AuthErrorPanel', () => {
  it('shows the error message', () => {
    render(<AuthErrorPanel error={{ kind: 'invalidCredentials' }} onRetry={() => {}} />)

    expect(screen.getByText('Invalid email or password')).toBeVisible()
  })
})
```

### Container components

A container component connects presentational components to the store and use cases. A page
view is one. It should hold almost no logic, so one test is enough: render it with its
providers and check that it renders.

### Hooks

Hooks can get complicated, so keep them thin. Move as much logic as you can into units, where
it is tested as pure operators. What is left in the hook is only the connecting code, which
needs just a few tests.

Effect hooks (`useXEffect`) are tested by passing use cases made from plain functions to the
use case provider, and checking the actions that get dispatched.

If a hook needs many tests, it holds logic that belongs in a unit.

### Server handlers

A handler is like a container component, with almost no logic. Test each one by passing it
use cases made from plain functions, with one test for each kind of result: a parse failure,
a success, and an error. Parsing and error mapping live in DTO units and error extensions,
which are tested as pure operators. See
[architecture-shell-server.md](./architecture-shell-server.md#testing).

Message handlers in a consumer app and jobs in a cron app follow the same rule. See
[architecture-shell-consumer.md](./architecture-shell-consumer.md#testing) and
[architecture-shell-cron.md](./architecture-shell-cron.md#testing).

---

## Summary

| Rule | Description |
|---|---|
| Coverage | Core and polyfill ideally 100%, shell at least 70% |
| Testing effort | Most at the bottom layers, same target everywhere |
| Placement | `{file-name}.test.ts` next to the file under test |
| Abstraction barrier | Test through exported operators only |
| Structure | `describe` per unit, nested `describe` per operator, `it` per behavior |
| Test names | Present tense behavior, no "should" |
| Arrange, act, assert | Three parts, one act per test |
| No logic | No `if`, loops, or `try`/`catch`, use `it.each` |
| Test data | Built with constructors, shared through `make{Unit}` fixtures |
| Assertions | On returned values, whole values with `toEqual` |
| Predictable tests | No real time, randomness, network, or order dependence |
| Mocking | Never in the core, sparingly and only at the boundary in the shell |
| Presentational components | Tested like pure functions, props in, rendered output out |
| Container components | One test case that renders them with their providers |
| Hooks | Kept thin, logic extracted into units, few tests for the wiring |
| Server handlers | One test per kind of result, use cases built from plain functions |
