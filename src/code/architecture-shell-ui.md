# Architecture: UI Shell

This document covers the structure and rules for the UI Shell. The shell calls the core
through use cases, implements contracts, and shows the UI. It holds no business logic.

The UI shell is not tied to any UI framework. The examples use React, but every idea here,
such as state, actions, commands, stores, use case providers, and containers, works in any
UI framework, such as Vue, Svelte, or Solid. Use that framework's own tools for each idea:

| Idea | In React | In other frameworks |
|---|---|---|
| Use case provider | React Context | The framework's way of passing values down, such as Vue `provide`/`inject` or Svelte context |
| Page error boundary | An error boundary component | The framework's error catching, such as Vue `onErrorCaptured` or Svelte `<svelte:boundary>` |
| Hooks | Hooks | The framework's reusable logic, such as Vue composables |

Components, hooks, and the like follow the best practices of the framework in use. For
React, see [react.md](./react.md).

---

## Overview

The UI shell is responsible for three things:

1. Implementing contracts defined by the core
2. Connecting contracts and use cases once, at startup, outside the UI framework
3. Showing the UI and handling what users do. This follows a simple loop: the user does
   something, which becomes an **action**. A function called the reducer turns the action
   into new **state**, and may also ask for a **command**, which is a job that needs the
   outside world, such as saving data.

The shell may call core unit operators directly, including constructors and transformers.
They are pure and immutable, so calling them has no side effects. Operations that need the
outside world, such as fetching or saving data, go through use cases.

---

## Opinionated frameworks

Some UI frameworks decide where files go and how the app is put together. For example,
Next.js, Nuxt, and SvelteKit turn folders into routes, and some frameworks have no `main.tsx`
for you to write. When you use such a framework, follow it. But keep the framework's files
thin, so the architecture still holds:

- Framework files only connect the framework to our code. They hold no logic. For example, a
  Next.js `page.tsx` only shows the page from our module.
- The core never changes for a framework. Use cases and contracts stay plain functions, with
  no framework imports.
- When the framework already does a job this document describes, let the framework do it.
  The rule behind the job still applies:
  - Routing by folders replaces `module-name-routes.ts`, and the framework's own code
    splitting replaces lazy loading.
  - A built-in error page per route, such as Next.js `error.tsx`, can be the page error
    boundary. Every page still needs one.
  - Without a `main.tsx`, contracts and use cases are still built once, in a single setup
    file that the framework files import.

The rest of this document describes the setup for frameworks that do not decide these
things, including the directory structure.

---

## Directory structure

A UI shell is a client app in `apps/`. Code shared with other client apps goes in a
`client` package, and code shared with server apps goes in a `shell` package. See
[architecture-repository.md](./architecture-repository.md).

```
/apps/web/src
  main.tsx             # entry point, builds config, contracts, use cases, and router, renders the app
  /common              # optional, shared across all modules
    /units             # e.g. Config, Loadable
  /module-name
    /pages
      /login
        /units         # page-scoped units
          login-state.ts
          login-action.ts
          login-command.ts
        /extensions    # page-scoped extensions
        /hooks         # page-scoped hooks
          use-login-effect.ts
        /components    # page-scoped presentational components
        /containers    # page-scoped container components
        /subpages      # page-scoped subpages, such as modals and panels
        index.tsx      # sets up the page: providers, error boundary, anything else needed
        login.tsx      # page view component
        login-store.ts # createStore call for this page
        login-styles.ts
    /subpages          # module-scoped subpages
    /components        # module-scoped presentational components
      /auth-error-panel
        index.ts
        auth-error-panel.tsx
        auth-error-panel-styles.ts
    /contexts          # module-scoped contexts and use case providers
    /contracts         # shell implementations of core contracts
      /find-user-by-id
        index.ts
        find-user-by-id.http.ts
        find-user-by-id-deps.http.ts
    /units             # module-scoped units
    /extensions        # module-scoped extensions
    /hooks             # module-scoped hooks
    module-name-contracts.ts   # all contract implementations of the module
    module-name-use-cases.ts   # all use cases of the module
    module-name-routes.ts
    module-name-store.ts  # only when necessary
    index.ts
```

Each level (page, module, global) has its own scope for units, extensions, hooks, and
components. A page-scoped unit is not accessible outside that page. A module-scoped unit
is not accessible outside that module.

---

## Shell units

Units in the shell follow the rules in [architecture-unit.md](./architecture-unit.md). Unlike
core units, they may break the purity and immutability rules when needed, for example a unit
that wraps a third-party SDK that keeps its own state. Keep it contained to the operators
that need it.

Shell extensions may extend core units, for example to add display formatting to the core
`User` unit.

---

