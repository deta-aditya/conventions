# Architecture: Cron Shell

This document covers the structure and rules for the Cron Shell: an app that runs jobs on a
schedule. Examples are a job that expires unpaid orders every five minutes, or one that sends
a daily report. The shell calls the core through use cases, implements contracts, and runs
jobs. It holds no business logic.

These conventions are not tied to any scheduler library or platform. Examples use a `Job`,
`JobRun`, and `JobOutcome` that work with any of them. Map them to the scheduler you use.

The cron shell works a lot like the [server shell](./architecture-shell-server.md) and the
[consumer shell](./architecture-shell-consumer.md). A job run is handled like a request or a
message. This document repeats the shared rules briefly, and goes into detail on what is
different about scheduled jobs.

---

## Overview

The cron shell is responsible for three things:

1. Implementing contracts defined by the core
2. Connecting contracts and use cases once, at startup
3. Running jobs: building the use case request from the run, calling a use case, and
   reporting the outcome

The shell may call core unit operators directly, including constructors and transformers.
Operations that need the outside world go through use cases.

What makes scheduled jobs different from requests and messages:

- **Nothing outside starts the work.** The clock does. The only data a run brings is the
  time it was due.
- **A run can be missed.** If the app is down or busy when a run is due, that run may never
  happen.
- **A run can happen twice, or overlap.** A slow run can still be going when the next one
  starts. And when the app runs on more than one machine, each machine may start the same
  run.
- **Nobody is waiting for an answer.** The outcome is reported for people to watch, not sent
  anywhere.

---

## Opinionated frameworks and platforms

