# Conventions

Coding and architecture conventions for TypeScript codebases. The architecture is not tied
to any framework.

Current version: **0.4.0**. See the [changelog](CHANGELOG.md) for what changed between
versions.

---

## Documents

The documents come in two groups: how to decide what to build, and how the code should look.

### Process

| Document | Covers |
|---|---|
| [Process](src/process/README.md) | The steps from the business to working software, working in slices, and going back |
| [Step 1: Domain discovery](src/process/1-domain-discovery/README.md) | Finding the business's words, rules, workflows, and views, with a [domain model template](src/process/1-domain-discovery/template.md) |
| [Step 2: Architectural mapping](src/process/2-architectural-mapping/README.md) | Giving every part of the domain model one place in the architecture, including the UI, with a [technical design template](src/process/2-architectural-mapping/template.md) |
| [Design a: Visual foundation](src/process/a-visual-foundation/README.md) | The tokens and components every screen uses |
| [Design b: Screen layout](src/process/b-screen-layout/README.md) | Arranging each screen from the step 2 brief, with every state drawn |

### Code

Start with [Architecture](src/code/architecture.md), then read the rest as needed.

| Document | Covers |
|---|---|
| [Architecture](src/code/architecture.md) | Functional core and imperative shell, modules, dependency direction |
| [Architecture: Repository](src/code/architecture-repository.md) | `apps/` and `packages/`, package categories, import rules, package exports, and the conventions version |
| [Architecture: Unit](src/code/architecture-unit.md) | Units, operators, and extensions, the building blocks used in every layer |
| [Architecture: Core](src/code/architecture-core.md) | Extensions, units, contracts, use cases, transactions, and events in the core |
| [Architecture: UI Shell](src/code/architecture-shell-ui.md) | Pages, subpages, page error boundaries, stores, commands, initialization, use case providers, and contract implementations |
| [Architecture: Server Shell](src/code/architecture-shell-server.md) | Configuration, initialization, routes, handlers, DTOs, error mapping, and authentication |
| [Architecture: Consumer Shell](src/code/architecture-shell-consumer.md) | Subscriptions, message handlers, message outcomes, retries, duplicate and out-of-order messages, and the outbox publisher |
| [Architecture: Cron Shell](src/code/architecture-shell-cron.md) | Schedules, jobs, job outcomes, missed, repeated, and overlapping runs, and monitoring |
| [Testing](src/code/testing.md) | Coverage targets, test structure, test data, mocking, and testing framework units |
| [Naming](src/code/naming.md) | Casing, booleans, type parameters, discriminated union variants, use cases, contracts, and files |
| [TypeScript](src/code/typescript.md) | Type definitions, functions, classes, parsing, and inference |
| [React](src/code/react.md) | Components, hooks, state, context, and effects |

---

## Getting started

A checklist for setting up a repository that follows these conventions. It works for a new
repository and for one you are moving over.

### 1. Lay out the repository

Put deployable apps in `apps/` and shared code in `packages/`, even when there is only one
app. See [Architecture: Repository](src/code/architecture-repository.md).

```
/apps
  /web                # a client app, if you have a UI
  /api                # a server app, if you have an HTTP API
/packages
  /lang               # polyfill: Option, Result
  /core               # core: your business logic
```

Add more apps and packages only when you need them.

### 2. Declare the version and categories

The root `package.json` says which version of these conventions the repository follows:

```json
{
  "conventions": {
    "version": "0.4.0"
  }
}
```

Every package and app says which category it belongs to, in its own `package.json`:

```json
{
  "name": "@acme/core",
  "conventions": {
    "category": "core"
  },
  "exports": {
    ".": "./src/index.ts"
  }
}
```

Packages use `polyfill`, `core`, `shell`, `client`, `server`, or `tooling`. Apps use
`client` or `server`. List each entry point in `exports`, with no wildcards.

### 3. Add the polyfills

Create the `polyfill` package with `Option` and `Result`, or use a library that provides
them. Everything else builds on these.

### 4. Write the first core module

First find out what to build. Run
[domain discovery](src/process/1-domain-discovery/README.md) for one workflow.

Then, in the `core` package, create one module for one area of the business, such as `order`,
with these directories:

```
/order
  /extensions
  /units
  /contracts
  /use-cases
```