## Page-level units

Pages have their own units, which follow the same one-unit-per-file rule and the same block
structure as core units. These units describe the state, actions, and commands of that page.
They have no reason to break the purity and immutability rules, so they stay pure.

The reducer is a transformer on `LoginState`. It lives in `login-state.ts`, not in the store
file. It returns a pair, a tuple of the new state and a list of commands. A tuple counts as a
wrapper around the unit, like `Result` does.

```ts
// login-state.ts

// --- Unit ---

export type LoginState = {
  email: string
  password: string
  status: LoginStatus
}

// --- Constructors ---

export const createLoginState = (): LoginState => ({
  email: '',
  password: '',
  status: { kind: 'idle' },
})

// --- Selectors ---

export const isSubmitting = (state: LoginState): boolean =>
  state.status.kind === 'submitting'

// --- Transformers ---

export const loginReducer = (
  state: LoginState,
  action: LoginAction,
): [LoginState, LoginCommand[]] => {
  switch (action.kind) {
    case 'emailChanged':
      return [{ ...state, email: action.value }, []]
    case 'submitPressed':
      return [
        { ...state, status: { kind: 'submitting' } },
        [{ kind: 'submitLogin', email: state.email, password: state.password }],
      ]
    // ...
  }
}
```

```ts
// login-action.ts

// --- Unit ---

export type LoginAction =
  | { kind: 'emailChanged'; value: string }
  | { kind: 'passwordChanged'; value: string }
  | { kind: 'submitPressed' }
  | { kind: 'loginSucceeded'; user: User }
  | { kind: 'loginFailed'; error: AuthError }
```

```ts
// login-command.ts

// --- Unit ---

export type LoginCommand =
  | { kind: 'submitLogin'; email: string; password: string }
```

---

## Store

A store holds the state of a page. Each page gets its own, made with `createStore`, which
takes the page reducer and returns everything React needs to use it. The result is split
into separate names, so other files can import each one directly instead of writing
`store.something`.

