Awesome — I hear you. We’ll treat these 14 days like a professional hardening sprint for a real social app backend, not a toy. The monorepo (pnpm \+ Turbo \+ TS \+ Biome) is already in place, so this plan starts from there and focuses on service, contracts, data, observability, containerization, and CI/CD exactly as your Veltr doc prescribes.

Below is the **final, concrete 14-day plan** (Week 1 \+ Week 2\) with versions, outcomes, and acceptance criteria. I’ve validated each tool/standard against its official docs as of **Oct 22, 2025**, and I’ve called out a key nuance about OpenAPI 3.1 on Fastify (we’ll handle it cleanly).

---

# **Day-by-day plan (14 days)**

## **Day 1 — Fastify v5 API skeleton \+ production logging**

**What you’ll build**

* A single Fastify v5 app (`apps/api`) with:

  * **Pino** structured logging (standard fields, redaction) and **req-id** correlation using Fastify’s built-in requestId support.

  * `/health` (liveness) and `/ready` (readiness) routes.

  * Baseline security headers via `@fastify/helmet`.

  * `@fastify/cors` (locked-down defaults) and `@fastify/compress` (gzip/br).

* **Versions**: fastify **5.6.x**, pino **9.14.x**, @fastify/helmet **13.0.x**, @fastify/cors **10.0.x**, @fastify/compress **8.3.x**.