Start with the units: the types and the operators that work on them. Add contracts for the
data the module needs from outside, then use cases for the operations the app performs. See
[Architecture: Unit](src/code/architecture-unit.md) and
[Architecture: Core](src/code/architecture-core.md).

### 5. Build each app from its shell document

Each kind of app has its own document. Follow its directory structure and initialization.

| App | Read |
|---|---|
| A UI, such as a web app | [Architecture: UI Shell](src/code/architecture-shell-ui.md) |
| An HTTP API | [Architecture: Server Shell](src/code/architecture-shell-server.md) |
| A worker that reads from a queue | [Architecture: Consumer Shell](src/code/architecture-shell-consumer.md) |
| Scheduled jobs | [Architecture: Cron Shell](src/code/architecture-shell-cron.md) |

Every app follows the same steps at startup: parse the config, build the contract
implementations, build the use cases, then start.

### 6. Keep to the everyday rules

While writing code, keep these close:

- [Naming](src/code/naming.md), for names of files, types, use cases, and contracts
- [Testing](src/code/testing.md), for coverage targets and how tests are written
- [TypeScript](src/code/typescript.md), and [React](src/code/react.md) if you use React

### Moving an existing repository

Do not move everything at once. Set the root version, then move one package or app at a
time. A package that has not moved yet can declare an older version, or none, until it does.
See [Conventions version](src/code/architecture-repository.md#conventions-version).

---

## Key terms

| Term | Meaning |
|---|---|
| Domain model | The written result of domain discovery: the business's words, actors, domain objects, rules, and workflows |
| Core | The business logic. It is pure: it only works from its input, and it never reads or writes anything outside the program or imports a framework |
| Shell | The outer layer that talks to the real world and calls the core |
| App | A deployable shell in `apps/`, never imported by anything |
| Package | Shared code in `packages/`, with a category declared in its `package.json`: `polyfill`, `core`, `shell`, `client`, `server`, or `tooling` |
| Module | A slice of the core that covers one area of the business, such as orders or billing |
| Unit | One exported type and all the functions that work on it (its operators), in any layer |
| Operator | A constructor, selector, or transformer of a unit |
| Framework unit | A building block defined by a framework, such as a React component or hook, which follows the framework instead of the unit rules |
| Extension | Operators added to a unit the current scope does not own |
| Contract | A function type in the core that says what the business needs from the outside world, such as "find a user by id". The shell provides the real code |
| Use case | A function type the shell calls to do one operation that needs the outside world |
| Contract implementation | Shell code that connects a contract to a real technology, such as a database or an HTTP API, named `{contract-name}.{tech}.ts` |
| Event | A unit recording something that happened, such as `orderPlaced`, saved by the same contract as the change it describes |
| Outbox | A table where events are saved in the same transaction as their change, and wait to be sent by the outbox publisher |
| DTO | A schema unit for data that travels between apps, such as a request body, a response body, or a message body. DTO stands for data transfer object |
| Page error boundary | The mandatory error boundary at the root of every page in a client app |
| Route | A unit connecting an HTTP method and path to one handler in a server app |
| Handler | Thin shell code that checks the input, calls exactly one use case, and turns the result into a response or an outcome, for a request or a message |
| Subscription | A unit connecting a topic or queue to one message handler in a consumer app |
| Message outcome | What a message handler tells the broker to do next: `ack`, `retry`, or `deadLetter` |
| Schedule | A unit connecting a job to the times it runs in a cron app |
| Job | Thin shell code that runs on a schedule and calls exactly one use case |
| Job outcome | What a job reports when it ends: `succeeded` or `failed` |

---

## Versioning

The conventions are versioned as a whole using [Semantic Versioning](https://semver.org).
Each release is tagged `vX.Y.Z` in git and listed in the [changelog](CHANGELOG.md).

- **Major**: code that followed the previous version no longer complies, such as a renamed
  concept, a reversed rule, or a newly required structure.
- **Minor**: new guidance that does not make compliant code non-compliant, such as a new
  document, a new optional pattern, or a relaxed rule.
- **Patch**: wording, typo, and example fixes that do not change any rule.

While the version is below 1.0.0, breaking changes bump the minor version instead of the
major version.

Projects that adopt these conventions declare which version they follow in the
`conventions.version` field of their root `package.json`. A package or app may override it
while it migrates to a newer version. See
[architecture-repository.md](src/code/architecture-repository.md#conventions-version).