A store belongs to one page by default. A store for a whole module or the whole app is
allowed when pages really need to share state. A [subpage](#subpages) has its own store, the
same way as a page.

The store provider takes its first state in one of two ways:

- **`initialState`**, the first state, when nothing has to happen yet.
- **`init`**, a pair of the first state and the first commands, when work has to start as
  soon as the store is created, such as loading data. The pair comes from a constructor of the
  state unit, such as `initOrderDetail`. Never start that work in a `useEffect`.

```ts
// login-store.ts

const {
  StoreProvider: LoginStoreProvider,
  useStoreState: useLoginState,
  useStoreDispatcher: useLoginDispatcher,
  useCommandListener: useLoginCommandListener,
} = createStore(loginReducer)

export {
  LoginStoreProvider,
  useLoginState,
  useLoginDispatcher,
  useLoginCommandListener,
}
```

---

## Routes

Each module exposes a routes file that lazy loads pages. This keeps the initial bundle
small by only loading a page when it is navigated to. Route objects follow the router
library in use, so they are framework units, not units of our own.

```ts
// auth-routes.ts

const LoginPage = lazy(() => import('./pages/login'))
const RegisterPage = lazy(() => import('./pages/register'))

export const authRoutes: RouteObject[] = [
  { path: '/login', element: <LoginPage /> },
  { path: '/register', element: <RegisterPage /> },
]
```

At [initialization](#initialization), the routes of every module are collected into one
`routes` list, and the router is built from it. This keeps the full list of pages in the app
in one place, the same as routes in the
[server shell](./architecture-shell-server.md#routes).

---

## Page setup

`index.tsx` is where the page is set up. It puts the providers, the error boundary, and
anything else the page needs around the page view. No rendering logic lives here.

```tsx
// index.tsx

const LoginPage = () => (
  <PageErrorBoundary>
    <LoginStoreProvider initialState={createLoginState()} config={storeConfig}>
      <LoginView />
    </LoginStoreProvider>
  </PageErrorBoundary>
)

export default LoginPage
```

---

## Page error boundary

Every page must have an error boundary at its root, as the outermost component of its
`index.tsx`. This is mandatory.

Expected errors are values. They travel as `Result` and `Option`, and the page handles them
through actions. Throwing is only for truly unexpected situations that the code cannot
recover from, and the page error boundary is where those end up. Without it, one failing page
takes down the whole app.

The page error boundary must:

1. Catch every error that nothing inside the page handled
2. Report it, for example to logs or error monitoring
3. Render a fallback in place of the page, while the rest of the app keeps working

It never swallows an error silently.

A page error boundary only catches errors thrown while rendering. Errors thrown later, such
as in a command handler or an event handler, never reach it. See
[Unexpected errors](#unexpected-errors).

In React, error boundaries can only be class components. Use a library such as
`react-error-boundary`, or keep a single shared class component at this edge, for example
in `/common/components`.

---

## Page view

`login.tsx` is the actual page view component. It is a container component: it reads state
via selectors, dispatches actions, and calls `useXEffect` when the page has commands to
handle. As the page grows, move state selection into smaller leaf containers. See
[Container components](#container-components).

```tsx
// login.tsx

const LoginView = () => {
  useLoginEffect()

  const email = useLoginState(state => state.email)
  const dispatch = useLoginDispatcher()

  const handleEmailChange = (value: string) => dispatch({ kind: 'emailChanged', value })

  return (
    // JSX...
  )
}
```

---

## Command handling

When a page has commands, a hook named `useXEffect` connects each command to its use case. It
listens for commands and calls the right use case for each one. Not every page needs this
hook. Create it only when the page has commands to handle.

```ts
// use-login-effect.ts

const useLoginEffect = () => {
  const { login } = useAuthUseCase()
  const dispatch = useLoginDispatcher()

  useLoginCommandListener(async (command) => {
    switch (command.kind) {
      case 'submitLogin': {
        const result = await login({ email: command.email, password: command.password })
        result.match({
          ok: user => dispatch({ kind: 'loginSucceeded', user }),
          err: error => dispatch({ kind: 'loginFailed', error }),
        })
        break
      }
    }
  })
}
```

---

## Subpages

A subpage is a part of a page with its own state and actions, such as a modal, a panel, or a
drawer. It is built like a small page that lives inside a page.

Use a subpage only when the part has state and actions of its own. A part that only shows the
page's state and dispatches the page's actions is a
[container component](#container-components).

### Structure

A subpage has the same parts as a page: its own units for state, actions, and commands, with
the reducer in the state unit, its own store, a view, and a `useXEffect` hook when it has
commands. Its `index.tsx` sets it up, like a page's.

```
/pages
  /my-orders
    /subpages
      /cancel-order
        /units
          cancel-order-state.ts
          cancel-order-action.ts
          cancel-order-command.ts
        /hooks
          use-cancel-order-effect.ts
        /components
        /containers
        index.tsx            # sets up the subpage: store provider, error boundary from props
        cancel-order.tsx     # subpage view component
        cancel-order-store.ts
    index.tsx
    my-orders.tsx
    my-orders-store.ts
```

A subpage lives at the narrowest scope that covers every page using it, the same as
[components](#components):

| Scope | Location | Used by |
|---|---|---|
| Module | `/module-name/subpages` | Any page in the module |
| Page | `/module-name/pages/page-name/subpages` | Only that page |

Start at the page scope. Move a subpage up when a second page needs it.

### Opening and closing

The page decides whether a subpage is open, and with what input. That is part of the page's
state:

```ts
// my-orders-state.ts

export type MyOrdersState = {
  orders: Order[]
  subpage: MyOrdersSubpage
}

export type MyOrdersSubpage =
  | { kind: 'none' }
  | { kind: 'cancelOrder'; order: PlacedOrder }
```

The subpage's own state is created when it opens, from its input, and dropped when it closes.

### Input that loads later

Sometimes the page does not have the subpage's input yet when it opens the subpage, and has
to load it first. Then the page passes the input as a `Loadable`, a shell unit with three
variants. This is for subpages that are not navigable. A
[navigable subpage](#navigable-subpages) loads its own input.

```ts
// /common/units/loadable/loadable.ts

// --- Unit ---

export type Loadable<T, E> =
  | { kind: 'loading' }
  | { kind: 'success'; value: T }
  | { kind: 'failure'; error: E }
```

The page always does the loading, and the subpage never loads its own input. The subpage
shows each variant: something while it is loading, the failure as a value, like any other
expected error, and itself once it is a success. It creates its store only on `success`,
from the loaded value, so its state is still created from its input.

```ts
// my-orders-state.ts

export type MyOrdersSubpage =
  | { kind: 'none' }
  | { kind: 'cancelOrder'; order: PlacedOrder }
  | { kind: 'changeAddress'; addresses: Loadable<Address[], ListAddressesError> }
```

Here the cancel order subpage gets an order the page already has, while the change address
subpage gets addresses the page is still loading.

### Talking to the page

A subpage talks to its page only through props. It gets its input as props, and reports back
through `on` props, which the page turns into its own actions. A subpage never reads the
page's store, and the page never reads the subpage's store. This keeps both reducers pure, and
each can be tested without the other.

```tsx
// my-orders.tsx

const MyOrdersView = () => {
  useMyOrdersEffect()

  const subpage = useMyOrdersState(state => state.subpage)
  const dispatch = useMyOrdersDispatcher()

  return (
    <>
      <MyOrdersList />
      {subpage.kind === 'cancelOrder' && (
        <CancelOrderSubpage
          order={subpage.order}
          onCancelled={order => dispatch({ kind: 'orderCancelled', order })}
          onClosed={() => dispatch({ kind: 'subpageClosed' })}
          ErrorBoundary={MyOrdersSubpageErrorBoundary}
        />
      )}
    </>
  )
}
```

Reporting back to the page is a command of the subpage, handled in its `useXEffect` by calling
the `on` prop. The reducer stays pure, and decides when to report, like any other command. The
subpage view passes its `on` props to its `useXEffect`, and nothing else calls them.

```ts
// use-cancel-order-effect.ts

const useCancelOrderEffect = ({ onCancelled, onClosed }: CancelOrderEffectProps) => {
  const { cancelOrder } = useOrderUseCase()
  const dispatch = useCancelOrderDispatcher()

  useCancelOrderCommandListener(async (command) => {
    switch (command.kind) {
      case 'cancelOrder': {
        const result = await cancelOrder({ orderId: command.orderId })
        result.match({
          ok: order => dispatch({ kind: 'cancelSucceeded', order }),
          err: error => dispatch({ kind: 'cancelFailed', error }),
        })
        break
      }
      case 'reportCancelled': {
        onCancelled(command.order)
        break
      }
      case 'reportClosed': {
        onClosed()
        break
      }
    }
  })
}
```

### Navigable subpages

A subpage can have its own URL. Give it one when a person should be able to:

- link to it, or share it, such as an order detail drawer at `/orders/123`
- refresh the browser and land back in it
- close it with the back button

A short-lived part, such as a confirmation dialog, has no URL. Opening it from a link or after
a refresh would make no sense.

Being navigable is the page's choice. The subpage's `index.tsx` is the same either way: it
takes props. So one page can make a subpage navigable, and another can render it directly.

Everything about a navigable subpage stays in its own scope: its state, actions, commands,
and the loading of its own input. No page hands it input, so it loads it from its URL.

A navigable subpage adds two files, a **location** unit and a **route entry**:

```
/order
  /pages
    /my-orders
    /order-history
  /subpages
    /order-detail              # module scope: navigable from both pages
      /units
        order-detail-location.ts
        order-detail-state.ts
        order-detail-action.ts
        order-detail-command.ts
      /hooks
        use-order-detail-effect.ts
      /subpages                # its own subpages, navigable or not, the same way
      index.tsx                # the subpage: props in
      order-detail-route.tsx   # route entry: reads the URL, renders index.tsx
      order-detail.tsx
      order-detail-store.ts
  order-routes.ts
```

#### Routes

A navigable subpage is a child route of every page that makes it navigable, in the module's
[routes file](#routes). Define the child route once, and nest it under each page.

The routes file imports only entry files: the `index.tsx` of a page, and the route entry of a
navigable subpage. It never reaches further into a page or a subpage.

```tsx
// order-routes.ts

const MyOrdersPage = lazy(() => import('./pages/my-orders'))
const OrderHistoryPage = lazy(() => import('./pages/order-history'))
const OrderDetailRoute = lazy(() => import('./subpages/order-detail/order-detail-route'))

const orderDetailChild: RouteObject = { path: ':orderId', element: <OrderDetailRoute /> }

export const orderRoutes: RouteObject[] = [
  { path: '/orders', element: <MyOrdersPage />, children: [orderDetailChild] },
  { path: '/history', element: <OrderHistoryPage />, children: [orderDetailChild] },
]
```

#### The page

The page view marks where its child routes appear with an outlet. It passes the subpage's
`on` props and error boundary through the outlet, since the router renders the subpage, not
the page. The outlet's type, `OrderDetailOutlet`, belongs to the subpage. Import it with
`import type`, so the lazy route entry is not loaded early.

```tsx
// /pages/my-orders/my-orders.tsx

const MyOrdersView = () => {
  useMyOrdersEffect()
  const dispatch = useMyOrdersDispatcher()

  const orderDetail: OrderDetailOutlet = {
    onClosed: () => dispatch({ kind: 'orderDetailClosed' }),
    onOrderChanged: order => dispatch({ kind: 'orderChanged', order }),
    ErrorBoundary: MyOrdersSubpageErrorBoundary,
  }

  return (
    <>
      <MyOrdersList />
      <Outlet context={orderDetail} />
    </>
  )
}
```

The page opens and closes the subpage by navigating, relative to its own route. Navigation
is a command handled in the page's `useXEffect`, with no use case. The back button changes the
route too, and the router closes the subpage by itself.

```ts
// /pages/my-orders/units/my-orders-state.ts

case 'orderPressed':
  return [state, [{ kind: 'navigate', path: toOrderDetailPath({ orderId: action.orderId }) }]]
case 'orderDetailClosed':
  return [state, [{ kind: 'navigate', path: '.' }]]
```

#### Location

The location unit holds what the URL says about the subpage. It is the only code that knows
the names of the URL's parameters. The route entry reads the URL with its constructor, and
pages build the path with its selector, so neither builds or reads the URL by hand.

```ts
// /subpages/order-detail/units/order-detail-location.ts

// --- Unit ---

export type OrderDetailLocation = {
  orderId: OrderId
}

// --- Constructors ---

export const parseOrderDetailLocation = (params: RouteParams): Result<OrderDetailLocation, ParseError> => ...

// --- Selectors ---

export const toOrderDetailPath = (location: OrderDetailLocation): string => ...
```

The routes file still writes the pattern, such as `:orderId`. A [routes test](#testing) keeps
the two in step.

#### Route entry

The route entry is the only file that touches the router. It parses the URL, takes the
outlet's props, and renders the subpage. The `key` gives a fresh subpage, with a fresh store,
when the URL points to another order.

```tsx
// /subpages/order-detail/order-detail-route.tsx

export type OrderDetailOutlet = {
  onClosed: () => void
  onOrderChanged: (order: Order) => void
  ErrorBoundary?: ComponentType<PropsWithChildren>
}

const OrderDetailRoute = () => {
  const params = useParams()
  const outlet = useOutletContext<OrderDetailOutlet>()

  return (
    <OrderDetailSubpage
      key={params.orderId}
      location={parseOrderDetailLocation(params)}
      {...outlet}
    />
  )
}

export default OrderDetailRoute
```

#### Loading its own input

The subpage starts loading when its store is created, with an [init](#store) from its state
unit. There is no `useEffect`. A URL that does not parse is a `failure`, shown like any other
expected error.

```ts
// /subpages/order-detail/units/order-detail-state.ts

// --- Unit ---

export type OrderDetailState = {
  order: Loadable<Order, OrderDetailError>
}

// --- Constructors ---

export const initOrderDetail = (
  location: Result<OrderDetailLocation, ParseError>,
): [OrderDetailState, OrderDetailCommand[]] =>
  location.match({
    ok: ({ orderId }) => [{ order: { kind: 'loading' } }, [{ kind: 'loadOrder', orderId }]],
    err: error => [{ order: { kind: 'failure', error } }, []],
  })

// --- Transformers ---

export const orderDetailReducer = (
  state: OrderDetailState,
  action: OrderDetailAction,
): [OrderDetailState, OrderDetailCommand[]] => {
  switch (action.kind) {
    case 'orderLoaded':
      return [{ ...state, order: { kind: 'success', value: action.order } }, []]
    case 'orderLoadFailed':
      return [{ ...state, order: { kind: 'failure', error: action.error } }, []]
    case 'closePressed':
      return [state, [{ kind: 'reportClosed' }]]
    // ...
  }
}
```

```tsx
// /subpages/order-detail/index.tsx

export const OrderDetailSubpage = ({
  location,
  onClosed,
  onOrderChanged,
  ErrorBoundary = Fragment,
}: OrderDetailSubpageProps) => (
  <ErrorBoundary>
    <OrderDetailStoreProvider init={initOrderDetail(location)} config={storeConfig}>
      <OrderDetailView onClosed={onClosed} onOrderChanged={onOrderChanged} />
    </OrderDetailStoreProvider>
  </ErrorBoundary>
)
```

#### A subpage never navigates to its page

Closing, and any other way of leaving, goes back to the page through an `on` prop, as in
`closePressed` above. The page decides where to go. A subpage that navigates to its page
would have to know the page's URL, and could not be used by a second page.

### Subpage error boundary

A subpage takes an optional `ErrorBoundary` prop, and wraps itself in it in its `index.tsx`.
The page decides which one to pass:

- **Pass one** so that a crash replaces only the subpage, for example by closing the modal
  and showing a short message, while the rest of the page keeps working.
- **Leave it out** and the error reaches the [page error boundary](#page-error-boundary).

A subpage never picks its own error boundary. The same subpage can then be used by pages
that handle a crash differently. Whatever is passed follows the same rules as the page error
boundary: it catches, reports, renders a fallback, and never swallows an error silently.

```tsx
// /subpages/cancel-order/index.tsx

type CancelOrderSubpageProps = {
  order: PlacedOrder
  onCancelled: (order: CancelledOrder) => void
  onClosed: () => void
  ErrorBoundary?: ComponentType<PropsWithChildren>
}

export const CancelOrderSubpage = ({
  order,
  onCancelled,
  onClosed,
  ErrorBoundary = Fragment,
}: CancelOrderSubpageProps) => (
  <ErrorBoundary>
    <CancelOrderStoreProvider initialState={createCancelOrderState(order)} config={storeConfig}>
      <CancelOrderView onCancelled={onCancelled} onClosed={onClosed} />
    </CancelOrderStoreProvider>
  </ErrorBoundary>
)
```

---

## Configuration

Configuration, such as the API base URL, is read once at startup and parsed with a schema
into a `Config` unit, the same as in the
[server shell](./architecture-shell-server.md#configuration). It may come from build-time
environment variables, such as `import.meta.env`, or from a config file fetched at startup.
If it is invalid, the app shows a startup error instead of running half broken.

Nothing outside initialization reads `import.meta.env` or other configuration sources
directly. Whatever needs a configuration value receives it through deps.

Everything in a client app's configuration is visible to anyone who opens the app. Never put
secrets in it.

---

## Contract implementations

A contract implementation binds a contract defined in the core to something in the shell,
such as an API client, so that use cases can use it. It is not a use case.

Contract implementations live in `/contracts` at the module level. Each one is built by a
function that receives what it needs, its deps, the same way core use cases are.

The filename names the technology the implementation binds to, as
`{contract-name}.{tech}.ts`. The same goes for its deps file. For example,
`find-user-by-id.http.ts` implements `FindUserById` by calling an HTTP client. The tech is
written in kebab-case, such as `http`, `graphql`, `local-storage`, or `indexed-db`. This
makes the binding visible at a glance, and lets one contract have several implementations
side by side.

```
/contracts
  /find-user-by-id
    index.ts
    find-user-by-id.http.ts
    find-user-by-id-deps.http.ts
    find-user-by-id.local-storage.ts
    find-user-by-id-deps.local-storage.ts
```

```ts
// /contracts/find-user-by-id/find-user-by-id-deps.http.ts

type FindUserByIdDeps = {
  apiClient: ApiClient
}
```

```ts
// /contracts/find-user-by-id/find-user-by-id.http.ts

export const createFindUserById = (deps: FindUserByIdDeps): FindUserById =>
  async (request) => {
    const response = await deps.apiClient.get(`/users/${request.id}`)
    if (!response.ok) return Option.none()
    return Option.some(parseUser(response.data))
  }
```

This example returns an `Option`, which only says that no user came back. A `Result` would
also say why, such as the user not existing or the network failing. Both are allowed, but a
`Result` gives clearer data.

Contract implementations are never imported inside components or hooks. They only reach
use cases through initialization.

---

## Parse at the edge

Every piece of data that enters the UI is parsed into a unit where it enters, including
errors. See [architecture.md](./architecture.md#parse-at-the-edge) for the rule. In the UI
shell, data enters here:

| Data | Where it is parsed |
|---|---|
| API responses | In the contract implementation, before it returns |
| API errors | In the contract implementation, into one of our error units |
| Local storage, cookies, and other browser storage | In the contract implementation that reads it |
| WebSocket messages and third-party SDK callbacks | In the contract implementation or effect that receives them |
| URL, route, and query parameters | Where they are read, with a parse operator such as `parseOrderFilters` |
| Form input | When the form is submitted, in the page reducer, with a schema unit |
| Environment variables and config files | At startup, into the `Config` unit |

The contract implementation is the only place that knows what the backend sends. It turns
both the success data and the errors into units:

```ts
// /contracts/verify-credentials/verify-credentials.http.ts

export const createVerifyCredentials = (deps: VerifyCredentialsDeps): VerifyCredentials =>
  async (request) => {
    const response = await deps.apiClient.post('/sessions', request)

    if (response.status === 401) return Result.err({ kind: 'invalidCredentials' })
    if (!response.ok) return Result.err({ kind: 'unavailable' })

    return parseUser(response.data)
  }
```

From there, the error travels as a value. The use case returns it, the reducer stores the
error unit in state, and only the presentational component decides what text to show and how
to show it. Nothing turns the error into text before the component.

Form input is parsed in the reducer, since parsing is pure. When the form is valid, the
reducer issues a command with the parsed request. When it is not, it stores the parse errors
in state for the form to show.

---

## Module contracts and use cases

Each module centralizes its contract implementations in `module-name-contracts.ts`, and its
use cases in `module-name-use-cases.ts`. Both are units: a type listing everything the
module provides, and a constructor that builds it.

```ts
// auth-contracts.ts

// --- Unit ---

export type AuthContracts = {
  findUserById: FindUserById
}

// --- Constructors ---

export const createAuthContracts = (deps: AuthContractsDeps): AuthContracts => ({
  findUserById: createFindUserById({ apiClient: deps.apiClient }),
})
```

```ts
// auth-use-cases.ts

// --- Unit ---

export type AuthUseCases = {
  login: Login
  logout: Logout
}

// --- Constructors ---

export const createAuthUseCases = (contracts: AuthContracts): AuthUseCases => ({
  login: createLogin({ findUserById: contracts.findUserById }),
  logout: createLogout(),
})
```

---

## Initialization

Configuration, infrastructure, contracts, and use cases are built once, at initialization in
`main.tsx`, outside the UI framework. Components and hooks never build them, so
infrastructure such as API clients does not leak into them.

Initialization is also where modules are connected to each other. When a use case in one
module depends on a contract from another, it is passed in here.

```tsx
// main.tsx

const config = parseConfig(import.meta.env).unwrap()
const apiClient = createApiClient(config.apiBaseUrl)

const authContracts = createAuthContracts({ apiClient })
const authUseCases = createAuthUseCases(authContracts)

const routes: RouteObject[] = [
  ...authRoutes,
  ...orderRoutes,
]

const router = createBrowserRouter(routes)

createRoot(rootElement).render(
  <AuthUseCaseProvider useCases={authUseCases}>
    <RouterProvider router={router} />
  </AuthUseCaseProvider>
)
```

---

## Use case providers

Each module has one use case provider. It receives the use cases already built at startup and
makes them available to components and hooks. It never builds anything itself. The context
object stays inside the file and is never exported. Other code uses the hook the file
provides.

```tsx
// /contexts/auth-use-case-provider.tsx

const AuthUseCaseContext = createContext<AuthUseCases | null>(null)

type AuthUseCaseProviderProps = PropsWithChildren<{ useCases: AuthUseCases }>

export const AuthUseCaseProvider = ({ useCases, children }: AuthUseCaseProviderProps) => (
  <AuthUseCaseContext.Provider value={useCases}>
    {children}
  </AuthUseCaseContext.Provider>
)

export const useAuthUseCase = (): AuthUseCases => {
  const context = useContext(AuthUseCaseContext)
  if (context === null) throw new Error('useAuthUseCase must be used within AuthUseCaseProvider')
  return context
}
```

In tests, pass use cases built from plain functions to the provider instead.

---

## Components

Components are thin. They hold no business logic, make no use case calls, and fetch no data
directly. There are two kinds: presentational components and container components.

Components, hooks, contexts, and stores are framework units. They follow the UI framework's
best practices, such as [react.md](./react.md) for React, not the unit rules. Styles live in a
separate `component-name-styles.ts` file next to the component.

### Presentational components

A presentational component gets everything through props, shows it, and reports events
through `on` props. It never reads the store, use cases, or other contexts. This makes it
reusable anywhere and easy to test like a pure function.

Components in `/components` directories should ideally be presentational. They live at the
narrowest scope that covers everything using them:

| Scope | Location | Used by |
|---|---|---|
| Common | `/common/components` | Any module in the app |
| Module | `/module-name/components` | Any page in the module |
| Page | `/module-name/pages/page-name/components` | Only that page |

Start at the page scope. Move a component up a scope when a second page or module needs it.
When another app needs it too, move it into a `client` package.

```tsx
// /common/components/text-input/text-input.tsx

type TextInputProps = {
  label: string
  value: string
  onChange: (value: string) => void
}

export const TextInput = ({ label, value, onChange }: TextInputProps) => (
  // JSX...
)
```

### Container components

A container component connects presentational components to the page: it picks the state it
needs, dispatches actions, and passes both down as props. The page view is a container
component.

A page view does not have to pick all the state itself. It may be split into smaller
container components, which live in the page's `/containers` directory. The goal is to:

- Pick state in the "leaf" containers, the smallest ones at the end of the tree, as close as
  possible to the presentational components that need it. Each leaf picks only what it shows,
  so a state change redraws only the containers that use that state.
- Keep every container small. The page view ends up as mostly layout, made of leaf
  containers.

Only the page view calls the page's `useXEffect` hook.

```tsx
// login.tsx

const LoginView = () => {
  useLoginEffect()

  return (
    <AuthLayout>
      <LoginEmailField />
      <LoginPasswordField />
      <LoginSubmitButton />
    </AuthLayout>
  )
}
```

```tsx
// /containers/login-email-field.tsx

export const LoginEmailField = () => {
  const email = useLoginState(state => state.email)
  const dispatch = useLoginDispatcher()

  const handleChange = (value: string) => dispatch({ kind: 'emailChanged', value })

  return <TextInput label="Email" value={email} onChange={handleChange} />
}
```

Containers are page-scoped, since they bind to the page store. A module-level container
exists only when it binds to a module-level store.

---

## Unexpected errors

Throwing is reserved for truly unexpected, unrecoverable situations. Errors thrown while
rendering end up in the [page error boundary](#page-error-boundary). Errors thrown anywhere
else, such as in a command handler, an event handler, or a timer, do not.

Register a top-level handler for those at initialization, such as the browser's `error` and
`unhandledrejection` events. It reports the error, for example to logs or error monitoring.
It never swallows an error silently.

---

## Testing

The UI shell follows the shell rules in [testing.md](./testing.md): at least 70% coverage,
with mocking used sparingly.

- **Page-level units**, such as state, actions, commands, and the reducer, are units. Test
  them as pure operators. Most of a page's logic lives here, so most of its tests do too.
  The units of a subpage are tested the same way, apart from its page.
- **Routes** get one test for each navigable subpage. It goes to a path built with the
  subpage's location selector, such as `toOrderDetailPath`, and checks that the route entry
  parses it as a success. This keeps the pattern in the routes file and the location unit in
  step.
- **Presentational components** are tested like pure functions: given these props, render
  this, and report these events.
- **Container components** get one test case that renders them with their providers.
- **Hooks**, such as `useXEffect`, are kept thin. Test how they connect commands to use cases,
  using use cases built from plain functions.
- **Contract implementations** are tested against a fake of the outside world at the
  boundary, such as a fake HTTP server.

See [Testing framework units](./testing.md#testing-framework-units).

---

## Rules summary

| Rule | Description |
|---|---|
| Opinionated frameworks | Followed thinly, framework files only connect to our code, the core never changes |
| Parse at the edge | All data, including errors, is parsed into units where it enters |
| Error values | Errors stay values until the component, only presentational components turn an error into text |
| Calling operators | Core operators are pure and immutable, so the shell may call them directly |
| Use cases | Fetching or saving data always goes through a use case |
| Configuration | Parsed at startup into a `Config` unit, never read directly elsewhere, never holds secrets |
| Initialization | Contracts and use cases are built once per module in `main.tsx`, never inside components or hooks |
| Routes list | Every module's routes are collected into one `routes` list at initialization |
| Reducer | A transformer, lives in the state unit file, not in the store file |
| Store exports | Destructure and alias createStore results for named exports |
| Store scope | Page-level by default, module or app-level only when state is genuinely shared |
| Lazy pages | Always use lazy imports in the routes file |
| Commands | Handled in `useXEffect`, only created when the page has commands |
| Subpages | A part of a page with its own state and actions, built like a small page, at the narrowest scope that covers its pages |
| Subpage boundary | Talks to its page only through props, and neither reads the other's store |
| Subpage error boundary | Optional, passed in by the page through the `ErrorBoundary` prop, never picked by the subpage |
| Subpage input that loads later | For a subpage that is not navigable, the page loads it and passes it as a `Loadable`, with `loading`, `success`, and `failure` variants |
| Navigable subpages | Only when a person should link to it, refresh into it, or close it with back. A child route of each page that makes it navigable, defined once in the routes file |
| Navigable subpage scope | Its state, actions, commands, and the loading of its own input stay in the subpage |
| Route entry | The only file of a navigable subpage that touches the router, gets its props from the outlet |
| Location unit | The only code that knows the URL's parameter names, read by the route entry, built by pages |
| Leaving a subpage | Through an `on` prop, a subpage never navigates to its page |
| Store init | `init` gives the first state and the first commands, work never starts in `useEffect` |
| Use case injection | Through context, never imported directly inside components or hooks |
| Constructor injection | Contract implementations use it, never call infrastructure directly without deps |
| Implementation names | `{contract-name}.{tech}.ts`, such as `find-user-by-id.http.ts` |
| Thin components | No business logic, no use case calls, no data fetching |
| Presentational components | The default, props in, JSX out, at the narrowest scope that covers their users |
| Containers | Select at the leaves, page views are mostly layout, leaf containers select state |
| One unit per file | Applies to page-level and module-level units equally |
| Any UI framework | Any UI framework works, using its own tools for each idea |
| Framework units | Components, hooks, contexts, and stores follow the framework, such as [react.md](./react.md) |
| Deviations | Shell units may deviate, purity and immutability can be relaxed when needed, kept contained |
| Page error boundary | Mandatory, the outermost component of every page's `index.tsx` |
| Unexpected errors | Outside rendering, caught at the top: a top-level handler reports errors the page error boundary cannot catch |
| Testing | At least 70% coverage, mocking used sparingly, see [testing.md](./testing.md) |
