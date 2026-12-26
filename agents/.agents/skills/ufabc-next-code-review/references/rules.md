# Rules

Cite these ids in findings. A finding without an id is a nit at most.

## SEC: public boundary, secrets and personal data

The repository and every GitHub surface (PR body, comments, issues, CI logs) is public.

- **SEC-1** No secret, token, cookie, private URL, environment value or local path in source, tests, commits, PR bodies, issues or logs. A leaked value is always a blocker, and the fix includes rotating it.
- **SEC-2** No real student data anywhere: RA, name, history, coefficients, grades, enrollment PDFs, Moodle session IDs. Fixtures, tests and examples use generated values.
- **SEC-3** Never log personal data or credentials. Log the entity key (`studentKey`, `componentId`), never a name, grade, PDF content, session cookie or `sesskey`; truncate bodies when they must be logged.
- **SEC-4** Error payloads never leak internals: no stack traces, driver/database messages, `_id`, tokens or personal data in `description` or `additionalData`. Use `NextError` with a key-level `additionalData`.
- **SEC-5** A route must be protected deliberately. Public access comes from adding a prefix to `PUBLIC_ROUTES` in `apps/core/src/routes/autohooks.ts`, which matches by **prefix** — flag any new route that falls under an existing public prefix by accident, and any mutating route without `permissionVerifyHook` or an equivalent auth hook.
- **SEC-6** Webhook and integration endpoints authenticate themselves (shared key/signature hook), not only by being unlisted in `PUBLIC_ROUTES`.

## SIM: simplicity

- **SIM-1** Prefer the flatter shape. No layer, class or abstraction without a need that exists today.
- **SIM-2** No inheritance between services, repositories or connectors, and no `protected` members opened up for a subclass.
- **SIM-3** No passthrough methods that only forward to another class.
- **SIM-4** No dead code: unused exports, constants, methods, or a private helper with no caller.
- **SIM-5** No duplicated endpoints, schemas or blocks. The same endpoint exists once: a v2 controller and a filesystem route for the same path is a blocker.
- **SIM-6** A helper with a single caller is a private method of the class that owns the behaviour, or inlined when trivial. `utils/` is for helpers shared by more than one module. Constants live in `constants.ts`; a single-use constant there is not a finding.
- **SIM-7** One change per PR: no drive-by reformatting, renames or unrelated fixes.
- **SIM-8** No ad-hoc script, table or endpoint to investigate one case. Use logs, a query or a temporary script outside the app.

## LAY: layers (see `layers.md`)

- **LAY-1** One controller per resource; it parses the request, calls a service, replies with the service/mapper output. No rules, models or queries inline.
- **LAY-2** A controller calls services only — never a repository, model or connector directly.
- **LAY-3** A job calls the same service a controller would. Business rules, repositories and connectors inside a handler are a finding.
- **LAY-4** Repositories are the only place that touches Mongoose models and query objects. A service building a query or importing a model is a finding.
- **LAY-5** Connectors own every external API and SDK client: request building, `globalTraceId`, timeouts, typed results, and translation of vendor errors into `NextError`.
- **LAY-6** Mappers are flat: one model in, one response out, no I/O and no logic. They are the only place that renames fields.
- **LAY-7** Schemas are flat and per resource, in zod. Every route declares request and response schemas; types are inferred from them.
- **LAY-8** Hooks and middleware throw `NextError`; they never reply.
- **LAY-9** Utils are pure: no I/O of their own, no state, no knowledge of a collection. They receive what they need and return a value.
- **LAY-10** New background work uses `defineJob()` in `src/jobs/` and registers in `jobRegistry`; the legacy `src/queue/` system is not extended.
- **LAY-11** Config is read through `app.config` / the config plugin in new code. A new direct `process.env` read outside config and logger is a finding (legacy call sites are pre-existing).

## DATA: Mongo, ids and contracts

