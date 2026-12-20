# React

Rules for writing React code that is consistent and easy to maintain. For how a React app is
structured as a whole, see [Architecture: UI Shell](./architecture-shell-ui.md).

---

## Naming

Components and contexts use `PascalCase`. Hooks use `camelCase` and start with `use`.

```tsx
// ✅ DO

const PrimaryButton = () => { ... }

const UserContext = createContext(...)
const UserProvider = ({ children }: PropsWithChildren) => { ... }
const useUser = () => { ... }

const useCountdown = (targetDate: string) => { ... }

// ❌ DON'T

const primaryButton = () => { ... }     // not PascalCase
const userContext = createContext(...)   // not PascalCase
const UseCountdown = () => { ... }      // not camelCase
const countdown = () => { ... }         // missing use prefix
```

---

## Keep state in one place

Keep state in one central place, such as a store, instead of spread across components. The
logic that changes state and reads from it can then live in plain functions outside the
components, where it is easy to test and reuse.

Any state library will do. What matters is that the state lives in one place, not in many
separate `useState` calls.

Local state with `useState` is allowed when a component is fully on its own and nothing else
needs the state. Use it rarely. The more local state there is, the more often it falls out of
step with the central state.

Some state already has a home outside React, such as URL query parameters, the route, and
local storage. Read from those directly instead of copying them into React state, so there
are not two copies to keep in step. Parse what you read into a unit before using it, since
it comes from outside the app. See [Parse at the edge](./architecture.md#parse-at-the-edge).

```tsx
// ✅ DO

const SomeComponent = () => {
  const { dispatch, select } = useCentralizedState()

  const data = select(getSomeComponentData)

  const handleClick = () => {
    dispatch(doSomething())
  }

  return (
    // JSX...
  )
}

// ❌ DON'T

const SomeComponent = () => {
  const [data, setData] = useState(...)
  const [otherData, setOtherData] = useState(...)
  const [moreData, setMoreData] = useState(...)

  const handleClick = () => {
    setData(...)
    setOtherData(...)
    setMoreData(...)
  }

  return (
    // JSX...
  )
}
```

---

## Context should have a provider and a usage hook

Never export a context object for other code to read with `useContext`. Wrap it in a
provider component and a hook that reads it. The context object then stays hidden, and the
code using it only sees a simple provider and hook that do not change when the inside does.

Name them like this:

- Context object: `XContext`, not exported
- Provider component: `XProvider`, exported
- Usage hook: `useX`, exported

```tsx
// ✅ DO

type UserContextValue = {
  user: User
  logout: () => void
}

const UserContext = createContext<UserContextValue | null>(null)

export const UserProvider = ({ children }: PropsWithChildren) => {
  const [user, setUser] = useState<User>(...)

  const logout = () => { ... }

  return (
    <UserContext.Provider value={{ user, logout }}>
      {children}
    </UserContext.Provider>
  )
}

export const useUser = (): UserContextValue => {
  const context = useContext(UserContext)
  if (context === null) throw new Error('useUser must be used within UserProvider')
  return context
}

// ❌ DON'T

export const UserContext = createContext<UserContextValue | null>(null)

// Every component now has to call useContext(UserContext) itself
const SomeComponent = () => {
  const context = useContext(UserContext)
  // ...
}
```

---

## Keep infrastructure out of React

Infrastructure means the tools that talk to the outside world, such as API clients, storage,
and third-party SDKs. It is built once when the app starts, outside React. React code only
reaches it through use cases, which are passed in through a context. Components then do not
depend on how data is fetched or saved, which also makes them easier to test.

Sometimes a piece of infrastructure has to be inside React, such as a third-party SDK whose
React tools need the SDK object. Only then, wrap it in a context first, with a provider and a
usage hook like any other context. Never import it directly in components or hooks.

```tsx
// ✅ DO

// Infrastructure stays outside React. Only use cases are passed in.
const useLoginEffect = () => {
  const { login } = useAuthUseCase()
  // ...
}

// ✅ DO

// Only when infrastructure has to be inside React, wrap it in a context first
const AnalyticsContext = createContext<AnalyticsClient | null>(null)

type AnalyticsProviderProps = PropsWithChildren<{ client: AnalyticsClient }>

export const AnalyticsProvider = ({ client, children }: AnalyticsProviderProps) => (
  <AnalyticsContext.Provider value={client}>
    {children}
  </AnalyticsContext.Provider>
)

export const useAnalytics = (): AnalyticsClient => {
  const context = useContext(AnalyticsContext)
  if (context === null) throw new Error('useAnalytics must be used within AnalyticsProvider')
  return context
}

// ❌ DON'T

import { apiClient } from '@/infrastructure/apiClient'

const useUserData = () => {
  // Tied directly to the API client
  return apiClient.getUser()
}
```

---

## Avoid `useEffect`

People often reach for `useEffect` to update one piece of state when another changes. That
usually means the state is shaped wrong. Instead, calculate the value from the state you
already have, or change the state where the change starts.

Use `useEffect` only to keep React in step with something outside React, such as a browser
API, a WebSocket, or a third-party library.

When you catch yourself writing `useEffect` to copy state into other state, stop and ask:
can I calculate this instead? Can I change it where the change starts?

See [You Might Not Need an Effect](https://react.dev/learn/you-might-not-need-an-effect) for
more.

```tsx
// ✅ DO

// Calculated from existing state, no effect needed
const fullName = `${firstName} ${lastName}`

// ✅ DO

// Keeping in step with something outside React is a good use of useEffect
useEffect(() => {
  const socket = new WebSocket(url)
  socket.onmessage = (event) => { ... }
  return () => socket.close()
}, [url])

// ❌ DON'T

// Copying state into other state
useEffect(() => {
  setFullName(`${firstName} ${lastName}`)
}, [firstName, lastName])
```

---

## Prefer a new component over a render function

Do not write functions that return JSX inside a component. JSX is already harder to read
than plain TypeScript, and render functions scattered through a component make it worse.

When a piece of JSX is worth pulling out, make it a real component, not a function inside
another one.

The [React documentation](https://react.dev/learn/your-first-component#nesting-and-organizing-components)
warns about this too.

```tsx
// ✅ DO

const SomeComponent = () => (
  <div>
    <SubComponent />
  </div>
)

const SubComponent = () => (
  <p>SubComponent</p>
)

// ❌ DON'T

const SomeComponent = () => {
  const renderSubComponent = () => (
    <p>SubComponent</p>
  )

  return (
    <div>
      {renderSubComponent()}
    </div>
  )
}
```

---

## Keep components and hooks simple

Components and hooks should not hold many `if`s, loops, or data changes. When the logic in
a component or hook grows, move it into plain functions, such as the operators of a unit.

React code is for showing things on screen and connecting the pieces. Heavy calculations and
business rules belong elsewhere.

```tsx
// ✅ DO

// Logic moved into a plain function
const buildChartData = (transactions: Transaction[]): ChartData => {
  // complex transformation here
}

const TransactionChart = ({ transactions }: Props) => {
  const chartData = buildChartData(transactions)
  return <Chart data={chartData} />
}

// ❌ DON'T

const TransactionChart = ({ transactions }: Props) => {
  const chartData = transactions
    .filter(t => ...)
    .reduce((acc, t) => {
      // many lines of transformation...
    }, {})

  return <Chart data={chartData} />
}
```

---

## Start event props with `on`

Props that are called when something happens start with `on`. HTML does the same, with
`onClick` and `onChange`, and it makes event props easy to tell apart from data props.

```tsx
// ✅ DO

type SpecialInputProps = {
  value: string
  onChange: (value: string) => void
  onSubmit: (value: string) => void
  onBlur: () => void
}

// ❌ DON'T

type SpecialInputProps = {
  setValue: (value: string) => void    // does not start with on
  whenSubmitted: (value: string) => void
  blur: () => void
}
```

---

## Start event handler functions with `handle`

Functions that respond to an event start with `handle`. The prop says what can happen, such
as `onChange`. The function says what to do about it, such as `handleChange`. The two names
then never get mixed up.

```tsx
// ✅ DO

const SpecialInput = ({ value, onChange, onSubmit, onBlur }: SpecialInputProps) => {
  const handleChange = (e: ChangeEvent<HTMLInputElement>) => onChange(e.target.value)
  const handleSubmit = () => onSubmit(value)

  return <input value={value} onChange={handleChange} onBlur={onBlur} />
}

// ❌ DON'T

const SpecialInput = ({ value, onChange, onSubmit, onBlur }: SpecialInputProps) => {
  const change = (e: ChangeEvent<HTMLInputElement>) => onChange(e.target.value)
  const submit = () => onSubmit(value)

  return <input value={value} onChange={change} onBlur={onBlur} />
}
```

---

## Do not use `FC<Props>`

Do not type components with `React.FC`, `React.FunctionComponent`, or `FunctionComponent`.
They add an extra layer for no gain, and no other function in the codebase is typed that way.

Type the props parameter directly instead. It is clearer, matches every other function, and
avoids the hidden `children` prop that `FC` added before React 18.

```tsx
// ✅ DO

type ButtonProps = {
  label: string
  onClick: () => void
}

const Button = ({ label, onClick }: ButtonProps) => (
  <button onClick={onClick}>{label}</button>
)

// ❌ DON'T

const Button: React.FC<ButtonProps> = ({ label, onClick }) => (
  <button onClick={onClick}>{label}</button>
)
```

---

## Edge cases

These rules may be broken when a third-party library needs its own patterns. For example,
some animation or form libraries have their own way of writing components or hooks. Break
the rule only in the code that connects to the library. Everywhere else, the rules apply as
usual.

---

## Summary

| Rule | Do | Don't |
|---|---|---|
| Component naming | `PascalCase` | `camelCase` or `MACRO_CASE` |
| Hook naming | `camelCase` with `use` prefix | Missing prefix or `PascalCase` |
| State | Keep in one place, local state rarely | Many separate `useState` calls |
| Context | Provider and usage hook, hidden context object | Export the context object |
| Infrastructure | Keep outside React, wrap in a context only when it has to be inside | Import infrastructure directly |
| `useEffect` | Keep in step with things outside React only | Copy state into other state |
| Sub-components | Pull out as real components | Render functions inside a component |
| Component logic | Move into plain functions | Heavy logic inside the component |
| Event props | Start with `on` | Other prefixes or no prefix |
| Event handler functions | Start with `handle` | Other prefixes or no prefix |
| Component typing | Type the props parameter directly | Use `FC<Props>` or `FunctionComponent<Props>` |
