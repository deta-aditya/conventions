# Changelog

All notable changes to these conventions are listed here. Versioning rules are described in
the [README](README.md#versioning).

---

## Unreleased

### Changed

**Repository**

- The code documents moved from `src/` to [src/code/](src/code/architecture.md).

### Added

**UI shell**

- [Subpages](src/code/architecture-shell-ui.md#subpages): a part of a page with its own
  state and actions, such as a modal or a panel. It is built like a small page, talks to its
  page only through props, and takes an optional error boundary from the page.
  Input that loads later is passed as a `Loadable`.
- Navigable subpages: a child route of each page that makes it navigable. It has a route entry
  and a location unit, loads its own input, and never navigates to its page.
- Store `init`: the first state and the first commands, so work starts when the store is
  created, never in `useEffect`.

**Naming**

- `{subpage-name}-route.tsx` for the route entry of a navigable subpage.

**Process**

- [Process](src/process/README.md): the steps from the business to working software, working in slices, checking every step, and going back.
- [Step 1: Domain discovery](src/process/1-domain-discovery/README.md): the analyst role, the screen test, how to work, refactoring, and a check.
- A [domain model template](src/process/1-domain-discovery/template.md).
- Views in step 1: what an actor needs to know, and by which rules. Reports are views. The
  template has a Views section.
- [Step 2: Architectural mapping](src/process/2-architectural-mapping/README.md): the
  architect role, the one-home test, where each part of the domain model goes, workflows
  and views as use cases, the shell and UI structure, how detailed a design is, and a check.
- A [technical design template](src/process/2-architectural-mapping/template.md) and a module
  map in `docs/design/modules.md`.
- A design track next to the numbered steps, with lettered steps:
  [a. Visual foundation](src/process/a-visual-foundation/README.md) and
  [b. Screen layout](src/process/b-screen-layout/README.md).
- Step 1 treats screens drawn before it like existing software, as a source of `found`
  rules. The section is now "Existing software and designs".
- Step 2's UI section is the brief for screen layout, and each screen links to its layout.

---

## 0.5.0 - 2026-11-16

### Added

**README**

- A getting started checklist for setting up a new repository or moving an existing one.

**Architecture**

- A Summary table at the end of [architecture.md](src/code/architecture.md), like the other documents have.

### Fixed

**Repository**

- The conventions version examples use current versions.

**Wording**

- Every document in `src/` and the README now uses shorter sentences and everyday words.
- Jargon such as "bounded context", "idempotent", "dead letter", "optimistic locking", and "mock" is explained where it first appears.
- No rules changed in the plain-language pass.
- Some headings were reworded, and links to them were updated.
- The Rule column in the summary tables of the UI, server, consumer, and cron shell documents now holds short labels, with the full sentence in the Description column.
- "Non-anemic" is now "Functions live with their type".
- "Page composition root" is now "Page setup".
- "Deterministic" in [testing.md](src/code/testing.md) is now "Predictable tests".
- A few headings in [react.md](src/code/react.md) were shortened.
- The UI shell Overview now explains the action, state, and command loop in a few words.
- Core examples use `T[]` instead of `Array<T>` outside generics, following [typescript.md](src/code/typescript.md).

---

## 0.4.0 - 2026-11-08

### Changed (breaking)

**Core**

- Events are saved by the same contract call as the change they describe. Never publish an
  event with its own contract call after saving.
- A module never imports another module's event unit. The reacting module parses the
  message DTO into its own use case request.

**UI shell**

- Configuration is parsed once at startup into a `Config` unit, and never holds secrets.
- The routes of every module are collected into one `routes` list at initialization.
- A top-level handler, such as for the browser's `error` and `unhandledrejection` events,
  reports unexpected errors that the page error boundary cannot catch.

**Server shell**

- Routes are built with a `Route` unit. The routes and middlewares of every module are
  collected into one `routes` list and one `middlewares` list at initialization. A module
  provides middlewares through `module-name-middlewares.ts`, which returns a list.
- The app shuts down cleanly: it stops taking requests, finishes the ones in progress, then
  closes its connections.

### Added

**New documents**

- [architecture-shell-consumer.md](src/code/architecture-shell-consumer.md): configuration,
  initialization and clean shutdown, subscriptions as a `Subscription` unit, message
  handlers, message DTOs, message outcomes (`ack`, `retry`, `deadLetter`), error mapping
  with `toMessageOutcome`, limited retries, duplicate messages, message order, the outbox
  publisher, unexpected errors, and testing for consumer apps.
- [architecture-shell-cron.md](src/code/architecture-shell-cron.md): platform schedulers,
  configuration, initialization and clean shutdown, schedules as a `Schedule` unit, jobs,
  time taken from the run, large jobs, job outcomes with `toJobOutcome`, missed and
  repeated runs, overlapping runs, monitoring, unexpected errors, and testing for cron apps.

**Core**

- Events: an event is a unit owned by the module that saves it, with an `id`, the time it
  happened, and the version of what it describes. The use case builds events with the event
  unit's constructors. Events are used to reach other modules, and for slow or failing side
  effects in the same module.

**UI shell**

- A Testing section, covering page-level units, components, hooks, and contract
  implementations.

**README**

- Key terms for contract implementations, events, the outbox, DTOs, routes, handlers,
  subscriptions, message outcomes, schedules, jobs, and job outcomes.

**Naming**

- `{module-name}-middlewares.ts` for the middlewares a module provides.
- `{module-name}-subscriptions.ts` for the message subscriptions of a module. `-handler.ts`
  and `-dto.ts` also cover message handlers and message DTOs.
- `{module-name}-schedules.ts` for the job schedules of a module, and `{name}-job.ts` for a
  scheduled job.
- Events are named with an object and a past-tense verb, such as `orderPlaced`.

---

## 0.3.0 - 2026-11-05

### Changed (breaking)

**Architecture**

- Parse at the edge: every piece of data that enters the app, including errors, is parsed
  into a unit where it enters. Inner code only gets units. The UI and server shells list
  where data enters and where it is parsed.

**Core**

- Never use hidden transactions, such as one opened per request in a middleware and picked
  up by contracts without being told.
- One transaction never spans two modules. Modules use events and the outbox pattern
  instead.

**UI shell**

- Errors stay values until a presentational component decides how to show them. Nothing
  turns an error into text before that.
- Form input is parsed in the page reducer when the form is submitted.

### Added

**Core**

- Transactions and consistency: one contract per change that must happen together by
  default, a `version` field with conflicts returned as error values for concurrent
  changes, and a transaction contract only when the use case must control the transaction.

**Units**

- Choosing between `Option` and `Result` is not strict. Both are allowed, but `Result` is
  preferred, since it says what went wrong.

**UI shell**

- The UI shell is not tied to React. Its ideas work in any UI framework, using that
  framework's own tools, with a table mapping React tools to other frameworks. The doc is
  renamed from "React UI Shell" to "UI Shell".
- Opinionated frameworks: when a UI framework decides its own structure, such as Next.js,
  follow it, but keep its files thin so the architecture still holds.

**Server shell**

- Transactions: how contract implementations run writes together, check versions, roll back
  a transaction contract on `Err` as well as on a throw, and save outbox events.

---

## 0.2.0 - 2026-11-02

### Changed (breaking)

**Repository**

- Repositories always use `apps/` and `packages/` at the root. Deployable shells are apps,
  and the core lives in `core` packages.
- Every package and app declares its category in `conventions.category` in its
  `package.json`, and follows the import rules between categories.
- Every package lists explicit entry points in the `exports` field of its `package.json`,
  with no wildcards.
- The root `package.json` declares the conventions version it follows in
  `conventions.version`.

**Core**

- Renamed "data gateway" to "contract". The `/data-gateways` directory is now `/contracts`,
  in both the core and the shell.
- Polyfills moved out of core modules into `polyfill` packages. Core modules now have four
  strata: extensions, units, contracts, and use cases.
- Use cases are required only for operations that need the outside world. The shell may
  call core unit operators directly, including constructors and transformers.

**Units**

- A unit file exports only the unit's type and its operators.
- Selectors and transformers take the unit as their first parameter, and the unit parameter
  is never wrapped.
- Extensions extend a unit the current scope does not own, such as a language type, a
  polyfill or library type, a `common` unit, or, in the shell, a core unit. A unit the scope
  owns gets new operators in its own file instead.
- Extension files are named `{unit-name}.ext.ts` instead of `{unit-name}.ts`.

**UI shell**

- The UI shell lives in `apps/{app-name}/src`.
- Each module centralizes its contract implementations in `module-name-contracts.ts` and its
  use cases in `module-name-use-cases.ts`. Both are built once at initialization in
  `main.tsx`, outside React.
- Use case providers receive the use cases built at initialization instead of constructing
  them, and are set up in `main.tsx` instead of in each page.
- Contract implementation files name the technology they bind to, as
  `{contract-name}.{tech}.ts`, such as `find-user-by-id.http.ts`. Their deps files follow
  the same pattern, such as `find-user-by-id-deps.http.ts`.
- Every page must have an error boundary as the outermost component of its `index.tsx`.

**React**

- Infrastructure such as API clients stays out of React and reaches it only through use
  cases. When it absolutely has to enter React, it is wrapped in a context first. This
  replaces injecting infrastructure via React Context.

**Testing**

- Core and polyfill packages should ideally reach 100% unit test coverage without mocks.
  Apps and shell, client, and server packages must reach at least 70%, with mocking used
  sparingly.

**Naming**

- Use cases are named after the business operation, with a domain verb and an object, and
  never after a contract they call.

### Added

**New documents**

- [architecture-unit.md](src/code/architecture-unit.md): units as a concept used in every
  layer, not only the core. The unit rules moved here from
  [architecture-core.md](src/code/architecture-core.md).
- [architecture-repository.md](src/code/architecture-repository.md): apps, the six package
  categories (`polyfill`, `core`, `shell`, `client`, `server`, `tooling`), import rules,
  package exports, and the conventions version.
- [testing.md](src/code/testing.md): coverage targets, test placement and structure, test names,
  arrange-act-assert, test data and fixtures, assertions, determinism, and mocking.
- [architecture-shell-server.md](src/code/architecture-shell-server.md): configuration,
  contract implementations, initialization, routes, handlers, DTOs, error mapping,
  authentication and authorization, unexpected errors, and testing for server apps. When a
  server framework decides its own structure, follow it, but keep its files thin so the
  architecture still holds.
- README and changelog, with a versioning policy.

**Units**

- A unit and its operators form an abstraction barrier.
- A Type section covering custom types, discriminated unions, branded types, classes, and
  schemas. A schema with its inferred type counts as a unit, and the schema may be exported
  alongside the type.
- An Operators section, with a table of the parameters, return value, type signature, and
  usage of constructors, selectors, and transformers.
- `Record<U, V>` is a valid selector.
- Constructors and transformers may wrap the unit in a generic type, and a tuple counts as
  one. A reducer returning `[State, Command[]]` is a transformer.
- Class units: methods are operators, with `this` as the implicit first parameter.
- Framework units: components, hooks, contexts, providers, and stores follow the framework's
  best practices instead of the unit rules.
- Core units must be pure and immutable. Shell units may deviate when needed, such as when
  wrapping a third-party SDK, as long as the deviation stays contained.
- An expanded stratified design section: use cases sit at the top as very specific units,
  code is generic and brittle at the bottom and specific and fluid at the top, unit tests
  are more valuable at the bottom, and reaching too deep may signal a missing unit.

**Core**

- Contract implementations bind a core contract to something in the shell. They are not use
  cases.

**UI shell**

- Initialization in `main.tsx`, which is also where modules are wired together.
- Presentational components live at the common, module, or page scope, starting at the page
  scope and moving up when shared.
- Container components: page views may be broken down into leaf containers in a page's
  `/containers` directory, which select state close to where it is rendered.

**Testing**

- Spend the most testing effort at the bottom strata, while keeping the same coverage
  target everywhere.
- Test rules for presentational components, container components, hooks, and server
  handlers.

**Naming**

- Contracts are named after the operation they perform on the outside world, with any verb
  that describes it clearly.
- File naming: `kebab-case`, with hyphen suffixes for related things and dot suffixes for
  roles, and a table of every file pattern, including server handlers, middlewares, and
  DTOs.

---

## 0.1.0

- Initial conventions: architecture overview, core, React UI shell, naming, TypeScript, and
  React.
