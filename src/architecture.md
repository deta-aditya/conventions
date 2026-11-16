# Architecture

This document gives an overview of how the codebase is built. Each section links to a
longer document with the details.

---

## Functional Core, Imperative Shell

The codebase has two layers.

**The Functional Core** holds the business logic. It does no side effects. It does not
import frameworks, and it never reads or writes anything outside the program, such as a
database, a file, or the network. It is predictable: the same input always gives the same
output.

**The Imperative Shell** is the outer layer that talks to the real world. React components,
hooks, API calls, storage, timers, queue consumers, and scheduled jobs all live here. It
starts the work and calls the core, but holds no business logic itself.

The shell depends on the core. The core never depends on the shell.

---

## Repository

Every repository uses `apps/` and `packages/` at the root. The core always lives in
packages. Deployable shells are apps. Code shared between shells also goes in packages.

```
/apps
  /web
  /api
/packages
  /lang               # polyfill
  /core               # core
  /dto                # shell
  /design-system      # client
  /database           # server
  /eslint-config      # tooling
```

Every package belongs to one category: `polyfill`, `core`, `shell`, `client`, `server`, or
`tooling`. The category is declared in the package's `package.json`, and it decides who may
import the package. An app is never imported, not even by another app. See
[architecture-repository.md](./architecture-repository.md) for the categories and the full
import rules.

---

## Modules

The core is split into modules, kept in core packages. Each module should cover one area of
the business, such as orders or billing. In domain-driven design, this area is called a
bounded context. Keeping a module to one area makes it easier to separate it later.

```
/common        # optional, shared by all modules
/module-a
/module-b
/module-c
```

### Common module

`common` is an optional module for small, basic units that several modules use, such as
`Email`, `Money`, or `Pagination`. It sits at the bottom, and every module may import from it
directly.

Not every app needs `common`. Add it only when several modules really share the same units.

### How modules talk to each other

Modules talk to each other through contracts, not by importing each other's units. A module
offers contracts as its public face. Another module that needs data from it uses those
contracts. The shell connects each contract to its real implementation.

Importing units directly across modules is not allowed. The one exception is `common`, which
exists to be shared, so any module can import it.

```
module-a                    module-b
  /units                      /units
  /contracts      <------     /use-cases
                         |      (depends on module-a's
                         |       contract type,
                         |       shell connects the impl)
```

---

## Units

A unit is one exported type plus all the functions that work on it, called operators. Units
are the basic building block of every layer, not only the core. The core uses them for
business objects. The shell uses them for things like page state, actions, and commands.

Core units must be pure and immutable. That means an operator only works from its input and
never changes anything. Shell units follow the same rules by default, but may break them when
needed, such as when they call a third-party API. See
[architecture-unit.md](./architecture-unit.md) for the full rules, including extensions.

---

## Core

The core holds all the business logic, in four layers. See
[architecture-core.md](./architecture-core.md) for the details.

```
/module-name
  /extensions
  /units
  /contracts
  /use-cases
```

---

## Shell variants

The shell comes in several variants, depending on where the code runs. Each variant has its
own structure and its own concerns, and each is deployed as one or more apps.

| Variant | Context |
|---|---|
| [UI Shell](./architecture-shell-ui.md) | Client apps in any UI framework, such as React |
| [Server Shell](./architecture-shell-server.md) | HTTP servers, REST or RPC APIs |
| [Consumer Shell](./architecture-shell-consumer.md) | Message queue consumers |
| [Cron Shell](./architecture-shell-cron.md) | Scheduled jobs |

All shell variants follow the same principles. They implement the contracts the core
defines, reach the outside world through use cases, stay thin with no business logic, and
connect everything together once, where the app starts.

---

## Parse at the edge

Data from outside the app can be anything. A field can be missing, a type can be wrong, or
an API can change its format without warning. So every piece of data is checked and turned
into a unit at the exact point where it enters the app. This is called parsing.

- **Parse where the data enters.** That point is always in the shell. Never pass raw data
  further in.
- **Inner code only gets units.** The core, and all code past the entry point, never sees
  raw data.
- **Parse, don't cast.** A cast such as `as User` only tells TypeScript to trust the data. It
  checks nothing. See [typescript.md](./typescript.md#prefer-parsing-over-casting).
- **A failed parse is an expected error.** It comes back as a `Result` or an `Option`, and
  is handled like any other error. Both are allowed, but prefer `Result`. An `Option` only
  says that something is missing, while a `Result` also says what went wrong.
- **Errors count as data too.** When the outside world sends an error, such as an HTTP
  status, a GraphQL error, or an exception from a third-party SDK, turn it into one of our
  error units at the same point, such as `{ kind: 'invalidCredentials' }`. Inner code never
  sees the outside world's error format.

Data enters the app from many places:

| Source | Examples |
|---|---|
| Requests and messages | HTTP request bodies, query parameters, headers, queue messages |
| Responses | API responses, and the errors they return |
| Storage | Database rows, local storage, cookies, files |
| Environment | Environment variables, config files |
| Users and the browser | Form input, URL and route parameters, browser APIs |
| Third parties | SDK return values, callbacks, and exceptions |

Each shell doc lists where data enters that shell, and where it is parsed.

---

## Testing

Core unit tests should ideally reach 100% coverage without mocks. Shell unit tests should
reach at least 70%, with mocking used sparingly. See [testing.md](./testing.md) for how
tests are written.

---

## Dependency direction

```
polyfill packages
  ^
  |
common
  ^
  |
module (core)
  /extensions
  /units
  /contracts
  /use-cases
  ^
  |
shell
  (implements contracts)
  (calls use cases)
  (connects the dependencies)
```

From lowest to highest:

1. Polyfill packages fill gaps in TypeScript and its standard library
2. `common` holds the basic units that several modules share
3. Core extensions add operators to units the module does not own
4. Core units are business objects and their operators
5. Core contracts describe the outside data the business needs
6. Core use cases are what the shell calls to do an operation
7. The shell connects everything and talks to the real world

---

## Summary

| Rule | Description |
|---|---|
| Functional core, imperative shell | The core holds business logic and is pure, the shell talks to the real world |
| Dependency direction | The shell depends on the core, the core never depends on the shell |
| Root layout | Always `apps/` and `packages/`, see [architecture-repository.md](./architecture-repository.md) |
| Package categories | `polyfill`, `core`, `shell`, `client`, `server`, `tooling`, declared in `package.json` |
| Modules | One module per area of the business, kept in core packages |
| Common module | Optional, only for basic units that several modules really share |
| Module boundaries | Modules talk through contracts and never import each other's units, except from `common` |
| Units | One exported type and its operators, used in every layer, see [architecture-unit.md](./architecture-unit.md) |
| Purity and immutability | Required in the core, the default in the shell with contained exceptions |
| Core layers | Extensions, units, contracts, and use cases, each depends only on the layers below |
| Shell variants | UI, server, consumer, and cron, each with its own document |
| Thin shell | No business logic, reaches the outside world through use cases |
| Initialization | Everything is connected once, where the app starts |
| Parse at the edge | All data, including errors, is turned into units where it enters the shell |
| Parsing over casting | Check data with a parser, never trust it with `as` |
| Parse failures | Expected errors, returned as `Result`, or `Option` when nothing more needs saying |
| Testing | Core ideally 100% without mocks, shell at least 70% with mocking used sparingly, see [testing.md](./testing.md) |