Some frameworks decide where jobs live and how they are registered, such as NestJS with its
schedule module. Follow them the same way as in the
[server shell](./architecture-shell-server.md#opinionated-frameworks): framework files only
connect the framework to our code, the core never changes for a framework, and when the
framework does a job this document describes, the rule behind the job still applies.

Some platforms run the schedule for you, such as a Kubernetes CronJob or a cloud scheduler.
They start the app, or call it, when a run is due. In that case the app has no scheduler of
its own: its entry point runs one job, chosen by name, and then exits. Everything else in
this document still applies.

The rest of this document describes the setup for an app that runs its own scheduler.

---

## Directory structure

A cron shell is a server app in `apps/`. Code shared with other server apps goes in a
`server` package. See [architecture-repository.md](./architecture-repository.md).

```
/apps/scheduler/src
  main.ts                      # entry point, builds config, contracts, use cases, and scheduler
  /common                      # optional, shared across all modules
    /units                     # e.g. Config, JobOutcome, Schedule
  /module-name
    /jobs
      /expire-orders
        index.ts
        expire-orders-job.ts
    /contracts                 # shell implementations of core contracts
      /find-expired-orders
        index.ts
        find-expired-orders.postgres.ts
        find-expired-orders-deps.postgres.ts
    /units                     # module-scoped units
    /extensions                # module-scoped extensions, e.g. error to outcome mapping
      /expire-orders-error
        index.ts
        expire-orders-error.ext.ts
    module-name-contracts.ts   # all contract implementations of the module
    module-name-use-cases.ts   # all use cases of the module
    module-name-schedules.ts   # all schedules of the module
    index.ts
```

Each level (module, global) has its own scope for units and extensions. A module-scoped unit
is not accessible outside that module.

A small project may run its jobs inside the server or consumer app instead of a separate
app. The rules in this document still apply to that code.

---

## Shell units

Units in the shell follow the rules in [architecture-unit.md](./architecture-unit.md). They
may deviate from purity and immutability when needed, such as a unit that wraps a scheduler
library. Keep the deviation contained to the operators that need it.

Jobs are framework units. They follow the library's own best practices, not the unit rules.

---

## Configuration

Configuration is read once at startup and parsed into a `Config` unit, the same as in the
[server shell](./architecture-shell-server.md#configuration). If it is invalid, the app
fails to start. Nothing outside initialization reads `process.env` directly.

Schedules that may differ between environments, such as running a report hourly in staging
but daily in production, are read from `Config` too.

---

## Contract implementations

Contract implementations bind core contracts to the outside world, such as a database. They
follow the [server shell rules](./architecture-shell-server.md#contract-implementations):
they live in `/contracts`, get their dependencies through deps, are named
`{contract-name}.{tech}.ts`, and parse what they read before returning it. Their
[transaction rules](./architecture-shell-server.md#transactions) apply too.

---

## Parse at the edge

Every piece of data that enters the cron app is parsed into a unit where it enters,
including errors. See [architecture.md](./architecture.md#parse-at-the-edge) for the rule. In
the cron shell, data enters here:

| Data | Where it is parsed |
|---|---|
| The time a run was due | In the scheduler, into the `JobRun` passed to the job |
| The job name, when a platform starts the app | In `main.ts`, before choosing the job |
| Environment variables and config files | At startup, into the `Config` unit |
| Database rows | In the contract implementation, before it returns |
| External API responses and their errors | In the contract implementation, before it returns |
| Third-party SDK return values and exceptions | In the contract implementation that calls the SDK |

---

## Module contracts and use cases

Each module centralizes its contract implementations in `module-name-contracts.ts`, and its
use cases in `module-name-use-cases.ts`. This is the same as in the
[server shell](./architecture-shell-server.md#module-contracts-and-use-cases).

---

## Initialization

Configuration, infrastructure, contracts, use cases, and the scheduler are built once, at
initialization in `main.ts`. Nothing is constructed per run except what the run itself
carries. Initialization is also where modules are connected to each other.

```ts
// main.ts

const config = parseConfig(process.env).unwrap()
const database = createDatabase(config.databaseUrl)

const orderContracts = createOrderContracts({ database })
const reportContracts = createReportContracts({ database })

const orderUseCases = createOrderUseCases(orderContracts)
const reportUseCases = createReportUseCases(reportContracts)

const schedules: Schedule[] = [
  ...createOrderSchedules(orderUseCases, config),
  ...createReportSchedules(reportUseCases, config),
]

const scheduler = createScheduler({ database, schedules })

scheduler.start()

process.on('SIGTERM', async () => {
  await scheduler.stop()
  await database.close()
})
```

### Shutting down

When the app is told to stop, it stops starting new runs, lets the runs already going
finish, and only then closes its connections. A run that is cut off halfway is not retried
by anyone, so it must leave things in a state the next run can pick up from. See
[Missed and repeated runs](#missed-and-repeated-runs).

---

## Schedules

A schedule connects one job to the times it runs. It is a shell unit in `/common/units`, so
every module builds its schedules the same way, and the scheduler only ever sees a list of
`Schedule`. The times are written as a cron expression, a short piece of text such as
`*/5 * * * *` ("every five minutes").

```ts
// /common/units/schedule/schedule.ts

// --- Unit ---

export type Schedule = {
  name: string
  cron: CronExpression
  job: Job
}

// --- Constructors ---

export const createSchedule = (name: string, cron: CronExpression, job: Job): Schedule =>
  ({ name, cron, job })
```

Each module exposes a schedules file that lists its schedules. It is the cron equivalent of
the server shell's routes file. It receives the module's use cases and passes them to each
job's constructor.

```ts
// order-schedules.ts

export const createOrderSchedules = (useCases: OrderUseCases, config: Config): Schedule[] => [
  createSchedule('expire-orders', config.expireOrdersCron, createExpireOrdersJob(useCases)),
]
```

At [initialization](#initialization), the schedules of every module are collected into one
`schedules` list before the scheduler is built. This keeps the full list of what the app
runs, and when, in one place.

- **Every schedule has a unique name.** The name is used for locks, logs, and choosing a job
  when a platform starts the app.
- **Cron expressions are in UTC.** Never depend on the server's time zone. When a job must
  run at a local time, such as 9 AM in Jakarta, write the time zone into the schedule.

A job is named after the use case it calls, such as `expire-orders-job.ts`.

---

## Jobs

A job turns one run into one use case call. It has almost no logic, like a server handler.
A job always:

1. Builds the use case request from the run
2. Calls exactly one use case
3. Turns the result into a job outcome

```ts
// /jobs/expire-orders/expire-orders-job.ts

export const createExpireOrdersJob = (useCases: OrderUseCases): Job =>
  async (run) => {
    const result = await useCases.expireOrders({ now: run.dueAt })

    return result.match({
      ok: expired => succeeded({ count: expired.length }),
      err: error => toJobOutcome(error),
    })
  }
```

A job never calls a contract implementation or infrastructure directly, and never calls more
than one use case.

### Time comes from the run

The core never reads the clock. A job puts the time into the use case request, taken from
`run.dueAt`, the time the run was due. It never calls `Date.now()` itself. This keeps the use
case predictable, and lets tests pass a fixed time. See
[testing.md](./testing.md#predictable-tests).

### Large jobs

A job with a lot of work, such as sending an email to every user, does not do it all in one
run. Either:

- **Work in batches.** The use case takes a limit, such as 500 orders, and the next run picks
  up the rest. Pick a limit that finishes well before the next run is due.
- **Hand the work to a consumer.** The use case saves one event per item to the outbox, and a
  [consumer](./architecture-shell-consumer.md) handles each one. This gives each item its own
  retries.

---

## Job outcomes

The job returns a `JobOutcome` unit. The scheduler reports it, for example to logs or
monitoring.

```ts
// /common/units/job-outcome/job-outcome.ts

// --- Unit ---

export type JobOutcome =
  | { kind: 'succeeded'; count?: number }
  | { kind: 'failed'; reason: string }
```

### Error mapping

Expected errors are values. Each one is turned into an outcome by a selector named
`toJobOutcome`, kept in a shell extension of the core error unit. This is the cron version of
the server shell's `toHttpResponse`.

```ts
// /extensions/expire-orders-error/expire-orders-error.ext.ts

// --- Selectors ---

export const toJobOutcome = (error: ExpireOrdersError): JobOutcome => {
  switch (error.kind) {
    case 'conflict': return failed('conflict')
  }
}
```

A failed run is not retried right away. The next run picks up what was left. See
[Missed and repeated runs](#missed-and-repeated-runs).

---

## Missed and repeated runs

A run can be missed, and a run can happen twice. So a job must never depend on every run
happening exactly once.

- **Process what is due, not what changed since the last run.** "Expire every order that is
  past its deadline" works no matter how many runs were missed. "Expire orders created in
  the last five minutes" loses orders whenever a run is missed.
- **Running twice must be safe.** A run that repeats work already done changes nothing. This
  comes for free when the job handles what is due, since work already done is no longer due.
  See [Duplicate messages](./architecture-shell-consumer.md#duplicate-messages) for the same
  idea in the consumer shell.
- **Changes use a `version` field** when a user or another job may change the same thing at
  the same time. See
  [Transactions and consistency](./architecture-core.md#2-concurrent-changes-a-version-field).

---

## Overlapping runs

Only one run of the same schedule may happen at a time, even when the app runs on more than
one machine. Before it starts a run, the scheduler takes a lock named after the schedule. If
the lock is already taken, it skips the run. A skipped run is reported, so you notice a job
that always takes longer than its schedule.

The lock belongs to the scheduler, not to the job or the use case. It only decides whether a
run starts. It is not a transaction, and it does not replace the version check, because a
lock can run out while a slow run is still going.

When a platform runs the schedule, use its own setting where it has one, such as
`concurrencyPolicy: Forbid` on a Kubernetes CronJob.

---

## Monitoring

Nobody watches a job run, so it is easy to miss a job that quietly stops. The scheduler
reports the start, the end, how long it took, and the outcome of every run. Set up an alert
for a schedule that has not succeeded for longer than expected, not only for a run that
failed. A job that never starts never fails.

---

## Unexpected errors

Throwing is reserved for truly unexpected, unrecoverable situations. Register a top-level
error handler around every run. It reports the error, for example to logs or error
monitoring, releases the lock, and lets the scheduler carry on with other runs. It never
swallows an error silently, and one failing job never stops the others.

---

## Testing

The cron shell follows the shell rules in [testing.md](./testing.md): at least 70%
coverage, with mocking used sparingly.

- **`Schedule`, `JobOutcome`, and error extensions** are units. Test them as pure
  operators, and map every error variant to an outcome.
- **Jobs** are tested like server handlers. Pass use cases built from plain functions and a
  `JobRun` with a fixed time, with one test per kind of result: a success and an error.
- **Contract implementations** are tested against the real technology where practical. For
  a job that processes what is due, run it twice and check that the second run changes
  nothing.

---

## Rules summary

| Rule | Description |
|---|---|
| Opinionated frameworks | Followed thinly, framework files only connect to our code, the core never changes |
| Platform schedulers | Run one job and exit: the entry point picks the job by name, the other rules still apply |
| Calling operators | Core operators are pure and immutable, so the shell may call them directly |
| Use cases | Reading or writing data always goes through a use case |
| Parse at the edge | All data, including errors, is parsed into units where it enters |
| Configuration | Parsed at startup into a `Config` unit, including schedules that differ per environment |
| Initialization | Contracts and use cases are built once per module in `main.ts`, never per run |
| Shutdown | Stop starting runs, finish the ones in progress, then close connections |
| Schedules | A `Schedule` unit maps a job to its times, one `module-name-schedules.ts` per module, collected into one list at initialization |
| Schedule names | Unique, and UTC by default, with time zones stated explicitly when needed |
| Thin jobs | Build the request, call exactly one use case, map the result to an outcome |
| Time source | Jobs pass `run.dueAt` to the use case and never read the clock |
| Large jobs | Split in batches, or handed to a consumer through the outbox |
| Error mapping | `toJobOutcome` selector per core error unit |
| Missed and repeated runs | Process what is due, so missed runs are caught up and repeated runs change nothing |
| Overlapping runs | One run per schedule at a time: the scheduler takes a lock named after the schedule |
| Monitoring | Every run is reported, alert when a schedule has not succeeded for too long |
| Unexpected errors | Caught at the top: reported, the lock released, and other jobs keep running |
| Testing | At least 70% coverage, mocking used sparingly, see [testing.md](./testing.md) |
