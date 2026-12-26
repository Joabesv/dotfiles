# Layers

`apps/core` is a Fastify API with two endpoint systems. `apps/web`, `apps/extension` and `apps/static` are clients; shared code lives in `packages/*`.

```
apps/core/src/
├── app.ts                  # builds the app, registers plugins, hooks, controllers, error handler
├── server.ts               # listens; no logic
├── constants.ts            # shared constants, JOB_NAMES, enums
├── plugins/
│   ├── external/config.ts  # env validated with zod once
│   └── v2/                 # aws, db, queue, swagger, error handler
├── routes/
│   ├── autohooks.ts        # PUBLIC_ROUTES / EXTENSION_ROUTES, JWT default
│   └── <area>/index.ts     # filesystem routes
├── controllers/<area>-controller.ts   # explicit v2 controllers (FastifyPluginAsyncZod)
├── services/<area>-service.ts
├── repositories/<area>-repository.ts
├── models/<Model>.ts
├── mappers/<area>-mapper.ts
├── schemas/<area>.ts       # zod schemas, per resource
├── jobs/
│   ├── registry.ts
│   └── <job-name>.ts
├── connectors/<external-api>.ts
├── hooks/                  # auth, session, permission
├── errors/                 # base-error.ts, custom-errors.ts
├── utils/                  # pure helpers, logger, aws-client-options
├── queue/                  # LEGACY job system, do not extend
└── lib/, types/
```

## Call direction

```
route | controller | job  ->  service  ->  repository  ->  model
                                  |
                                  +->  connector  ->  external API / S3 / Moodle / SIGAA
                                  +->  mapper     ->  response shape
```

- A controller parses and replies; a job validates and delegates. Neither holds rules.
- A service orchestrates: it may call several repositories, connectors and mappers. Rules that fit one resource stay in its service.
- A repository is the only place with Mongoose calls, projections and query objects.
- A connector is the only place with an HTTP client, SDK client, timeout and vendor error type.

## Base classes

| Base | Constructor | Gives |
|---|---|---|
| `BaseService` | `{ globalTraceId }` | `this.logger` (child with class name), `this.globalTraceId` |
| `BaseRepository` | `{ globalTraceId }` | `this.logger` (component + module) |
| `BaseRequester` | `baseURL, globalTraceId` | `request`, `requestRaw`, outgoing/incoming logs, `global-trace-id` header |
| `BaseAWSConnector` | client | request/response logging middleware |

Constructors always accept `{ globalTraceId }` and pass it down. A service created inside a controller takes `request.id` as `globalTraceId`.

## Endpoints

- **v2 controllers** (`controllers/`): typed with `fastify-type-provider-zod`, registered in `app.ts`. Use `schema: { querystring | params | body, response }` and `preHandler` for auth/permission.
- **Filesystem routes** (`routes/`): autoloaded, auth decided in `autohooks.ts` by prefix.
- A path is served by one of them. Two handlers for the same path, or a new v2 controller that duplicates an existing route, is a blocker.

## Config and secrets

- `plugins/external/config.ts` validates env with zod; code reads `app.config.*`.
- Legacy call sites still read `process.env` directly (`queue/`, `connectors/ufabc-parser.ts`, `utils/logger.ts`). Do not add new ones.
- Secrets come from the environment and the encrypted env file (`git-secret`). They are never committed.

## Errors and responses

- Throw `NextError` subclasses from `errors/custom-errors.ts` with `code` (`NEX####`), `httpStatus`, `description` and `translatedDescription`.
- The global error handler formats the response. A controller or hook that calls `reply.status().send()` for an error bypasses it.
- `additionalData` carries keys, never `_id`, tokens or personal data.

## Vocabulary

`CONTEXT.md` is the glossary. Use `subject`, `component`, `enrollment`, `student`, `teacher`, `comment`, `reaction`, `history`, `graduation`, `season` in code, tests and PR text.
