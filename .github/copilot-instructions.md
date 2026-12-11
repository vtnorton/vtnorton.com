# Code review and code standard

A comment is worth writing when it names a defect that happens with today's code and data. The comments that pay off are real bugs: concurrency, failure paths that drop work, cache and state errors, security and permission gaps, accessibility, and changes that are hard to undo.

## How to review

- Read the callers, the types and the surrounding code before commenting. Do not flag a case the code already handles or the types already rule out.
- Do not reopen a choice the PR description or the code makes on purpose.
- Write each finding as a scenario: the input or state, then the wrong result.
- Do not ask for a defensive check, fallback, optional parameter or `?? default` unless you can name the caller or input that produces the bad value.
- Do not ask for code comments, docstrings or JSDoc.
- Do not ask for tests on small functions or for coverage. Ask for a test when a regression on a critical path would go unnoticed.
- Flag new code that redoes what the repository, the language, the platform or an installed dependency already does.
- Flag a fix that guards a value created somewhere else, or repeats a correction at a second call site: point to where the value is born.

```ts
// ✗ the driver types modifiedCount as number, so the ?? defends against a shape the contract rules out
if ((result.modifiedCount ?? 0) > 0) return 'updated'

// ✓ read as the contract declares it
if (result.modifiedCount > 0) return 'updated'
```

## Reversibility

- When a change is hard to undo (a schema or data migration, a deletion or backfill, a change to a public contract or API, a published package, a message sent to people), the PR must say what else runs this path, whether a migration or backfill is needed, and how to roll back. Flag it when the PR does not.
- Flag a destructive operation (delete, overwrite, reset, force push, stash, drop) that runs without first checking what it will touch.
- Removing a piece should mean deleting its folder plus a few lines where it is assembled.
- A feature flag is a second code path. Flag a flag with no end date.

## Readability

- Names carry the meaning. If the body must be read to learn what something is, the name failed: flag `data`, `process`, `handle`, `aux`, and single letters.
- `const name = (...) => {}`, never `function` declarations.
- Callee above caller: helpers first, the orchestrator last.
- Anything that branches, or a chain over more than one line, gets a block body and an explicit `return`. An implicit arrow body is for a one-line expression with no decision.
- No nested ternaries, and one clever construct per expression.
- A non-trivial value inside a returned object or array gets a named `const` above the `return`.
- Callbacks are written as calls: `items.map((item) => toRecord(item))`, never `items.map(toRecord)`.
- `await` is a statement of its own: `const response = await load()`, then `response.text`. Never `(await load()).text` or `x ?? (await y())`.
- No curried factories (`() => () =>`): a plain function with named parameters.
- A long function is hiding steps that deserve names: extract them.
- Logs carry the signal that explains what happened (the reason, the variant, the subject's id), never per-run constants or volume counts.

## Comments

- Zero comments. What the code does belongs in names, why a design was chosen belongs in the commit or the PR, the task it came from belongs in the ticket.
- Commented-out code is dead code: delete it.
- The only comment that stays is a why the code cannot show: a workaround for an external bug, an invariant nobody could rebuild from the code, a unit conversion between two systems.

```ts
// ✗ restates the code
// loop through the users and send each one an email
for (const user of users) sendEmail(user)

// ✓ the names say it
for (const user of overdueUsers) sendPaymentReminder(user)
```

## Types

- No `any`, no `as` without proof, no `!` non-null assertion. Validate parsed input with a schema and make absence an explicit case.
- A closed set is never a `string`: a union literal when it lives in one file, an `as const` object with its derived type when it crosses files.
- One fact, one type. Flag a second type, flag, enum or union that encodes something that already has a home, like `isPaid` next to `status`.
- Signatures take the named type: no `Pick<X, ...>`, no indexed access like `State['filters']`, no re-export aliases like `export type { A as B }`.

```ts
// ✗ two spots where the floor gives way, both invisible at the call site
const config = JSON.parse(raw) as AppConfig
const user = users.find((candidate) => candidate.id === id)!

// ✓ the parse is validated and absence is a case
const config = appConfigSchema.parse(raw)
const user = users.find((candidate) => candidate.id === id)
if (!user) return notFound(id)
```

## Simplicity

- Every `if`, guard, optional parameter and fallback answers to a case that happens today. Flag an optional parameter every caller passes, a compat layer for code with no callers yet, a branch for "maybe later".
- An interface, abstract class or factory with one implementation is debt. Code that talks to an outside system lives in its own module, called by its real name.
- A new moving part (queue, cache, cron, worker, feature flag, build step) needs a reason that exists today.
- A value that exists only during one step is passed to where it is used, never parked on a long-lived object.
- The cleanup goes with the change: unused parameters removed (not renamed to `_x`), dead branches, orphaned config and unused exports deleted, and an extracted helper wired into the call path.

## Dependencies and platform

- A vendor integration uses the official SDK, not hand-written HTTP.
- Dates, timezones, money, auth and crypto use a maintained library. Auth and crypto are never hand-rolled.
- No dependency for a few lines of code, and no second library for a job the project already does one way.
- Prefer the native primitive (an HTML element, a browser or runtime API) when a framework wrapper adds nothing.

## Error paths

- The error path gets the same care as the happy path. Flag a `catch` that logs and returns `null` or swallows the error: log with the subject's id and rethrow a typed error with `cause`.

## Files and folders

- The file name says what it is and what kind it is: `subscriptionsRepository.ts`, `emailUtils.ts`. A bare `utils.ts` or `helpers.ts` only lives inside a folder that already gives it identity.
- camelCase files, PascalCase for components and DTOs, kebab-case only where the platform forces it.
- `index.ts` exports the folder's entry point and nothing else, and never holds implementation.
- A helper lives beside its only caller. Moving it to `shared/` needs a second real consumer.
- A file that changes for unrelated reasons is doing too much. One change that touches many files means a responsibility is scattered.

## User interface

- Semantic HTML: the element says what it is (`button`, `a`, `label`, `nav`), and a native element comes before a framework wrapper or ARIA.
- Styles are written for the component and scoped to it, with no utility CSS framework. When your own component needs to look different, edit it; never fight it from outside with override classes or `!important`.
- A `renderX()` helper that returns markup is a component: its own file, props in, no closure over the parent's locals.
- Every control works by keyboard, has an accessible name and a visible focus, and a disabled option cannot be picked by keyboard either.
- Loading, empty and error states are part of the screen.

## Tests

- A test lives beside its source (`cadence.test.ts` next to `cadence.ts`) and runs on the project's own runner.
- Tests earn their place: an integration test on a critical path, a smoke test that proves the system starts, a regression test for a real bug.
- Flag the tautology (mock the unit, call the mock, assert the mock was called), the false green (passes only because local state already exists), and production code exported or reshaped only so a test can reach inside.
- Mock only what calls external systems, never internal modules.
- Each test creates its own data, stays flat (no loops, conditionals or try/catch) and short, and every value it asserts appears first in its arrange phase.
- Do not ask to add a test setup to a project that has none.
