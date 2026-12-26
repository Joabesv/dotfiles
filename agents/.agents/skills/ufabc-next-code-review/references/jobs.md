# Jobs, queues and external calls

New background work uses the builder in `packages/queues`, registered in `apps/core/src/jobs/registry.ts`. The legacy `apps/core/src/queue/` system is frozen.

## Builder

```ts
export const pdfDownloadJob = defineJob(JOB_NAMES.COMPONENTS_ARCHIVES_PROCESSING_PDF)
  .input(z.object({ rawUrl: z.string().url(), componentId: z.string() }))
  .concurrency(3)
  .handler(async ({ job, app }) => { /* validate, call a service, return */ });
```

- `.input(zod)` — payload schema, validated before the handler runs.
- `.iterator('key')` — splits an array payload into one job per item.
- `.concurrency(n)` / `.rateLimit(max, duration)` — throttle. Required for anything that fans out to Moodle, S3, SIGAA or the parser.
- `.every('pattern')` — scheduled job.
- Handler context: `{ job, app, manager }`. `manager.dispatchFlow` enqueues a parent/child flow.
- Defaults: 3 attempts with exponential backoff (1s). Retention is set by the worker, not by the job.

## Rules

- The name is a `JOB_NAMES` constant and the job appears in `jobRegistry`; an unregistered job never runs.
- The handler validates, calls a service, returns a plain object. Rules, queries and connector calls belong in the service.
- `UnrecoverableError` (from `bullmq`) for permanent failures — bad payload, impossible precondition. Plain throws for transient failures, so the builder retries.
- Never catch an error only to log it and return success: the job silently loses work.
- Assume at-least-once: the same job can run twice. Guard on stored state or upsert on the natural key.
- Payload schemas change additively (optional fields) so jobs already in Redis survive a deploy.

## Memory and external bodies

Jobs are where a worker process dies. The reference is `ArchiveEngine.downloadAndUpload`:

- Stream large bodies (`PDF`, exports, heap snapshots) straight to S3 with an explicit `ContentLength`; do not hold the file in memory.
- When a size is unknown, buffer under a hard cap and fail loudly past it.
- Close or destroy a stream on every failure path, and forward source errors to the consumer so a dropped connection fails the job instead of hanging.
- Bound in-process fan-out (a small worker pool over the items) and per-item pacing; a `Promise.all` over hundreds of external calls is a blocker.
- Log sizes and counts, not bodies.

## Scheduling and pacing

- Delays that exist for production pacing are configurable and zero in tests.
- Batch size × per-item delay must fit inside the schedule interval; if it cannot, say so in the PR.

## Queue changes

Renamed or removed queue/job names need a plan for the jobs already queued (drain, migrate or accept loss). See `rollout.md` (ROL-3).