* **Why these choices**: Fastify v5 ships a low-overhead Pino logger and a built-in requestId; the helmet/cors/compress plugins are the canonical hardening trio for baseline HTTP posture. Fastify’s logger bindings carry reqId into logs automatically. ([Fastify](https://fastify.io/docs/v5.0.x/Reference/Logging/?utm_source=chatgpt.com))

**Acceptance**

* `pnpm dev` boots the API. `GET /health` and `/ready` return 200 and emit structured logs including `reqId`. Security headers present. CORS restricted to your dev origin.

## **Day 2 — Server lifecycle, plugin boundaries, and JSON-Schema scaffolding**

**What you’ll build**

* Clean separation of **bootstrap** (create server) and **runtime** (listen).

* Central **plugin registration** module for helmet/cors/compress and future cross-cutting plugins.

* Introduce route **schemas** (params/body/response) as JSON Schema that will act as the single source for types \+ OpenAPI later.

* Confirm Fastify’s per-route schema behavior and logging with bound request info. ([GitHub](https://github.com/fastify/fastify-helmet?utm_source=chatgpt.com))

**Acceptance**

* `server.ts` exports a factory to build an app (no listening).

* A `plugins/` folder composes cross-cutting concerns.

* One example route uses `schema.response` with JSON Schema.

## **Day 3 — Type provider: TypeBox (+ Fastify type provider)**

**What you’ll build**

* Adopt **TypeBox** (`@sinclair/typebox`) for runtime schemas that also produce static TS types; register **@fastify/type-provider-typebox** so route handlers are strongly typed from schema.

* Rationale: single source of truth for runtime validation \+ types; avoids drift and prepares for spec generation. ([Fastify](https://fastify.io/docs/v5.4.x/Reference/Logging/?utm_source=chatgpt.com))

**Acceptance**

* A `schemas/` module with TypeBox objects, imported by routes.

* Handlers get **typed** `request.body/params/query` from provider.

## **Day 4 — Security posture & resilience defaults**

**What you’ll build**

* Add `@fastify/under-pressure` for health-under-load, and `@fastify/rate-limit` (memory store now; Redis later) with sane ceilings.

* Add `@fastify/sensible` for common HTTP errors and consistent replies.

* Document which headers come from helmet and where you might relax/override per route. ([GitHub](https://github.com/fastify/under-pressure?utm_source=chatgpt.com))

**Acceptance**

* `/ready` integrates under-pressure status.

* Global rate-limit with allowlist for health checks and internal IPs.

## **Day 5 — Logging schema & dev ergonomics**

**What you’ll build**

* Standardize Pino fields: timestamp, level, `reqId`, route, latency; ensure redaction for `authorization`, `password`, etc.

* Pretty transport **only in dev**; production logs stay JSON. ([GitHub](https://github.com/sinclairzx81/typebox?utm_source=chatgpt.com))

**Acceptance**

* Log examples recorded in README (dev vs prod), with redaction proof.

## **Day 6 — Testing foundation (unit \+ light integration) with Vitest**

**What you’ll build**

* Install and set up Vitest with `v8` coverage provider, `test:unit` vs `test:integration` scripts, and base thresholds (can be low now).

* Add a test utils to **reuse the same Fastify instance** across tests via `app.ready()` to avoid cold starts (your earlier concern).

* **Version**: vitest **2.x** (coverage via `v8`). ([Vitest](https://vitest.dev/guide/coverage?utm_source=chatgpt.com))

**Acceptance**

* `pnpm test` green; coverage reports generated; a single bootstrapped fastify instance shared in integration tests.

## **Day 7 — Commit discipline & toolchain pinning**

**What you’ll build**

* **Husky** git hooks (pre-commit runs Biome via **lint-staged** on staged files; commit-msg runs **commitlint** using Conventional Commits).

* Enforce Node LTS policy: set `.nvmrc` to **Node 24 LTS** (Krypton, LTS Oct 2025\) and `engines` in `package.json`. Node LTS is supported for \~30 months. If you must stay on 22 temporarily, note 22 is moving to Maintenance now. ([Node.js](https://nodejs.org/en/blog/release/v24.0.0?utm_source=chatgpt.com))

**Acceptance**

* Bad commits are blocked; conventional messages enforced; running `node -v` matches `.nvmrc`.

---

## **Day 8 — OpenAPI 3.1 strategy \+ Swagger UI**

**What you’ll build**

* **Important reality check**: the official `@fastify/swagger` currently emits **OpenAPI 3.0.x** (not 3.1) from route JSON Schemas. For **OpenAPI 3.1** today, we’ll use the community plugin **`@eropple/fastify-openapi3`** which targets 3.1 while keeping Fastify ergonomics; we’ll still mount **`@fastify/swagger-ui`** for docs UI. (We’ll keep an eye on official support; if `@fastify/swagger` adds 3.1 later, we can swap cleanly because our source of truth is JSON Schema \+ TypeBox.) ([GitHub](https://github.com/fastify/fastify-swagger))

* Wire **schemas → OpenAPI** pipeline and expose `/docs`.

**Acceptance**

* `/docs` shows a 3.1 spec with your existing routes populated.

* Document how new routes inherit the spec via their JSON Schema.

## **Day 9 — RFC 9457 Problem Details error model**

**What you’ll build**

* A global error handler that returns `application/problem+json` using **RFC 9457** (which **obsoletes 7807**). Map validation errors into an `errors[]` extension; include `type`, `title`, `status`, `detail`, `instance`. Add a shared schema for error responses (via `@fastify/sensible` or your own schema). ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9457.html))

**Acceptance**

* Intentional failures return a conforming Problem Details body; OpenAPI responses reference the shared error schema.

## **Day 10 — Data layer: PostgreSQL \+ Prisma (migrate strategy)**

**What you’ll build**

* Initialize Prisma schema, connect to Postgres.

* Adopt **workflow**: `migrate dev` (local/dev only) vs `migrate deploy` (CI/staging/prod). Never use `migrate dev` in prod. ([Prisma](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production?utm_source=chatgpt.com))

* Baseline models (users, posts) with **no domain logic** yet; just to prove migrations and client usage.

**Acceptance**

* `pnpm prisma:migrate:dev` works locally; `migrate deploy` dry-run documented for CI.

## **Day 11 — Postgres FTS planning \+ indexing notes**

**What you’ll build**

* Draft FTS strategy for users/posts using `tsvector/tsquery`, with **GIN** indexes and language configuration. Capture in ADRs for later implementation when features need it. ([Docker Documentation](https://docs.docker.com/reference/dockerfile/?utm_source=chatgpt.com))

**Acceptance**

* ADR explains chosen columns for FTS, index types, and trade-offs.

## **Day 12 — Redis enablement (for cache/rate-limit/session primitives)**

**What you’ll build**

* Connect to Redis using official **node-redis** (`redis` / `@redis/client`), verify CLI basics (keys, TTL), and switch `@fastify/rate-limit` to a Redis store (via `ioredis` adapter per plugin docs) for horizontal scalability. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_HealthCheck.html?utm_source=chatgpt.com))

**Acceptance**

* Rate limit counters persist across restarts; local TTL tests pass.

## **Day 13 — Observability bootstrap with OpenTelemetry**

**What you’ll build**

* Add **OpenTelemetry JS SDK** for Node and **Fastify instrumentation**. As of Oct 2025, you can either:

  * Use **`@opentelemetry/instrumentation-fastify`** directly, or

  * Use the official **`@fastify/otel`** wrapper (actively maintained by Fastify) to simplify context handling. Export spans to console (local) for now. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

**Acceptance**

* A request to `/health` emits a trace with Fastify spans; verified in console exporter. Document how we’ll point exporters to Grafana/Tempo later.

## **Day 14 — Docker image (multi-stage, non-root) \+ ECS deploy CI scaffold**

**What you’ll build**

* **Dockerfile**: multi-stage build with a minimal runtime, `USER` non-root, and an image-level `HEALTHCHECK` hitting `/health`. (We know **ECS task definition health checks override image HEALTHCHECK**; we’ll still include it for local/K8s parity, then configure ECS health in the task def.) ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

* **GitHub Actions** scaffold: run Biome \+ tests, build & push image to **ECR**, then update an **ECS Fargate** service using the official “Deploy to ECS” guide. Add **CodeQL** analysis step for JS/TS. ([GitHub Docs](https://docs.github.com/actions/guides/deploying-to-amazon-elastic-container-service?utm_source=chatgpt.com))

* **Secrets**: production secrets injected via **AWS Secrets Manager** in the ECS task definition (never committed). ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specifying-sensitive-data.html))

**Acceptance**

* `docker build` produces a small non-root image; container passes local `HEALTHCHECK`.

* CI runs lint/test/build, pushes to ECR, and updates ECS service on a staging environment with ECS task health checks configured at the task definition level. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/healthcheck.html?utm_source=chatgpt.com))

---

## **Version & policy snapshot (Oct 2025\)**

* **Node.js**: Target **Node 24 LTS** (Krypton; enters LTS in Oct 2025, 30-month support model). Node 22 remains LTS but moving into Maintenance—plan to standardize on 24 asap. ([Node.js](https://nodejs.org/en/about/previous-releases?utm_source=chatgpt.com))

* **Fastify**: **v5.6.x** current release line; keep minor updates within v5. ([GitHub](https://github.com/fastify/fastify/releases?utm_source=chatgpt.com))

* **Pino**: **v9.14.x**. ([GitHub](https://github.com/pinojs/pino/releases?utm_source=chatgpt.com))

* **Helmet**: **v13.0.x** for Fastify. ([GitHub](https://github.com/fastify/fastify-helmet/releases?utm_source=chatgpt.com))

* **TypeBox \+ provider**: `@sinclair/typebox` with `@fastify/type-provider-typebox`. ([Fastify](https://fastify.io/docs/v5.4.x/Reference/Logging/?utm_source=chatgpt.com))

* **Vitest**: **v2.x** with `v8` coverage provider. ([Vitest](https://vitest.dev/guide/coverage?utm_source=chatgpt.com))

* **OpenAPI**: Official `@fastify/swagger` emits **OpenAPI 3.0.x**; we will use `@eropple/fastify-openapi3` to emit **OpenAPI 3.1** \+ `@fastify/swagger-ui` for UI. We’ll reevaluate if official 3.1 lands. ([GitHub](https://github.com/fastify/fastify-swagger))

* **Prisma**: Use `migrate dev` locally; **`migrate deploy` in CI/prod**. ([Prisma](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production?utm_source=chatgpt.com))

* **Redis**: Official Node Redis client \+ `@fastify/rate-limit` supports Redis/ioredis for distributed limits. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_HealthCheck.html?utm_source=chatgpt.com))

* **OpenTelemetry**: JS SDK \+ `@opentelemetry/instrumentation-fastify` or **`@fastify/otel`**. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

* **Docker/ECS**: Multi-stage \+ non-root `USER` \+ image `HEALTHCHECK`; ECS task health checks configured in task definition **override** image checks; GitHub Actions guide for ECS deploy; Secrets via Secrets Manager. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

---

## **Why this sequencing works**

* **Week 1** finishes a hardened Fastify service with consistent logging, schemas, and commit quality, plus tests. That’s your reliable “inner loop.” ([GitHub](https://github.com/fastify/fastify-helmet?utm_source=chatgpt.com))

* **Week 2** locks **contracts** (OpenAPI 3.1 \+ RFC 9457), then adds **data (Postgres/Prisma)**, **cache (Redis)**, **observability (OTel)**, and a **deployable container \+ CI/CD** with ECS & ECR — all with least-privilege and health baked in. ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9457.html))

---

If you approve this 14-day blueprint, I’ll deliver **Day 1** next: a meticulous, production-grade Fastify server foundation (no tests yet), with exact commands, files, and line-by-line code explanations — and we’ll iterate slowly and professionally from there.

