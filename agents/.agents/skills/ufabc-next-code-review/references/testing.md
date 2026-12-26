# Testing

Two suites, both in `apps/core/tests`, run with Vitest (`apps/core/vitest.config.ts`, 60s test timeout).

| Suite | Folder | Purpose |
|---|---|---|
| Unit | `tests/unit/*.spec.ts` | Pure logic and services with mocked seams |
| Integration | `tests/integration/**/*.spec.ts` | The real app against real infrastructure |

## Unit tests

- Mock at a seam we own: `vi.mock('../../src/connectors/moodle.js', …)`, `vi.mock('../../src/repositories/…')`, `vi.mock('../../src/models/…')`. Never mock a third-party library's surface.
- Build the object under test directly (`new ArchiveEngine({ session, s3Connector })`) and pass doubles as `as never` where the type is the real connector.
- Assert behaviour: returned value, uploaded bytes, the state a double ended in. Not private methods or call order.
- A double that consumes a stream must consume the real stream (`for await`), so the production code path is exercised.

## Integration tests

- Boot the stack with `startTestStack()` from `@next/testing/containers`: MongoDB, Redis and LocalStack in Testcontainers, plus the S3 bucket.
- Register the app through `buildApp` with `{ config: { ...stack.config, NODE_ENV: 'test' } }`.
- Drive the app with `app.inject({ method, url, headers, payload })`; assert status and body.
- External HTTP (Moodle) is mocked with `nock` through `@next/testing/mocks` (`moodleMock.setupArchiveFlow`, `moodleMock.cleanup`).
- Async work: wait with `waitForJobCompletion(queue)` from `@next/testing/methods`, never `sleep`.
- Env is required by the config schema (`ALLOWED_ORIGINS`, `AWS_*`, `OAUTH_GOOGLE_*`, `UFABC_PARSER_*`, …). CI provides dummy values; locally, reuse CI's values.

## Rules

- A new write endpoint or job needs an integration test (TEST-1).
- A test never writes to the database and never enqueues a job by hand; it goes through the endpoint and the app's own workers.
- No real student data, RA, name, grade or Moodle session anywhere (SEC-2). Generate payloads.
- Tests are independent: each sets up its own state and does not depend on order.
- No `sleep`, no fixed delay, no retry loop around a flaky assertion.
- Do not copy implementation logic into the test to compute the expected value; assert the contract.

## CI

`.github/workflows/ci.yml` builds, lints (only where a package defines the script) and type-checks the affected packages on a PR, then runs `pnpm --filter @next/container test` — a package that does not exist. **No test runs in CI.** Treat local output as the only test evidence, and never write "CI checks the tests" in a PR body.

## Known local caveat

The integration suite cannot boot on every machine: `buildApp` may time out (`Plugin did not start in time: 'buildApp-auto-1'`) when env or containers are missing. That failure also happens on untouched `main`, so it is not evidence about the change — say so instead of blaming the diff.
