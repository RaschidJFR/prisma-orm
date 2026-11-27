# Summary

Add first-class user-facing transaction support for SQLite and MongoDB facades.

SQLite already has lower-level transaction support through the SQL runtime and SQLite driver, but the `sqlite(...)` facade does not expose the same `db.transaction(...)` convenience that Postgres exposes. MongoDB has no transaction surface yet; it needs session-backed runtime/driver support and a facade-level `db.transaction(...)` API.

The project delivers the smallest useful surface first:

1. **SQLite facade parity** — add `db.transaction(fn)` to `SqliteClient<TContract>` by reusing the existing SQL `withTransaction(runtime, fn)` helper.
2. **MongoDB session transactions** — add a Mongo transaction scope backed by `ClientSession.withTransaction()`, route runtime execution through that scope, then expose `db.transaction(fn, options?)` on the Mongo facade. The user-facing shape (options, retries, names inside `tx`, errors) was agreed through the docs-first review in the companion docs PR (prisma-web#2) and the prototype PR (prisma-orm#1); the sections below record that agreement.

## Status update, 2026-11-25

- **The SQLite facade (Milestone 1) is already on `main`.** `sqlite()` has `db.transaction(fn, options?)`. Work after this spec was first written added `isolationLevel` and `timeout` options and a nested `tx.transaction(cb)`, which opens a savepoint ([ADR 326](../../docs/architecture%20docs/adrs/ADR%20326%20-%20A%20nested%20transaction%20is%20a%20savepoint.md)). FR1, FR2 and the SQLite acceptance criteria below describe the original scope. Where they say the SQLite `tx` has no `transaction()`, `main` is the source of truth. At close-out, verify and tick the SQLite criteria; no SQLite implementation remains.
- **SQL transactions gained options and nesting while this spec waited.** Mongo has to be reconciled with them: see D9 and open question 3. SQL options are documented in `docs/reference/transaction-options.md`.
- **The Mongo user experience is agreed** (Decisions section) and is what the remaining milestones implement.

# Description

## Problem

Transaction support is uneven across target facades:

- Postgres exposes both a low-level SQL runtime helper and a high-level facade API: `db.transaction(async (tx) => { ... })`.
- SQLite has SQL runtime and driver transaction support, but no high-level `db.transaction(...)` method on the facade.
- MongoDB has no transaction support. The Mongo e2e fixture already uses `MongoMemoryReplSet` and carries a note that a future `withTransaction()` test should run there, but the runtime and driver currently execute commands without sessions.

This creates a user-facing inconsistency: applications can express multi-operation atomic work ergonomically for Postgres, but not for SQLite or MongoDB.

## Current state

### SQLite

SQLite transaction mechanics already exist:

- `packages/3-targets/sqlite/3-driver/src/sqlite-driver.ts`
  - `SqliteConnectionImpl.beginTransaction()` executes `BEGIN`.
  - `SqliteTransactionImpl.commit()` executes `COMMIT`.
  - `SqliteTransactionImpl.rollback()` executes `ROLLBACK`.
- `packages/2-sql-family/5-runtime/src/sql-runtime.ts`
  - `Runtime.connection()` exposes `RuntimeConnection.transaction()`.
  - `withTransaction(runtime, fn)` handles callback execution, commit, rollback, invalidation, and connection cleanup.

The missing piece is only the extension facade:

- `packages/3-targets/sqlite/9-facade/src/runtime/sqlite.ts`
  - `SqliteClient<TContract>` exposes `sql`, `orm`, `raw`, `context`, `stack`, `connect()`, `runtime()`, `prepare()`, `close()`, and `[Symbol.asyncDispose]()`.
  - It does not expose `transaction()`.

### MongoDB

Mongo transaction mechanics are absent:

- `packages/2-mongo-family/6-transport/mongo-lowering/src/driver-types.ts`
  - `MongoDriver.execute(wireCommand)` accepts only a wire command, with no session/scope parameter.
- `packages/3-targets/mongo/3-driver/src/mongo-driver.ts`
  - `MongoDriverImpl.execute(...)` directly calls collection methods without `{ session }`.
- `packages/2-mongo-family/7-runtime/src/mongo-runtime.ts`
  - `MongoRuntime` exposes only `execute(...)` and `close()`.
  - A comment notes that future connection/transaction surfaces should mirror SQL scope handling.
- `packages/3-targets/mongo/9-facade/src/runtime/mongo.ts`
  - `MongoClient<TContract>` exposes `orm`, `query`, `raw`, `contract`, `connect()`, `runtime()`, `close()`, and `[Symbol.asyncDispose]()`.
  - It does not expose `transaction()`.

Mongo migrations/control remain a separate concern. The Mongo control target already documents that DDL operations such as `createCollection`, `createIndex`, `collMod`, and validation changes are not wrapped transactionally; this project does not change that migration guarantee.

# Requirements

## Functional Requirements

### FR1 — SQLite facade transaction API

- Add `transaction<R>(fn: (tx: SqliteTransactionContext<TContract>) => PromiseLike<R>): Promise<R>` to `SqliteClient<TContract>`.
- `SqliteTransactionContext<TContract>` must mirror the Postgres transaction context shape where possible:
  - extends the SQL runtime `TransactionContext` so low-level `tx.execute(...)` and `tx.executePrepared(...)` remain available;
  - exposes `tx.sql` with the same type as `db.sql`;
  - exposes `tx.orm` with the same type as `db.orm`.
- The transaction callback return type must be preserved exactly in the returned `Promise<R>`.
- The transaction context must not expose nested `transaction()`.
- The implementation must use existing SQL runtime transaction machinery instead of duplicating commit/rollback cleanup logic.

### FR2 — SQLite transaction behavior

- On callback success, the transaction commits.
- On callback error, the transaction rolls back and rethrows the callback error unless rollback itself fails according to existing SQL runtime behavior.
- Queries through `tx.sql`, `tx.orm`, `tx.execute(...)`, and `tx.executePrepared(...)` run on the transaction scope.
- Returned `AsyncIterableResult` values are collected before commit when awaited by the helper, matching SQL runtime behavior.
- Escaped transaction-scoped results reject after the transaction has ended, matching the existing `withTransaction(...)` invalidation guard.
- Calling `db.transaction(...)` after `db.close()` rejects with `Error('SQLite client is closed')` through the existing runtime access guard.

### FR3 — Mongo driver transaction scope

- Add a session-capable Mongo execution scope below or inside `MongoDriver`, built on the callback-based `ClientSession.withTransaction()` (decision D1).
- Commands executed inside a transaction must pass the same `ClientSession` to every supported MongoDB operation:
  - `insertOne`
  - `insertMany`
  - `updateOne`
  - `updateMany`
  - `deleteOne`
  - `deleteMany`
  - `findOneAndUpdate`
  - `findOneAndDelete`
  - `aggregate`
- Transaction sessions must be ended after commit/abort.
- The driver must support transaction scopes for both facade-owned clients (`url` / `uri` + `dbName`) and caller-supplied `MongoClient` bindings.
- If implementation reveals that `MongoDriverImpl.fromDb(db)` cannot reliably access the underlying `MongoClient`, add a factory/binding path that receives the `MongoClient` explicitly rather than weakening transaction support.
- A transaction on a standalone `mongod` must fail with the structured error `DRIVER.TRANSACTIONS_UNSUPPORTED`, keeping MongoDB's own error (code 20) on `cause`. All other MongoDB errors reach the caller unchanged. The code is registered in `docs/reference/error-reference.md`.

### FR4 — Mongo runtime transaction API

- Add a Mongo runtime transaction helper/surface that hides session plumbing from users.
- The transaction runtime scope must expose `execute(plan, options?)` with the same row typing as normal runtime execution.
- Middleware context scope must be `transaction` for executions routed through a transaction.
- Each transaction-scoped execution must still mint a fresh `planExecutionId`.
- Abort signals must continue to flow through lower/encode/decode/stream boundaries as they do for normal Mongo runtime execution.
- Transaction-scoped results must not be safely consumable after the transaction has ended; mirror the SQL invalidation behavior.

### FR5 — Mongo facade transaction API

- Add `transaction<R>(fn: (tx: MongoTransactionContext<TContract>) => PromiseLike<R>, options?: MongoTransactionOptions): Promise<R>` to `MongoClient<TContract>`.
- `MongoTransactionOptions` follows the MongoDB driver's transaction options (`readConcern`, `writeConcern`, `readPreference`, `maxCommitTimeMS`, `timeoutMS`) plus a Prisma `retry` flag. `retry` defaults to `true`; `retry: false` runs the callback once.
- `MongoTransactionContext<TContract>` must expose, with the same names and meaning as the PostgreSQL transaction context:
  - `tx.orm`, equivalent in type to `db.orm`, but executing through the transaction scope;
  - `tx.query(plan)`, which **runs** a plan built with `db.query` and returns rows (`tx.queryRows()` collects them);
  - `tx.execute(plan)`, which runs a plan in the transaction.
- Query builders stay on `db` (`db.query`, `db.raw`). `tx` does not build plans. On MongoDB `db.query` builds while `tx.query` runs; aligning that is out of scope and tracked separately (D3).
- The transaction callback return type must be preserved exactly in the returned `Promise<R>`.
- The transaction context must not expose nested `transaction()`.
- `db.transaction(...)` must lazily create the runtime just like `db.orm` terminals and `db.runtime()` do today.

### FR6 — Mongo transaction behavior

- On callback success, all transaction-scoped writes commit atomically.
- On callback error, all transaction-scoped writes abort and the callback error is rethrown unless abort/cleanup fails with a more specific transaction failure envelope.
- Reads inside the transaction observe writes made earlier in the same transaction.
- Reads outside the transaction do not observe uncommitted transaction writes.
- Transaction support requires a MongoDB replica set or sharded cluster. The implementation must not silently degrade to non-transactional execution on standalone MongoDB; it fails with `DRIVER.TRANSACTIONS_UNSUPPORTED` (FR3).
- **The callback can run more than once.** The driver re-runs it after a `TransientTransactionError` and retries an unknown commit result (`UnknownTransactionCommitResult`), up to 120 seconds or `timeoutMS`. `retry: false` runs the callback once.
- Queries cannot run in parallel inside one transaction. A `Promise.all` of queries at the start fails with MongoDB code 117 (`ConflictingOperationInProgress`); this is documented, not serialized by Prisma.
- The transaction time limit is the server setting `transactionLifetimeLimitSeconds`, not a transaction option. `timeoutMS` limits only the client side.
- Queries made through `tx` after the transaction ends fail with `RUNTIME.TRANSACTION_CLOSED`.

## Non-Functional Requirements

- Keep the public user-facing shape consistent: `db.transaction(async (tx) => { ... })` for Postgres, SQLite, and MongoDB.
- Avoid a broad cross-family transaction abstraction in the first implementation. SQL and Mongo may share surface concepts, but their runtime internals should remain family-specific until a common abstraction has proven value.
- Preserve existing SQL runtime semantics for Postgres and SQLite.
- Preserve existing Mongo non-transaction execution behavior for callers that do not call `db.transaction(...)`.
- Follow repo constraints:
  - write or update tests before implementation;
  - no `any`;
  - no bare production `as` casts;
  - no lint suppressions;
  - no TypeScript import extensions;
  - no backwards-compat aliases unless explicitly requested.

## Non-goals

- Adding or changing Postgres transaction behavior.
- Adding a cross-family framework-level `TransactionalRuntime` abstraction in this project.
- Mongo migration/control DDL transactions. Mongo DDL remains resumable/verify-gated, not transactionally rolled back across spaces.
- Nested transactions or savepoints.
- A manual transaction handle (for example `db.beginTransaction()` with explicit commit/abort). Proposed as a separate issue (D6).
- Serializing or otherwise supporting parallel queries inside one Mongo transaction (D5).
- Renaming MongoDB's `db.query` (builds) to match PostgreSQL's `db.query` (runs) (D3).
- Change streams or other session-adjacent Mongo features.
- Example/demo updates before explicit approval, per repo rules.

# Acceptance Criteria

## SQLite facade parity

- [ ] `SqliteClient<TContract>` exposes `transaction<R>(...)`.
- [ ] `SqliteTransactionContext<TContract>` exposes `sql`, `orm`, `execute`, and `executePrepared`.
- [ ] `tx.sql` has the same type as `db.sql`.
- [ ] `tx.orm` has the same type as `db.orm`.
- [ ] `tx.transaction` is absent at the type level and at runtime.
- [ ] `db.transaction(async () => value)` returns `Promise<typeof value>`.
- [ ] Successful SQLite facade transactions commit.
- [ ] Failing SQLite facade transactions roll back.
- [ ] ORM write/read inside a SQLite facade transaction uses the transaction scope.
- [ ] Escaped SQLite transaction results reject after transaction end.
- [ ] `db.transaction(...)` after `db.close()` rejects with `Error('SQLite client is closed')`.

## Mongo runtime and driver

- [ ] `MongoDriver` or a closely scoped companion interface can execute commands inside a `ClientSession` transaction.
- [ ] Every supported Mongo wire command receives `{ session }` when executed in a transaction.
- [ ] Sessions are ended on success and failure.
- [ ] Runtime middleware sees `ctx.scope === 'transaction'` inside Mongo transactions.
- [ ] Runtime middleware sees a fresh `planExecutionId` for each transaction-scoped execution.
- [ ] Mongo transaction-scoped execution preserves existing abort-signal behavior.
- [ ] Escaped Mongo transaction results reject after transaction end.

## Mongo facade

- [ ] `MongoClient<TContract>` exposes `transaction<R>(...)`.
- [ ] `MongoTransactionContext<TContract>` exposes `orm`, `query(plan)`, `queryRows(plan)`, and `execute(plan)`, all running in the transaction.
- [ ] `tx.orm` has the same type as `db.orm`.
- [ ] `tx.query(plan)` accepts a plan built with `db.query` / `db.raw` and returns its rows with the same row typing.
- [ ] `db.transaction(fn, options?)` accepts `MongoTransactionOptions` (`readConcern`, `writeConcern`, `readPreference`, `maxCommitTimeMS`, `timeoutMS`, `retry`); options are forwarded to the driver.
- [ ] `tx.transaction` is absent at the type level and at runtime.
- [ ] `db.transaction(async () => value)` returns `Promise<typeof value>`.
- [ ] `db.transaction(...)` lazily creates the runtime when needed.
- [ ] `db.transaction(...)` after `db.close()` rejects with `Error('Mongo client is closed')`.

## Mongo behavior

- [ ] A Mongo transaction that writes multiple documents commits all writes on success.
- [ ] A Mongo transaction that throws after one or more writes rolls back all writes.
- [ ] A read inside the Mongo transaction observes a prior write from the same transaction.
- [ ] A read outside the Mongo transaction cannot observe uncommitted writes.
- [ ] The transaction e2e tests run against `MongoMemoryReplSet`, not standalone `MongoMemoryServer`.
- [ ] Running against a standalone `mongod` rejects with `DRIVER.TRANSACTIONS_UNSUPPORTED`, with MongoDB's error (code 20) on `cause`, and does not run non-transactionally.
- [ ] A transient error re-runs the callback by default; with `retry: false` the callback runs once.
- [ ] A duplicate-key error inside the callback aborts the transaction and reaches the caller unchanged.
- [ ] A `Promise.all` of queries at the start of a transaction fails with MongoDB code 117 (documented behavior).
- [ ] `tx` queries after the transaction ends reject with `RUNTIME.TRANSACTION_CLOSED`.
- [ ] The user-facing docs (prisma-web `fundamentals/transactions` and the pages listed in prisma-web#2) match the shipped behavior.

# Adapter impact

- `packages/3-targets/sqlite/9-facade/**` — add facade transaction context type, client method, type tests, unit/facade tests, and possibly e2e coverage.
- `packages/2-mongo-family/6-transport/mongo-lowering/**` — extend Mongo driver/queryable types for transaction/session-capable execution.
- `packages/3-targets/mongo/3-driver/**` — implement session-backed command execution, transaction lifecycle, options forwarding, and the standalone-server error.
- `packages/2-mongo-family/7-runtime/**` — add transaction-scoped runtime execution and middleware context scope handling.
- `packages/3-targets/mongo/9-facade/**` — add facade transaction context type, `options` argument, client method, and e2e/type tests.
- `docs/reference/error-reference.md` — `DRIVER.TRANSACTIONS_UNSUPPORTED`.
- `packages/3-extensions/middleware-cache/**` — no expected implementation change, but Mongo transaction tests should confirm transaction scope bypasses runtime-only cache behavior the same way SQL does.

# References

- SQLite facade: `packages/3-targets/sqlite/9-facade/src/runtime/sqlite.ts`
- Postgres facade transaction precedent: `packages/3-targets/postgres/9-facade/src/runtime/postgres.ts`
- SQL runtime transaction helper: `packages/2-sql-family/5-runtime/src/sql-runtime.ts`
- SQL driver transaction interfaces: `packages/2-sql-family/4-lanes/relational-core/src/ast/driver-types.ts`
- SQLite driver transaction implementation: `packages/3-targets/sqlite/3-driver/src/sqlite-driver.ts`
- Mongo runtime: `packages/2-mongo-family/7-runtime/src/mongo-runtime.ts`
- Mongo driver interface: `packages/2-mongo-family/6-transport/mongo-lowering/src/driver-types.ts`
- Mongo driver implementation: `packages/3-targets/mongo/3-driver/src/mongo-driver.ts`
- Mongo facade: `packages/3-targets/mongo/9-facade/src/runtime/mongo.ts`
- Mongo replica-set e2e tests: `packages/3-targets/mongo/9-facade/test/mongo.e2e.test.ts`
- Mongo DDL transaction non-goal precedent: `packages/3-targets/mongo/1-target`
- Agreed user experience, written as docs: https://github.com/RaschidJFR/prisma-web/pull/2 (main page `apps/docs/content/docs/orm/fundamentals/transactions.mdx`)
- Prototype and design decisions: https://github.com/RaschidJFR/prisma-orm/pull/1

# Decisions (agreed)

These replace the earlier open questions 1, 2 and 4.

- **D1 — Low-level shape.** Callback-based, around `ClientSession.withTransaction()`. No explicit begin/commit handle.
- **D2 — Options and retries.** `db.transaction(fn, options?)`, with the driver's transaction options plus `retry`. Driver retries stay on by default; `retry: false` runs the callback once.
- **D3 — Names inside `tx`.** `tx.query(plan)` and `tx.execute(plan)` run plans, as on PostgreSQL. Builders stay on `db`.
- **D4 — Standalone server.** Structured `DRIVER.TRANSACTIONS_UNSUPPORTED` error with the original error on `cause`; other errors pass through.
- **D5 — Parallel queries.** Unsupported by MongoDB inside one transaction; documented, not serialized.
- **D6 — No manual transaction API** in this project.
- **D7 — Time limit** is the server setting `transactionLifetimeLimitSeconds`; `timeoutMS` is client-side only.
- **D8 — Error matching.** Users and docs identify errors by `code` (Prisma's `error.code`, MongoDB's `error.code` or error label), never `instanceof`, which breaks when several copies of an error class are bundled. The MongoDB docs examples must not use `instanceof` (the PostgreSQL docs examples are out of scope for this project), and the project must not export an error class for users to check against.
- **D9 — No nested transactions on Mongo.** The SQL facades nest transactions with savepoints ([ADR 326](../../docs/architecture%20docs/adrs/ADR%20326%20-%20A%20nested%20transaction%20is%20a%20savepoint.md)). MongoDB has no savepoints, so the Mongo `tx` has no `transaction()` member, in the type or at runtime. ADR 326 says MongoDB "has no transactions"; update that line when this ships.

# Open Questions

1. **`retry: false` scope.** Should `retry: false` also stop the driver retrying a commit whose outcome is unknown (`UnknownTransactionCommitResult`), or only re-running the callback?
   - Undecided. Must be settled before implementing the `options` argument.

2. **Mongo result invalidation.** Should Mongo reuse a family-neutral helper for guarding escaped `AsyncIterableResult` values?
   - Default assumption: implement Mongo-local parity with SQL first; extract only if duplication becomes meaningful.

3. **Options parity with the SQL facades.** SQL facades take `{ isolationLevel, timeout }`; `timeout` is a deadline that invalidates the transaction and rejects with `RUNTIME.TRANSACTION_TIMEOUT`. The agreed Mongo options are the driver's (`readConcern`, `writeConcern`, `readPreference`, `maxCommitTimeMS`, `timeoutMS`) plus `retry`, where `timeoutMS` limits only the client side and the server limit is `transactionLifetimeLimitSeconds`. Should Mongo also accept `timeout` with the SQL meaning, and should `isolationLevel` map to a read concern?
   - Undecided. The docs in prisma-web#2 currently show the driver options only. Settle before implementing the `options` argument.