- **DATA-1** Never return a Mongoose document as the API payload: use `.lean()` plus an explicit projection/selection, and a mapper for the response shape.
- **DATA-2** Bound every query: pagination/`limit`, projection, and an index that serves the filter. An unbounded `.find({})` over a growing collection is a blocker.
- **DATA-3** No N+1: batch with `$in` or one aggregation instead of a query per item in a loop.
- **DATA-4** This app has no Mongo transactions (no `startSession`/`withTransaction` in `apps/core`). A multi-step write must therefore be idempotent and ordered so a retry or a crash cannot leave a half-state: guard on the stored status, use atomic `findOneAndUpdate`, and write state before dispatching the follow-up job. A read-then-write on a shared row without an atomic guard is a finding.
- **DATA-5** A natural key (`ra`, `studentKey`, `componentKey`) needs a unique index, not only an application-level check.
- **DATA-6** No hard deletes of academic or collaborative data (histories, comments, reactions, archives) without an explicit product decision; prefer a status transition.
- **DATA-7** `snake_case` stays inside the model/repository layer; `camelCase` appears only after a mapper. Never spread a document into a response.
- **DATA-8** One concept has one name, following `CONTEXT.md`: `subject` is the catalog discipline, `component` is its offering in a season. Do not reintroduce `disciplina` for a new field.
- **DATA-9** Do not change an external contract (portal client in `@next/services`, UFABC parser webhook payload, extension endpoints) in an unrelated PR. Contract changes move schema, handler, client and consumers together.

## JOB: jobs, queues and external calls (see `jobs.md`)

- **JOB-1** Every job has a zod input schema, a `JOB_NAMES` constant and an entry in `jobRegistry`.
- **JOB-2** Permanent failures throw `UnrecoverableError`; transient ones throw and let the builder retry. Swallowing an error to avoid a retry is a finding.
- **JOB-3** Assume every handler runs twice: retries and duplicate dispatches are normal. Guard on state or use an upsert keyed by the natural key.
- **JOB-4** Fan-out to an external service is bounded: `.concurrency()`/`limiter` on the job, and no unbounded `Promise.all` over external calls.
- **JOB-5** Never buffer a whole external body in memory in a hot path (PDFs, exports, heap snapshots). Stream to disk/S3 and pass `ContentLength`; flag `arrayBuffer()` on large responses.
- **JOB-6** Pacing delays (rate spacing, dispatch intervals) are configurable and zero in tests.
- **JOB-7** Job payload schemas are additive: new fields optional, so jobs already queued keep working across a deploy.

## CODE: naming and control flow

- **CODE-1** Never `new Error()`. Throw a class from `src/errors/custom-errors.ts` extending `NextError`.
- **CODE-2** A new error code takes the next free `NEX####` number and is never duplicated or reused for a different failure.
- **CODE-3** No code comments, including JSDoc that restates the signature. Rationale belongs in the PR body or an ADR.
- **CODE-4** `globalTraceId` flows through the whole chain: request context → service → repository/connector/job. Generating a fresh UUID mid-chain is a finding.
- **CODE-5** No `any`, no non-null assertion to silence the compiler; use `unknown` and narrow.
- **CODE-6** Route and job names describe what they do; a mutating route is not documented as read-only.
- **CODE-7** No static methods in new code. A single-caller helper is a private instance method on the class that owns the behaviour — if oxlint's `class-methods-use-this` fires, give the method a reason to be on the instance (its logger or state) instead of making it static. `utils/` is for helpers shared across modules. `ArchiveEngine` still carries pre-existing private statics, which are legacy and not a model to copy.
- **CODE-8** Logs are structured objects, never interpolated sentences, and never carry personal data (SEC-3).

## ROL: rollout

See `rollout.md`.

- **ROL-1** New index or schema change: additive, documented, and created before the code that depends on it runs.
- **ROL-2** Backfill or new job: how to trigger it, and the first run is small.
- **ROL-3** Queue or job rename: a drain plan for pending jobs.
- **ROL-4** The PR says what to watch after deploy and what a healthy run looks like.
- **ROL-5** Reversibility: say how to undo it, or say it cannot be undone.
- **ROL-6** Public PR hygiene: no personal data in the description, screenshots or logs; sanitized and approved before publishing.

## TEST: tests (see `testing.md`)

- **TEST-1** A new write endpoint or job has an integration test; non-trivial pure logic has a unit test. CI does not run `apps/core` tests (`.github/workflows/ci.yml` filters `@next/container`, which does not exist), so "has a test" means the command the reviewer ran locally — never cite CI as test evidence.
- **TEST-1b** An integration test that asserts a route which no longer exists is not coverage; check the route is registered before trusting the test.
- **TEST-2** Integration tests drive the app through its HTTP surface (`app.inject`), not by writing to the database or calling jobs directly.
- **TEST-3** Unit tests mock at a seam we own (connector, repository, SDK wrapper), never a third-party library's surface.
- **TEST-4** Assert behaviour: the response, the re-read state, the uploaded bytes. Not private methods, call order or implementation copies.
- **TEST-5** No `sleep` or fixed delay; poll with a timeout (`waitForJobCompletion` and friends).
- **TEST-6** Tests are independent and deterministic, with generated data — never real student data.
- **TEST-7** Do not weaken an assertion to make a flaky test pass; fix the source of the flakiness.
