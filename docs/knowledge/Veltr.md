# **Veltr — Capstone Back-End (10-Month Build)**

## **Purpose**

Build a production-grade social backend that proves mid-level competence through real cloud deployment, performance, reliability, and security—not toy APIs. Minimal paperwork, maximal shipping.

## **What Veltr is (project intro)**

**Veltr** is a Twitter-class micro-posting backend (with optional communities) focused on the hard problems: follow graph, hybrid fan-out timelines, real-time notifications, search, media pipeline, observability, and cost-sane cloud operations. We optimize for **REST \+ OpenAPI contracts**, strong error semantics, predictable latency, and clear SLOs. We deploy in **AWS Middle East (UAE) – me-central-1** for locality. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/aws/now-open-aws-region-in-the-united-arab-emirates-uae/?utm_source=chatgpt.com))

## **Tech stack (final)**

* **Language/Runtime:** Node.js (LTS) \+ TypeScript. Follow Node LTS policy (12 months active \+ 18 months maintenance) and track branches (22 LTS; 24 current). ([GitHub](https://github.com/nodejs/Release?utm_source=chatgpt.com))

* **HTTP framework:** **Fastify** with JSON-Schema validation/serialization (high-perf). ([fastify.io](https://fastify.io/docs/latest/Reference/Validation-and-Serialization/?utm_source=chatgpt.com))

* **API contract:** **OpenAPI 3.1**; errors via **RFC 9457 Problem Details** (application/problem+json). ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

* **DB/ORM:** **PostgreSQL** \+ **Prisma** (type-safe client & migrations). ([Prisma](https://www.prisma.io/docs/getting-started/setup-prisma/start-from-scratch/relational-databases-typescript-postgresql?utm_source=chatgpt.com))

* **Cache & limits:** **Redis** (sessions, cache-aside, rate-limits). ([Redis](https://redis.io/docs/latest/develop/clients/nodejs/?utm_source=chatgpt.com))

* **Events/async:** **Redpanda** (Kafka-API compatible) for feed fan-out, notifications, analytics. ([Redpanda Documentation](https://docs.redpanda.com/current/develop/kafka-clients/?utm_source=chatgpt.com))

* **Infra & deploy:** **Docker** → **AWS ECS** (Fargate/EC2). Prefer ECS (no control-plane fee); learn EKS (per-cluster fee typically **$0.10/hr**) for trade-off literacy. ([Amazon Web Services, Inc.](https://aws.amazon.com/ecs/pricing/?utm_source=chatgpt.com))

* **IaC & CI/CD:** Terraform; GitHub Actions \+ **CodeQL** code scanning. ([GitHub Docs](https://docs.github.com/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql?utm_source=chatgpt.com))

* **Observability:** **OpenTelemetry** (Node SDK) \+ Prometheus/Grafana/Loki. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

* **Load testing:** **k6** (JS scripts; run local/CI/cloud). ([Grafana Labs](https://grafana.com/docs/k6/latest/?utm_source=chatgpt.com))

* **Lint/format:** **Biome** (replaces ESLint \+ Prettier; faster). ([Biome](https://biomejs.dev/?utm_source=chatgpt.com))

## **What “end-to-end backend pipeline” means here**

From a blank repo to a live, observable system:

1. **Monorepo & DX:** pnpm workspaces, strict TS, path aliases, **Biome** for lint/format on commit. ([Biome](https://biomejs.dev/?utm_source=chatgpt.com))

2. **API surface:** Fastify routes with JSON-Schema; **OpenAPI 3.1** generated and published; **Problem Details (RFC 9457\)** error envelope. ([fastify.io](https://fastify.io/docs/latest/Reference/Validation-and-Serialization/?utm_source=chatgpt.com))

3. **Data layer:** Prisma migrations; seed; indices & FTS for posts/users; read-replica plan. ([Prisma](https://www.prisma.io/docs/getting-started/setup-prisma/start-from-scratch/relational-databases-typescript-postgresql?utm_source=chatgpt.com))

4. **Caching & limits:** Redis connection, safe rate-limiters, cache-aside for hot timelines. ([Redis](https://redis.io/docs/latest/develop/clients/nodejs/?utm_source=chatgpt.com))

5. **Events & workers:** Redpanda topics (posts, reactions, follow), idempotent consumers, dead-letter policy. ([Redpanda Documentation](https://docs.redpanda.com/current/develop/kafka-clients/?utm_source=chatgpt.com))

6. **Media:** S3 presigned uploads; async transcode hooks (queued).

7. **Security baseline:** OWASP ASVS-aligned controls (authN/Z, secrets, validation, logging). Argon2id for password storage. ([OWASP Foundation](https://owasp.org/www-project-application-security-verification-standard/?utm_source=chatgpt.com))

8. **Observability:** OTel traces/metrics/logs → dashboards/alerts. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

9. **CI/CD & quality:** GH Actions (typecheck, unit/integration, docker build/push), **CodeQL** scan. ([GitHub Docs](https://docs.github.com/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql?utm_source=chatgpt.com))

10. **Infra & deploy:** Terraform networking, RDS Postgres, ElastiCache Redis, ECS services behind ALB; blue/green rollout. ([Amazon Web Services, Inc.](https://aws.amazon.com/ecs/pricing/?utm_source=chatgpt.com))

11. **Perf gates:** k6 smoke/perf suites with thresholds tied to SLOs. ([Grafana Labs](https://grafana.com/docs/k6/latest/?utm_source=chatgpt.com))

## **Build cadence: 10 months, shipping weekly**

We’ll spend **Days 1–14** on a rock-solid foundation, then build continuously. No heavy docs; only essentials (runbook snippets, SLOs, ADR bullets when they unblock work).

### **Phase 0 — Turbo Foundations (Days 1–14)**

* **Week 1:** Repo, pnpm, strict TS, **Biome**, Fastify skeleton, health/readiness

* **Week 2:** OpenAPI 3.1 \+ Problem Details, Prisma \+ Postgres, Redis, CI (Actions \+ CodeQL), Docker/ECS bootstrap, OTel init ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

### **Months 1–10 — Table of contents (week titles only)**

* **Week 3:** AuthN/AuthZ (Argon2id, JWT, refresh rotation) ([OWASP Foundation](https://owasp.org/Top10/A02_2021-Cryptographic_Failures/?utm_source=chatgpt.com))

* **Week 4:** Profiles & device sessions; RBAC (user/mod/admin)

* **Week 5:** Posts domain (text, mentions, hashtags)

* **Week 6:** Social graph (follow, block, mute)

* **Week 7:** Rate limits \+ Redis caching (hot keys, TTL strategy) ([Redis](https://redis.io/docs/latest/develop/clients/nodejs/?utm_source=chatgpt.com))

* **Week 8:** Search v1 (Postgres FTS \+ relevance ranks)

* **Week 9:** Timelines v1 (pull on read; denormalized counters)

* **Week 10:** Event bus bootstrap (Redpanda topics, producer/consumer libs) ([Redpanda Documentation](https://docs.redpanda.com/current/develop/kafka-clients/?utm_source=chatgpt.com))

* **Week 11:** Timelines v2 (hybrid fan-out with hot-account fallback)

* **Week 12:** Idempotent workers, retries, DLQs

* **Week 13:** Reactions (like/repost) and counters

* **Week 14:** Replies & threaded conversations

* **Week 15:** Notifications v1 (in-app)

* **Week 16:** Email digests \+ templates

* **Week 17:** Media pipeline v1 (S3 presigned uploads; limits)

* **Week 18:** Async media transforms \+ virus scan hook

* **Week 19:** Communities module (create/join/roles)

* **Week 20:** Community moderation & rules engine

* **Week 21:** Timeline ranking hooks (freshness/affinity)

* **Week 22:** Abuse reporting, actioning, audit log

* **Week 23:** Contract hardening (pagination/versioning/errors) ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

* **Week 24:** Observability v1 (golden signals dashboards) ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

* **Week 25:** Load testing v1 (smoke, stress) with **k6** in CI ([Grafana Labs](https://grafana.com/docs/k6/latest/?utm_source=chatgpt.com))

* **Week 26:** Backpressure, timeouts, circuit breakers

* **Week 27:** Read replicas & connection pooling strategy

* **Week 28:** Partitioning strategy for posts (design \+ migration rehearsal)

* **Week 29:** Search v2 (OpenSearch adapter, if needed)

* **Week 30:** Cost controls (ECS autoscaling, spot where safe) ([Amazon Web Services, Inc.](https://aws.amazon.com/ecs/pricing/?utm_source=chatgpt.com))

* **Week 31:** Blue/green deploys; rollback drills

* **Week 32:** Disaster recovery (RDS snapshots, restore drills)

* **Week 33:** WebSocket notifications & fan-out tuning

* **Week 34:** Data retention & S3 lifecycle policies

* **Week 35:** Perf campaign (p95/p99 targets; cache hit-rate)

* **Week 36:** Security pass (ASVS checklist sweep) ([OWASP Foundation](https://owasp.org/www-project-application-security-verification-standard/?utm_source=chatgpt.com))

* **Week 37:** Observability v2 (trace sampling, log enrichment) ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

* **Week 38:** Multi-environment promotions (staging → prod)

* **Week 39:** Feature toggles & migrations without downtime

* **Week 40:** Production hardening (WAF, rate-limit policies review)

* **Week 41:** Final perf \+ chaos drills

* **Week 42:** Ops polish (runbooks, on-call rotations—brief and practical)

* **Week 43:** Public demo dataset & replay scripts (no fluff)

* **Week 44:** Final pass & ship checklist

## **Guardrails (non-negotiables)**

* **REST-first, contract-driven**, **Problem Details** for errors. ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

* **Biome** for lint/format; no ESLint/Prettier configs. ([Biome](https://biomejs.dev/?utm_source=chatgpt.com))

* **ECS by default**, understand **EKS** costs & trade-offs. ([Amazon Web Services, Inc.](https://aws.amazon.com/ecs/pricing/?utm_source=chatgpt.com))

* **OWASP ASVS L2 mindset**; **Argon2id** for passwords. ([OWASP Foundation](https://owasp.org/www-project-application-security-verification-standard/?utm_source=chatgpt.com))

* **OTel everywhere**; **k6** in CI as a release gate. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

---

# **Week 1 — Turbo Foundations I: Repo, Tooling, Service Skeleton**

**week mission/plan:**  
 Establish a production-grade monorepo with pnpm \+ Turborepo, Node LTS policy, Biome (lint/format), commit discipline (Husky \+ lint-staged \+ commitlint with Conventional Commits), and a Fastify API skeleton featuring structured logging (Pino), health/readiness, request-id correlation, baseline security headers, and a minimal testing harness (Vitest). ([pnpm](https://pnpm.io/workspaces?utm_source=chatgpt.com))

**core concepts:**

* pnpm workspaces \+ `pnpm-workspace.yaml`; Turborepo task graph & caching. ([pnpm](https://pnpm.io/workspaces?utm_source=chatgpt.com))

* Node **LTS** usage policy (30-month support) & toolchain pinning. ([Node.js](https://nodejs.org/en/about/previous-releases?utm_source=chatgpt.com))

* **Biome** as single tool for lint \+ format (no ESLint/Prettier). ([Biome](https://biomejs.dev/?utm_source=chatgpt.com))

* Git hooks pipeline: **Husky** \+ **lint-staged** \+ **commitlint**; Conventional Commits. ([typicode.github.io](https://typicode.github.io/husky/?utm_source=chatgpt.com))

* Fastify app layout; JSON-Schema validation; request logging; request-id; security headers with `@fastify/helmet`. ([fastify.io](https://fastify.io/docs/v5.6.x/?utm_source=chatgpt.com))

* Structured logging with **Pino** (low overhead). ([getpino.io](https://getpino.io/?utm_source=chatgpt.com))

* Test runner selection and baseline config with **Vitest**. ([vitest.dev](https://vitest.dev/?utm_source=chatgpt.com))

**learning agenda:**

* **Repository & Workspaces**

  * Initialize git \+ Node version policy (LTS) and engines; set `.nvmrc`/tool to pin LTS. ([Node.js](https://nodejs.org/en/about/previous-releases?utm_source=chatgpt.com))

  * Create `pnpm-workspace.yaml` and root scripts; verify workspace linking & `workspace:` protocol for local deps. ([pnpm](https://pnpm.io/workspaces?utm_source=chatgpt.com))

  * Add **Turborepo** with `turbo.json` to orchestrate `build/test/lint/format/dev` across packages. ([Turborepo](https://turborepo.com/docs/crafting-your-repository/running-tasks?utm_source=chatgpt.com))

* **DX: Biome as single source of truth**

  * Install & initialize **Biome**; enforce as formatter \+ linter; define `format`/`lint` scripts; disable ESLint/Prettier entirely. ([Biome](https://biomejs.dev/?utm_source=chatgpt.com))

  * Add editor integration notes (format on save) and CI targets for Biome.

* **Commit Quality & Hooks**

  * Install **Husky** and enable hooks via `prepare`; add `pre-commit` to run Biome (via **lint-staged**) on staged files only. ([typicode.github.io](https://typicode.github.io/husky/?utm_source=chatgpt.com))

  * Enforce **Conventional Commits** with **commitlint** in `commit-msg` hook; share team rules using `@commitlint/config-conventional`. ([commitlint.js.org](https://commitlint.js.org/?utm_source=chatgpt.com))

* **Service Skeleton (Fastify)**

  * Create `/apps/api` with Fastify v5; enable built-in request ID and structured logging (Pino); add `/health` (liveness) and `/ready` (readiness). ([fastify.io](https://fastify.io/docs/v5.6.x/?utm_source=chatgpt.com))

  * Register `@fastify/helmet` for baseline security headers; document per-route enable/disable behavior. ([GitHub](https://github.com/fastify/fastify-helmet?utm_source=chatgpt.com))

  * Plan JSON-Schema usage for request/response validation to support OpenAPI generation in Week 2\. ([fastify.io](https://fastify.io/ecosystem/?utm_source=chatgpt.com))

* **Testing Foundations**

  * Install **Vitest**; define unit vs integration test folders; add scripts for watch and CI runs; set coverage thresholds (placeholders) for later hardening. ([vitest.dev](https://vitest.dev/?utm_source=chatgpt.com))

* **Logging & Tracing Prep**

  * Standardize Pino log fields (timestamp, level, reqId, route, latency); confirm Fastify logger bindings. ([getpino.io](https://getpino.io/?utm_source=chatgpt.com))

  * Draft tracing plan for Week 2 (OpenTelemetry Node SDK \+ exporters). ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/?utm_source=chatgpt.com))

* **Configuration & Secrets Strategy**

  * Define local `.env` usage for dev only; document production secrets via **AWS Secrets Manager → ECS task env injection** (no secrets committed). ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html?utm_source=chatgpt.com))

* **Task Graph & CI Stubs**

  * Add Turborepo pipeline targets (`lint`, `format`, `build`, `test`) and caching; outline Week-2 GitHub Actions workflow to run these tasks. ([Turborepo](https://turborepo.com/docs/crafting-your-repository/configuring-tasks?utm_source=chatgpt.com))

* **Exit Criteria (Week 1\)**

  * Monorepo boots with `pnpm dev` for API; Biome auto-formats; hooks block bad commits; Fastify health/readiness live with security headers; Vitest runs green; Node LTS pinned; initial task graph defined. ([Node.js](https://nodejs.org/en/about/previous-releases?utm_source=chatgpt.com))

# **Week 2 — Turbo Foundations II: Contracts, Data, CI/CD & Deploy Scaffold**

**week mission/plan:**  
 Lock API contracts and error semantics (OpenAPI 3.1 \+ RFC 9457), stand up data layer (PostgreSQL \+ Prisma migrate strategy), wire Redis, establish observability bootstrap (OpenTelemetry for Node/Fastify), and deliver a working CI/CD path (GitHub Actions with CodeQL, Docker multi-stage, ECR/ECS Fargate deploy scaffold) with container health/least-privilege baked in. ([GitHub](https://github.com/fastify/fastify-swagger?utm_source=chatgpt.com))

**core concepts:**

* **OpenAPI 3.1 on Fastify** using `@fastify/swagger` \+ `@fastify/swagger-ui`; schemas come from route JSON-Schema (Type Provider). ([GitHub](https://github.com/fastify/fastify-swagger?utm_source=chatgpt.com))

* **Problem Details** error model (**RFC 9457**, obsoletes 7807\) for consistent machine-readable errors. ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9457.html?utm_source=chatgpt.com))

* **Prisma migrate workflows**: `migrate dev` (local) vs `migrate deploy` (CI/prod). ([Prisma](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production?utm_source=chatgpt.com))

* **Postgres FTS** (baseline relevance search) and index planning. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-intro.html?utm_source=chatgpt.com))

* **Redis** as cache/session/rate-limit backbone; ops basics and CLI. ([Redis](https://redis.io/docs/latest/commands/?utm_source=chatgpt.com))

* **OpenTelemetry for Node/Fastify** (auto-instrumentations \+ Fastify instrumentation). ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/?utm_source=chatgpt.com))

* **Docker** production images: multi-stage, non-root `USER`, and health checks; ECS health behavior. ([Docker Documentation](https://docs.docker.com/build/building/best-practices/?utm_source=chatgpt.com))

* **CI/CD** with **GitHub Actions** (workflow syntax, CodeQL scan) → build & push to **ECR**, deploy to **ECS Fargate**. ([GitHub Docs](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions?utm_source=chatgpt.com))

**learning agenda:**

* **API Contract & Errors**

  * Register `@fastify/swagger` \+ `@fastify/swagger-ui`; confirm spec emits **OpenAPI 3.1** from route JSON-Schemas. ([GitHub](https://github.com/fastify/fastify-swagger?utm_source=chatgpt.com))

  * Adopt **Type Providers** (TypeBox or json-schema-to-ts) so runtime validation and TS types stay in sync. ([fastify.io](https://fastify.io/docs/latest/Reference/Type-Providers/?utm_source=chatgpt.com))

  * Define the global error envelope using **RFC 9457 Problem Details** (`type`, `title`, `status`, `detail`, `instance`). ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9457.html?utm_source=chatgpt.com))

  * Publish Swagger UI route; note private/staging exposure strategy for later. ([GitHub](https://github.com/fastify/fastify-swagger-ui?utm_source=chatgpt.com))

* **Data Layer (PostgreSQL \+ Prisma)**

  * Initialize Prisma schema; establish dev vs prod migration policy: `migrate dev` locally, `migrate deploy` in CI/prod. ([Prisma](https://www.prisma.io/docs/orm/prisma-migrate/workflows/development-and-production?utm_source=chatgpt.com))

  * Plan initial FTS (Postgres `tsvector`/`tsquery`) for posts/users; capture index strategy (GIN/GIST) for later execution. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-intro.html?utm_source=chatgpt.com))

* **Redis Enablement**

  * Connect to Redis for cache and session primitives; validate with `redis-cli` and review core commands/expiry semantics. ([Redis](https://redis.io/docs/latest/develop/tools/cli/?utm_source=chatgpt.com))

* **Observability Bootstrap (OTel)**

  * Initialize OpenTelemetry JavaScript SDK; add **auto-instrumentations** for Node \+ **Fastify instrumentation**. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/?utm_source=chatgpt.com))

  * Verify spans appear locally (console/exporter) as a pre-Grafana step. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

* **Containers & Health**

  * Author **multi-stage Dockerfile**; ensure minimal runtime layer and deterministic build. ([Docker Documentation](https://docs.docker.com/build/building/best-practices/?utm_source=chatgpt.com))

  * Enforce **non-root** with `USER`; capture rationale and UID/GID approach. ([Docker Documentation](https://docs.docker.com/build/building/best-practices/?utm_source=chatgpt.com))

  * Add **HEALTHCHECK** for `/health` (image-level) and note that **ECS task HealthCheck** in the task definition overrides image healthchecks. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_HealthCheck.html?utm_source=chatgpt.com))

* **CI/CD Pipeline (GitHub → ECR/ECS)**

  * Draft **GitHub Actions** workflow: Biome lint/format (from Week 1), Vitest, build Docker image, push to **ECR**, update ECS task/service. ([GitHub Docs](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions?utm_source=chatgpt.com))

  * Enable **CodeQL** analysis with default or security-extended query suites. ([GitHub Docs](https://docs.github.com/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql?utm_source=chatgpt.com))

  * Follow GitHub’s official **Deploying to ECS** guide for required AWS steps (ECR repo, task def, service, cluster). ([GitHub Docs](https://docs.github.com/actions/guides/deploying-to-amazon-elastic-container-service?utm_source=chatgpt.com))

  * Review AWS **Fargate** (serverless containers) and **ECS** getting-started materials to confirm concepts (cluster, task, service, ALB). ([Amazon Web Services, Inc.](https://aws.amazon.com/fargate/getting-started/?utm_source=chatgpt.com))

* **Test & Runner Refinements**

  * Finalize **Vitest** config surface (coverage thresholds, env, watch/CI modes). ([vitest.dev](https://vitest.dev/config/?utm_source=chatgpt.com))

* **Exit Criteria (Week 2\)**

  * Swagger UI serves a validated **OpenAPI 3.1** spec; global **Problem Details** error envelope documented. ([GitHub](https://github.com/fastify/fastify-swagger?utm_source=chatgpt.com))

  * Prisma migrations executed locally; `migrate deploy` wired into CI for non-dev. ([Prisma](https://www.prisma.io/docs/orm/prisma-client/deployment/deploy-database-changes-with-prisma-migrate?utm_source=chatgpt.com))

  * Redis connectivity verified; basic cache ops succeed. ([Redis](https://redis.io/docs/latest/develop/tools/cli/?utm_source=chatgpt.com))

  * OTel auto-instrumentation active; Fastify requests emit traces. ([npm](https://www.npmjs.com/package/%40opentelemetry/auto-instrumentations-node?utm_source=chatgpt.com))

  * Docker image builds **multi-stage**, runs as **non-root**, exposes health endpoint; ECS health policy noted. ([Docker Documentation](https://docs.docker.com/build/building/best-practices/?utm_source=chatgpt.com))

  * GitHub Actions pipeline runs lint/test/build, **CodeQL** scan, pushes to **ECR**, and updates **ECS Fargate** service (scaffold level). ([GitHub Docs](https://docs.github.com/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql?utm_source=chatgpt.com))

# **Week 3 — AuthN/AuthZ (Argon2id, JWT, Refresh Rotation) — OWASP-aligned**

**week mission/plan:**  
 Design and implement a production-grade authentication & authorization foundation: secure password storage with **Argon2id**, **short-lived JWT access tokens**, **rotating refresh tokens** (reuse-detection \+ revocation), device/session tracking, and claim-based authorization hooks. Define cookie vs bearer strategies, CSRF posture, and **key management & rotation (JWKS)**. Ship policies for token lifetimes, scopes, logout, and breach response; verify against **OWASP ASVS V2/V3** controls. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html?utm_source=chatgpt.com))

**core concepts:**

* **Password storage (Argon2id):** Adopt OWASP minimums (e.g., Argon2id with ≥19 MiB memory, iter=2, parallelism=1) and document tuning methodology \+ rehash policy. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html?utm_source=chatgpt.com))

* **JWT fundamentals:** JWT structure (JWS/JWE), mandatory claim validation (`iss`, `aud`, `exp`, `iat`, `nbf`, `jti`), algorithm pinning, and payload hygiene (no secrets). ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7519?utm_source=chatgpt.com))

* **Error-proof token handling:** Enforce expected algorithms, strong HMAC secrets or private keys, header `kid` handling, and reject `none`/unexpected algs. ([OWASP Foundation](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/10-Testing_JSON_Web_Tokens?utm_source=chatgpt.com))

* **Refresh token rotation:** Single-use refresh tokens; issue a new one on each refresh; **invalidate the previous** and detect reuse (signal of breach). ([IETF Datatracker](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-10?utm_source=chatgpt.com))

* **Token revocation & logout:** Central revocation list \+ **RFC 7009** semantics for server-side invalidation. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7009?utm_source=chatgpt.com))

* **Key management & JWKS:** Publish and cache a **JWKS**; plan periodic signing-key rotation; respect `kid` during verification. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7517?utm_source=chatgpt.com))

* **Session transport & CSRF posture:** Decide **Bearer header** vs **HttpOnly+Secure+SameSite** cookie delivery and apply cookie flags correctly when used. ([OWASP Foundation](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes?utm_source=chatgpt.com))

* **ASVS alignment:** Map to OWASP **ASVS** Authentication (V2) and **Session Management** (V3) requirements to ensure logout, idle/absolute timeouts, and session binding. ([OWASP Foundation](https://owasp.org/www-project-application-security-verification-standard/?utm_source=chatgpt.com))

**learning agenda:**

* **Credential pipeline**

  * Specify password policy and **Argon2id** parameters \+ rehash thresholds aligned to OWASP guidance. Define breach rotation procedure for credentials. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Token model**

  * Access token: **JWT (JWS)**, short TTL; scopes/roles; required claims and validation rules (audience, issuer, time skew). Reference **RFC 7519**. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7519?utm_source=chatgpt.com))

  * Refresh token: **opaque, one-time** (DB-backed, hashed) or JWT with strict reuse detection; rotation on every refresh; store old→new linkage for anomaly detection per OAuth 2.1 draft. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-10?utm_source=chatgpt.com))

  * **Revocation & logout:** Implement server-side token revocation per **RFC 7009**; decide on per-device vs global logout semantics. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7009?utm_source=chatgpt.com))

* **Key lifecycle**

  * Signing keys: generate, store, and rotate periodically; expose **JWKS**; verify with `kid`; cache keys and honor cache headers; deprecate old keys after max token TTL. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7517?utm_source=chatgpt.com))

  * Document rotation runbook (publish new key → dual-sign window → retire old). ([engineering.zalando.com](https://engineering.zalando.com/posts/2025/01/automated-json-web-key-rotation.html?utm_source=chatgpt.com))

* **Transport & storage decisions**

  * For browser clients: prefer **HttpOnly+Secure+SameSite** cookies when feasible; otherwise strict Bearer header handling and **no tokens in URLs** (per OAuth BCP). ([OWASP Foundation](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes?utm_source=chatgpt.com))

  * CSRF controls for cookie mode; CORS policy for header mode. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Threats & mitigations**

  * Defend against alg-confusion, `kid` injection, token replay, and stale keys; validate header & claims rigorously (deny by default). ([OWASP Foundation](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/10-Testing_JSON_Web_Tokens?utm_source=chatgpt.com))

  * Rate-limit login/refresh, device binding metadata, IP/user-agent heuristics (tie into ASVS V3 session binding). ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/IndexASVS.html?utm_source=chatgpt.com))

* **Compliance checklist (ship criteria)**

  * Passwords hashed with **Argon2id**; password upgrade path documented. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html?utm_source=chatgpt.com))

  * Access tokens validated against **RFC 7519** claims and strict alg set; error responses normalized. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7519?utm_source=chatgpt.com))

  * **Refresh rotation** implemented with reuse detection; on reuse → revoke family, force re-auth, alert. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-10?utm_source=chatgpt.com))

  * **RFC 7009** revocation endpoint semantics integrated for logout. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7009?utm_source=chatgpt.com))

  * **JWKS** hosted and cached; signing-key rotation policy documented and tested. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7517?utm_source=chatgpt.com))

  * Cookie/Bearer delivery strategy chosen and **cookie flags** correctly set if used. ([OWASP Foundation](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/06-Session_Management_Testing/02-Testing_for_Cookies_Attributes?utm_source=chatgpt.com))

  * Controls mapped to **OWASP ASVS V2/V3**; idle \+ absolute timeouts enforced. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/IndexASVS.html?utm_source=chatgpt.com))

# **Week 4 — Profiles & Device Sessions; RBAC (user/mod/admin)**

**week mission/plan:**  
 Design and ship a robust **Profile** subsystem (PII-minimal profiles, username policy, update/privacy controls), introduce **Device Sessions** (per-device refresh families, metadata, per-device revoke, logout-all, inactivity & absolute timeouts), and implement **RBAC** (user/mod/admin) with centralized, server-side enforcement and deny-by-default. Align behavior with **OWASP** authorization guidance and **NIST** session standards; ensure auditability for profile edits, role grants/revokes, and session events. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html?utm_source=chatgpt.com))

**core concepts:**

* **RBAC model (NIST):** Explicit **user↔role** and **role↔permission** many-to-many mappings; roles group permissions; evaluate potential for role hierarchies later. ([NIST](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=916402&utm_source=chatgpt.com))

* **Authorization principles (OWASP):** Enforce **deny-by-default**; perform **server-side** checks for every request; avoid client-side trust; prevent IDOR and privilege escalation. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Session timeouts (NIST SP 800-63B):** Apply **inactivity** and **absolute** session timeouts with reauthentication before expiry when appropriate. ([NIST Pages](https://pages.nist.gov/800-63-4/sp800-63b/session/?utm_source=chatgpt.com))

* **Refresh hygiene (IETF OAuth BCP):** Refresh tokens are **rotated** (or sender-constrained) and reuse indicates compromise; bind device sessions to refresh families. ([IETF Datatracker](https://datatracker.ietf.org/doc/rfc9700/?utm_source=chatgpt.com))

* **Security logging (OWASP):** Log security-relevant events (profile changes, role changes, session create/revoke, failed access checks) using consistent vocabulary and avoiding secrets in logs. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

**learning agenda:**

* **Profile domain**

  * Define profile fields (public vs private), **minimal PII**, username policy (case-insensitive unique, reserved words, change limits), and privacy toggles (discoverability, DM/mentions).

  * Add endpoints: get self, get by handle, update self; enforce ownership checks and audit logging for changes; include Problem Details 400/401/403/409 responses in **OpenAPI**. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Device sessions**

  * Model **device\_session** with fingerprint metadata (UA string, created\_at, last\_seen\_at, ip snapshot), current **refresh token family** id, and status (active/revoked).

  * Endpoints: **list sessions**, **revoke session**, **logout current**, **logout all**; upon revoke, invalidate refresh family and require reauth.

  * Enforce **inactivity** and **absolute** timeout policies and reauthentication prompts per **NIST 800-63B** guidance. ([NIST Pages](https://pages.nist.gov/800-63-4/sp800-63b/session/?utm_source=chatgpt.com))

  * Treat **refresh reuse** as breach: detect, revoke family, log event, notify user; align with **RFC 9700** guidance on rotation/sender-constraining. ([IETF Datatracker](https://datatracker.ietf.org/doc/rfc9700/?utm_source=chatgpt.com))

* **RBAC (user/mod/admin)**

  * Define a **permission catalog** (e.g., profile:write\_self, session:list, session:revoke, user:role\_grant, content:moderate).

  * Create **roles** (user/mod/admin) → map to permissions; prefer **flat RBAC** now, document potential **hierarchical** extension later (e.g., admin ⊇ mod ⊇ user). ([NIST](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=916402&utm_source=chatgpt.com))

  * Implement a **central Policy Enforcement Point** (PEP) applied to every route; evaluate permissions against subject, action, resource, context; keep checks **server-side** and default-deny. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Access control guarantees**

  * Enforce **object ownership** for profile updates; block cross-user writes; ensure admin/mod operations are segregated and audited.

  * Document negative tests (elevation attempts, IDOR paths, missing checks) mapped to **Broken Access Control** risks. ([OWASP Foundation](https://owasp.org/Top10/A01_2021-Broken_Access_Control/?utm_source=chatgpt.com))

* **Observability & audit**

  * Extend security logging to include: profile\_update, role\_grant/role\_revoke, session\_created, session\_revoked, refresh\_reuse\_detected, authz\_denied; follow OWASP logging guidance. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Contract updates**

  * Update **OpenAPI** with RBAC-driven **403** responses and Problem Details schemas; tag profile and session endpoints accordingly. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html?utm_source=chatgpt.com))

# **Week 5 — Posts Domain (text, mentions, hashtags)**

**week mission/plan:**  
 Define and ship the **Posts** domain: canonical text handling (Unicode normalization), robust **mention** and **hashtag** extraction/normalization, server-side validation via JSON Schema, OpenAPI contract updates (including Problem Details), persistence schema for posts \+ edges (`post_mentions`, `post_hashtags`), and search/indexing strategy (PostgreSQL FTS \+ pg\_trgm). Establish creation/read/delete/list endpoints (owner/mod/admin per RBAC), rate-limit post creation, and document parsing rules & test cases. ([fastify.io](https://fastify.io/docs/latest/Reference/Validation-and-Serialization/?utm_source=chatgpt.com))

**core concepts:**

* **Server-side validation** with Fastify’s schema-first model; inputs validated/serialized via JSON Schema (backed by Ajv). ([fastify.io](https://fastify.io/docs/latest/Reference/Validation-and-Serialization/?utm_source=chatgpt.com))

* **Problem Details (RFC 9457\)** as the uniform error envelope for validation/authorization/limits. ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9457.html?utm_source=chatgpt.com))

* **Unicode-aware identifiers** for **hashtags** and **handles** using **UAX \#31 Hashtag Identifiers** guidance (broader than ASCII; stable across scripts). ([Unicode](https://www.unicode.org/reports/tr31/?utm_source=chatgpt.com))

* **PostgreSQL search**: use **FTS** (`tsvector`/`tsquery`) for body search and **pg\_trgm** for fuzzy/tag lookups and handle suggestions. ([PostgreSQL](https://www.postgresql.org/docs/current/datatype-textsearch.html?utm_source=chatgpt.com))

* **Rate limiting semantics** for create/update endpoints using HTTP **429** (Retry-After optional). ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc6585?utm_source=chatgpt.com))

* **Sanitization & input validation** patterns per OWASP (syntactic \+ semantic checks). ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Federated-style entities reference** (how mature platforms expose mentions/hashtags as first-class entities for clients). ([docs.joinmastodon.org](https://docs.joinmastodon.org/api/guidelines/?utm_source=chatgpt.com))

**learning agenda:**

* **Post object & constraints**

  * Specify fields: `id`, `author_id`, `text_raw`, `text_norm`, `lang`, `visibility`, `reply_to_id` (nullable), `created_at`, `edited_at`, `deleted_at` (soft delete), `metrics` (denormalized counts).

  * Enforce Unicode **NFC** normalization and max length; reject control characters outside permitted whitespace; define allowed markdown subset (if any) and strip/escape HTML (server-side). Apply syntactic \+ semantic validation per OWASP. ([cheatsheetseries.owasp.org](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html?utm_source=chatgpt.com))

  * JSON Schema request/response models; publish **OpenAPI 3.1**; ensure all 4xx use **Problem Details**. ([fastify.io](https://fastify.io/docs/latest/Reference/Validation-and-Serialization/?utm_source=chatgpt.com))

* **Mentions (@handle) extraction & storage**

  * Parser rules: start marker `@`, then an identifier that follows **UAX \#31 Hashtag/Identifier** profile (letters, numbers, connector punctuation like `_`; exclude punctuation/emoji breaks). Document case-folding strategy and canonicalization. ([Unicode](https://www.unicode.org/reports/tr31/?utm_source=chatgpt.com))

  * Resolve handle → user id (case-insensitive match); store edges in `post_mentions(post_id, mentioned_user_id, start, end, handle_raw, handle_canon)`.

  * Validation: disallow self-mentions loops in replies if policy requires; produce 400 with Problem Details on invalid handles. ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9457.html?utm_source=chatgpt.com))

* **Hashtags (\#tag) extraction & storage**

  * Parser rules: start marker `#`, identifier per **UAX \#31 Hashtag Identifiers**; define canonical form (lowercase Unicode case-fold). ([Unicode](https://www.unicode.org/reports/tr31/?utm_source=chatgpt.com))

  * Persist in `post_hashtags(post_id, tag_raw, tag_canon, start, end)`; index `tag_canon`.

  * Expose tag feeds and (later) tag follow mechanics—reference how mature systems treat hashtags as first-class tags. ([docs.joinmastodon.org](https://docs.joinmastodon.org/api/guidelines/?utm_source=chatgpt.com))

* **Search & indexing plan**

  * For **post body search**: maintain a generated `tsvector` column (language-aware config) \+ GIN index; queries via `websearch_to_tsquery`/`plainto_tsquery`. ([PostgreSQL](https://www.postgresql.org/docs/current/datatype-textsearch.html?utm_source=chatgpt.com))

  * For **fuzzy lookups** (hashtags/handles): enable **pg\_trgm**; create GIN/GiST trigram indexes for `tag_canon` and usernames to speed suggestions/partial matches. ([PostgreSQL](https://www.postgresql.org/docs/current/pgtrgm.html?utm_source=chatgpt.com))

* **Endpoints & contracts**

  * `POST /posts` (create), `GET /posts/{id}`, `DELETE /posts/{id}` (owner/mod/admin), `GET /users/{id|handle}/posts`, `GET /tags/{tag}/posts`.

  * Schemas: enforce size limits, forbidden content types, mention/hashtag arrays in response for clients (entities). All error responses via **RFC 9457**. ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9457.html?utm_source=chatgpt.com))

* **Rate limits & abuse controls**

  * Define per-user creation quotas (e.g., N per minute/hour/day) with Redis counters; on exceed → **429** with optional `Retry-After`. Log and surface Problem Details with `type` pointing to rate-limit doc. ([MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429?utm_source=chatgpt.com))

  * Reserve protected handles/hashtags (system words); reject in validation with 409/400 as appropriate.

  * Add anti-mention spam heuristics: cap unique mentions per post; require account age threshold for mass-mention.

* **Entity exposure for clients**

  * Return mentions/hashtags as typed entities alongside rendered text (ids, offsets) similar to how federated APIs expose `mentions` and `tags` arrays. ([docs.joinmastodon.org](https://docs.joinmastodon.org/api/guidelines/?utm_source=chatgpt.com))

* **Testing & quality gates**

  * Parser test corpus: multi-script examples (Arabic, Latin, Devanagari), underscores/digits, boundary cases (start/end, emoji adjacency), invalid separators; property tests for extraction.

  * DB tests for FTS correctness (ranking) and pg\_trgm fuzzy match behavior. ([PostgreSQL](https://www.postgresql.org/docs/current/datatype-textsearch.html?utm_source=chatgpt.com))

* **Observability hooks**

  * Emit traces/spans for parse → persist → index update path; log extraction counts and rate-limit decisions for dashboards. (Integrates with OTel added earlier.) ([fastify.io](https://fastify.io/docs/latest/Reference/Validation-and-Serialization/?utm_source=chatgpt.com))

# **Week 6 — Social Graph (follow, block, mute)**

**week mission/plan:**  
 Model and ship the **social graph** with durable, idempotent follow/unfollow; implement **block** (hard deny \+ relationship teardown) and **mute** (visibility suppression without breaking relationships); add rate limits and abuse controls; define precedence rules (block \> mute \> follow) and ensure graph filters apply across reads (timelines, search, notifications). Back this with **PostgreSQL** composite-unique edges, **UPSERT**\-based idempotency, and indexes for both directions. ([PostgreSQL](https://www.postgresql.org/docs/current/indexes-unique.html?utm_source=chatgpt.com))

**core concepts:**

* **Graph storage in Postgres:** single **edges** table (`follower_id`, `followee_id`, `status`) with **composite UNIQUE(follower\_id, followee\_id)**; reverse lookup indexes for followers/following. Use `INSERT ... ON CONFLICT` for idempotent follow/unfollow. ([PostgreSQL](https://www.postgresql.org/docs/current/indexes-unique.html?utm_source=chatgpt.com))

* **Block vs mute semantics:** **Block** prevents following and interaction; many platforms allow blocked users to still view *public* posts (policy choice—ours will **hide** on read paths). **Mute** silently hides a user’s content; muted users are not notified. ([Help Center](https://help.x.com/en/using-x/blocking-and-unblocking-accounts?utm_source=chatgpt.com))

* **Mute variants:** Some ecosystems support muting by **account** and by **words/hashtags**, often time-bound; we’ll scope to account mutes now, words later. ([Help Center](https://help.x.com/en/using-x/advanced-x-mute-options?utm_source=chatgpt.com))

* **Abuse & rate controls:** Platforms cap follows and use ratio rules to combat spam—adopt **follow/create rate limits** and anomaly detection. ([Help Center](https://help.x.com/en/using-x/x-follow-limit?utm_source=chatgpt.com))

* **Fan-out implications:** Graph changes must propagate to feed/notification filters (e.g., block removes visibility; mute suppresses delivery without altering relationships). (See timeline fan-out tradeoffs in industry writeups.) ([High Scalability](https://highscalability.com/the-architecture-twitter-uses-to-deal-with-150m-active-users/?utm_source=chatgpt.com))

* **Indexing & performance:** Proper B-tree/composite indexes and query patterns for follower/following lists; watch read/write paths. ([Heroku Dev Center](https://devcenter.heroku.com/articles/postgresql-indexes?utm_source=chatgpt.com))

**learning agenda:**

* **Data model & invariants**

  * Define `social_edges` schema with `status ∈ {following, none}` (or soft-deleted edge with tombstone); enforce **UNIQUE(follower\_id, followee\_id)** and foreign keys. ([PostgreSQL](https://www.postgresql.org/docs/current/indexes-unique.html?utm_source=chatgpt.com))

  * Implement **idempotent follow** via `INSERT ... ON CONFLICT DO NOTHING/UPDATE` to recover from retries; **idempotent unfollow** with status flip/tombstone. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com))

  * Create covering indexes for `follower_id → followee_id` (outbound) and `followee_id → follower_id` (inbound) to serve “who I follow” / “who follows me” efficiently. ([Heroku Dev Center](https://devcenter.heroku.com/articles/postgresql-indexes?utm_source=chatgpt.com))

* **Follow lifecycle & limits**

  * Endpoints: `POST /users/:id/follow`, `DELETE /users/:id/follow`, `GET /users/:id/followers`, `GET /users/:id/following`.

  * Add **rate limits** for follow/unfollow bursts and **ratio guardrails** (align with industry practice of global/ratio caps). ([Help Center](https://help.x.com/en/using-x/x-follow-limit?utm_source=chatgpt.com))

* **Block semantics (hard deny)**

  * Endpoints: `POST /users/:id/block`, `DELETE /users/:id/block`, `GET /me/blocks`.

  * Effects: break existing follow edges **both directions**; deny future follows; filter **all reads** (feeds, profiles, search) across services. Note industry variant where blocked users may still see public posts—**our policy**: blocked users won’t appear in any reads we generate. ([Help Center](https://help.x.com/en/using-x/blocking-and-unblocking-accounts?utm_source=chatgpt.com))

* **Mute semantics (silent hide)**

  * Endpoints: `POST /users/:id/mute`, `DELETE /users/:id/mute`, `GET /me/mutes`.

  * Effects: do **not** alter edges; suppress from timelines/notifications; no user notification; optional expiration later. ([Help Center](https://help.x.com/en/safety-and-security/control-your-x-experience?utm_source=chatgpt.com))

* **Filtering & precedence**

  * Apply **block \> mute \> follow** on every read path (timeline assembly, search, mentions, notifications).

  * Ensure feed/notification workers consult **block/mute filters** during fan-out (push) or assembly (pull). (See timeline fan-out scaling notes.) ([High Scalability](https://highscalability.com/the-architecture-twitter-uses-to-deal-with-150m-active-users/?utm_source=chatgpt.com))

* **Consistency & propagation**

  * On **block**: publish an event to retract any queued/delivered items and to prevent future deliveries; remove any pending follow requests.

  * On **mute**: add suppression rules to delivery pipeline; retain data for analytics but exclude from user-facing reads.

* **Contracts & errors**

  * **OpenAPI 3.1**: define 200/204 success, 400/401/403 (Problem Details) for invalid/forbidden actions (e.g., follow self, follow blocked, block self).

  * Idempotency: safe repeated calls return 200/204 with consistent state; document in endpoint descriptions.

* **Audit & observability**

  * Log security-relevant events: `follow_created`, `follow_removed`, `block_added`, `block_removed`, `mute_added`, `mute_removed`; tag with actor/target IDs and request IDs.

  * Dashboards: follower/following counts, follow attempt rate, block/mute rates, 429s for follow burst limits.

* **Test plan (scope)**

  * Unit tests for idempotent follow/unfollow; block preventing follow; mute not altering edges; read filters honoring precedence.

  * Load tests on follower list queries and follow-create bursts to validate indexes and rate limiter behavior. ([Heroku Dev Center](https://devcenter.heroku.com/articles/postgresql-indexes?utm_source=chatgpt.com))

# **Week 7 — Rate Limits \+ Redis Caching (hot keys, TTL strategy)**

**week mission/plan:**  
 Design and enforce multi-tier **rate limits** (per-IP, per-user, per-endpoint, global) using Redis-backed algorithms, and stand up a robust **Redis caching layer** (cache-aside/write-through) with clear TTL policy, eviction settings, and **cache-stampede** protections. Establish operational guardrails for **hot keys**, clustering/sharding, and monitoring so limits and cache stay reliable under load. ([Redis](https://redis.io/glossary/rate-limiting/?utm_source=chatgpt.com))

**core concepts:**

* **Rate-limiting algorithms:** fixed window, sliding window (log/counter), token/leaky bucket—tradeoffs for burstiness vs smoothness; Redis primitives (INCR/EXPIRE, ZSET time buckets, scripts) to implement each. ([foojay](https://foojay.io/today/rate-limiting-with-redis-an-essential-guide/?utm_source=chatgpt.com))

* **Service integration:** per-route and global limits; Fastify ecosystem plugin vs bespoke limiter servicing multiple dimensions; standardized 429 responses. ([fastify.io](https://fastify.io/ecosystem/?utm_source=chatgpt.com))

* **Caching patterns:** **cache-aside** vs **write-through** (and when to prefer each); TTL validity and consistency trade-offs. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html?utm_source=chatgpt.com))

* **TTL & eviction policy:** TTL baselines \+ jitter to reduce herd effects; choose `maxmemory` and **eviction policy** (e.g., allkeys-lru vs volatile-lru) explicitly. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/cache-validity.html?utm_source=chatgpt.com))

* **Cache-stampede mitigation:** stale-while-revalidate, request collapsing/locking, and probabilistic early refresh to avoid thundering herds. ([web.dev](https://web.dev/articles/stale-while-revalidate?utm_source=chatgpt.com))

* **Hot key management:** identify hot/big keys; mitigate via sharding/Redis Cluster, key hashing, local read-through caches where safe. ([Redis](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/?utm_source=chatgpt.com))

* **Capacity & scaling:** ElastiCache sizing/sharding guidance; plan for cluster mode, replicas, and client behavior during failover. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/database/best-practices-for-sizing-your-amazon-elasticache-for-redis-clusters/?utm_source=chatgpt.com))

**learning agenda:**

* **Policy design**

  * Define limit tiers: **per-IP**, **per-user**, **per-endpoint**, and **global concurrency**; map each to an algorithm (e.g., sliding window for public reads, token bucket for write endpoints). Document thresholds and burst size per tier with rationale. ([foojay](https://foojay.io/today/rate-limiting-with-redis-an-essential-guide/?utm_source=chatgpt.com))

  * Standardize 429 **Problem Details** contract (retry guidance) and logging fields for quota events. (Ties to earlier OpenAPI/error model.) ([GitHub](https://github.com/fastify/fastify-rate-limit?utm_source=chatgpt.com))

* **Limiter implementation plan**

  * Choose integration path: start with **@fastify/rate-limit** for simple IP/route caps; specify bespoke Redis scripts/keys for user-scoped or composite limits. Validate algorithm behavior under bursty load (sliding window vs fixed window). ([fastify.io](https://fastify.io/ecosystem/?utm_source=chatgpt.com))

  * Key schema for limits: include subject, route, and window granularity; decide on **precision** and **clock skew** handling. ([Redis](https://redis.io/learn/develop/dotnet/aspnetcore/rate-limiting/sliding-window?utm_source=chatgpt.com))

* **Caching layer blueprint**

  * **Cache-aside** for read-heavy endpoints (profiles, user cards, counts); **write-through** for latency-sensitive counters where freshness matters. Record consistency and failure modes of each. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html?utm_source=chatgpt.com))

  * TTL policy: base TTLs per entity, **randomized TTL (jitter)** windows to avoid coordinated expiry, and validation using Redis **TTL** command. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/cache-validity.html?utm_source=chatgpt.com))

  * **Eviction**: set `maxmemory` and select eviction policy appropriate to data volatility (e.g., allkeys-lru for general caches); document fallbacks when evictions spike. ([Redis](https://redis.io/docs/latest/develop/reference/eviction/?utm_source=chatgpt.com))

* **Stampede protection**

  * Adopt **stale-while-revalidate** semantics for expensive keys; plan **request collapsing** (single recompute holder) and **probabilistic early refresh** to smooth origin load. ([web.dev](https://web.dev/articles/stale-while-revalidate?utm_source=chatgpt.com))

* **Hot keys & scaling**

  * Detection & mitigation checklist for **hot keys**/**big keys**; shard with **Redis Cluster** (hash slots) and validate client library cluster awareness; consider local LRU for extremely hot, small objects. ([Redis](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/?utm_source=chatgpt.com))

  * Capacity planning using **ElastiCache** sizing guidance; define shard count vs memory headroom targets and replication strategy. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/database/best-practices-for-sizing-your-amazon-elasticache-for-redis-clusters/?utm_source=chatgpt.com))

* **Ops & observability**

  * Metrics: cache **hit ratio**, keyspace/memory, evictions, CPU, latency; per-limit counters and 429 rates. Use Redis `INFO` and dashboards; alert on rapid TTL expirations & hot-key concentration. ([Redis](https://redis.io/docs/latest/develop/reference/eviction/?utm_source=chatgpt.com))

  * Failure modes: **fail-open** vs **fail-closed** decisions for cache/limiter outages; circuit-breaker posture for backing stores when cache misses surge.

* **Exit criteria (Week 7\)**

  * Documented rate-limit matrix (tiers → algorithms → thresholds) with Redis key schema; validated against load scenarios. ([foojay](https://foojay.io/today/rate-limiting-with-redis-an-essential-guide/?utm_source=chatgpt.com))

  * Caching strategy per entity (pattern, TTL+jitter, eviction policy) with stampede protections selected and tested. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html?utm_source=chatgpt.com))

  * Hot-key plan and Redis Cluster/sharding decision with capacity baseline and monitoring SLOs. ([Redis](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/?utm_source=chatgpt.com))

# **Week 8 — Search v1 (PostgreSQL FTS \+ relevance ranks)**

**week mission/plan:**  
 Design and ship a first-class **full-text search** for posts/users/tags using PostgreSQL: language-aware tokenization, stemming, **prefix \+ phrase search**, **relevance ranking** (`ts_rank` / `ts_rank_cd` with weights/normalization), **highlighted snippets**, and **GIN** indexing. Implement **stored `tsvector`** columns (or expression indexes per language), choose dictionaries (stopwords, stemmer, optional thesaurus/synonyms), and add **accent-insensitive** search via `unaccent`. Expose contracts for query syntax (web-style, phrase, minus operator) and ensure indexes match configurations. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-tables.html))

**core concepts:**

* **FTS building blocks:** `to_tsvector` parses text into lexemes (positions kept), `to_tsquery`/`plainto_tsquery`/`phraseto_tsquery`/`websearch_to_tsquery` create queries; results ranked and optionally highlighted. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

* **Indexing strategy:** Prefer **GIN** (inverted index) for FTS; **GiST** is lossy and usually slower for this use case. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-indexes.html))

* **Stored vs expression:** You can index `to_tsvector('lang', col)` directly, **or** store a generated `tsvector` column and GIN-index it (often faster and avoids specifying config at query time). Expression indexes **must** specify config. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-tables.html))

* **Ranking:** Use `ts_rank` / **cover density** `ts_rank_cd` with **weights A–D** and **normalization** options to account for document length and proximity. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

* **Weights:** Combine fields with `setweight` (e.g., title=A, tags=B, body=C/D) to boost important sections. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

* **Queries UX:** **Prefix** matches with `:*`; **phrase** via `<->` or `phraseto_tsquery`; **web-style input** (`"quoted"`, `OR`, `-excluded`) via `websearch_to_tsquery`. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

* **Dictionaries:** Stopwords, Snowball/Ispell stemming, optional **synonym/thesaurus** layers; can insert **unaccent** as a filtering dictionary for accent-insensitive search. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-dictionaries.html))

* **Snippets:** Use `ts_headline` to generate concise, highlighted extracts. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

**learning agenda:**

* **Scope & Entities**

  * Define searchable fields for **posts** (text, normalized tags/mentions), **users** (handle, name, bio), **hashtags** (canonical). Tie to RBAC/visibility rules established earlier.

* **Language & configuration**

  * Choose default `default_text_search_config` (e.g., `english`) and document multi-language story; if mixing languages, index with a column-driven config (`to_tsvector(config_name, body)`) or per-language generated columns. Ensure query paths **match the index config**. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-tables.html))

  * Add **`unaccent`** as a filtering dictionary where accent-insensitive matching is required. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-dictionaries.html))

* **Index design**

  * **Option A (stored column):** Add a **generated ALWAYS** `tsvector` (`title A || tags B || body C/D`) and **GIN** index it; simpler queries and faster searches. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-tables.html))

  * **Option B (expression):** Create GIN on `to_tsvector('lang', col)`; **must** use the two-argument form in queries to use the index. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-tables.html))

  * Document when **GiST** is acceptable (rare; expect false positives and higher heap fetches). ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-indexes.html))

* **Query features (v1)**

  * **Free-text**: `websearch_to_tsquery` for raw user input (handles `"phrases"`, `OR`, `-exclude`, never throws syntax errors). ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

  * **Exact/advanced**: `to_tsquery` for AND/OR/NOT and **phrase operator** `<->` / `<N>` (proximity). ([PostgreSQL](https://www.postgresql.org/docs/current/datatype-textsearch.html?utm_source=chatgpt.com))

  * **Prefix**: enable fast **prefix search** with `:*` for partial terms (e.g., handle/tag suggestions). ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

* **Ranking policy**

  * Base ranking on `ts_rank_cd` (proximity-aware) with A–D weights `{1.0, 0.4, 0.2, 0.1}` and **normalization** to down-weight long documents; tune via built-in normalization flags. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

  * Add secondary boosts (recency, engagement) outside FTS score if needed (document this combination point). ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

* **Results & snippets**

  * Return **highlighted snippets** via `ts_headline(config, text, query, options)` (limit fragment count/length). ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

  * Define stable response shape: hits array with id, score, snippet, matched terms, and rank breakdown.

* **Performance & maintenance**

  * Confirm that **FTS without index is slow**; require GIN for production. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-tables.html))

  * For large write volumes, schedule **reindex/analyze** windows; consider **partitioning** posts later. Prefer **stored `tsvector`** for fewer on-the-fly `to_tsvector` calls. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-tables.html))

  * Document **`maintenance_work_mem`** considerations for faster GIN builds. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-indexes.html))

* **Dictionaries & relevance quality**

  * Configure **stopwords** appropriately; verify impact on ranks (positions shift). ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-dictionaries.html))

  * Optionally add **synonym** or **thesaurus** dictionaries (domain terms, common misspellings) before the stemmer. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-dictionaries.html))

* **Contracts & testing**

  * OpenAPI: define search endpoints (`/search/posts`, `/search/users`, `/tags/{tag}/search`), accepted query syntax (web-style vs advanced), and error model (Problem Details).

  * Test matrix: stemming behavior, stopwords effects, **prefix**, **phrase**, **proximity**, accent-insensitivity, multi-language configs; verify **index usage** and rank ordering on curated fixtures. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-tables.html))

* **Exit criteria (Week 8\)**

  * GIN-indexed FTS in production with stored/generated `tsvector` (or expression index) and matching query configs. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-tables.html))

  * `websearch_to_tsquery` enabled for user input; **prefix** and **phrase** queries supported. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

  * Ranking uses `ts_rank`/`ts_rank_cd` with documented weights/normalization; snippets via `ts_headline`. ([PostgreSQL](https://www.postgresql.org/docs/current/textsearch-controls.html))

  * Accent-insensitive matches for targeted fields via `unaccent` dictionary. ([PostgreSQL](https://www.postgresql.org/docs/current/unaccent.html?utm_source=chatgpt.com))

# **Week 9 — Timelines v1 (pull on read; denormalized counters)**

**week mission/plan:**  
 Ship the first home-timeline service using **pull-on-read** assembly (merge recent posts from followed users at request time), **keyset pagination** for stable performance, **cache-aside** for hot reads, and **denormalized reaction counters** (likes/reposts/replies) to avoid heavy aggregates. Establish query contracts, indexing, precedence filters (block \> mute \> follow), and baseline SLOs for p95 latency. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

**core concepts:**

* **Pull-on-read vs fan-out-on-write:** Start with pull-on-read for simplicity and cost; fan-out is reserved for v2. Twitter’s timeline talks detail trade-offs and the **celebrity problem** when pushing to many followers. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

* **Keyset (seek) pagination:** Prefer keyset over OFFSET to avoid the “ramp” problem and scanning discarded rows; paginate by `(created_at, id)` (or monotonic id). ([use-the-index-luke.com](https://use-the-index-luke.com/blog/2013-07/pagination-done-the-postgresql-way?utm_source=chatgpt.com))

* **Cache-aside \+ TTL:** Serve hot reads via Redis with explicit TTLs; application manages population & invalidation (read miss → DB → fill cache). ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html?utm_source=chatgpt.com))

* **Denormalized counters:** Store pre-computed counts (likes, replies, reposts) to trade small write overhead for fast reads; avoid `COUNT(*)` over large join tables on the read path. ([TigerData](https://www.tigerdata.com/blog/counter-analytics-in-postgresql-beyond-simple-data-denormalization?utm_source=chatgpt.com))

* **Write-through / write-behind options:** Critical counters can be write-through; high-rate counters may use write-behind (accepting short inconsistency) with batch syncs to Postgres. ([Redis](https://redis.io/learn/howtos/solutions/caching-architecture/write-through?utm_source=chatgpt.com))

**learning agenda:**

* **API & contract**

  * Define `GET /timeline/home?limit=&cursor=` with **keyset cursor** (`created_at,id`), deterministic sort (desc), and stable pagination guarantees. Document Problem Details for 400/401/403. ([use-the-index-luke.com](https://use-the-index-luke.com/blog/2013-07/pagination-done-the-postgresql-way?utm_source=chatgpt.com))

  * Response includes items with embedded **denormalized counters**, author summary, and entity metadata (mentions/hashtags).

* **Read assembly (pull-on-read)**

  * Fetch top *K* recent posts per followee (bounded by cap) and **merge k-sorted lists** server-side; apply **block/mute** filters before return.

  * Set **followee cap** (e.g., first N by recency) to bound fan-in work; note this mirrors real systems’ handling of high-degree nodes. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

* **Indexes & data access**

  * Require composite index on posts by author for recency lookups (e.g., `(author_id, created_at desc, id)`); ensure covering columns for timeline projections.

  * Guarantee stable order with `(created_at,id)` to avoid duplicates/holes across pages; cursor encodes both. ([use-the-index-luke.com](https://use-the-index-luke.com/blog/2013-07/pagination-done-the-postgresql-way?utm_source=chatgpt.com))

* **Caching strategy**

  * **Per-user hot lists** (cache-aside): cache the last *M* post ids per followee and the last merged home page; apply **TTL with jitter** to avoid synchronized expiry. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html?utm_source=chatgpt.com))

  * Define **invalidation** on new posts by followees (cheap: evict/shorten TTL for impacted keys) and on deletes.

  * Monitor **hit ratio**, key size, and evictions; plan for hot-key mitigation later (Week 7 principles). ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html?utm_source=chatgpt.com))

* **Denormalized counters**

  * **Storage:** add integer counters on posts (`like_count`, `repost_count`, `reply_count`) and maintain via small atomic updates; surface in timeline without joins. ([TigerData](https://www.tigerdata.com/blog/counter-analytics-in-postgresql-beyond-simple-data-denormalization?utm_source=chatgpt.com))

  * **Cache policy:** write-through for correctness-critical counters; consider **write-behind** (batch flush from Redis) for very high-rate signals, accepting brief eventual consistency. ([Redis](https://redis.io/learn/howtos/solutions/caching-architecture/write-through?utm_source=chatgpt.com))

  * **Reconciliation:** background job to reconcile cached deltas with Postgres and repair drift.

* **Correctness & filters**

  * Enforce **block \> mute \> follow** on the read path; dedupe reblogs/reposts; hide deleted/soft-deleted items.

  * Honor visibility rules (private/limited audiences) before caching home pages.

* **Performance targets & guardrails**

  * **SLO:** set initial p95 read latency budget (e.g., ≤250–300 ms) for first page under realistic follow counts; record baseline. (Twitter material emphasizes fast read path for timeline.) ([High Scalability](https://highscalability.com/the-architecture-twitter-uses-to-deal-with-150m-active-users/?utm_source=chatgpt.com))

  * Load-test keyset pagination under large follow sets; validate no OFFSET scans; verify cache hit-rate improvements at steady state. ([use-the-index-luke.com](https://use-the-index-luke.com/blog/2013-07/pagination-done-the-postgresql-way?utm_source=chatgpt.com))

* **Observability**

  * Expose spans for: followee fetches, merge time, cache hits/misses, and counter reads; export metrics for p50/p95/p99, hit ratio, and merge fan-in size.

* **Exit criteria (Week 9\)**

  * Home timeline returns merged results via **pull-on-read** with **keyset pagination** and precedence filters applied. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

  * **Cache-aside** in place for hot reads with documented TTLs and invalidation paths. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html?utm_source=chatgpt.com))

  * **Denormalized counters** displayed from stored fields; policy chosen for write-through vs write-behind and reconciliation scheduled. ([TigerData](https://www.tigerdata.com/blog/counter-analytics-in-postgresql-beyond-simple-data-denormalization?utm_source=chatgpt.com))

  * Baseline SLO met for first page p95; dashboards show merge latency, cache metrics, and zero OFFSET scans. ([use-the-index-luke.com](https://use-the-index-luke.com/blog/2013-07/pagination-done-the-postgresql-way?utm_source=chatgpt.com))

# **Week 10 — Event Bus Bootstrap (Redpanda topics, producer/consumer libs)**

**week mission/plan:**  
 Stand up a Kafka-API–compatible **event bus** on **Redpanda** with battle-tested defaults: topic design (partitions, replication, retention, cleanup policy), **Schema Registry** and compatibility rules, **idempotent producers** (+ optional transactions for EOS), consumer-group contracts, **DLQ** pattern, and **observability** via metrics and Console. Deliver a working dev cluster \+ staging/prod templates, topic conventions, and producer/consumer library choices (KafkaJS), ready for downstream workers. ([Redpanda Documentation](https://docs.redpanda.com/current/develop/config-topics/?utm_source=chatgpt.com))

**core concepts:**

* **Topic fundamentals:** partitions (parallelism & ordering), replication factor (fault tolerance), retention by **time/size** (`retention.ms`/`retention.bytes`), and **cleanup.policy** (`delete` vs `compact`). Use **rpk** for creation/inspection. ([Redpanda Documentation](https://docs.redpanda.com/current/develop/config-topics/?utm_source=chatgpt.com))

* **Kafka-compat libraries:** **KafkaJS** producers/consumers (keying, headers, batching, acks, retries, backoff). ([KafkaJS](https://kafka.js.org/docs/producing?utm_source=chatgpt.com))

* **Delivery guarantees:** **idempotent producers** to prevent duplicates on retry; optional **transactions** for EOS when crossing topics/partitions. ([Redpanda Documentation](https://docs.redpanda.com/current/develop/produce-data/idempotent-producers/?utm_source=chatgpt.com))

* **Schema management:** Redpanda **Schema Registry** (Confluent-compatible API); choose **BACKWARD** compatibility to allow consumer rewind and safe evolution. ([Redpanda Documentation](https://docs.redpanda.com/current/manage/schema-reg/schema-reg-api/?utm_source=chatgpt.com))

* **DLQ pattern:** isolate poison messages in per-service **dead-letter topics** for inspection/replay. ([Confluent](https://www.confluent.io/learn/kafka-dead-letter-queue/?utm_source=chatgpt.com))

* **Observability:** Redpanda **/public\_metrics** (Prometheus) and **Console** for topic/consumer lag and broker health. ([Redpanda Documentation](https://docs.redpanda.com/current/manage/monitoring/?utm_source=chatgpt.com))

* **Capacity & cost:** **Tiered storage** for long-retention topics; compaction for key-latest state streams. ([Redpanda Documentation](https://docs.redpanda.com/current/manage/tiered-storage/?utm_source=chatgpt.com))

**learning agenda:**

* **Cluster tiers & environments**

  * **Dev:** single-node Redpanda (local) with rpk; minimal replication. **Staging/Prod:** 3-broker cluster, RF=3 for critical topics; capture broker/partition placement policy. Use **rpk** to validate health and topic configs. ([Redpanda Documentation](https://docs.redpanda.com/current/reference/rpk/rpk-topic/rpk-topic-create/?utm_source=chatgpt.com))

* **Topic taxonomy & conventions**

  * Define **namespaces** and subjects: `veltr.posts.created`, `veltr.posts.reacted`, `veltr.graph.follow_changed`, `veltr.notifications.enqueue`, `veltr.search.index_update`. For each, decide **partition key** (e.g., `author_id` for posts to preserve per-author order) and **partition count** targets. Document growth policy (how to **add partitions** later). ([Redpanda Documentation](https://docs.redpanda.com/current/develop/config-topics/?utm_source=chatgpt.com))

  * Pick **retention** per topic (e.g., posts/reactions 7–30 days; notifications queue shorter; index updates longer with **tiered storage**). Tune `retention.bytes` for size guards. ([Redpanda Documentation](https://docs.redpanda.com/current/reference/properties/topic-properties/?utm_source=chatgpt.com))

  * Choose **cleanup.policy**: `delete` for append-only event logs; `compact` for latest-state streams (e.g., user profile cache stream). ([Redpanda Documentation](https://docs.redpanda.com/current/manage/cluster-maintenance/compaction-settings/?utm_source=chatgpt.com))

* **Schema Registry & serialization**

  * Select **serialization** (Avro/Protobuf/JSON-Schema). Register subjects, set **BACKWARD** compatibility, define subject naming strategy, and document evolution rules (additive changes, defaults). ([Redpanda Documentation](https://docs.redpanda.com/current/manage/schema-reg/schema-reg-api/?utm_source=chatgpt.com))

* **Producers (service contracts)**

  * Library: **KafkaJS**. Enforce **acks=all**, **idempotent producers** (enable and validate), bounded **batch.size**/**linger** for throughput, and headers for trace correlation (request-id, user-id). Capture **retry/backoff** policy and ordering caveats (ordering is **per-partition**). ([KafkaJS](https://kafka.js.org/docs/producing?utm_source=chatgpt.com))

  * **Transactions (optional this week):** define when EOS is required (multi-topic atomic writes) and capture costs/operational implications. ([Redpanda Documentation](https://docs.redpanda.com/current/develop/transactions/?utm_source=chatgpt.com))

* **Consumers (processing contracts)**

  * Library: **KafkaJS**. Define **consumer groups** (one per service), concurrency model, **max in-flight** limits, and **offset** strategy. Establish **at-least-once** baseline with **idempotent handlers** (dedupe store keyed by message id) and **retry → DLQ** routing. ([KafkaJS](https://kafka.js.org/docs/consuming?utm_source=chatgpt.com))

  * Decide **rebalancing** behavior and backpressure controls (pause/resume) for overload scenarios. ([KafkaJS](https://kafka.js.org/docs/consuming?utm_source=chatgpt.com))

* **DLQ & retries**

  * Per-consumer **retry topic** (limited attempts, exponential backoff) → **DLQ** on terminal failure. Document replay procedure and observability (alert on DLQ rate). ([Confluent](https://www.confluent.io/learn/kafka-dead-letter-queue/?utm_source=chatgpt.com))

* **Observability & ops**

  * Scrape **/public\_metrics** for broker/topic/partition metrics (produce/consume rates, storage, under-replicated partitions). Use **Redpanda Console** for consumer-lag dashboards and topic inspection. ([Redpanda Documentation](https://docs.redpanda.com/current/manage/monitoring/?utm_source=chatgpt.com))

  * Set alert thresholds (lag, disk, leader health).

* **Cost & retention controls**

  * Enable **tiered storage** for long-retention topics; validate restore/lookup behavior. Prefer **compaction** where only the latest record by key matters. ([Redpanda Documentation](https://docs.redpanda.com/current/manage/tiered-storage/?utm_source=chatgpt.com))

* **Exit criteria (Week 10\)**

  * Dev cluster running; **topics created** with documented partitions/replication/retention/cleanup; **Schema Registry** configured with **BACKWARD** compatibility. ([Redpanda Documentation](https://docs.redpanda.com/current/reference/rpk/rpk-topic/rpk-topic-create/?utm_source=chatgpt.com))

  * **KafkaJS producers/consumers** connected and exchanging test events; **idempotent producers** verified; (optional) **transactions** validated on a sample multi-topic flow. ([KafkaJS](https://kafka.js.org/docs/producing?utm_source=chatgpt.com))

  * **DLQ** topics provisioned with replay runbook; **metrics & Console** dashboards show healthy throughput and bounded lag.

# **Week 11 — Timelines v2 (hybrid fan-out with hot-account fallback)**

**week mission/plan:**  
 Evolve the timeline from pull-on-read to a **hybrid** model: **fan-out-on-write** for normal authors (precompute followers’ inboxes) with **hot-account fallback** that skips push for very high-degree authors and merges their posts at read time. Define hotness thresholds, inbox storage, backfill rules on follow, idempotent eventing, de-duplication, ordering, cache invalidation, and SLOs. Validate the design against proven industry patterns (Twitter/LinkedIn/Pinterest) and Kafka delivery guarantees. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

**core concepts:**

* **Hybrid fan-out:** Push most authors’ posts into per-follower inboxes; for “celebrity” accounts, **do not pre-push**—merge their user timelines during reads. This avoids catastrophic write amplification while keeping common reads fast. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

* **Hot-account detection:** Thresholds based on **follower count** and **recent fan-out cost** (posts/min × followers). When over threshold, mark author as *hot* for a time window and switch to pull-on-read for their content. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

* **Inbox model:** Materialized **per-user home inbox** (list of post ids \+ metadata) for fast reads; celebrity posts are *joined/merged* at request time from author timelines. (LinkedIn’s FollowFeed describes on-request aggregation patterns.) ([LinkedIn](https://www.linkedin.com/blog/engineering/feed/followfeed-linkedin-s-feed-made-faster-and-smarter?utm_source=chatgpt.com))

* **Idempotent fan-out & EOS:** Producers are **idempotent**; consumers are **at-least-once** with idempotent handlers; consider **transactions** for read-process-write cycles that require atomicity. ([Confluent](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/?utm_source=chatgpt.com))

* **Keyset pagination & ordering:** Maintain stable sort by `(created_at, id)`; cursors carry both to prevent duplicates/holes across merges. ([Medium](https://medium.com/%40karan99/system-design-twitter-793ab06c9355?utm_source=chatgpt.com))

* **Precedence & filtering:** Apply **block \> mute \> follow** consistently on push and read paths; ensure filters are enforced in workers and read assemblers. ([GeeksforGeeks](https://www.geeksforgeeks.org/interview-experiences/design-twitter-a-system-design-interview-question/?utm_source=chatgpt.com))

**learning agenda:**

* **Topic & event design (Redpanda/Kafka)**

  * Events: `post.created`, `post.deleted`, `graph.followed`, `graph.unfollowed`. Keys favor **author\_id** for fan-out locality; followers are chunked/batched by partition. Enforce **acks=all**, enable **idempotent producers**; document when **transactions** are required (e.g., emit to multiple topics \+ mutate inbox store). ([Confluent](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/?utm_source=chatgpt.com))

  * Consumer groups: **fan-out workers** (push path), **inbox compactor** (de-dup, TTL), **merge assembler** (read path join for hot authors). Set retry→DLQ policies. ([Confluent Documentation](https://docs.confluent.io/kafka/design/delivery-semantics.html?utm_source=chatgpt.com))

* **Inbox storage & caching**

  * Choose storage for per-user inbox (e.g., Redis list \+ Postgres backing table for durability) and define **max length**/TTL. Precompute **first page(s)** for active users; celebrity items are merged at read. (Industry timelines at scale emphasize precomputation \+ merge.) ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

  * Invalidation rules: on `post.created` push → append to follower inbox (non-hot authors); on `post.deleted` → tombstone \+ purge from cached pages; on block/mute → retract or filter. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

* **Hot-account fallback**

  * Define **hotness threshold** (e.g., follower\_count or dynamic cost). When author marked hot, **skip push** to follower inboxes; instead, the read path merges **author’s user timeline** into home timeline. (Twitter’s hybrid approach for celebrities.) ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

  * Cooling policy: decay metrics over time to return authors to normal push path automatically. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

* **Read assembly (merge)**

  * Pull recent items from: (a) precomputed inbox, (b) user timelines of hot authors followed; **k-way merge** with keyset pagination; enforce **filters** (block/mute/visibility). (LinkedIn documents on-request aggregation in FollowFeed.) ([LinkedIn](https://www.linkedin.com/blog/engineering/feed/followfeed-linkedin-s-feed-made-faster-and-smarter?utm_source=chatgpt.com))

* **Backfill on follow**

  * When a user follows someone, backfill last *N* posts into their inbox (bounded) unless the author is currently hot (then rely on read merge); schedule **asynchronous backfill** to avoid write spikes. (Common production practice to keep first page relevant.) ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

* **De-duplication & idempotency**

  * Inbox write idempotency: `(user_id, post_id)` unique constraint; retries safe. Consumer offset mgmt \+ idempotent handler logic to avoid duplicate entries. (Kafka recommends idempotent producers and transactional processing when needed.) ([Confluent](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/?utm_source=chatgpt.com))

* **SLOs & protections**

  * Target first-page p95 budget (e.g., ≤200–300 ms) under realistic follower counts; monitor **merge time**, **cache hit-rate**, and **fan-out lag**. Twitter’s talks emphasize fast timeline reads and managing celebrity fan-out cost. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

  * Guardrails: cap per-request merge fan-in (max followees consulted), degrade to serving cached page only if upstreams exceed latency budget; queue backpressure on fan-out workers. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

* **Operational playbooks**

  * Hot-account storms: automatically toggle authors to pull-on-read; shed non-critical work; increase cache TTL for merged pages briefly. (Hybrid designs explicitly address celebrity spikes.) ([High Scalability](https://highscalability.com/the-architecture-twitter-uses-to-deal-with-150m-active-users/?utm_source=chatgpt.com))

  * Rebuild & reconciliation: periodic jobs to compact inboxes (drop expired/tombstoned posts) and verify per-user limits; replay from topics if needed. ([Confluent Documentation](https://docs.confluent.io/kafka/design/delivery-semantics.html?utm_source=chatgpt.com))

* **Exit criteria (Week 11\)**

  * Hybrid mode active with **push for normal** authors and **pull-merge for hot** authors; thresholds, cooling, and metrics defined. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

  * Durable **inbox store** \+ cache, invalidation rules, and backfill-on-follow implemented; de-dup/idempotency proven under retries. ([InfoQ](https://www.infoq.com/presentations/Twitter-Timeline-Scalability/?utm_source=chatgpt.com))

  * **Producer/consumer** configs enforce idempotence (and transactions where required); DLQ runbook in place. ([Confluent](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/?utm_source=chatgpt.com))

  * Read path meets p95 target with k-way merge \+ keyset pagination; dashboards show merge latency, cache hit-rate, fan-out lag, and hot-account rate. ([Medium](https://medium.com/%40karan99/system-design-twitter-793ab06c9355?utm_source=chatgpt.com))

# **Week 12 — Idempotent Workers, Retries, DLQs**

**week mission/plan:**  
 Design a resilient worker framework that treats **duplicates as normal**, classifies failures into **retryable vs non-retryable**, uses **non-blocking retries** (retry topics with backoff \+ jitter), and isolates poison messages into **DLQs** with replay/runbooks. Workers must be **idempotent** (exactly-once effects even under at-least-once delivery) and observable (lag, retry rates, DLQ volume). ([Confluent Documentation](https://docs.confluent.io/kafka/design/delivery-semantics.html?utm_source=chatgpt.com))

**core concepts:**

* **Delivery semantics & guarantees:** Kafka is **at-least-once** by default; **exactly-once semantics (EOS)** require idempotent producers \+ transactions, typically via Streams/transactions, and add operational cost—prioritize **idempotent consumers** either way. ([Confluent Documentation](https://docs.confluent.io/kafka/design/delivery-semantics.html?utm_source=chatgpt.com))

* **Idempotent consumer pattern:** Deduplicate by a stable **message ID** (key/header/payload) stored in a **processed-messages** table; replays become no-ops. Side effects (DB writes, outbound events) must be **idempotent** too. ([microservices.io](https://microservices.io/patterns/communication-style/idempotent-consumer.html?utm_source=chatgpt.com))

* **Non-blocking retry architecture:** On transient failure, **publish to retry topic(s)** (e.g., 1m/10m/1h delays) with a separate consumer, keeping the main consumer fast; after N attempts, route to **DLQ**. ([Confluent](https://www.confluent.io/blog/error-handling-patterns-in-kafka/?utm_source=chatgpt.com))

* **Backoff & jitter:** Use **exponential backoff with jitter** to avoid retry storms; cap the max delay. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/?utm_source=chatgpt.com))

* **DLQ policy:** Send **only non-retryable** (bad schema/validation/irrecoverable) to DLQ; keep payload \+ headers \+ error context for diagnosis/replay. ([Stack Overflow](https://stackoverflow.com/questions/65747292/what-is-the-best-practice-to-retry-messages-from-dead-letter-queue-for-kafka?utm_source=chatgpt.com))

* **Client configs & behavior:** Tune client retry/backoff (e.g., consumer `retry.backoff.ms` and related settings) and commit logic to avoid tight failure loops. ([Confluent Documentation](https://docs.confluent.io/platform/current/installation/configuration/consumer-configs.html?utm_source=chatgpt.com))

* **Observability:** Monitor consumer lag, throughput, error/retry/DLQ rates; Redpanda exposes Prometheus metrics and Console dashboards for topic/lag health. ([microservices.io](https://microservices.io/patterns/communication-style/idempotent-consumer.html?utm_source=chatgpt.com))

**learning agenda:**

* **Idempotency design**

  * Choose **message ID source** (producer-assigned UUID in header) and define **dedupe key** schema `(topic, message_id)`; store in DB with TTL to bound growth. ([microservices.io](https://microservices.io/patterns/communication-style/idempotent-consumer.html?utm_source=chatgpt.com))

  * Make handlers idempotent: ensure **upserts**/conditional writes and guard against double-emit by checking dedupe store before side effects. ([Nejc Korasa](https://nejckorasa.github.io/posts/idempotent-kafka-procesing/?utm_source=chatgpt.com))

* **Failure taxonomy & routing**

  * Classify outcomes: **success**, **retryable** (timeouts, 5xx, dependency unavailable), **non-retryable** (schema/validation violations, forbidden state). Route retryable to **tiered retry topics**; route non-retryable to **DLQ** with rich context. ([Confluent](https://www.confluent.io/blog/error-handling-patterns-in-kafka/?utm_source=chatgpt.com))

* **Retry topics & scheduling**

  * Create **retry topics** (e.g., `.retry.1m`, `.retry.10m`, `.retry.60m`) and a **DLQ topic** per service. Consumers advance messages through tiers until success or DLQ; ensure headers track `attempt`/`first_seen_at`. ([Confluent](https://www.confluent.io/blog/error-handling-patterns-in-kafka/?utm_source=chatgpt.com))

  * Apply **exponential backoff \+ jitter** policy; cap max delay to stabilize recovery. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/?utm_source=chatgpt.com))

* **Producer/consumer guarantees**

  * Enable **idempotent producers** (acks=all) for workers that emit new events; evaluate **transactions (EOS)** only where read-process-write atomicity truly matters. ([Confluent](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/?utm_source=chatgpt.com))

  * Set consumer **retry/backoff** settings and safe commit strategy to avoid hot-looping failures. ([Confluent Documentation](https://docs.confluent.io/platform/current/installation/configuration/consumer-configs.html?utm_source=chatgpt.com))

* **DLQ operations & replay**

  * Define DLQ schema (original payload, headers, error class, stack, attempts). Provide a **replay tool/runbook** that validates fixes, re-keys for correct partitions, and re-publishes to the **initial topic** (not to DLQ). ([Confluent](https://www.confluent.io/learn/kafka-dead-letter-queue/?utm_source=chatgpt.com))

* **Observability & SLOs**

  * Track **lag**, **retry rate**, **DLQ rate**, and **time-to-recovery**; alert on rising DLQ or repeated retries. Use Redpanda **/public\_metrics** and Console for consumer-lag dashboards. ([microservices.io](https://microservices.io/patterns/communication-style/idempotent-consumer.html?utm_source=chatgpt.com))

* **Capacity & safety checks**

  * Guard against amplifier effects (retries multiplying throughput) with **backpressure**, capped concurrency, and max in-flight messages per consumer group. Consider topic retention and size for retry tiers. ([Confluent](https://www.confluent.io/blog/error-handling-patterns-in-kafka/?utm_source=chatgpt.com))

# **Week 13 — Reactions (like/repost) and counters**

**week mission/plan:**  
 Ship **reactions** with durable, idempotent semantics and fast reads: model **like** and **repost** (toggle \+ audit), enforce uniqueness (`user_id`,`post_id`,`type`), emit reaction events, and maintain **denormalized counters** with a correctness-first policy (PostgreSQL upsert in a transaction) and optional **Redis** accelerators. Ensure at-least-once pipelines remain safe (idempotent handlers, dedupe), and document API contracts, rate limits, and SLOs. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com))

**core concepts:**

* **Idempotent toggles:** Use HTTP method semantics (PUT for set-like states; DELETE to clear) so repeated requests do not change final state; server enforces uniqueness per reaction. ([REST API Tutorial](https://restfulapi.net/idempotent-rest-apis/?utm_source=chatgpt.com))

* **Upsert for on-write correctness:** PostgreSQL `INSERT ... ON CONFLICT DO UPDATE/NOTHING` on a **unique** (`user_id`,`post_id`,`type`) index guarantees single creator and safe retries. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com))

* **Counters as denormalized state:** Store `like_count`, `repost_count` on `posts` and update atomically on reaction writes; denormalization trades extra writes for fast reads. ([Splunk](https://www.splunk.com/en_us/blog/learn/data-denormalization.html?utm_source=chatgpt.com))

* **Cache accelerators:** **Redis** `INCR/INCRBY` for hot counters with periodic reconciliation; operations are atomic at the key level. ([Redis](https://redis.io/docs/latest/commands/incr/?utm_source=chatgpt.com))

* **Eventing & delivery semantics:** Kafka-API (Redpanda) producers set acks=all and idempotence; consumers are **at-least-once**, so handlers must be **idempotent** (dedupe store). EOS/transactions only when truly needed. ([Confluent Documentation](https://docs.confluent.io/kafka/design/delivery-semantics.html?utm_source=chatgpt.com))

* **Graph/store context:** Social systems (e.g., Facebook **TAO**) use denormalized, cache-heavy stores for edges and counts to hit read latency targets. ([USENIX](https://www.usenix.org/system/files/conference/atc13/atc13-bronson.pdf?utm_source=chatgpt.com))

**learning agenda:**

* **Domain & schema**

  * Tables: `post_reactions (post_id, user_id, type, created_at, PRIMARY KEY (post_id, user_id, type))`; `posts` extended with `like_count`, `repost_count`.

  * Constraints: uniqueness prevents duplicate likes/reposts; soft deletes allowed (tombstone) or hard delete with counter decrement. (Use `ON CONFLICT` to make toggles safe under retries.) ([PostgreSQL](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com))

* **API contracts**

  * **Like**: `PUT /posts/{id}/like` (idempotent create), `DELETE /posts/{id}/like`.

  * **Repost**: `PUT /posts/{id}/repost`, `DELETE /posts/{id}/repost`.

  * Responses: 200/204; 400/401/403 via **Problem Details**; include current counters in 200 bodies. (Idempotent semantics per REST guidance.) ([REST API Tutorial](https://restfulapi.net/idempotent-rest-apis/?utm_source=chatgpt.com))

* **Write path & counters**

  * In one transaction: upsert reaction → increment/decrement post counter → emit `reaction.created|deleted` event. Prefer DB-first correctness; cache updates may lag briefly. (Denormalization rationale.) ([Splunk](https://www.splunk.com/en_us/blog/learn/data-denormalization.html?utm_source=chatgpt.com))

  * Optional hot-path: mirror counters in Redis (`INCR/DECR`) and periodically reconcile to Postgres (writer is source of truth). ([Redis](https://redis.io/docs/latest/commands/incr/?utm_source=chatgpt.com))

* **Caching & reconciliation**

  * Strategy: **write-through** for counters that must reflect immediately; **write-behind** allowed for best-effort aggregates. Reconciliation job scans events to repair drift. (Denormalized counters best practices.) ([TigerData](https://www.tigerdata.com/blog/counter-analytics-in-postgresql-beyond-simple-data-denormalization?utm_source=chatgpt.com))

* **Event bus integration**

  * Producers (API): acks=all, idempotent enabled; key by `post_id` (or `author_id`) for locality; headers carry `reaction_id`/trace ids.

  * Consumers (counters/notifications/search): implement **idempotent consumer** pattern with a processed-message table to discard duplicates. Consider transactions only for read-process-write atomic chains. ([Confluent Documentation](https://docs.confluent.io/kafka/design/delivery-semantics.html?utm_source=chatgpt.com))

* **Concurrency controls**

  * Favor **upsert** over explicit locks; if you must serialize, use **row-level locks** (`FOR UPDATE`) sparingly or advisory locks for coarse coordination. ([PostgreSQL](https://www.postgresql.org/docs/current/explicit-locking.html?utm_source=chatgpt.com))

* **Abuse & limits**

  * Rate-limit reactions per user/IP; on exceed, return **429** with `Retry-After`. (Document in Problem Details.) ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc6585?utm_source=chatgpt.com))

* **Read path & timelines**

  * Counters read from `posts` (cached when hot). Reposts appear in follower timelines per Week 11 rules; ensure **de-dup** if author reposts their own post. (Hybrid fan-out readiness.) ([USENIX](https://www.usenix.org/system/files/conference/atc13/atc13-bronson.pdf?utm_source=chatgpt.com))

* **Observability**

  * Metrics: reaction QPS, counter drift (DB vs cache), event lag, dedupe hit-rate. Tracing: span around upsert→counter update→produce.

* **Tests & SLOs**

  * Idempotency: repeated PUT/DELETE produce stable state; concurrent like/unlike maintains correct counts.

  * Load: counters sustain target QPS with bounded p95; verify Redis hit ratio when enabled.

* **Exit criteria (Week 13\)**

  * Reactions API (like/repost) shipped with **idempotent** semantics and unique constraints; OpenAPI updated. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com))

  * Post counters persisted and correct under concurrent load; optional Redis accelerator and reconciliation job in place. ([Redis](https://redis.io/docs/latest/commands/incr/?utm_source=chatgpt.com))

  * Reaction events produced/consumed with **idempotent** handlers; no data loss under at-least-once delivery; dashboards/alerts live. ([Confluent Documentation](https://docs.confluent.io/kafka/design/delivery-semantics.html?utm_source=chatgpt.com))

# **Week 14 — Replies & Threaded Conversations**

**week mission/plan:**  
 Ship multi-level **threaded replies** with fast subtree reads and stable pagination: choose a hierarchy model (prefer **materialized path with `ltree`**, fallback **adjacency list \+ recursive CTE**), define **conversation root**, enforce max depth, support sorts (**new/top**) with **relevance ranks**, maintain **reply counters**, and integrate events for cache invalidation and analytics. Ensure filters (block/mute/visibility) apply across thread reads. ([PostgreSQL](https://www.postgresql.org/docs/current/ltree.html?utm_source=chatgpt.com))

**core concepts:**

* **Hierarchy storage in Postgres:**

  * **Materialized path (`ltree`)** for subtree queries and depth ops (`nlevel`), GIN indexing on path; excellent for read-heavy trees. ([PostgreSQL](https://www.postgresql.org/docs/current/ltree.html?utm_source=chatgpt.com))

  * **Adjacency list \+ `WITH RECURSIVE`** as a universal fallback (slower for deep trees, but portable). ([PostgreSQL](https://www.postgresql.org/docs/current/queries-with.html?utm_source=chatgpt.com))

* **Pagination & ordering inside threads:** use **keyset (seek) pagination** on `(created_at, id)` to avoid OFFSET drift and scans. ([use-the-index-luke.com](https://use-the-index-luke.com/no-offset?utm_source=chatgpt.com))

* **“Top” ranking:** if replies can be liked/upvoted, compute **confidence-weighted score** (e.g., **Wilson lower bound**) to avoid naive average/sum bias. ([Evan Miller](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html?utm_source=chatgpt.com))

* **Counters & correctness:** maintain `reply_count` via **atomic upsert** (`INSERT … ON CONFLICT DO UPDATE`) to withstand retries. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com))

**learning agenda:**

* **Data model & invariants**

  * Extend post entity with: `root_id` (conversation root), `parent_id` (nullable), `path ltree` (materialized path), `depth smallint`, `reply_count int`. Enforce `root_id` \= self for roots; `depth = nlevel(path)-1`. ([PostgreSQL](https://www.postgresql.org/docs/current/ltree.html?utm_source=chatgpt.com))

  * Indexes: GIN on `path`; B-tree on `(root_id, created_at DESC, id)` for per-thread reads; FK to parent with ON DELETE (soft-delete policy still hides). ([PostgreSQL](https://www.postgresql.org/docs/current/ltree.html?utm_source=chatgpt.com))

  * Max depth (policy): cap at N (e.g., 7); reject deeper with Problem Details 400\.

* **Write path (create/delete reply)**

  * On create: derive `root_id`/`path` (`parent.path || new_id`), set `depth`, **upsert** parent/root `reply_count += 1` in a transaction; emit `reply.created` event. On delete: mark tombstone, decrement counts, emit `reply.deleted`. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com))

  * Idempotency: guard with unique `(author_id, parent_id, created_at_bucket)` if needed; rely on Week 12 dedupe for bus consumers.

* **Read path (thread retrieval)**

  * Endpoints:

    * `GET /threads/{rootId}` → returns root \+ first page of children; params: `sort={new|top}`, `cursor`, `depth`, `limit`.

    * `GET /posts/{id}/replies` → children of a node (pageable).

  * **Keyset pagination** by `(created_at,id)`; deterministic order. ([use-the-index-luke.com](https://use-the-index-luke.com/no-offset?utm_source=chatgpt.com))

  * Sorts:

    * **new**: `created_at DESC`.

    * **top**: combine **Wilson score** (likes) with tie-break by recency; document formula and normalization. ([Evan Miller](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html?utm_source=chatgpt.com))

  * Subtree fetch: `ltree` query `path <@ root_path` with `depth` filter; or **recursive CTE** when `ltree` unavailable. ([PostgreSQL](https://www.postgresql.org/docs/current/ltree.html?utm_source=chatgpt.com))

* **Caching & invalidation**

  * Cache first page per thread and per node’s replies with TTL+jitter; **invalidate** on `reply.created/deleted`. (Keyset ensures stable slices after invalidation.) ([use-the-index-luke.com](https://use-the-index-luke.com/blog/2013-07/pagination-done-the-postgresql-way?utm_source=chatgpt.com))

* **Moderation & filters**

  * Apply **block \> mute \> follow** filters before serialization; hide tombstoned replies with “removed” placeholder; preserve counts vs visible counts per policy.

* **Ranking details (top)**

  * Inputs: `like_count`, age; compute **Wilson LB** for binary feedback; guard against low-n items (minimum votes threshold). ([Evan Miller](https://www.evanmiller.org/how-not-to-sort-by-average-rating.html?utm_source=chatgpt.com))

* **Edge cases & limits**

  * Prevent cycles (FK \+ check); enforce single root per tree; limit **fan-out** when expanding many children (page by sibling sets).

* **Observability & SLOs**

  * Metrics: subtree query latency, cache hit ratio, reply create QPS, count update conflicts; trace spans for **assemble → rank → paginate**.

* **Event bus hooks**

  * Topics: `veltr.replies.created`, `veltr.replies.deleted`, `veltr.threads.metrics`; consumers update counters/search and clear caches; DLQ path per Week 12\.

* **Testing strategy**

  * Depth tests (0…N), subtree correctness, keyset pagination (no duplicates/holes), ranking determinism, counter accuracy under concurrency (upsert contention), and visibility filters. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-insert.html?utm_source=chatgpt.com))

# **Week 15 — Notifications v1 (in-app)**

**week mission/plan:**  
 Design and ship an **in-app notifications** service fed by domain events (posts, follows, replies, mentions, reactions). Build the end-to-end path: **event ingestion → preference & dedupe → persistence → unread/seen counters → real-time delivery (SSE/WebSocket) → mark-read/mark-all APIs → monitoring**. Optimize for correctness (idempotent workers), low latency delivery, and scalable **mark-all-as-read** without row-by-row updates. ([engineering.contentsquare.com](https://engineering.contentsquare.com/2023/building-a-reliable-notification-system/?utm_source=chatgpt.com))

**core concepts:**

* **Transport choice (real-time):** Prefer **Server-Sent Events (SSE)** for one-way in-app updates (server→client) with browser `EventSource` support; WebSockets remain the duplex fallback for future features. ([MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/EventSource?utm_source=chatgpt.com))

* **Fastify integration:** Use **@fastify/websocket** for WS routes (if needed) and an **SSE plugin** for streaming events; note registration order and Fastify lifecycle integration. ([GitHub](https://github.com/fastify/fastify-websocket?utm_source=chatgpt.com))

* **Seen vs Read semantics:** Support **seen** (user opened the tray) and **read** (acted on/visited the item). Industry APIs expose separate flags and counters for these states. ([Stream](https://getstream.io/activity-feeds/docs/node/v2/notification_system/?utm_source=chatgpt.com))

* **“Mark all as read” pattern:** Avoid updating every row; prefer **cursor/timestamp** strategy or async bulk mark-all like GitHub’s API (returns **202 Accepted** and processes asynchronously). ([GitHub Docs](https://docs.github.com/en/rest/activity/notifications?utm_source=chatgpt.com))

* **Unread counters:** Maintain cheap **badge counts** tied to last-read/last-seen markers; expose unread count endpoints and keep badge guidance sane (don’t over-alert). ([Slack Developer Docs](https://docs.slack.dev/reference/methods/conversations.info/?utm_source=chatgpt.com))

* **Idempotent workers & dedupe:** Event pipeline is **at-least-once**; deduplicate by stable **message ID** in a processed-messages store; producers run **acks=all \+ idempotence**. ([Confluent Documentation](https://docs.confluent.io/platform/current/installation/configuration/producer-configs.html?utm_source=chatgpt.com))

* **Schema evolution:** Version notification payloads via **Schema Registry** with **BACKWARD** compatibility so consumers keep working as schemas evolve. ([Redpanda Documentation](https://docs.redpanda.com/current/manage/schema-reg/schema-reg-overview/?utm_source=chatgpt.com))

* **Delivery UX constraints:** Batch/aggregate similar events (e.g., “X and 5 others liked…”) and throttle to avoid spam; treat notifications as a reliability product surface. ([engineering.contentsquare.com](https://engineering.contentsquare.com/2023/building-a-reliable-notification-system/?utm_source=chatgpt.com))

**learning agenda:**

* **Event taxonomy & topics**

  * Define event subjects and keys: `veltr.notifications.{reaction,reply,mention,follow}`, key by **recipient\_id** to align partitions with inbox updates. Register Avro/JSON-Schema subjects with **BACKWARD** compatibility and document evolution rules. ([Redpanda Documentation](https://docs.redpanda.com/current/console/ui/schema-reg/?utm_source=chatgpt.com))

  * Producer posture from upstream services: **acks=all**, **idempotence on**, bounded in-flight to preserve ordering guarantees per partition. ([Confluent Documentation](https://docs.confluent.io/platform/current/installation/configuration/producer-configs.html?utm_source=chatgpt.com))

* **Persistence model & indices**

  * Tables: `notifications (id, recipient_id, kind, actor_id, entity_ref, created_at, read_at, seen_at, meta)`; `notification_agg` (optional) for grouped items; `user_notification_state (user_id, last_seen_at, last_read_cursor, unread_count_cache)` for fast badge updates. Use **keyset** indexes `(recipient_id, created_at desc, id)` for stable pagination. ([Medium](https://medium.com/%40tanushree2102/designing-a-scalable-notification-system-from-hld-to-lld-e2ed4b3fb348?utm_source=chatgpt.com))

  * Adopt **cursor/timestamp** strategy to implement **mark all as read** without scanning/updating every row; fall back to async bulk update if necessary (GitHub pattern). ([GitHub Docs](https://docs.github.com/en/rest/activity/notifications?utm_source=chatgpt.com))

* **API contracts**

  * `GET /notifications?cursor=&limit=&filter=` (returns groups/items \+ `unread_count`).

  * `POST /notifications/:id/read` and `POST /notifications/read-all` (accepts **cursor or timestamp**; may return **202 Accepted** for async).

  * `POST /notifications/:id/seen` and `POST /notifications/seen-all`.

  * `GET /me/notification-counts` (badge endpoint). Align responses with Problem Details for errors. ([GitHub Docs](https://docs.github.com/en/rest/activity/notifications?utm_source=chatgpt.com))

* **Real-time delivery**

  * **SSE v1**: `GET /notifications/stream` emits server-pushed events (id \+ data), uses **Last-Event-ID** for resume, and keep-alive heartbeats. Keep WS as a future extension for bidirectional acks. ([MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/EventSource?utm_source=chatgpt.com))

  * Fastify wiring: register **SSE plugin** / **@fastify/websocket** early; respect Fastify hooks and error handling. ([GitHub](https://github.com/mpetrunic/fastify-sse-v2?utm_source=chatgpt.com))

* **Aggregation & throttling**

  * Define grouping windows (e.g., 60–120s) for like/repost storms; coalesce into single notification with counts. Add per-user **rate limits** on notification emission to avoid overload. ([engineering.contentsquare.com](https://engineering.contentsquare.com/2023/building-a-reliable-notification-system/?utm_source=chatgpt.com))

* **Idempotency, retries, DLQs**

  * Consumers store processed message IDs (topic \+ msg\_id) to prevent double-deliver; on transient failure, push to retry topics with backoff \+ jitter; DLQ on terminal failure (per Week 12 standards). Reinforce with Kleppmann’s idempotent event processing principle. ([Nejc Korasa](https://nejckorasa.github.io/posts/idempotent-kafka-procesing/?utm_source=chatgpt.com))

* **Counters & badges**

  * Compute unread via **last\_read\_cursor** \+ total since; optionally **materialize** `unread_count_cache` and repair periodically. Follow Slack/GitHub-style semantics for unread/badge and bulk read. ([Slack Developer Docs](https://docs.slack.dev/reference/methods/conversations.info/?utm_source=chatgpt.com))

* **Preferences & privacy**

  * Per-type toggles (reactions, replies, mentions, follows) and quiet hours; ensure **block/mute** filters from earlier weeks suppress generation/delivery. (Industry practice to limit noise.) ([engineering.contentsquare.com](https://engineering.contentsquare.com/2023/building-a-reliable-notification-system/?utm_source=chatgpt.com))

* **Observability & SLOs**

  * Metrics: enqueue→persist→deliver latency, consumer lag, retries/DLQ rate, badge drift; dashboards and alerts for spikes. (Reliability focus from engineering postmortems.) ([engineering.contentsquare.com](https://engineering.contentsquare.com/2023/building-a-reliable-notification-system/?utm_source=chatgpt.com))

* **Exit criteria (Week 15\)**

  * Events flowing from domain services into **Notifications** with **idempotent** consumption, **BACKWARD-compatible** schemas, and durable storage. ([Redpanda Documentation](https://docs.redpanda.com/current/console/ui/schema-reg/?utm_source=chatgpt.com))

  * **SSE stream** live; clients receive near-real-time in-app notifications; **mark-read / mark-all** endpoints implemented with cursor/timestamp semantics. ([MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/EventSource?utm_source=chatgpt.com))

  * Unread/seen counters accurate under load; aggregation & throttling active; dashboards showing healthy lag and delivery latency. ([engineering.contentsquare.com](https://engineering.contentsquare.com/2023/building-a-reliable-notification-system/?utm_source=chatgpt.com))

# **Week 16 — Email Digests \+ Templates**

**week mission/plan:**  
 Ship a production-grade **Email Service** for in-app digests and transactional messages: standards-compliant templates (**multipart/alternative** with text \+ HTML), domain authentication (**SPF, DKIM, DMARC**), **one-click unsubscribe** headers, **bounce/complaint** handling with suppression lists, and scheduled **daily/weekly digests** with idempotent generation. Integrate with **Amazon SES**, enforce size/perf constraints (avoid Gmail clipping), and establish deliverability observability (Postmaster/SES events). ([RFC Editor](https://www.rfc-editor.org/rfc/rfc2046.html?utm_source=chatgpt.com))

**core concepts:**

* **Auth & deliverability baseline:** Publish **SPF (RFC 7208\)**, sign with **DKIM (RFC 6376\)**, and enable **DMARC (RFC 7489\)** with alignment to `From:`; Gmail/Yahoo bulk-sender policies (2024→) require auth, one-click unsubscribe, and low spam rates. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7208?utm_source=chatgpt.com))

* **Unsubscribe headers:** Add **`List-Unsubscribe`** (RFC 2369\) and **`List-Unsubscribe-Post: List-Unsubscribe=One-Click`** (RFC 8058\) for mailbox UI one-click; mandated for high-volume senders (Gmail/Yahoo). ([IETF](https://www.ietf.org/rfc/rfc2369.txt?utm_source=chatgpt.com))

* **Message format:** Send as **MIME multipart/alternative** (HTML \+ plaintext) per MIME/IMF standards (RFC 2046/RFC 5322). ([RFC Editor](https://www.rfc-editor.org/rfc/rfc2046.html?utm_source=chatgpt.com))

* **HTML email realities:** Client CSS support is uneven; prefer a responsive framework (**MJML**) and verify support via **Can I Email**/vendor tables. ([MJML](https://mjml.io/documentation/?utm_source=chatgpt.com))

* **Gmail clipping guardrails:** Gmail commonly clips emails ≈**102 KB** of HTML; aim \<**80–100 KB** after ESP rewrites. ([Email on Acid](https://www.emailonacid.com/blog/article/email-development/gmail-email-clipping/?utm_source=chatgpt.com))

* **Images & tracking caveats:** Gmail proxies/caches images, impacting open-rate accuracy; rely on **send/deliver/click** events over opens. ([Litmus](https://www.litmus.com/blog/gmail-adds-image-caching-what-you-need-to-know?utm_source=chatgpt.com))

* **SES events & suppression:** Use **SES configuration sets \+ event destinations** (SNS/Firehose/CloudWatch) for sends, deliveries, **bounces/complaints**; enable **account-level suppression list**. ([AWS Documentation](https://docs.aws.amazon.com/ses/latest/dg/event-publishing-add-event-destination-firehose.html?utm_source=chatgpt.com))

**learning agenda:**

* **Provider & DNS setup**

  * Verify sending identity with **Amazon SES**; enable **Easy DKIM**, publish CNAMEs; ensure **SPF** TXT record; publish initial **DMARC** (`p=none; rua=`) then tighten later. ([AWS Documentation](https://docs.aws.amazon.com/ses/latest/dg/send-email-authentication-dkim-easy.html?utm_source=chatgpt.com))

  * Register with **Gmail Postmaster** / Yahoo sender tools; monitor spam rate (\<**0.3%** for Gmail bulk senders). ([Google Help](https://support.google.com/a/answer/14229414?hl=en&utm_source=chatgpt.com))

* **Template system & rendering**

  * Choose **MJML → HTML** pipeline (responsive, componentized); compile server-side. Maintain **plaintext** variant. Validate CSS support with **Can I Email** tables. ([MJML](https://mjml.io/documentation/?utm_source=chatgpt.com))

  * Use a safe variable engine (**Handlebars** or **Nunjucks**) with auto-escaping; define partials for headers/footers and brand. ([handlebarsjs.com](https://handlebarsjs.com/guide/?utm_source=chatgpt.com))

  * **Size/perf budget:** HTML \< **80–100 KB** to avoid clipping; minify; reduce nested tables; inline critical CSS if needed. ([Email on Acid](https://www.emailonacid.com/blog/article/email-development/gmail-email-clipping/?utm_source=chatgpt.com))

* **Compliance & preferences**

  * Implement **List-Unsubscribe** and **One-Click** headers; host HTTPS unsubscribe endpoint; process within 2 days (industry norm) and reflect instantly in account suppression. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc8058?utm_source=chatgpt.com))

  * Store **per-type** notification preferences (reactions, replies, follows, mentions, digests) and honor **block/mute** policies before queuing. (Aligns with Week 15 semantics.)

  * Include **postal/contact** info and clear sender identity (best practice for inbox providers). ([Senders](https://senders.yahooinc.com/best-practices/?utm_source=chatgpt.com))

* **Eventing & idempotency**

  * **Digest inputs:** consume `notifications.*` events (Week 15\) keyed by **recipient\_id**; aggregate per user. Use **idempotency keys** (`recipient_id + window_start`) to make generation **replay-safe**. (Matches Week 12 worker patterns.)

  * **Outbox pattern:** persist a digest “outbox” row before send; exactly-once visible effect under at-least-once delivery. (General event-processing best practice.)

* **Digest logic & scheduling**

  * Windows: **daily** (24 h) and **weekly**; timezone-aware; generate **summary sections** (counts \+ top items) then item list.

  * **Inclusion cursor:** per user, track last included event id/timestamp to prevent duplicates across windows.

  * **Scheduling:** cron job (Redpanda-triggered or orchestrator) with backpressure and shard by user hash to smooth load. (Hybrid timeline/event bus alignment.)

* **Sending & feedback loop**

  * Send via **SES** with **Configuration Sets**; publish events to **SNS/Firehose** for storage/alerts; wire **bounces/complaints** to auto-suppress. ([AWS Documentation](https://docs.aws.amazon.com/ses/latest/dg/event-publishing-add-event-destination-firehose.html?utm_source=chatgpt.com))

  * Monitor **delivery, bounce, complaint, open/click** (opens are proxy-affected); alert on spike thresholds; review **Postmaster** spam rate. ([Litmus](https://www.litmus.com/blog/gmail-adds-image-caching-what-you-need-to-know?utm_source=chatgpt.com))

* **Testing & QA**

  * Local/dev: capture with **Mailpit** (or MailHog) instead of real SMTP; inspect HTML/headers, run link/image checks, spam score test. ([mailpit.axllent.org](https://mailpit.axllent.org/?utm_source=chatgpt.com))

  * Client rendering checks on common clients; verify dark-mode contrast and ALT text; validate **multipart/alternative** parts render. (Standards from RFC 2046/IMF.) ([RFC Editor](https://www.rfc-editor.org/rfc/rfc2046.html?utm_source=chatgpt.com))

* **Exit criteria (Week 16\)**

  * **Authenticated domain** (SPF, DKIM) and **DMARC** record live; Gmail/Yahoo sender requirements met incl. **one-click unsubscribe**. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7208?utm_source=chatgpt.com))

  * **Digest generator** produces daily/weekly emails idempotently with user prefs honored; size \<**100 KB** HTML; plaintext included. ([Email on Acid](https://www.emailonacid.com/blog/article/email-development/gmail-email-clipping/?utm_source=chatgpt.com))

  * **SES pipeline** emitting events; **bounces/complaints** auto-suppressed (account-level suppression) with dashboards/alerts. ([AWS Documentation](https://docs.aws.amazon.com/ses/latest/APIReference-V2/API_EventDestination.html?utm_source=chatgpt.com))

  * Cross-client rendering verified; deliverability baseline established via **Postmaster** metrics and SES event telemetry. ([Google Help](https://support.google.com/a/answer/14229414?hl=en&utm_source=chatgpt.com))

# **Week 17 — Media pipeline v1 (S3 presigned uploads; limits)**

**week mission/plan:**  
 Stand up a **secure, scalable media ingestion pipeline** for images/video using **Amazon S3 presigned uploads** (prefer **POST policies** for server-enforced constraints), strict **size/type limits**, **bucket hardening** (Object Ownership \= *Bucket owner enforced*, **Block Public Access**, default encryption), **CORS** for browser uploads, and **evented processing** (scan/validate, basic thumbnails, metadata persist). Define contracts, quotas, retention, and delivery path (private S3 behind **CloudFront OAC**; signed access later). ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-HTTPPOSTConstructPolicy.html?utm_source=chatgpt.com))

**core concepts:**

* **Presigned uploads:** Time-limited URLs/POST forms grant upload without AWS creds; **POST policies** add server-checked conditions (e.g., `content-length-range`, `Content-Type`, `x-amz-meta-*`). ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html?utm_source=chatgpt.com))

* **Limits & integrity:** Browser uploads use **multipart** for large files (≥100 MB recommended; parts 5 MiB–5 GiB; ≤10k parts). Prefer **checksums** (SigV4 supports SHA-256/CRC32C headers) over ETag for integrity, especially with multipart. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html?utm_source=chatgpt.com))

* **CORS & upload path:** Configure S3 **CORS rules** so browsers can PUT/POST; understand preflight behavior and allow only needed methods/headers. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html?utm_source=chatgpt.com))

* **Ownership, privacy, encryption:** Set **Object Ownership: Bucket owner enforced** (ACLs disabled), enable **Block Public Access**, and rely on default **SSE-S3** (optionally **SSE-KMS**). ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html?utm_source=chatgpt.com))

* **Distribution:** Serve reads via **CloudFront** with **Origin Access Control (OAC)**; choose **signed URLs vs signed cookies** later. ([AWS Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html?utm_source=chatgpt.com))

* **Evented processing:** Trigger workers via **S3 Event Notifications / EventBridge** for scan/transform/index tasks. Prefer serverless hooks for v1. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html?utm_source=chatgpt.com))

* **Malware scanning & validation:** Pattern: Lambda/containers run **ClamAV** (or managed AV) on new objects; quarantine/delete on fail. **Content-Type claimed by clients isn’t validated by S3**, so perform magic-number/MIME checks server-side. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/developer/virus-scan-s3-buckets-with-a-serverless-clamav-based-cdk-construct/?utm_source=chatgpt.com))

* **Transcoding & thumbnails:** Use **AWS Elemental MediaConvert** for video (Elastic Transcoder is being retired) and **Serverless Image Handler**/**Lambda@Edge** for on-the-fly image variants (v2). ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/media/migrating-workflows-from-amazon-elastic-transcoder-to-aws-elemental-mediaconvert/?utm_source=chatgpt.com))

* **Performance (optional):** Consider **S3 Transfer Acceleration** for globally distributed uploads. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html?utm_source=chatgpt.com))

**learning agenda:**

* **Interface & quotas**

  * Decide **max object sizes** per type (e.g., images ≤ 20 MB; videos ≤ 200 MB for v1), **allowed MIME** list, **per-user daily caps**, and **expiry** for presigned URLs (e.g., ≤ 5 min). Document HTTP response mapping for failures (413 for size, 415 for type, 400 for policy mismatch).

  * Choose **presigned POST** for browser uploads to enforce `content-length-range` and `Content-Type`; note that S3 **does not verify payload type**, only the metadata—server must scan/sniff after upload. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-HTTPPOSTConstructPolicy.html?utm_source=chatgpt.com))

* **Bucket hardening**

  * Enable **Bucket owner enforced** (ACLs off), **Block Public Access**, default **SSE-S3** (evaluate **SSE-KMS** if stricter controls/keys per env). Record required IAM permissions. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html?utm_source=chatgpt.com))

  * Configure **CORS** with least privilege: allowed origins (your domains), methods (PUT/POST/HEAD), and only headers you need (e.g., `Content-Type`, `x-amz-meta-*`). ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cors.html?utm_source=chatgpt.com))

* **Upload protocols & integrity**

  * Use multipart for large uploads (min part 5 MiB; up to 10k parts). Publish client guidance (parallelism, retry). Add **checksum headers** (SigV4) and verify server-side; don’t rely on ETag for multipart MD5. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/qfacts.html?utm_source=chatgpt.com))

  * Consider **S3 Transfer Acceleration** for distant clients; capture cost trade-offs. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/transfer-acceleration.html?utm_source=chatgpt.com))

* **Storage & lifecycle**

  * Prefix strategy (e.g., `media/{env}/{yyyymm}/{userId}/`) for parallelism and organization; lifecycle rules (e.g., move originals to **Intelligent-Tiering** after 30 days if appropriate). (Performance/guidance on prefixes & scaling.) ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html?utm_source=chatgpt.com))

* **Evented processing (v1 scope)**

  * **S3 → EventBridge/Lambda** on object create:

    1. **AV scan** (ClamAV or managed),

    2. **MIME/sniff & EXIF sanitize** (reject on mismatch),

    3. **basic image thumbnails** (size set) or **metadata extraction** (duration/codec),

    4. **DB upsert** of media record \+ status,

    5. emit `media.validated|failed|thumbed` events (Redpanda consumed later). ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventBridge.html?utm_source=chatgpt.com))

* **Distribution & access**

  * Reads via **CloudFront** with **OAC** and S3 private origin; map cache keys by variant. Add signed access in v2 (URLs or cookies) for private media. ([AWS Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html?utm_source=chatgpt.com))

* **Contracts & metadata**

  * Upload-init API returns **POST policy** (bucket, key, fields, conditions) and expected **metadata** (`x-amz-meta-user`, `x-amz-meta-kind`). Define **status states** (`PENDING_UPLOAD` → `UPLOADED` → `SCANNED_OK|FAILED` → `READY`).

  * Document **error taxonomy** (policy reject, CORS, AV fail, type mismatch) and **retry rules**.

* **Observability & ops**

  * Metrics: upload success rate, AV pass rate, scan/thumbnail latency, EventBridge→Lambda failures, S3 4xx/5xx, and CloudFront cache hit.

  * Alerts on AV failures spike, unscanned objects age, EventBridge DLQ growth.

* **Performance options (later)**

  * For video, integrate **MediaConvert** pipelines; for images at scale, adopt **Serverless Image Handler** or **Lambda@Edge** transform. (Keep v1 minimal.) ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/media/migrating-workflows-from-amazon-elastic-transcoder-to-aws-elemental-mediaconvert/?utm_source=chatgpt.com))

**exit criteria (Week 17):**

* **Hardened S3 bucket** (Object Ownership *bucket owner enforced*, **Block Public Access**, default encryption), **CORS** minimal and verified by browser preflight. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/about-object-ownership.html?utm_source=chatgpt.com))

* **Presigned POST** flow in place with **policy conditions** (size/type/meta) and short expiry; documented quotas. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-HTTPPOSTConstructPolicy.html?utm_source=chatgpt.com))

* **Multipart guidance** documented; **checksum verification** strategy agreed for single/multipart uploads. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html?utm_source=chatgpt.com))

* **Evented processors** wired via **S3 Event Notifications/EventBridge**: AV scan \+ type validation \+ basic thumbnail/metadata \+ DB status update \+ events. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html?utm_source=chatgpt.com))

* **Read path** via **CloudFront OAC** to private S3 origin, ready for signed access in v2. ([AWS Documentation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html?utm_source=chatgpt.com))

* Dashboards/alerts live; runbook for quarantine/delete on failed scans and for manual replay of failed events. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/architecture/how-usaa-built-an-amazon-s3-malware-scanning-solution/?utm_source=chatgpt.com))

# **Week 18 — Async Media Transforms \+ Virus Scan Hook**

**week mission/plan:**  
 Wire an **asynchronous media-processing workflow** that runs after upload: **S3 ObjectCreated → EventBridge → Step Functions**. First **virus-scan gate** (GuardDuty Malware Protection for S3 or ClamAV pattern), then **type/MIME validation**, then branch: **images → Sharp derivatives (resize/strip metadata)**; **videos → MediaConvert transcode \+ thumbnails**. Persist metadata, update media state, emit events, and implement **retries \+ DLQs** with clear observability. ([AWS Documentation](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-cloudwatch-events-s3.html?utm_source=chatgpt.com))

**core concepts:**

* **Evented orchestration:** Use **S3 Event Notifications** to **EventBridge**, then trigger **Step Functions**. Choose **Standard** (durable, exactly-once execution history) for long-running jobs; **Express** for high-throughput short runs. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html?utm_source=chatgpt.com))

* **Virus scan hook:** Prefer **GuardDuty Malware Protection for S3** (managed scanning on upload). If DIY, implement **Lambda \+ ClamAV** with signature storage (EFS) and quarantine path. ([AWS Documentation](https://docs.aws.amazon.com/guardduty/latest/ug/gdu-malware-protection-s3.html?utm_source=chatgpt.com))

* **Content validation & integrity:** Follow **OWASP File Upload** guidance (don’t trust `Content-Type`; check magic numbers; whitelist types). Use **S3 checksums** (CRC/SHA) from SDKs to verify upload integrity. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Image transforms:** Use **Sharp/libvips**; default behavior strips metadata (smaller, safer). Keep only needed EXIF if explicitly required. ([sharp](https://sharp.pixelplumbing.com/api-output/?utm_source=chatgpt.com))

* **Video pipeline:** Offload to **AWS Elemental MediaConvert** (templates, API integration) including poster frames/thumbnails; orchestrate via Step Functions. ([AWS Documentation](https://docs.aws.amazon.com/step-functions/latest/dg/connect-mediaconvert.html?utm_source=chatgpt.com))

* **Scaling & limits:** Mind **Lambda** limits (≤15 min, memory/ephemeral storage) and mount **EFS** when signatures/binaries are large. ([AWS Documentation](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html?utm_source=chatgpt.com))

* **Retries & DLQs:** For task decoupling/backoff, place SQS between stages where useful; enable **DLQs** and tune **visibility timeout** for processing windows. ([AWS Documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html?utm_source=chatgpt.com))

**learning agenda:**

* **Workflow wiring**

  * Enable **S3 → EventBridge** for `ObjectCreated:*` (prefix/suffix filtered). Rule targets a Step Functions **state machine** that fans out by media kind. ([AWS Documentation](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-cloudwatch-events-s3.html?utm_source=chatgpt.com))

  * Pick **Standard vs Express**; document throughput, cost, and execution semantics trade-offs. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/step-functions-workflows.html?utm_source=chatgpt.com))

* **Scan stage (gate)**

  * **Option A (managed):** Turn on **GuardDuty Malware Protection for S3** for the ingest bucket; consume findings to quarantine/delete. ([AWS Documentation](https://docs.aws.amazon.com/guardduty/latest/ug/gdu-malware-protection-s3.html?utm_source=chatgpt.com))

  * **Option B (DIY):** **Lambda \+ ClamAV** pattern; store virus definitions on **EFS**; fail closed on scanner errors; tag objects (`scan=clean|infected`). ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/compute/using-amazon-efs-for-aws-lambda-in-your-serverless-applications/?utm_source=chatgpt.com))

* **Validation & integrity**

  * Enforce **allow-list** of types; verify **magic numbers**; reject mismatches (Problem Details). Verify transfers via **S3 checksums** (SDKs compute & S3 verifies). ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Images branch**

  * Derivatives: small/medium/large and square thumbnails; **strip metadata by default**; only preserve orientation when needed. ([sharp](https://sharp.pixelplumbing.com/api-output/?utm_source=chatgpt.com))

  * Persist width/height/bytes; emit `media.image.transformed` event.

* **Videos branch**

  * Submit **MediaConvert** jobs with **job templates**; generate **ABR renditions** and **thumbnails/poster frames**; poll/callback via Step Functions. ([AWS Documentation](https://docs.aws.amazon.com/mediaconvert/latest/apireference/jobtemplates.html?utm_source=chatgpt.com))

  * Record duration/codec/bitrate; emit `media.video.transcoded`.

* **Backpressure & retries**

  * Where stages are spiky (e.g., AV scan or transcode), insert **SQS** with **DLQ**; size **visibility timeout** to task duration; use redrive for poison messages. ([AWS Documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html?utm_source=chatgpt.com))

* **Operational guardrails**

  * Enforce **Lambda** time/storage settings for scan/thumbnail functions (increase `/tmp` if needed) and consider **EFS** when binaries are large. ([AWS Documentation](https://docs.aws.amazon.com/lambda/latest/dg/configuration-ephemeral-storage.html?utm_source=chatgpt.com))

  * Metrics: time from upload→ready, scan fail rate, transform latency, Step Functions failures, SQS DLQ depth.

* **Security & moderation (optional add-on)**

  * For images, run **Rekognition moderation** after transform to flag unsafe content (policy-driven). ([AWS Documentation](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_DetectModerationLabels.html?utm_source=chatgpt.com))

* **Reprocessing & idempotency**

  * Support **re-run** via Step Functions execution with object **VersionId** as idempotency key; bulk reprocess via **S3 Batch/Step Functions** if policies change. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/checking-object-integrity-at-rest.html?utm_source=chatgpt.com))

**exit criteria (Week 18):**

* **End-to-end workflow** live: S3 upload triggers **EventBridge → Step Functions**; jobs branch to **scan → validate → transform** with persisted status and events. ([AWS Documentation](https://docs.aws.amazon.com/step-functions/latest/dg/tutorial-cloudwatch-events-s3.html?utm_source=chatgpt.com))

* **Virus-scan gate** enforced (GuardDuty or Lambda+ClamAV) with quarantine path and auditable findings. ([AWS Documentation](https://docs.aws.amazon.com/guardduty/latest/ug/gdu-malware-protection-s3.html?utm_source=chatgpt.com))

* **Images** produce derivatives (metadata stripped by default); **videos** transcode and emit thumbnails via MediaConvert templates. ([sharp](https://sharp.pixelplumbing.com/api-output/?utm_source=chatgpt.com))

* **Resilience** in place: SQS **DLQs**, tuned visibility timeouts, and dashboards for latency/failures. ([AWS Documentation](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html?utm_source=chatgpt.com))

# **Week 19 — Communities Module (create / join / roles)**

**week mission/plan:**  
 Design and ship the **Communities** domain with: community creation (unique slug \+ display name), **types** (public / restricted / private), **membership flows** (open join, request/approve, invite-only), **roles** (owner / moderator / member) with RBAC enforcement, and baseline **moderation tools** (approve/remove content, ban/unban, rules). Deliver OpenAPI contracts, invariants, indexing, audit logging for admin/mod actions, and denial-by-default authz. ([Reddit](https://www.reddit.com/r/modguide/comments/dt2qgr/private_restricted_or_public_subreddits/?utm_source=chatgpt.com))

**core concepts:**

* **Community types & policy:** Model **public**, **restricted**, and **private** communities and their read/post permissions; changing type requires elevated controls as seen on large platforms. ([Reddit](https://www.reddit.com/r/modguide/comments/f3hjwc/how_to_change_your_community_type_public_private/?utm_source=chatgpt.com))

* **RBAC for communities:** Adopt **NIST RBAC** (users↔roles, roles↔permissions are many-to-many) with a flat role set now (owner/mod/member). Centralize checks server-side; **deny by default**. ([NIST](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=916402&utm_source=chatgpt.com))

* **Role semantics inspiration:** Mature community products (e.g., Discord) show coarse “Administrator”/“Manage Roles” powers and hierarchy constraints—use this to shape permission granularity. ([Discord Support](https://support.discord.com/hc/en-us/articles/214836687-Discord-Roles-and-Permissions?utm_source=chatgpt.com))

* **Moderation tooling baseline:** Provide mod tools for content and membership management (approve/remove, ban, rules/rule prompts) aligned with established platforms. ([Reddit Help](https://support.reddithelp.com/hc/en-us/articles/15484384020756-Moderation-Tools-overview?utm_source=chatgpt.com))

* **Slug & naming:** Community **slug** must be URL-safe (RFC 3986 path segment rules) with a restricted character set; apply normalization and reservations. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc3986?utm_source=chatgpt.com))

* **Auditability:** Security-relevant events (role grants/revokes, bans, type changes, rule edits) must be logged with structured context and protected per OWASP logging guidance. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

**learning agenda:**

* **Domain model & invariants**

  * Entities: `community(id, slug, display_name, type, is_nsfw, created_by, created_at, status)`; `community_rule(...)`; `community_role(role_id, name)`; `community_membership(community_id, user_id, role_id, state)` where `state ∈ {member, invited, requested, banned}`.

  * Uniqueness: `slug` unique (case-insensitive); `(community_id, user_id)` unique in membership.

  * **Type semantics:**

    * **public:** anyone can read; posting/commenting per role/policy.

    * **restricted:** read is open; posting/commenting require **approved** members/mods.

    * **private:** only members can read; join via invite or approved request. ([Reddit](https://www.reddit.com/r/modguide/comments/f3hjwc/how_to_change_your_community_type_public_private/?utm_source=chatgpt.com))

  * **Transitions:** Capture requests/approvals, invites/acceptances, bans/unbans as state transitions with audit logs. (Admin-gated **type changes** policy per precedent.) ([Reddit](https://www.reddit.com/r/modnews/comments/1fsyzjd/a_change_to_community_type_settings/?utm_source=chatgpt.com))

* **Permissions & RBAC matrix**

  * Roles: **owner** (full admin), **moderator** (content & membership moderation, rule management), **member** (post/comment per type), **non-member** (read per type).

  * Build a **permission catalog** (e.g., `community.manage`, `membership.invite`, `membership.approve`, `content.remove`, `rule.edit`), map to roles, and enforce via a centralized PEP (policy enforcement point) on every route; **deny-by-default** and no client-side trust. ([NIST Computer Security Resource Center](https://csrc.nist.gov/projects/role-based-access-control?utm_source=chatgpt.com))

  * Reference external patterns for admin powers and hierarchical constraints. ([Discord Support](https://support.discord.com/hc/en-us/articles/214836687-Discord-Roles-and-Permissions?utm_source=chatgpt.com))

* **Creation & naming policy**

  * Slug rules: lowercase letters, digits, `-` and `_`; reject others; normalize and percent-encode if needed per **RFC 3986**; maintain a reserved list. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc3986?utm_source=chatgpt.com))

  * Validation: length bounds, profanity/impersonation checks (foundation for future trust/safety).

* **Membership flows**

  * **Open join** (public), **request/approve** (restricted/private), and **invite** flows; endpoints for request, approve/deny, invite/accept/decline, leave, and ban/unban.

  * Rate-limit join/leave to combat spam; capture mod notes on approvals/denials. (Mirror real platforms’ queues & mod actions.) ([Reddit Help](https://support.reddithelp.com/hc/en-us/articles/15484384020756-Moderation-Tools-overview?utm_source=chatgpt.com))

* **Moderation tools v1**

  * Rules: CRUD for community rules and optional rule prompts during post creation. ([Reddit](https://www.reddit.com/r/modnews/comments/1j4yy8f/new_tools_to_improve_community_contributions_and/?utm_source=chatgpt.com))

  * Content moderation: remove/restore post, lock thread, sticky post; membership actions: ban/unban, mute (optional), view mod queue. ([Reddit Help](https://support.reddithelp.com/hc/en-us/articles/15484384020756-Moderation-Tools-overview?utm_source=chatgpt.com))

* **Contracts & endpoints**

  * **Communities:** `POST /communities` (create), `GET /communities/{slug}`, `PATCH /communities/{slug}` (limited to owner/mod), `POST /communities/{slug}/type` (guarded), `GET /communities?query=`.

  * **Membership:** `POST /communities/{slug}/join`, `POST /communities/{slug}/requests`, `POST /communities/{slug}/requests/{id}/approve|deny`, `POST /communities/{slug}/invites`, `POST /communities/{slug}/invites/{id}/accept|decline`, `DELETE /communities/{slug}/members/{userId}`, `POST /communities/{slug}/ban`, `DELETE /communities/{slug}/ban/{userId}`.

  * **Rules & mod queue:** `GET/POST/PATCH /communities/{slug}/rules`, `GET /communities/{slug}/mod-queue`.

  * All responses: **Problem Details** on 4xx; **403** for failed authz; include role & state where relevant (server-computed). (Authz centralized—**no** client trust.) ([OWASP](https://owasp.org/Top10/A01_2021-Broken_Access_Control/?utm_source=chatgpt.com))

* **Indexes & performance**

  * Slug unique index; membership composite indexes `(community_id, user_id)` and `(user_id, community_id)` for listing user’s communities.

  * For discovery: basic Postgres FTS over `display_name`/`slug` with GIN (ties to Week 8 search). (No new source required.)

* **Audit logging & observability**

  * Log: `community_created/updated`, `type_changed`, `rule_created/updated`, `membership_requested/approved/denied`, `invited/accepted/declined`, `banned/unbanned`, `content_removed/restored` with actor, target, reasons, request-id; structure logs and avoid sensitive data; alert on high-risk events. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Abuse & safety guardrails**

  * Enforce **server-side** authorization for every action; prevent IDOR/privilege escalation; avoid public endpoints changing membership/roles without checks. ([OWASP](https://owasp.org/Top10/A01_2021-Broken_Access_Control/?utm_source=chatgpt.com))

  * Throttle community creation and join bursts; queue requests for moderator review; keep ban lists effective across reads (timelines/search/notifications).

* **Exit criteria (Week 19\)**

  * Community types (public/restricted/private) fully enforced; creation \+ naming policy shipped; requests/invites/bans functional with logs. ([Reddit](https://www.reddit.com/r/modguide/comments/f3hjwc/how_to_change_your_community_type_public_private/?utm_source=chatgpt.com))

  * RBAC matrix (owner/mod/member) implemented and centrally enforced (**deny by default**); endpoints return correct **403/404** based on authz and visibility. ([NIST Computer Security Resource Center](https://csrc.nist.gov/projects/role-based-access-control?utm_source=chatgpt.com))

  * Moderator toolkit v1 live (content & membership actions, rules); moderation queue operational. ([Reddit Help](https://support.reddithelp.com/hc/en-us/articles/15484384020756-Moderation-Tools-overview?utm_source=chatgpt.com))

  * Audit logging in place for all privileged actions; dashboards/alerts for risky events (bans, type changes). ([OWASP](https://owasp.org/Top10/A09_2021-Security_Logging_and_Monitoring_Failures/?utm_source=chatgpt.com))

# **Week 20 — Community moderation & rules engine**

**week mission/plan:**  
 Design and ship a configurable **moderation rules engine** plus **moderation service**: auto-actions (deny, remove, hold-for-review, warn, timeout, temp-ban, permaban), **mod queue & workflows**, **transparency notices \+ appeals**, and **evidence-grade audit logs**. Use a **policy-as-code** core (OPA/Rego) to evaluate rules, safe regex (RE2), and ML/heuristic signals (toxicity; image moderation). Communities define their own policies within global safety guardrails. ([Open Policy Agent](https://openpolicyagent.org/docs?utm_source=chatgpt.com))

**core concepts:**

* **Policy-as-code (PDP/PEP):** Separate **policy decision** (OPA/Rego) from **enforcement** in services; ship versioned policies and evaluate decisions via a sidecar or library. ([Open Policy Agent](https://openpolicyagent.org/docs?utm_source=chatgpt.com))

* **Rules configuration:** YAML/JSON rules inspired by **Reddit AutoModerator** (account age, karma/rep, keywords, regex, link limits, report thresholds) with clear precedence and defaults. ([Reddit](https://www.reddit.com/r/reddit.com/wiki/automoderator/full-documentation/?utm_source=chatgpt.com))

* **Safe pattern matching:** Use **RE2** (no catastrophic backtracking) for keyword/regex checks in rules; document supported syntax and limitations. ([GitHub](https://github.com/google/re2/wiki/syntax?utm_source=chatgpt.com))

* **Signal fusion:** Combine heuristics with **ML toxicity scores (Perspective)** and **image moderation (AWS Rekognition DetectModerationLabels)**; ML is **advisory**, not the sole arbiter. ([Perspective](https://developers.perspectiveapi.com/s/?language=en_US&utm_source=chatgpt.com))

* **Anti-spam heuristics:** Limits on **mentions**/mass-pings; structured spam filters akin to **Discord AutoMod**. ([Discord](https://discord.com/safety/auto-moderation-in-discord?utm_source=chatgpt.com))

* **Due process:** Follow **Santa Clara Principles**—notice, explanation, and **appeal** paths for users; measure accuracy/nondiscrimination. ([Santa Clara Principles](https://santaclaraprinciples.org/?utm_source=chatgpt.com))

* **Audit & logging:** Structured, tamper-resistant logs; avoid sensitive data leakage per **OWASP logging** guidance. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

**learning agenda:**

* **Domain model & invariants**

  * Entities: `rule_set` (scoped: global → community), `rule` (id, version, conditions, action, priority), `moderation_case` (status, evidence, actor), `strike` (type, weight, expiry), `appeal` (state), `audit_event`.

  * Invariants: deterministic evaluation order; **deny-by-default** when rules or signals indicate high risk; immutable audit trail for decisions. (OPA evaluation; logging best practices.) ([Open Policy Agent](https://openpolicyagent.org/docs?utm_source=chatgpt.com))

* **Rules DSL & execution**

  * Config schema (YAML/JSON) with **declarative** conditions: user/account signals (age, prior strikes), content signals (length, links), **regex/keyword** lists (RE2), rate heuristics (posts/min), report thresholds, and context (community type). ([Reddit](https://www.reddit.com/r/reddit.com/wiki/automoderator/full-documentation/?utm_source=chatgpt.com))

  * Safety: cap rule complexity, eval time, and input sizes; pre-compile regex; forbid backreferences/lookbehinds not in RE2; include dry-run mode and staging. ([GitHub](https://github.com/google/re2/wiki/syntax?utm_source=chatgpt.com))

  * Policy engine: encode allow/deny/require-review in **Rego** with inputs from request \+ signals; version and roll out policies gradually. ([Open Policy Agent](https://openpolicyagent.org/docs/policy-language?utm_source=chatgpt.com))

* **Signal sources & thresholds**

  * **Text toxicity**: call **Perspective API** (TOXICITY, INSULT, THREAT, etc.); set conservative thresholds; always pair with human review path. ([Perspective](https://developers.perspectiveapi.com/s/?language=en_US&utm_source=chatgpt.com))

  * **Image moderation**: **Rekognition DetectModerationLabels** (unsafe/suggestive categories) gated by community \+ global policy; allow graded outcomes (blur/hold/remove). ([AWS Documentation](https://docs.aws.amazon.com/rekognition/latest/APIReference/API_DetectModerationLabels.html?utm_source=chatgpt.com))

  * **Heuristics**: mention-count ceilings, burst posting, URL/domain blocklists, account-age gates (inspired by AutoModerator playbooks). ([Reddit](https://www.reddit.com/r/reddit.com/wiki/automoderator/full-documentation/?utm_source=chatgpt.com))

* **Enforcement actions & escalation**

  * Actions: `DENY`, `REMOVE`, `HOLD_FOR_REVIEW`, `WARN`, `TIMEOUT(n)`, `TEMPBAN(n)`, `PERMABAN` with **strike** accrual and cooling; model **YouTube-style strike windows** as reference. ([Google Help](https://support.google.com/youtube/answer/2802032?hl=en&utm_source=chatgpt.com))

  * Precedence: global safety rules \> community rules \> user mutes/blocks; idempotent actions; all changes generate `audit_event`.

* **Mod queue & workflows**

  * Queue items with evidence (content snapshot, rules matched, signals, history). Actions: approve, edit (if policy allows), remove, escalate, ban, create exception.

  * SLA & ownership: assign, comment, tag; **case timeline** for later appeal/review (aligns with transparency norms). ([Santa Clara Principles](https://santaclaraprinciples.org/?utm_source=chatgpt.com))

* **User notice & appeals**

  * **Notice** payload includes violated rule, summary, and remediation; **appeal** endpoint opens a `moderation_case` with review SLA; track outcome metrics. (Santa Clara: notice \+ remedy.) ([Santa Clara Principles](https://santaclaraprinciples.org/?utm_source=chatgpt.com))

* **APIs & contracts**

  * `POST /moderation/evaluate` (service-internal), `POST /moderation/cases`, `PATCH /moderation/cases/{id}`, `POST /appeals`, `GET /me/moderation-events`.

  * **Problem Details** for errors; expose rule/version ids in responses and headers for traceability.

* **Observability & risk**

  * Metrics: false-positive/negative rates, overturn rate on appeal, rule hit counts, toxicity/moderation label distributions, queue SLAs; dashboards per community.

  * Logs: structured events per **OWASP logging**; redact PII except minimal identifiers; secure retention/rotation. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Governance & ops**

  * Change control: policy PRs, reviewers, canary rollout with **dry-run**; emergency **kill-switch** for misfiring rules.

  * Documentation: rule cookbook with examples (keywords, age gates, link limits) modeled after **AutoModerator** patterns; admin help for safe regex. ([Reddit](https://www.reddit.com/r/reddit.com/wiki/automoderator/full-documentation/?utm_source=chatgpt.com))

**exit criteria (Week 20):**

* **Policy engine** (OPA/Rego) integrated; rules (YAML/JSON) loaded, validated, and versioned; **RE2-safe** regex enforced. ([Open Policy Agent](https://openpolicyagent.org/docs?utm_source=chatgpt.com))

* **Moderation pipeline** live: evaluate → act (auto) → mod-queue (manual) with idempotent actions and full **audit logs**. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Signals** wired: **Perspective API** for text, **Rekognition** for images; thresholds documented; ML used as **assistive** signal only. ([Perspective](https://developers.perspectiveapi.com/s/?language=en_US&utm_source=chatgpt.com))

* **Due-process** features: user **notice** with reason, **appeals** workflow, and metrics per **Santa Clara Principles**. ([Santa Clara Principles](https://santaclaraprinciples.org/?utm_source=chatgpt.com))

* **Community presets** shipped (spam/mentions/age gates) inspired by **AutoModerator** and **Discord AutoMod**; rule cookbook published. ([Reddit](https://www.reddit.com/r/reddit.com/wiki/automoderator/full-documentation/?utm_source=chatgpt.com))

# **Week 21 — Timeline ranking hooks (freshness/affinity)**

**week mission/plan:**  
 Add a production-ready **ranking layer** to the Timeline service that scores candidates using **freshness (time-decay)** and **affinity** (user↔author/community interactions), with negative-feedback dampening and guardrail heuristics (author diversity, content balance). Ship v1 as a **deterministic linear scorer** with configurable weights, **keyset-stable pagination**, **ranking metadata** for observability, and experiment toggles for iterative improvement. Ground signals in industry practices: Instagram’s recency/relationship signals, LinkedIn’s dwell-time, Facebook’s ML-ranked feed, and X’s candidate→rank→heuristics pipeline. ([Instagram](https://about.instagram.com/blog/announcements/shedding-more-light-on-how-instagram-works?utm_source=chatgpt.com))

**core concepts:**

* **Freshness (time-decay):** Use exponential decay with a tunable **half-life** so newer items get a natural boost without hard cutoffs; this mirrors how feeds favor timeliness. ([Lumen Learning](https://courses.lumenlearning.com/suny-physics/chapter/31-5-half-life-and-activity/?utm_source=chatgpt.com))

* **Affinity signals:** Prior interactions between **viewer and author/community** (follows, likes, comments, replies, dwell) raise relevance; Instagram highlights relationship and recent interactions; LinkedIn shows **dwell time** is predictive. ([Instagram](https://about.instagram.com/blog/announcements/instagram-ranking-explained?utm_source=chatgpt.com))

* **Candidate→Rank→Heuristics:** Keep a clean separation: gather candidates, score, then apply **filters/heuristics** (e.g., author-diversity, content balance, block/mute). X documents this layering for its “For You” timeline. ([X Blog](https://blog.x.com/engineering/en_us/topics/open-source/2023/twitter-recommendation-algorithm))

* **Pre-ranking vs ranking:** Lightweight pre-ranking trims the set; the ranker orders the final list. Pinterest Engineering describes modernizing **pre-ranking** to better align with the heavy ranker. ([Medium](https://medium.com/pinterest-engineering/modernizing-home-feed-pre-ranking-stage-e636c9cdc36b?utm_source=chatgpt.com))

* **Popularity & social proof:** Early engagement velocity can be used as a mild boost; platforms document using popularity signals alongside personalization. ([Instagram](https://about.instagram.com/blog/announcements/instagram-ranking-explained?utm_source=chatgpt.com))

**learning agenda:**

* **Feature spec (online features)**

  * **Freshness:** `freshness_score = exp(-ln(2) * age_seconds / half_life_seconds)`; choose default half-life (e.g., 6–12h) per surface. ([Lumen Learning](https://courses.lumenlearning.com/suny-physics/chapter/31-5-half-life-and-activity/?utm_source=chatgpt.com))

  * **Author affinity:** rolling counts of viewer’s likes/replies/clicks/dwell on the author (7/30-day windows). Instagram/LinkedIn emphasize relationship and dwell-time utility. ([Instagram](https://about.instagram.com/blog/announcements/instagram-ranking-explained?utm_source=chatgpt.com))

  * **Community affinity:** membership \+ participation rate in the post’s community (visits, posts, approvals).

  * **Negative feedback:** mutes, hides, “show less,” low dwell; apply multiplicative dampening.

  * **Popularity (light):** recent like/reply velocity with decay (guard against bandwagoning).

* **Scoring & hooks**

  * Implement **Ranker v1** (linear): `score = w_fresh * Fresh + w_auth * Aff_author + w_comm * Aff_comm + w_pop * Pop - w_neg * Neg`. Weights from offline grid search on historical logs; expose as config.

  * Insert ranker hook after **candidate assembly** (Weeks 9/11) and before **mixing/serving**; preserve **keyset pagination** using `(score, created_at, id)`. X’s pipeline shows where heuristics apply post-ranking. ([X Blog](https://blog.x.com/engineering/en_us/topics/open-source/2023/twitter-recommendation-algorithm))

* **Heuristics & guardrails**

  * **Author diversity cap** (no \>N consecutive posts per author), **content balance** (community diversity), and enforce **block/mute** filters. These are called out as post-ranking safeguards in X’s system. ([X Blog](https://blog.x.com/engineering/en_us/topics/open-source/2023/twitter-recommendation-algorithm))

  * **Exploration window** (e.g., 5–10% small boost for under-seen in-network items) to avoid feedback loops; log exploration exposure.

* **Pre-ranking (optional, narrow)**

  * Add a light **pre-rank filter** to drop stale/low-affinity candidates earlier to reduce tail latency; align with the heavy ranker per Pinterest’s guidance. ([Medium](https://medium.com/pinterest-engineering/modernizing-home-feed-pre-ranking-stage-e636c9cdc36b?utm_source=chatgpt.com))

* **Event & data plumbing**

  * Start emitting **view \+ dwell** telemetry (enter/exit timestamps per item) so later models can learn; LinkedIn uses dwell-time as a core signal. ([LinkedIn](https://www.linkedin.com/blog/engineering/feed/understanding-feed-dwell-time?utm_source=chatgpt.com))

  * Maintain **per-viewer×author/community** interaction counters in nearline jobs; cache hot features in Redis.

* **APIs & contracts**

  * `GET /timeline?ranker=v1&cursor=&limit=` returns items \+ `ranking_meta` (feature slice, weights, score) for debug; include `experiment_key`.

  * **Explainability stub:** optional `why` field listing top contributing signals (e.g., “recent from @author”, “active community”).

* **Observability & SLOs**

  * Metrics: p50/p95 **ranking latency**, score distribution drift, author-diversity violations, negative-feedback hit-rate, dwell aggregates.

  * Dashboards per surface; log **ranker\_version** for experiment analysis.

* **Quality & iteration plan**

  * Ship with conservative weights (freshness-heavy) to minimize regressions; run A/B on engagement proxy (clicks/dwell) before expanding. Facebook/Instagram describe multi-signal ranking optimized by ML—this week lays hooks to evolve there. ([Engineering at Meta](https://engineering.fb.com/2021/01/26/core-infra/news-feed-ranking/?utm_source=chatgpt.com))

**exit criteria (Week 21):**

* Ranker v1 integrated in Timeline service with **freshness decay** and **affinity** features; **author-diversity** and **content-balance** heuristics active; block/mute respected in ranking stage. ([X Blog](https://blog.x.com/engineering/en_us/topics/open-source/2023/twitter-recommendation-algorithm))

* **Telemetry** for views/dwell and interaction counters flowing; **ranking\_meta** surfaced for debugging/analysis. ([LinkedIn](https://www.linkedin.com/blog/engineering/feed/understanding-feed-dwell-time?utm_source=chatgpt.com))

* Latency within target budget; A/B framework toggles on; weights/configs versioned for safe rollout.

* Documentation updated: signal definitions, formulas (half-life), weight table, and rollback plan. ([Lumen Learning](https://courses.lumenlearning.com/suny-physics/chapter/31-5-half-life-and-activity/?utm_source=chatgpt.com))

# **Week 22 — Abuse Reporting, Actioning, Audit Log**

**week mission/plan:**  
 Ship an end-to-end **abuse reporting → triage → actioning → appeals → audit** pipeline that is compliant-minded (DSA-style “notice & action”, statements of reasons), fair (transparent reasons \+ appeal path), and forensically sound (immutable, tamper-evident audit trail). Define reason taxonomy, evidence capture, reporter throttles, **mod queue** workflows, escalation ladders (warn/timeout/strike/ban), and publish **policy-backed statements** for every decision. ([Digital Services Act](https://www.eu-digital-services-act.com/Digital_Services_Act_Article_16.html?utm_source=chatgpt.com))

**core concepts:**

* **Notice & action (regulatory posture):** Provide an easy, electronic reporting mechanism and structured responses; align with **EU DSA Art. 16** requirements for user-friendly abuse notices. Where you take action, include a **statement of reasons** (basis, facts, policy), per DSA practice. ([Digital Services Act](https://www.eu-digital-services-act.com/Digital_Services_Act_Article_16.html?utm_source=chatgpt.com))

* **Due process & transparency:** Adopt the **Santa Clara Principles**: accurate systems, meaningful notice, human review/appeals, and nondiscrimination. ([Santa Clara Principles](https://santaclaraprinciples.org/?utm_source=chatgpt.com))

* **Enforcement ladder:** Use progressive actions and clear strike windows; public exemplars (e.g., **YouTube’s** three-strike / 90-day model) inform strike semantics. ([Google Help](https://support.google.com/youtube/answer/2802032?hl=en&utm_source=chatgpt.com))

* **Audit & logging:** Follow **OWASP logging** guidance and **OWASP Top-10 A09**: security-relevant events, integrity controls, and monitoring; use **NIST SP 800-92** for log program design. For immutability, consider **S3 Object Lock (WORM)** for evidence and audit snapshots. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Moderator operations:** Reason taxonomies, queues, SLAs, and published server/community rules (Discord’s best-practice playbooks are a useful reference). ([Discord](https://discord.com/community/best-practices-for-reporting-tools?utm_source=chatgpt.com))

**learning agenda:**

* **Reporter experience & data model**

  * **Entry points:** “Report post/reply/profile/message.” Capture **content id, permalink, reporter id (optional), reason category**, free-text details, and **evidence snapshots** (server-side copy of offending text/media). Require electronic submission (DSA style). ([Digital Services Act](https://www.eu-digital-services-act.com/Digital_Services_Act_Article_16.html?utm_source=chatgpt.com))

  * **Reason taxonomy:** abuse/harassment, hateful conduct, sexual content, violent/graphic, spam/scam, IP/copyright, legal request.

  * **Rate limits & abuse controls:** throttle repeat reporters, detect brigades (burst reporting on same target), and require minimal report quality (reason \+ context).

  * **Acknowledgement:** return a **report id** and policy link; if action occurs, issue a **statement of reasons** to reporter and affected user. ([transparency.dsa.ec.europa.eu](https://transparency.dsa.ec.europa.eu/statement?lang=en&utm_source=chatgpt.com))

* **Triage & queues**

  * **Queues:** “User safety,” “IP/legal,” “spam,” “community rules.” Each with SLA targets and **priority** (e.g., imminent harm \> spam).

  * **Signals:** reporter trust score, duplicate reports, prior actions on actor, ML heuristics (toxicity/moderation labels from Week 20).

  * **Workflows:** claim → investigate → decision → notify; support **bulk actions** (batched spam waves). Reference community-mod playbooks for consistent handling. ([Discord](https://discord.com/community/best-practices-for-reporting-tools?utm_source=chatgpt.com))

* **Actioning & strikes**

  * **Actions:** warn, remove, hold, timeout (temp restrictions), strike, temporary ban, permanent ban; per-community vs global scope.

  * **Strikes:** rolling windows, thresholds, and decay—document like **YouTube strike** semantics for clarity. ([Google Help](https://support.google.com/youtube/answer/2802032?hl=en&utm_source=chatgpt.com))

  * **Notices:** every action includes standardized **Problem Details** body \+ **statement of reasons** fielding rule/policy references and appeal info. ([transparency.dsa.ec.europa.eu](https://transparency.dsa.ec.europa.eu/statement?lang=en&utm_source=chatgpt.com))

* **Appeals & reviewer guidance**

  * **Appeals path:** users can request human review; track overturn rate and reasons per **Santa Clara**. Provide expected SLA and final resolution notice. ([Santa Clara Principles](https://santaclaraprinciples.org/?utm_source=chatgpt.com))

  * **Moderator guidelines:** publish do/don’t, evidence standards, and consistency checks; follow Discord’s guideline patterns for mod hygiene. ([Discord](https://discord.com/safety/developing-moderator-guidelines?utm_source=chatgpt.com))

* **Audit logging & evidence management**

  * **What to log:** report filed/updated, queue assignment, view/access of sensitive evidence, decision, action, notification, appeal, and final resolution. Include actor, target, timestamps, request-id, rule references; avoid secrets/PII leakage (OWASP). ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

  * **Tamper-evidence:** append-only storage and/or **S3 Object Lock** retention for decision packets (report, evidence hash, decision memo, notices). Configure retention/holds for investigations. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html?utm_source=chatgpt.com))

  * **Program controls:** log review process per **NIST SP 800-92** (aggregation, retention, rotation, alerting). ([NIST Computer Security Resource Center](https://csrc.nist.gov/pubs/sp/800/92/final?utm_source=chatgpt.com))

* **Policy & transparency outputs**

  * **Public policy docs:** community rules, enforcement ladder, reporting instructions, and appeal steps; mirror **Discord** style clarity. ([Discord](https://discord.com/safety/developing-moderator-guidelines?utm_source=chatgpt.com))

  * **Transparency artifacts:** aggregate stats of reports/actions and **statements of reasons** taxonomy (DSA-inspired), ready for periodic reports. ([transparency.dsa.ec.europa.eu](https://transparency.dsa.ec.europa.eu/statement?lang=en&utm_source=chatgpt.com))

* **APIs & contracts**

  * `POST /reports` (create), `GET /reports/{id}` (status for reporter), `POST /reports/{id}/withdraw`.

  * **Moderation service**: `GET /mod/queue`, `POST /mod/cases/{id}/decide`, `POST /mod/cases/{id}/escalate`.

  * **Appeals**: `POST /appeals`, `GET /appeals/{id}`.

  * All decisions produce **statement\_of\_reasons** payload and audit events.

* **Observability & risk**

  * Metrics: report volume by type/source, SLA adherence, action/appeal rates, false-positive rate, repeat-offender rate, time-to-decision, mod queue backlog.

  * Alerts: spikes in a reason category, brigading patterns, audit-write failures, or Object-Lock errors.

**exit criteria (Week 22):**

* **Report → triage → action → appeal** flows live with queues, SLAs, and standardized **statements of reasons**; DSA-style “notice & action” posture met. ([Digital Services Act](https://www.eu-digital-services-act.com/Digital_Services_Act_Article_16.html?utm_source=chatgpt.com))

* **Enforcement ladder** (warn/timeout/strike/ban) implemented with documented strike windows modeled on public practice. ([Google Help](https://support.google.com/youtube/answer/2802032?hl=en&utm_source=chatgpt.com))

* **Audit trail** meets **OWASP**/**NIST** guidance; evidence and decision packets retained immutably (e.g., **S3 Object Lock**). ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

* Published **moderation guidelines** and community rules; transparency metrics captured for periodic reporting. ([Discord](https://discord.com/safety/developing-moderator-guidelines?utm_source=chatgpt.com))

# **Week 23 — Contract hardening (pagination / versioning / errors)**

**week mission/plan:**  
 Lock down **API contracts** for pagination, versioning, and error handling to enterprise-grade standards. Adopt **cursor-based pagination** with HTTP **Link** headers and registered link relations; formalize **API versioning** (account-pinned default \+ per-request override \+ deprecation/sunset signals); standardize **errors** on **Problem Details**. Capture all of this in an **OpenAPI 3.1/3.2** spec with headers, examples, and lifecycle policies. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc8288?utm_source=chatgpt.com))

**core concepts:**

* **OpenAPI as source of truth:** Use **OpenAPI 3.1/3.2** to describe schemas, headers, and responses (OAS 3.1 aligns with JSON Schema 2020-12; 3.2 is current). ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

* **Errors \= Problem Details:** Standardize all non-2xx responses on **RFC 9457** (`application/problem+json`: `type`, `title`, `status`, `detail`, `instance`). Map to HTTP semantics per **RFC 9110**. ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9457.html?utm_source=chatgpt.com))

* **Pagination contract:** Prefer **cursor pagination** with **opaque cursors**; advertise navigation via HTTP **`Link`** header using **registered** relations (`next`, `prev`, `first`, `last`) per **RFC 8288** and IANA registry. Body may also expose a cursor field for convenience. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc8288?utm_source=chatgpt.com))

* **Industry pagination precedents:**

  * **GitHub**: `Link` header with `rel="prev|next|first|last"`. ([GitHub Docs](https://docs.github.com/rest/guides/using-pagination-in-the-rest-api?utm_source=chatgpt.com))

  * **Stripe**: cursor parameters (`starting_after`, `ending_before`). ([Stripe Docs](https://docs.stripe.com/api/pagination?utm_source=chatgpt.com))

  * **JSON:API**: pagination links contract (`first|last|prev|next`). ([JSON:API](https://jsonapi.org/format/?utm_source=chatgpt.com))

* **Versioning posture:** APIs **must** be explicitly versioned (Microsoft/Google guidance). Support **account-pinned default** plus **per-request override** via header (Stripe-style). Plan **deprecation** and **sunset** signals. ([API Stylebook](https://apistylebook.com/design/guidelines/microsoft-rest-api-guidelines?utm_source=chatgpt.com))

* **Lifecycle headers:** Emit **`Deprecation`** (RFC 9745\) and **`Sunset`** (RFC 8594\) with a documentation link (link relation) when winding down versions. ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9745.html?utm_source=chatgpt.com))

**learning agenda:**

* **Errors (Problem Details) hardening**

  * Define a **single Problem schema** in OAS and reuse across endpoints; include extension members (e.g., `code`, `correlation_id`, `errors[]`). Base shape per **RFC 9457**; status codes per **RFC 9110**. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc9457?utm_source=chatgpt.com))

  * Publish an error catalog and mapping matrix (e.g., 400 validation, 401/403 authN/Z, 404 resource, 409 conflict, 422 semantics, 429 rate limiting, 5xx transient). (Grounded in HTTP Semantics.) ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9110.html?utm_source=chatgpt.com))

  * Document retryability semantics and idempotency expectations for each error family (ties to earlier weeks’ idempotent workers). (Practical adoption guides). ([Swagger](https://swagger.io/blog/problem-details-rfc9457-api-error-handling/?utm_source=chatgpt.com))

* **Pagination contract & guidance**

  * **HTTP headers:** Return **`Link`** header with `rel="next|prev|first|last"` as available; values must be fully qualified URLs. Use only **registered** relation types. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc8288?utm_source=chatgpt.com))

  * **Request params:** `limit` (bounded), and **opaque** `cursor` (or `after`/`before` per surface). Provide deterministic order guarantees (ties → `(created_at,id)`), but keep this **out of cursor contents**. (Patterns from industry docs.) ([Stripe Docs](https://docs.stripe.com/api/pagination?utm_source=chatgpt.com))

  * **Response body:** Optionally mirror cursors (e.g., `next_cursor`) for clients that can’t parse headers; remain authoritative via `Link`. (Both styles seen in GitHub/JSON:API.) ([GitHub Docs](https://docs.github.com/rest/guides/using-pagination-in-the-rest-api?utm_source=chatgpt.com))

  * **Stability & HATEOAS:** Ensure cursors survive data churn (deletes/inserts) and are **opaque/base64**. Advise clients to follow **`Link`** relations instead of synthesizing URLs (RFC 8288 intent). ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc8288?utm_source=chatgpt.com))

* **Versioning & lifecycle**

  * **Version surface:** Choose **header-based** default (`X-Veltr-Version` or `Veltr-Version`) with **account-pinned** server default and **per-request override**, mirroring **Stripe**; document with examples. ([Stripe](https://stripe.com/blog/api-versioning?utm_source=chatgpt.com))

  * **Policy:** Major versions only for breaking changes; minor additions are backwards-compatible. Align with **Google AIP-185** (evolution strategies) and **Microsoft** “explicit versioning” requirement. ([Google API Improvement Proposals](https://google.aip.dev/185?utm_source=chatgpt.com))

  * **Runtime signals:** Emit **`Deprecation`** \+ **link rel="deprecation"** to explainer; add **`Sunset`** with RFC 1123 date for retirement. Capture in OAS **response headers**. ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9745.html?utm_source=chatgpt.com))

* **OpenAPI spec updates**

  * Upgrade/confirm spec on **OAS 3.1 (or 3.2)**; leverage JSON Schema 2020-12 alignment for precise validation. ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

  * Add reusable components: `headers.Link`, `headers.Sunset`, `headers.Deprecation`, `schemas.Problem`, `parameters.limit`, `parameters.cursor`. (OAI spec as reference.) ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

  * Include **pagination examples** (GitHub `Link` style, JSON:API `links`) and **cursor guidance** in `description` fields. ([GitHub Docs](https://docs.github.com/rest/guides/using-pagination-in-the-rest-api?utm_source=chatgpt.com))

* **Developer experience & docs**

  * Publish “**How pagination works**” (with `Link` walkthrough and cursor caveats), “**Error model**” (Problem Details), and “**Versioning & upgrades**” (pinning, per-request header, deprecation timeline). (Modeled on Stripe’s public docs.) ([Stripe Docs](https://docs.stripe.com/pagination?utm_source=chatgpt.com))

  * Provide Postman/HTTPie examples exercising `Link`, `Deprecation`, `Sunset`, `Veltr-Version` headers. (OAI ecosystem encourages examples.) ([openapis.org](https://www.openapis.org/?utm_source=chatgpt.com))

**exit criteria (Week 23):**

* **OpenAPI 3.1/3.2** updated across all endpoints with: shared **Problem Details** schema; **`Link`**/**`Deprecation`**/**`Sunset`** headers; standardized pagination params; concrete examples. ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

* **Errors**: every non-2xx response returns `application/problem+json` per **RFC 9457**; HTTP statuses consistent with **RFC 9110**. ([RFC Editor](https://www.rfc-editor.org/rfc/rfc9457.html?utm_source=chatgpt.com))

* **Pagination**: cursor-based contract live; responses include correct **`Link`** relations (`next|prev|first|last`) per **RFC 8288**/IANA; body cursors optional but consistent. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc8288?utm_source=chatgpt.com))

* **Versioning**: default account-pinned API version with **per-request override** header documented and enforced; **deprecation/sunset** runtime signals emitted (RFC 9745 / RFC 8594). ([Stripe](https://stripe.com/blog/api-versioning?utm_source=chatgpt.com))

* **Docs**: public pages for **pagination**, **error model**, and **versioning/upgrade** flow published, mirroring established patterns (GitHub, JSON:API, Stripe). ([GitHub Docs](https://docs.github.com/rest/guides/using-pagination-in-the-rest-api?utm_source=chatgpt.com))

# **Week 24 — Observability v1 (golden signals dashboards) (OpenTelemetry)**

**week mission/plan:**  
 Stand up **end-to-end observability** for Veltr’s services using **OpenTelemetry → OTel Collector → Grafana**: instrument Fastify services for **traces \+ metrics**, adopt **Golden Signals** dashboards (latency, traffic, errors, saturation) with **RED/USE** overlays, wire **exemplars** to jump from high-latency metrics to traces, and standardize **resource/semantic conventions** so dashboards are reusable across services. ([Google SRE](https://sre.google/sre-book/monitoring-distributed-systems/?utm_source=chatgpt.com))

**core concepts:**

* **Golden Signals baseline:** Prioritize **latency, traffic, errors, saturation** as the primary dashboards for user-facing health per Google SRE guidance. ([Google SRE](https://sre.google/sre-book/monitoring-distributed-systems/?utm_source=chatgpt.com))

* **RED \+ USE overlays:** For each API: **Rate, Errors, Duration**; for infra (nodes/containers): **Utilization, Saturation, Errors**—these shape quick triage panels. ([Grafana Labs](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/?utm_source=chatgpt.com))

* **OpenTelemetry everywhere:** Standardize on **OTLP** exporters and the **OpenTelemetry Collector** (agent/sidecar) as the single pipeline for traces/metrics/logs. Use **service.name** and resource attributes to make dashboards auto-discoverable. ([OpenTelemetry](https://opentelemetry.io/docs/languages/sdk-configuration/otlp-exporter/?utm_source=chatgpt.com))

* **Semantic conventions & stability:** Adopt OTel **HTTP semantic conventions** (e.g., `http.server.request.duration` histogram in **seconds**) and avoid custom names unless necessary. Prefer **exponential histograms** for latency distributions. ([OpenTelemetry](https://opentelemetry.io/blog/2023/http-conventions-declared-stable/?utm_source=chatgpt.com))

* **Correlation by design:** Propagate **W3C Trace Context** so logs/metrics link to traces; enable **Grafana exemplars** and trace correlations for fast drill-downs. ([W3C](https://www.w3.org/TR/trace-context/?utm_source=chatgpt.com))

* **Fastify \+ Pino integration:** Keep **structured JSON logs** with request context; align Pino with OTel correlation (trace/span IDs). ([fastify.io](https://fastify.io/docs/v5.4.x/Reference/Logging/?utm_source=chatgpt.com))

* **AWS/ECS posture:** If/when on ECS, run **ADOT (AWS Distro for OpenTelemetry)** Collector as sidecar/agent; keep the same OTLP contracts. ([AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/setup/ecs?utm_source=chatgpt.com))

**learning agenda:**

* **Instrumentation plan (services):**

  * Add OTel **Node.js** SDK \+ **Fastify instrumentation** to emit **traces \+ metrics** (HTTP server duration, active requests, status breakdown). Verify `service.name` via `OTEL_SERVICE_NAME` and/or `OTEL_RESOURCE_ATTRIBUTES`. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/getting-started/nodejs/?utm_source=chatgpt.com))

  * Enforce **semantic conventions** for attributes (HTTP method/route/status, network peer) to keep dashboards portable across services. ([OpenTelemetry](https://opentelemetry.io/docs/concepts/semantic-conventions/?utm_source=chatgpt.com))

* **Metrics modeling:**

  * **Latency:** publish **histograms** for `http.server.request.duration` (seconds). Prefer **exponential histograms** via OTel SDK/Collector for efficient, high-dynamic-range latency. ([OpenTelemetry](https://opentelemetry.io/blog/2023/http-conventions-declared-stable/?utm_source=chatgpt.com))

  * **Traffic/Errors:** derive request **rate** and **error ratios** from HTTP metrics; follow **Prometheus naming guidance** (units, `_total`, labels for method/route/status). ([Prometheus](https://prometheus.io/docs/practices/naming/?utm_source=chatgpt.com))

  * **Saturation:** chart CPU/memory/I/O queue and container limits (USE) alongside app concurrency (active requests). ([brendangregg.com](https://www.brendangregg.com/usemethod.html?utm_source=chatgpt.com))

* **Collector topology & exports:**

  * Deploy an **OpenTelemetry Collector** with OTLP receivers and processors (`batch`, `attributes`, **exponential histogram** enablement) and exporters to your metrics store \+ traces backend (Grafana stack or equivalent). ([OpenTelemetry](https://opentelemetry.io/docs/collector/configuration/?utm_source=chatgpt.com))

  * If on **ECS/Fargate**, use **ADOT** recipes/sidecar to collect container metrics/traces without changing app code paths. ([AWS Distro for OpenTelemetry](https://aws-otel.github.io/docs/setup/ecs?utm_source=chatgpt.com))

* **Dashboards v1 (Grafana):**

  * **Service Overview (per service)**:

    * **Golden Signals**: p50/p90/p99 latency (histogram), request rate, error rate, saturation (CPU/mem), with **exemplars** to open high-latency traces. ([Grafana Labs](https://grafana.com/docs/grafana/latest/fundamentals/exemplars/?utm_source=chatgpt.com))

    * **RED panel**: Rate/Errors/Duration by route \+ status. ([Grafana Labs](https://grafana.com/blog/2018/08/02/the-red-method-how-to-instrument-your-services/?utm_source=chatgpt.com))

  * **Infra (cluster/node/container)**: **USE** panels (utilization, saturation, errors) for compute/storage/network to catch resource bottlenecks. ([brendangregg.com](https://www.brendangregg.com/usemethod.html?utm_source=chatgpt.com))

  * **Trace overview**: service graph \+ top slow spans; enable **metrics-from-traces** where supported to enrich dashboards automatically. ([Grafana Labs](https://grafana.com/docs/tempo/latest/metrics-from-traces/?utm_source=chatgpt.com))

* **Correlation paths:**

  * **Exemplars**: enable in metrics to link outliers directly to traces in Grafana. ([Grafana Labs](https://grafana.com/docs/grafana/latest/explore/simplified-exploration/traces/investigate/view-exemplars/?utm_source=chatgpt.com))

  * **Logs↔Traces**: ensure logs include `trace_id`/`span_id`; configure **trace correlations** in Grafana (Tempo↔Loki) for “view related logs” from a trace and vice-versa. ([Grafana Labs](https://grafana.com/docs/grafana/latest/datasources/tempo/traces-in-grafana/trace-correlations/?utm_source=chatgpt.com))

* **Fastify logging standards:**

  * Use Fastify’s **Pino** logger with safe serializers; emit structured JSON; avoid throwing from serializers; add request context (method, path, correlation ids). ([fastify.io](https://fastify.io/docs/v5.4.x/Reference/Logging/?utm_source=chatgpt.com))

* **Label/cardinality hygiene:**

  * Keep label sets bounded (avoid user IDs in labels). Follow OTel/Prometheus naming and attribute guidelines so metrics aggregate cleanly and avoid cardinality explosions. ([Prometheus](https://prometheus.io/docs/practices/naming/?utm_source=chatgpt.com))

* **Trace context propagation:**

  * Verify **W3C `traceparent`/`tracestate`** on inbound/outbound HTTP so cross-service traces stitch correctly; this is required for reliable exemplars and log correlation. ([W3C](https://www.w3.org/TR/trace-context/?utm_source=chatgpt.com))

* **SRE workbook guardrails:**

  * Build panels that slice by **response code**, **RPC/route**, **peer**—the SRE workbook recommends these cuts for practical debugging and dependency health. ([Google SRE](https://sre.google/workbook/monitoring/?utm_source=chatgpt.com))

* **(Optional) Platform specifics:**

  * If adopting the **Grafana LGTM** path (Loki/Tempo/Mimir), confirm support for **OTel exponential histograms** and **exemplar** linking for a clean UX. ([Grafana Labs](https://grafana.com/docs/mimir/latest/send/otel-exponential-histograms/?utm_source=chatgpt.com))

# **Week 25 — Load testing v1 (smoke, stress) with k6 in CI (Grafana Labs)**

**week mission/plan:**  
 Establish **repeatable, SLO-driven** performance tests in CI using **k6** and official **GitHub Actions**. Ship two entry points: **Smoke** (fast, tiny load for every PR) and **Stress** (on-demand/cron to probe limits). Enforce **thresholds** that encode SLOs, wire **results outputs** for dashboards, and standardize **scenarios/executors** (open- vs closed-model) so tests reflect real traffic. ([Grafana Labs](https://grafana.com/blog/2024/07/15/performance-testing-with-grafana-k6-and-github-actions/?utm_source=chatgpt.com))

**core concepts:**

* **Test types & intent:** *Smoke* \= minimal load, very short runs to validate health and gather baselines; *Stress* \= push beyond normal to observe degradation/failure modes. ([Grafana Labs](https://grafana.com/load-testing/types-of-load-testing/?utm_source=chatgpt.com))

* **SLO-aligned thresholds:** k6 **thresholds** are pass/fail gates for metrics (codify latency/error SLOs); failing a threshold fails the test—ideal for CI quality bars. Tie these to your error-budget policy. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/thresholds/?utm_source=chatgpt.com))

* **Scenarios/executors:** Prefer **constant-arrival-rate** (steady RPS independent of system latency) and **ramping-arrival-rate** (open-model ramp) to model production arrival patterns; understand how these differ from VU-based (closed-model) executors. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/?utm_source=chatgpt.com))

* **Assertions vs checks:** Use **checks** (soft asserts that record pass/fail rates) and **assertions/expect** for behavioral guarantees; pair with thresholds to fail builds when behavior or SLOs regress. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/checks/?utm_source=chatgpt.com))

* **CI integration:** Use official **setup-k6** and **run-k6** GitHub Actions to install and execute tests across workflows (PR, main, nightly). ([Grafana Labs](https://grafana.com/blog/2024/07/15/performance-testing-with-grafana-k6-and-github-actions/?utm_source=chatgpt.com))

* **Results & dashboards:** k6 prints an **end-of-test summary** and supports streaming results to **InfluxDB** (and other backends) for Grafana dashboards. ([Grafana Labs](https://grafana.com/docs/k6/latest/get-started/results-output/?utm_source=chatgpt.com))

**learning agenda:**

* **Define performance guardrails**

  * Document target **SLOs** (e.g., p95 latency, error rate) and map them to k6 **thresholds** (e.g., `http_req_duration{p(95)}`, `http_req_failed{rate}`) that gate merges. Reference error-budget posture for deciding when to halt change after repeated misses. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/thresholds/?utm_source=chatgpt.com))

* **Select realistic executors**

  * Choose **constant-arrival-rate** for SLA validation/capacity and **ramping-arrival-rate** for ramps; record open-model implications (k6 raises VUs to maintain target RPS). Keep VU-based scenarios only where concurrency modeling is required. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/?utm_source=chatgpt.com))

* **Test suite structure & data**

  * Organize scripts per surface (Auth, Posts, Timeline, Media, Communities). Each includes: setup/teardown, test data seeding assumptions, auth token strategy, **checks** for correctness, and **thresholds** for SLOs. Follow k6 suite organization best practices. ([Grafana Labs](https://grafana.com/blog/2024/04/30/organizing-your-grafana-k6-performance-testing-suite-best-practices-to-get-started/?utm_source=chatgpt.com))

* **Smoke test (PR)**

  * Very small VU/RPS and short duration to validate endpoints \+ dependencies; run on **every PR** with strict thresholds and minimal fixtures. Purpose is shakeout \+ baseline. ([Grafana Labs](https://grafana.com/load-testing/types-of-load-testing/?utm_source=chatgpt.com))

* **Stress test (on-demand/cron)**

  * Scheduled or manual workflow that **ramps beyond expected peak** until saturation; observe breakpoints and degradation patterns for capacity planning. Capture failure thresholds and rollback triggers. ([Google SRE](https://sre.google/sre-book/testing-reliability/?utm_source=chatgpt.com))

* **CI wiring (GitHub Actions)**

  * Jobs: (1) **setup-k6** to install a chosen version; (2) **run-k6** to execute suites with thresholds; (3) publish artifacts (summary JSON/stdout) and optionally **stream to InfluxDB** for Grafana. Keep test stages parameterized per workflow. ([Grafana Labs](https://grafana.com/blog/2024/07/15/performance-testing-with-grafana-k6-and-github-actions/?utm_source=chatgpt.com))

* **Metrics & outputs**

  * Standardize on the k6 **end-of-test summary** for quick triage; add an **InfluxDB** output (or equivalent) for longitudinal dashboards—latency percentiles, error rates, throughput, and resource overlays. ([Grafana Labs](https://grafana.com/docs/k6/latest/get-started/results-output/?utm_source=chatgpt.com))

* **Quality signals & failure policy**

  * Enforce that any **threshold** miss marks the job failed; couple repeated CI failures to your **error-budget** process (slow/stop changes until reliability recovers). ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/thresholds/?utm_source=chatgpt.com))

* **Coverage plan**

  * Prioritize high-impact flows first (Auth, Post create/read, Timeline read, Media upload init, Communities join/post). Add tags/labels so dashboards and CI logs slice by domain. (General k6 suite org guidance.) ([Grafana Labs](https://grafana.com/blog/2024/04/30/organizing-your-grafana-k6-performance-testing-suite-best-practices-to-get-started/?utm_source=chatgpt.com))

* **Runbook & capacity notes**

  * Document expected **arrival rates**, input datasets, secrets handling, environment isolation, and how to interpret stress-test failures (e.g., saturation signals, timeouts) before escalating.

**exit criteria (Week 25):**

* **CI pipelines** run **Smoke** on every PR and **Stress** on schedule/on-demand via official **k6 GitHub Actions**; versions pinned; artifacts uploaded. ([Grafana Labs](https://grafana.com/blog/2024/07/15/performance-testing-with-grafana-k6-and-github-actions/?utm_source=chatgpt.com))

* **Thresholds** encode SLOs for latency and errors; builds **fail** on regressions; policy tied to **error-budget** playbook. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/thresholds/?utm_source=chatgpt.com))

* **Executors standardized** (constant-/ramping-arrival-rate) with documented parameters and rationale; checks/assertions present for key behaviors. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/scenarios/executors/constant-arrival-rate/?utm_source=chatgpt.com))

* **Results outputs**: end-of-test summaries archived; **InfluxDB** (or chosen backend) receiving k6 metrics for Grafana dashboards. ([Grafana Labs](https://grafana.com/docs/k6/latest/get-started/results-output/?utm_source=chatgpt.com))

# **Week 26 — Backpressure, timeouts, circuit breakers**

**week mission/plan:**  
 Introduce **system-wide overload protection**: enforce **timeouts/deadlines**, **bounded retries with jitter and retry budgets**, **circuit breakers** (service and mesh level), **bulkheads** (resource isolation), and **ingress/egress backpressure** (rate limiting, load shedding with 429/503 \+ `Retry-After`). Configure **Envoy/NGINX** and service clients consistently; document a **timeout matrix**, adopt **gRPC deadlines**, and publish **operational runbooks \+ SLO-aligned dashboards**. ([Amazon Web Services, Inc.](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/?utm_source=chatgpt.com))

**core concepts:**

* **Backpressure & overload control:** Reject work early to avoid cascading failure; load shed with **503** \+ `Retry-After` when saturated, throttle abusive clients with **429**. ([Amazon Web Services, Inc.](https://aws.amazon.com/builders-library/fairness-in-multi-tenant-systems/?utm_source=chatgpt.com))

* **Timeouts & deadlines:** Every remote call has an upper bound; propagate **gRPC deadlines** end-to-end; coordinate timeouts so callers’ deadlines dominate. ([Amazon Web Services, Inc.](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/?utm_source=chatgpt.com))

* **Retries (safe by design):** Use **exponential backoff \+ jitter**; cap with **retry budgets** to prevent storms. Prefer mesh-assisted retries honoring `Retry-After`. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/?utm_source=chatgpt.com))

* **Circuit breakers:** Trip on failure or saturation; fast-fail while allowing half-open probes; Envoy enforces concurrency/pending/request limits; app libraries optional. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker?utm_source=chatgpt.com))

* **Bulkheads:** Isolate resource pools (threads/connections) per dependency to contain blast radius. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead?utm_source=chatgpt.com))

* **Ingress rate limiting:** Prefer **token bucket**; advertise limits via emerging **RateLimit** headers; combine with 429 \+ `Retry-After`. ([Wikipedia](https://en.wikipedia.org/wiki/Token_bucket?utm_source=chatgpt.com))

* **Edge/proxy timeouts:** Set sane **Envoy/NGINX** connect/read/send timeouts; all retries bounded by overall request timeout. ([envoyproxy.io](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_routing.html?utm_source=chatgpt.com))

* **Node/Fastify specifics:** Configure server **keepAlive/connection/request** timeouts; respect **Node streams backpressure**; set client timeouts on **undici/fetch**. ([fastify.io](https://fastify.io/docs/v5.6.x/Reference/Server/?utm_source=chatgpt.com))

**learning agenda:**

* **Timeout matrix & deadlines (contract):**

  * Define per-hop defaults (client connect/TLS, request, total) and **end-to-end deadline propagation** (HTTP headers/gRPC deadlines). Ensure **all retries fit within the caller’s total timeout**. ([Amazon Web Services, Inc.](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/?utm_source=chatgpt.com))

  * Node/Fastify: set `connectionTimeout`, `keepAliveTimeout`, and request handling guidance; document outbound timeouts for **undici/fetch** and DB/queue clients. ([fastify.io](https://fastify.io/docs/v5.6.x/Reference/Server/?utm_source=chatgpt.com))

  * Proxy layer: Envoy/NGINX connect/read/send timeouts; **contain all retries within overall timeout**. ([envoyproxy.io](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_routing.html?utm_source=chatgpt.com))

* **Retry policy & budgets:**

  * Adopt **exponential backoff with jitter**; specify idempotency rules; set **per-client retry budget** (e.g., ≤10% of active requests) and **per-request cap**. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/?utm_source=chatgpt.com))

  * Envoy: enable **retry budgets**; if present, respect `Retry-After`/rate-limited backoff. ([envoyproxy.io](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_routing.html?utm_source=chatgpt.com))

  * SRE posture: tie aggressive retrying to **error-budget policy** (slow/stop releases on burn). ([Google SRE](https://sre.google/workbook/error-budget-policy/?utm_source=chatgpt.com))

* **Circuit breakers & bulkheads:**

  * Define **trip metrics**: consecutive errors, error rate, concurrency/pending caps, slow-request thresholds; configure **half-open probes**. (Pattern primer \+ Envoy breaker limits.) ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker?utm_source=chatgpt.com))

  * Bulkhead pools per dependency (HTTP/DB/queue) to cap in-flight and connection counts; document quotas. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/patterns/bulkhead?utm_source=chatgpt.com))

* **Ingress backpressure & rate limiting:**

  * Implement **token bucket** limiter (global \+ per-principal) at edge; on exceed, return **429** with `Retry-After` and (optionally) standardized **RateLimit** headers. ([Wikipedia](https://en.wikipedia.org/wiki/Token_bucket?utm_source=chatgpt.com))

  * For overload (not quota), shed with **503** \+ `Retry-After` to protect capacity. ([Amazon Web Services, Inc.](https://aws.amazon.com/builders-library/fairness-in-multi-tenant-systems/?utm_source=chatgpt.com))

* **Service-mesh / gateway policies:**

  * Envoy: set **circuit\_breaking** (max connections/requests/pending/retries), **outlier detection** (eject unhealthy hosts), **retry policies** with budgets. ([envoyproxy.io](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking?utm_source=chatgpt.com))

  * NGINX: tune `proxy_connect_timeout`/read/send timeouts on upstreams. ([Nginx](https://nginx.org/en/docs/http/ngx_http_proxy_module.html?utm_source=chatgpt.com))

* **Node runtime backpressure:**

  * Use `stream.pipeline()` and heed **writable backpressure** for file/net I/O; avoid unbounded buffers/queues. ([nodejs.org](https://nodejs.org/api/stream.html?utm_source=chatgpt.com))

* **gRPC deadlines:**

  * Require deadlines on all gRPC calls; servers cancel work past deadline to free resources. ([gRPC](https://grpc.io/docs/guides/deadlines/?utm_source=chatgpt.com))

* **Observability & runbooks:**

  * Dashboards: breaker state, retry rate vs budget, shed rate (429/503), timeout distribution, pending/in-flight per dependency.

  * Alerts: breaker stuck open, retry budget exhaustion, deadline-exceeded spikes, outlier-ejection churn. (Envoy stats help quantify breaker headroom.) ([envoyproxy.io](https://www.envoyproxy.io/docs/envoy/latest/configuration/upstream/cluster_manager/cluster_stats?utm_source=chatgpt.com))

**exit criteria (Week 26):**

* **Timeout matrix** published and enforced across services, proxies, and clients; **gRPC deadlines** enabled end-to-end. ([Amazon Web Services, Inc.](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/?utm_source=chatgpt.com))

* **Retry policy** \= backoff with jitter \+ **retry budgets**; mesh respects `Retry-After`; all retries bounded by overall timeout. ([envoyproxy.io](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_routing.html?utm_source=chatgpt.com))

* **Circuit breakers** active (Envoy and/or client) with half-open probes; **bulkheads** limit per-dependency concurrency. ([envoyproxy.io](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking?utm_source=chatgpt.com))

* **Ingress controls**: token-bucket rate limiter with **429 \+ Retry-After**/**RateLimit** headers; **503 \+ Retry-After** used for overload shedding. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/draft-ietf-httpapi-ratelimit-headers?utm_source=chatgpt.com))

* **Dashboards & runbooks** live for breakers/retries/timeouts/overload; SRE **error-budget** tie-in documented and adopted. ([Google SRE](https://sre.google/workbook/error-budget-policy/?utm_source=chatgpt.com))

# **Week 27 — Read replicas & connection pooling strateg**y

**week mission/plan:**  
 Design and enforce a **read/write topology**: primary for writes, **read replicas** for scalable reads with **lag-aware routing**; adopt a **server-side pooler** (PgBouncer or managed **RDS Proxy**) and right-size client pools. Ship **read-after-write consistency policies**, **replica health checks/alarms**, and **pool sizing limits** across services (Auth, Posts, Timeline, Communities). ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.Replication.ReadReplicas.html?utm_source=chatgpt.com))

**core concepts:**

* **Replication modes & lag:** PostgreSQL uses streaming replication; default is **asynchronous** (fast, risk of small data loss on failover) with optional **synchronous** standbys for durability/latency trade-offs. Monitor lag via WAL/LSN and replay timestamps. ([Crunchy Data](https://www.crunchydata.com/blog/synchronous-replication-in-postgresql?utm_source=chatgpt.com))

* **Read scaling surfaces:**

  * **RDS PostgreSQL** read replicas are **read-only**; add replicas to scale reads and monitor lag; cascading replicas and slots are supported on newer versions. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.Replication.ReadReplicas.html?utm_source=chatgpt.com))

  * **Aurora PostgreSQL** offers a **reader endpoint** that **balances connections** across replicas (per-connection, not per-query). Track `ReplicaLag` semantics for Aurora. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Reader.html?utm_source=chatgpt.com))

* **Connection limits:** PostgreSQL’s `max_connections` is typically **\~100** by default; poolers multiplex many clients onto fewer DB connections to avoid memory/CPU overhead. ([PostgreSQL](https://www.postgresql.org/docs/current/runtime-config-connection.html?utm_source=chatgpt.com))

* **Poolers:**

  * **PgBouncer** (transaction/session pooling). Tx-mode historically broke prepared statements; from **v1.21** you can enable prepared-statement tracking via `max_prepared_statements`. ([PgBouncer](https://www.pgbouncer.org/faq.html?utm_source=chatgpt.com))

  * **RDS Proxy** (managed): terminates client connections, **pools** DB connections, and supports **read-only endpoints** for replica traffic. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html?utm_source=chatgpt.com))

  * Alternatives: **Pgpool-II** for **read/write split** and **SELECT load balancing**; understand trade-offs. ([Pgpool-II](https://www.pgpool.net/docs/46/en/html/runtime-config-load-balancing.html?utm_source=chatgpt.com))

* **ORM/client specifics:** Node’s `pg` has a **built-in pool**; use **one pool per service** (don’t spawn many). Prisma uses prepared statements; with PgBouncer, configure **prepared-statement support** or follow Prisma’s guidance. ([Node Postgres](https://node-postgres.com/features/pooling?utm_source=chatgpt.com))

* **Read-after-write policy:** For critical flows, either **stick reads to primary** briefly, or gate replica reads until **standby LSN/replay** has caught up (compare `pg_current_wal_lsn()` vs `pg_last_wal_replay_lsn()` / timestamps). Avoid naïve use of replay timestamps that overstate lag during idle periods. ([PostgreSQL](https://www.postgresql.org/docs/current/functions-admin.html?utm_source=chatgpt.com))

* **Hot standby ergonomics:** Tuning `max_standby_streaming_delay`/`hot_standby_feedback` trades fewer canceled replica queries for possible bloat on primary—document defaults/risks. ([PostgreSQL](https://www.postgresql.org/docs/current/runtime-config-replication.html?utm_source=chatgpt.com))

**learning agenda:**

* **Topology & routing plan**

  * Define **writer endpoint** (primary) and **reader endpoints** (replicas). On **Aurora**, use the **reader endpoint** for connection-level load balancing; on **RDS PostgreSQL**, decide between app-level routing, **Pgpool-II** split, or **RDS Proxy read-only endpoints**. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Reader.html?utm_source=chatgpt.com))

  * Document **which domains** read from replicas (timeline, search, communities) and **which stay on primary** (auth writes, ACL changes, money/critical paths).

* **Lag detection & SLOs**

  * Implement **lag probes**: collect `pg_last_wal_receive_lsn()` / `pg_last_wal_replay_lsn()` and `pg_last_xact_replay_timestamp()`; expose **seconds/bytes lag** metrics and alarms. For Aurora, track **`ReplicaLag`** in CloudWatch. ([PostgreSQL](https://www.postgresql.org/docs/current/functions-admin.html?utm_source=chatgpt.com))

  * Set **policy thresholds** (e.g., serve from replica only when lag \< N seconds; else **fail over reads to primary**). Note idle-cluster caveat on timestamp-based lag. ([Adjust Engineering Blog](https://engineering.adjust.com/post/checking_postgresql_lag_with_pg_last_xact_replay_timestamp/?utm_source=chatgpt.com))

* **Read-after-write consistency**

  * For flows needing **read your writes**, add a **stickiness TTL** (route to primary for T seconds after a write), or **block until replica catches up** by comparing primary LSN to standby **replay LSN** before read. (Use admin functions; no built-in `WAIT FOR LSN` in core PG as of 2025). ([PostgreSQL](https://www.postgresql.org/docs/current/functions-admin.html?utm_source=chatgpt.com))

* **Pooler selection & runbook**

  * **Option A (managed):** **RDS Proxy** in front of RDS/Aurora; create **read-only endpoints** for replica traffic; tune pool size & idle timeouts. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-proxy.html?utm_source=chatgpt.com))

  * **Option B (self-hosted):** **PgBouncer** in **transaction mode** for web traffic; enable **prepared-statement support** in v1.21+ via `max_prepared_statements`; if not possible, follow Prisma guidance to avoid prepared statements in tx-mode. ([PgBouncer](https://www.pgbouncer.org/faq.html?utm_source=chatgpt.com))

  * (Alt) **Pgpool-II** for **read/write split \+ SELECT load balancing**; evaluate operational complexity before adoption. ([Pgpool-II](https://www.pgpool.net/docs/46/en/html/runtime-config-load-balancing.html?utm_source=chatgpt.com))

* **Client pooling guidelines**

  * One **`pg` Pool** per service; keep size modest; **don’t create many pools**. If using RDS Proxy/PgBouncer, client-side pooling can be shallow since the server-side pool is authoritative. ([Node Postgres](https://node-postgres.com/features/pooling?utm_source=chatgpt.com))

  * With Prisma \+ PgBouncer, align on the documented **PgBouncer config** and connection string options from Prisma’s guide. ([Prisma](https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/databases-connections/pgbouncer?utm_source=chatgpt.com))

* **Replica ergonomics & protections**

  * Tune **`max_standby_streaming_delay`** and optionally **`hot_standby_feedback`** to reduce query cancellations on replicas (note bloat risk on primary; review weekly). ([PostgreSQL](https://www.postgresql.org/docs/current/runtime-config-replication.html?utm_source=chatgpt.com))

  * For RDS PostgreSQL ≥14.1, understand **replication slots** use for in-region replicas and WAL archival behavior. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide//USER_PostgreSQL.Replication.ReadReplicas.Monitor.html?utm_source=chatgpt.com))

* **Monitoring & alarms**

  * Dashboards: **lag (seconds/bytes)**, **cancelled queries** on standby, **replica health**, **pool saturation** (client vs DB connections), and **failover routing rate**. Build queries from PG admin functions / `pg_stat_*`. ([PostgreSQL](https://www.postgresql.org/docs/current/functions-admin.html?utm_source=chatgpt.com))

* **Operational playbooks**

  * **Failover**: steps to **promote** a replica (RDS/Aurora procedures) and **repoint** readers; verify app routing and **pool drain**. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.Replication.ReadReplicas.html?utm_source=chatgpt.com))

  * **Capacity**: when lag/busy exceeds SLOs, add replicas (Aurora) or scale instance class; raise **pool limits** carefully; revisit `max_connections`. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Reader.html?utm_source=chatgpt.com))

**exit criteria (Week 27):**

* **Read routing** live: services use **writer** for writes and **replica endpoints** for reads; Aurora **reader endpoint** (if used) verified; **RDS Proxy**/**PgBouncer** in place with documented pool sizes. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/Aurora.Endpoints.Reader.html?utm_source=chatgpt.com))

* **Consistency policy** shipped: **stickiness TTL** or **LSN-gated reads** for read-after-write paths, with fallback to primary when lag \> threshold. ([PostgreSQL](https://www.postgresql.org/docs/current/functions-admin.html?utm_source=chatgpt.com))

* **Monitoring**: dashboards & alerts for **replication lag**, **standby query cancellations**, **pool saturation**, and **endpoint health** (incl. Aurora `ReplicaLag`). ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/AuroraPostgreSQL.Replication.html?utm_source=chatgpt.com))

* **Docs & runbooks**: pooler configuration (PgBouncer or RDS Proxy), Prisma/`pg` client guidance, failover steps (promote/readers repoint), and parameter tuning notes (`max_standby_streaming_delay`, `hot_standby_feedback`, `max_connections`). ([PostgreSQL](https://www.postgresql.org/docs/current/runtime-config-replication.html?utm_source=chatgpt.com))

# **Week 28 — Partitioning strategy for posts (design \+ migration rehearsal)**

**week mission/plan:**  
 Select and formalize a **partitioning design for `posts`**, define **indexes/keys** compatible with partitioning limits, and rehearse a **minimal-downtime migration** from the current monolith table. Deliver: partition key(s) and granularity, sub-partitioning plan, **read-path pruning guarantees**, **unique/PK strategy**, **index rollout playbook**, **default partition policy**, **retention automation**, and a **cutover runbook** using logical replication. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

**core concepts:**

* **Declarative partitioning & pruning:** PostgreSQL supports **RANGE/LIST/HASH**; the planner prunes partitions at plan time and **during execution** (runtime pruning) to avoid scanning irrelevant partitions. Choose keys that appear in `WHERE` clauses to enable pruning. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html?utm_source=chatgpt.com))

* **Limits that shape design:**

  * **PK/UNIQUE on partitioned tables must include all partition keys** (no global uniqueness across partitions). ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

  * **No global indexes**; every index is per-partition (attach pattern exists). ([TigerData](https://www.tigerdata.com/learn/when-to-consider-postgres-partitioning?utm_source=chatgpt.com))

  * Creating an index **CONCURRENTLY on the parent is not supported**; create concurrently on each partition, then **attach** to the parent index. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-createindex.html?utm_source=chatgpt.com))

* **Sub-partitioning & count of partitions:** Multi-level partitioning is supported; keep totals reasonable (planner handles **up to a few thousand** if most are pruned). ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

* **Foreign keys:** Since **PG 12**, FKs **to/from** partitioned tables are supported (with usual constraints). ([EDB](https://www.enterprisedb.com/blog/postgresql-12-foreign-keys-and-partitioned-tables?utm_source=chatgpt.com))

* **Attach/detach operations:** `ATTACH PARTITION` validates constraints; avoid long scans by pre-creating matching **CHECK** constraints. Default partitions are scanned unless excluded with a CHECK. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

* **Default (“catch-all”) partition:** Useful to capture out-of-range data during growth or migrations; monitor and empty promptly. ([Crunchy Data](https://www.crunchydata.com/blog/postgres-partitioning-with-a-default-partition?utm_source=chatgpt.com))

**learning agenda:**

* **Workload-aligned design**

  * **Primary key:** `RANGE (created_at)` → **monthly** partitions (retention/batch ops align with months). Add **sub-partition `HASH (author_id)`** into 8–16 buckets to spread hot authors and keep per-partition indexes small. Keep total partitions within pruning-friendly bounds. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

  * **Query fit:** Timeline/read paths filter by `created_at` (recent window) and often `author_id` → range pruning \+ hash fan-out reduce scanned bytes. Planner chooses partitions using partition bounds, not indexes. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

  * **Key/uniqueness posture:** Define **`PRIMARY KEY (id, created_at)`** (composite including the partition key) to satisfy uniqueness rules; if single-column `id` uniqueness is still desired, enforce at app level or via background checker—**global unique index is not available**. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

* **Indexing strategy**

  * Standardize **local indexes per partition** for hot paths (e.g., `(created_at DESC, id)`, `(author_id, created_at DESC)`).

  * **Build plan:** create the parent index definition **ON ONLY** the parent (invalid), build **CONCURRENTLY** on each partition, then **`ALTER INDEX … ATTACH PARTITION`** to validate the parent index. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

* **Retention & automation**

  * Pre-create next N partitions and drop old ones by policy; use **pg\_partman** to automate creation/retention of time-based partitions. ([GitHub](https://github.com/pgpartman/pg_partman?utm_source=chatgpt.com))

* **Observability of pruning**

  * Validate with `EXPLAIN` and check **“Partition Pruning”** and **“Subplans Removed”** to ensure plans touch only expected partitions; note runtime pruning behavior for parameterized queries. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

* **Migration rehearsal (minimal downtime)**

  * **A. Prep schema:** Create `posts_p` (partitioned) with RANGE (month) and HASH (author). Add **DEFAULT partition** temporarily. Mirror FKs. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

  * **B. Index rollout:** Use the **attach pattern** (concurrent on children, attach to parent) to avoid long locks. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-createindex.html?utm_source=chatgpt.com))

  * **C. Backfill without blocking:** For each month bucket, **stage child table with CHECK**, load data, then **`ATTACH PARTITION`**—skips full scan when constraints prove correctness; avoid scanning DEFAULT by adding excluding CHECK. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

  * **D. Dual-write or logical replication:**

    * Option 1 (**Logical replication**): create **PUBLICATION** on `posts`, **SUBSCRIPTION** into `posts_p`, let it catch up, then cut over. ([PostgreSQL](https://www.postgresql.org/docs/current/logical-replication-publication.html?utm_source=chatgpt.com))

    * Option 2 (app-level dual-write window) if replication is not feasible.

  * **E. Cutover:** pause writers, ensure replication lag \= 0, swap names/permissions in a short lock window, resume traffic. (Pattern used in real-world logical migration guides.) ([pganalyze](https://pganalyze.com/blog/5mins-postgres-zero-downtime-upgrades-logical-replication?utm_source=chatgpt.com))

  * **F. Post-cutover:** monitor pruning/latency; drain DEFAULT and **remove** it; enable automated creation/retention jobs. ([Crunchy Data](https://www.crunchydata.com/blog/postgres-partitioning-with-a-default-partition?utm_source=chatgpt.com))

* **Operational cautions**

  * Adding/attaching partitions holds locks; plan during low traffic and keep new-partition scans short via CHECK constraints. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

  * Too many partitions → higher planning memory/time; keep granularity pragmatic and revisit counts quarterly. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

**exit criteria (Week 28):**

* **Design doc** fixed: `posts` partition plan (**RANGE month \+ HASH author\_id**), target partition counts, and retention window—aligned to pruning and ops constraints. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

* **Keys & indexes** compatible with partition rules: composite **PK includes partition key**; index attach pattern documented and rehearsed. ([PostgreSQL](https://www.postgresql.org/docs/current/ddl-partitioning.html))

* **Default partition policy** (when to keep/drain) written; monitoring in place to detect strays. ([Crunchy Data](https://www.crunchydata.com/blog/postgres-partitioning-with-a-default-partition?utm_source=chatgpt.com))

* **Migration runbook** drafted and dry-run completed: **logical-replication** path, **CHECK-constrained attach**, **parent/child index attach**, and **cutover checklist**. ([PostgreSQL](https://www.postgresql.org/docs/current/logical-replication-publication.html?utm_source=chatgpt.com))

* **Automation** chosen (pg\_partman) for rolling partition create/drop and verified in staging. ([GitHub](https://github.com/pgpartman/pg_partman?utm_source=chatgpt.com))

# **Week 29 — Search v2 (OpenSearch adapter, if needed)**

**week mission/plan:**  
 Stand up a **Search v2** layer that can switch between **Postgres FTS** and **OpenSearch** via an adapter. If activated, OpenSearch will provide **hybrid retrieval** (BM25 \+ vectors) using **RRF** fusion, relevance evaluation, and quality guardrails (synonyms, fuzziness, highlights). Deliver: index mappings/analyzers, ingestion pipeline (near-real-time \+ backfill), **rank-eval judgments**, dashboards, and a go/no-go checklist for promoting OpenSearch to primary. ([OpenSearch Docs](https://docs.opensearch.org/latest/tutorials/vector-search/neural-search-tutorial/?utm_source=chatgpt.com))

**core concepts:**

* **Hybrid search & RRF:** Combine **BM25** lexical results with **k-NN**/neural results and merge with **Reciprocal Rank Fusion (RRF)** to improve relevance without score normalization. ([OpenSearch Docs](https://docs.opensearch.org/3.0/field-types/mapping-parameters/similarity/?utm_source=chatgpt.com))

* **Vector search (k-NN):** Use `knn_vector` fields and **HNSW**/ANN for fast semantic retrieval; consider **OpenSearch Service vector engine** (serverless, memory/disk-optimized options). ([OpenSearch Docs](https://docs.opensearch.org/2.0/search-plugins/knn/knn-index/?utm_source=chatgpt.com))

* **Analyzers & synonyms:** Standard analyzer \+ **lowercase/stop** filters; add **synonym** token filter where needed (posts, profiles). Avoid uncontrolled n-gram explosion; prefer prefix via **edge\_ngram** for type-ahead only. ([OpenSearch Docs](https://docs.opensearch.org/latest/analyzers/supported-analyzers/standard/?utm_source=chatgpt.com))

* **Typos & fuzziness:** Use `match`/`query_string` with **AUTO fuzziness** (Damerau–Levenshtein) within sane bounds. ([OpenSearch Docs](https://docs.opensearch.org/latest/query-dsl/full-text/match/?utm_source=chatgpt.com))

* **UX helpers:** **Highlighters** (plain/unified/FVH/semantic) and **semantic highlighting** for neural results. ([OpenSearch Docs](https://docs.opensearch.org/latest/search-plugins/searching-data/highlight/?utm_source=chatgpt.com))

* **Relevance evaluation:** Use **Rank Evaluation API** with curated judgments; iterate with **Learning-to-Rank** (XGBoost/RankLib) if needed. ([OpenSearch Docs](https://docs.opensearch.org/latest/api-reference/search-apis/rank-eval/?utm_source=chatgpt.com))

* **Operations:** **ISM** for index lifecycle (rollover/retention) and **Snapshots** for backup/migration. ([OpenSearch Docs](https://docs.opensearch.org/latest/im-plugin/ism/index/?utm_source=chatgpt.com))

**learning agenda:**

* **Adapter & contracts**

  * Define `SearchAdapter` interface: `searchPosts`, `searchUsers`, `suggest` (type-ahead), `reindex`, `rankEval`. Wire feature flag `search.provider ∈ {pg, opensearch}` with identical response shape (hits, score, highlight, explain). (General design; no external source)

* **Index design (OpenSearch)**

  * **Posts index:** fields for `body`, `hashtags`, `mentions`, `community`, `author`, timestamps; BM25 default similarity; add `knn_vector` (d=embedding size). ([OpenSearch Docs](https://docs.opensearch.org/3.0/field-types/mapping-parameters/similarity/?utm_source=chatgpt.com))

  * **Analyzers:** standard \+ lowercase/stop; **synonym** filter via managed list; **edge\_ngram** only on a dedicated `body_prefix` field for type-ahead. ([OpenSearch Docs](https://docs.opensearch.org/latest/analyzers/supported-analyzers/standard/?utm_source=chatgpt.com))

  * **Highlighting:** enable `unified`/`fvh`; consider **semantic highlighting** on neural results. ([OpenSearch Docs](https://docs.opensearch.org/latest/search-plugins/searching-data/highlight/?utm_source=chatgpt.com))

* **Retrieval flows**

  * **Lexical:** `match`/`multi_match` over `body`, `hashtags`, `author.name`, with **fuzziness=AUTO** and field boosts. ([OpenSearch Docs](https://docs.opensearch.org/latest/query-dsl/full-text/match/?utm_source=chatgpt.com))

  * **Neural:** k-NN over `knn_vector` with filters (community, language); **filtered vector search** supported on serverless vector engine. ([AWS Documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-vector-search.html?utm_source=chatgpt.com))

  * **Hybrid:** combine top-K lists with **RRF** in Neural Search; tune `k` and `ranking constant` (k-value). ([OpenSearch](https://opensearch.org/blog/introducing-reciprocal-rank-fusion-hybrid-search/?utm_source=chatgpt.com))

* **Indexing pipeline**

  * **Backfill:** bulk index from Postgres; store embeddings (batch inference) via **OpenSearch Ingestion (OSI)** \+ Bedrock/SageMaker or offline job. ([AWS Documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/configure-clients-ml-commons-batch.html?utm_source=chatgpt.com))

  * **Near-real-time:** subscribe to domain events (post/create/update/delete) and update index \+ embeddings (async) with eventual consistency. (General pattern; no external source)

  * **Lifecycle:** attach **ISM** policy (rollover by size/age, delete past window). ([OpenSearch Docs](https://docs.opensearch.org/latest/im-plugin/ism/index/?utm_source=chatgpt.com))

* **Quality program**

  * Build a **judgments set** (queries → relevant doc ids) and run **\_rank\_eval** to track `precision@k`, `MRR`, `nDCG`. ([OpenSearch Docs](https://docs.opensearch.org/latest/api-reference/search-apis/rank-eval/?utm_source=chatgpt.com))

  * If needed, add **Learning-to-Rank** to rescore BM25 results using click/dwell features collected in Weeks 21–24. ([OpenSearch Docs](https://docs.opensearch.org/latest/search-plugins/ltr/index/?utm_source=chatgpt.com))

  * Monitor typo coverage and recall impact from **fuzziness**; cap expansions/prefix length per docs. ([OpenSearch Docs](https://docs.opensearch.org/latest/query-dsl/full-text/query-string/?utm_source=chatgpt.com))

* **Capacity & cost**

  * Choose k-NN engine/index params (HNSW) to balance recall/latency; on AWS, evaluate **serverless vector engine** and **disk-optimized vectors** for scale/cost. ([AWS Documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/knn.html?utm_source=chatgpt.com))

  * Set shard/replica counts and rollover to keep segments/index sizes healthy; govern with **ISM**. ([AWS Documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/ism.html?utm_source=chatgpt.com))

* **Safety & backups**

  * Define snapshot cadence and restore drill using **Snapshot API** (domain or self-managed). ([OpenSearch Docs](https://docs.opensearch.org/latest/tuning-your-cluster/availability-and-recovery/snapshots/index/?utm_source=chatgpt.com))

**exit criteria (Week 29):**

* **Adapter** merged with feature flag; parity responses for PG FTS and OpenSearch; endpoints return highlights and stable scoring metadata.

* **OpenSearch indices** live with analyzers, synonyms, and `knn_vector`; **hybrid search** using **RRF** enabled and documented. ([OpenSearch Docs](https://docs.opensearch.org/latest/analyzers/token-filters/synonym/?utm_source=chatgpt.com))

* **Ingestion**: backfill complete; incremental indexing wired; embeddings produced via **OSI/Bedrock/SageMaker** (or offline job) and stored. ([AWS Documentation](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/configure-clients-ml-commons-batch.html?utm_source=chatgpt.com))

* **Relevance**: baseline **\_rank\_eval** report (precision@k/MRR/nDCG) and dashboards; optional **LTR** rescorer gated behind a flag. ([OpenSearch Docs](https://docs.opensearch.org/latest/api-reference/search-apis/rank-eval/?utm_source=chatgpt.com))

* **Ops**: ISM policies applied (rollover/retention); snapshots scheduled; runbook for restore tested. ([OpenSearch Docs](https://docs.opensearch.org/latest/im-plugin/ism/index/?utm_source=chatgpt.com))

# **Week 30 — Cost controls (ECS autoscaling, Spot where safe) (Amazon Web Services, Inc.)**

**week mission/plan:**  
 Establish an **ECS cost–efficiency posture** that scales to load and shrinks aggressively at idle: wire **ECS Service Auto Scaling** (tasks), **ECS Cluster Auto Scaling (CAS)** via **capacity providers** (instances), adopt **mixed On-Demand \+ Spot** with **price-capacity-optimized** strategy, enable **managed draining/termination protection** so scale-in and Spot interruptions are graceful, and set up **finops guardrails** (Savings Plans baseline, Budgets, Cost Anomaly Detection, cost-allocation tags). ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html?utm_source=chatgpt.com))

**core concepts:**

* **Two layers of scaling:**

  * **Service Auto Scaling** adjusts **desired task count** (target/step policies) using ECS service CPU/Memory metrics. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html?utm_source=chatgpt.com))

  * **Cluster Auto Scaling (CAS)** adjusts **EC2 capacity** through **capacity providers** with **managed scaling** and a `targetCapacity` utilization. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/cluster-auto-scaling.html?utm_source=chatgpt.com))

* **Capacity provider strategy (EC2 & Fargate):** Use **base \+ weight** to guarantee a minimum on **On-Demand** and distribute overflow to **Spot**; Fargate has **Fargate** and **Fargate Spot** providers. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_CapacityProviderStrategyItem.html?utm_source=chatgpt.com))

* **Spot done right:** Prefer **price-capacity-optimized** / **capacity-optimized** allocation, diversify instance types/sizes, and respond to **rebalance recommendations** before the 2-minute interruption. ([AWS Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/spot-best-practices.html?utm_source=chatgpt.com))

* **Graceful scale-in & interruptions:** Turn on **managed instance draining** and **managed termination protection** so ECS drains tasks before ASG termination and on Spot warnings. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/managed-instance-draining.html?utm_source=chatgpt.com))

* **Finops guardrails:**

  * **Savings Plans** for steady baseline (EC2/Fargate/Lambda); keep burst on On-Demand/Spot. ([AWS Documentation](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html?utm_source=chatgpt.com))

  * **AWS Budgets** (+ actions) and **Cost Anomaly Detection** for alerts; enable **cost allocation tags** for showback/chargeback. ([AWS Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html?utm_source=chatgpt.com))

**learning agenda:**

* **Right-size scaling signals (tasks):**

  * Define target tracking on **ECSServiceAverageCPU/Memory** per service; add step policies for bursty endpoints. Validate cool-downs. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service_utilization.html?utm_source=chatgpt.com))

* **Wire CAS (instances):**

  * Create **ASG capacity providers** with **managed scaling** (`targetCapacity` utilization) and attach to cluster. Enable **group metrics** for ASG cost/scale visibility. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/cluster-auto-scaling.html?utm_source=chatgpt.com))

* **Build a mixed-instances ASG for Spot \+ On-Demand:**

  * Configure **multiple instance types/sizes & AZs** and choose **price-capacity-optimized** (or capacity-optimized) allocation in the **mixed instances policy**. Set On-Demand base/percentage. ([AWS Documentation](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-mixed-instances-groups.html?utm_source=chatgpt.com))

* **Design the capacity provider strategy per service:**

  * Example: set **base=N** tasks on **On-Demand** provider; distribute remainder by **weight** across On-Demand and Spot providers. Document per-service tolerance. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/APIReference/API_CapacityProviderStrategyItem.html?utm_source=chatgpt.com))

* **Interruption hygiene:**

  * Enable **Spot instance draining** (`ECS_ENABLE_SPOT_INSTANCE_DRAINING=true`) and verify **managed instance draining** is ON for the capacity provider; test **rebalance recommendation** path. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/spot-instance-draining-linux-container.html?utm_source=chatgpt.com))

  * Turn on **managed termination protection** so CAS only terminates **task-empty** instances. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/managed-termination-protection.html?utm_source=chatgpt.com))

* **Fargate option (where infra-ops is costly):**

  * Consider **Fargate Spot** for interruption-tolerant tasks to remove ASG overhead while capturing discounts (2-minute warning applies). ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-capacity-providers.html?utm_source=chatgpt.com))

* **Cost guardrails & visibility:**

  * **Savings Plans:** model a **Compute SP** commitment for steady baseline usage; revisit quarterly. ([AWS Documentation](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html?utm_source=chatgpt.com))

  * **Budgets & Anomaly Detection:** set monthly and service-tagged budgets with **SNS emails/actions**; enable **Cost Anomaly Detection** monitors. ([AWS Documentation](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-create.html?utm_source=chatgpt.com))

  * **Cost allocation tags:** standardize keys (e.g., `app=veltr`, `env=prod`, `team=backend`), **activate** in Billing so costs roll up by tag. ([AWS Documentation](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html?utm_source=chatgpt.com))

* **Runbooks & tests:**

  * **Load ramp** to trigger task and instance scale-out; observe CAS response.

  * **Chaos drills:** forcibly trigger **Spot interruption** and confirm drain → reschedule → steady state within SLO. (Backed by managed draining docs.) ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/managed-instance-draining.html?utm_source=chatgpt.com))

**exit criteria (Week 30):**

* **Service Auto Scaling** (target/step) active for all services using ECS CPU/Memory metrics; cool-downs tuned to avoid flapping. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html?utm_source=chatgpt.com))

* **CAS** enabled with **capacity providers** (managed scaling \+ termination protection) and **ASG group metrics** turned on. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/cluster-auto-scaling.html?utm_source=chatgpt.com))

* **Mixed On-Demand \+ Spot** in production: **mixed-instances ASG** uses **price-capacity-optimized** (or capacity-optimized) allocation; per-service **capacity provider strategy** sets **base** on On-Demand and **weight** split to Spot. ([AWS Documentation](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-mixed-instances-groups.html?utm_source=chatgpt.com))

* **Interruption readiness:** **Spot draining** and **rebalance recommendations** verified via drills; tasks reschedule without error budget burn. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/spot-instance-draining-linux-container.html?utm_source=chatgpt.com))

* **Finops controls live:** **Compute Savings Plan** decision recorded; **AWS Budgets** (with actions) and **Cost Anomaly Detection** configured; **cost allocation tags** activated and visible in reports. ([AWS Documentation](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html?utm_source=chatgpt.com))

# **Week 31 — Blue/green deploys; rollback drills**

**week mission/plan:**  
 Ship **blue/green deployments** for Veltr services on **Amazon ECS** with **CodeDeploy** (or ECS native B/G) using **two ALB target groups** (blue/green), **test \+ prod listeners**, and **traffic shifting** (canary/linear/all-at-once). Add **validation hooks**, **CloudWatch alarm–based auto-rollback**, **bake-time/termination wait**, **Grafana deployment annotations**, and run **rollback game-day drills**. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html))

**core concepts:**

* **Blue/green on ECS via CodeDeploy:** CodeDeploy controls B/G deployments, creating a **replacement task set**, shifting traffic, and supporting **canary/linear/all-at-once** strategies. Requires ALB/NLB with **two target groups** and (optionally) a **test listener** for pre-prod validation. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html))

* **Traffic shifting & bake time:** Use predefined **ECSCanary/ECSLinear/ECSAllAtOnce** configs; configure **termination wait time** (“bake time”) before deleting the blue task set to keep fast rollback available. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html))

* **Validation hooks:** Wire Lambda hooks for **AfterAllowTestTraffic/BeforeAllowTraffic/AfterAllowTraffic** to run smoke/integration tests and fail the deployment on bad signals. ([AWS Documentation](https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure-hooks.html?utm_source=chatgpt.com))

* **Auto-rollback:** Guard deployments with **CloudWatch alarms**; CodeDeploy can **stop/rollback** on alarm breach and has a **Config rule** to enforce alarm/rollback config. ([AWS Documentation](https://docs.aws.amazon.com/codedeploy/latest/userguide/monitoring-create-alarms.html?utm_source=chatgpt.com))

* **Weighted routing options:** For gradual exposure outside CodeDeploy presets, ALB **weighted target-group forwarding** or Route 53 **weighted DNS** can split traffic between blue/green. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/aws/new-application-load-balancer-simplifies-deployment-with-weighted-target-groups/?utm_source=chatgpt.com))

* **Data compatibility:** For schema changes, follow **expand/contract** so old and new app versions run in parallel without downtime; apply DDL in compatible phases across B/G. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/blue-green-deployments/best-practices-for-managing-data-synchronization-and-schema-changes.html?utm_source=chatgpt.com))

* **Game days & runbooks:** Practice **rollback drills** regularly to validate alarms, runbooks, and team response. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_testing_resiliency_game_days_resiliency.html?utm_source=chatgpt.com))

* **Cost note:** B/G briefly **runs both versions**, increasing resource usage during deployments—plan capacity accordingly. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html))

**learning agenda:**

* **ECS B/G wiring**

  * Create **CodeDeploy application \+ deployment group** for each service; associate **ECS cluster/service**, **two ALB target groups**, **prod \+ (optional) test listener**, and pick **canary/linear/all-at-once** traffic routing. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html))

  * Set **terminationWaitTimeInMinutes** to keep blue alive post-cutover; document default/limits and rollback window. ([AWS Documentation](https://docs.aws.amazon.com/codedeploy/latest/APIReference/API_BlueInstanceTerminationOption.html?utm_source=chatgpt.com))

* **Pre-/post-traffic validation**

  * Implement Lambda **validation hooks** (e.g., health, synthetic checks) on **AfterAllowTestTraffic** (test listener) and **Before/AfterAllowTraffic**; fail fast on regression. ([AWS Documentation](https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure-hooks.html?utm_source=chatgpt.com))

* **Auto-rollback guards**

  * Attach **CloudWatch alarms** (error rate, latency, 5xx) to the deployment group; confirm **auto-rollback** and **deployment monitoring** are enabled (Config rule compliance). ([AWS Documentation](https://docs.aws.amazon.com/codedeploy/latest/userguide/monitoring-create-alarms.html?utm_source=chatgpt.com))

* **Weighted exposure (optional)**

  * If finer control is needed, configure **ALB weighted target groups** (80/20 → 100/0) or **Route 53 weighted records** for cross-env splits. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/aws/new-application-load-balancer-simplifies-deployment-with-weighted-target-groups/?utm_source=chatgpt.com))

* **Observability hooks**

  * Emit **deployment annotations** to Grafana (via API) and forward **CodeDeploy EventBridge events** to notifications/markers so incidents correlate with releases. ([Grafana Labs](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/annotate-visualizations/?utm_source=chatgpt.com))

* **Schema change playbook**

  * Execute **expand/contract**: deploy backward-compatible DDL first, roll app, migrate data, then contract. Validate reads/writes across blue/green during bake. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/blue-green-deployments/best-practices-for-managing-data-synchronization-and-schema-changes.html?utm_source=chatgpt.com))

* **Rollback drills (game day)**

  * Run **scripted failures** (bad build, misconfig, latent bug); verify **alarm trip → automatic rollback**, and practice **manual rollback** via CodeDeploy console. Capture gaps in runbooks. ([Amazon Web Services, Inc.](https://aws.amazon.com/blogs/containers/automate-rollbacks-for-amazon-ecs-rolling-deployments-with-cloudwatch-alarms/?utm_source=chatgpt.com))

**exit criteria (Week 31):**

* **B/G pipelines live** per service (ECS \+ CodeDeploy) with **two ALB target groups**, **test \+ prod listeners**, and chosen **traffic-shifting** strategy; **bake time** documented. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html))

* **Validation hooks** executing; failing hooks stop deployments **before full traffic**. ([AWS Documentation](https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file-structure-hooks.html?utm_source=chatgpt.com))

* **Auto-rollback** working: CloudWatch alarms attached, verified rollback on breach; **Config rule** shows compliant. ([AWS Documentation](https://docs.aws.amazon.com/codedeploy/latest/userguide/monitoring-create-alarms.html?utm_source=chatgpt.com))

* **Deployment markers**: Grafana **annotations** created for each deploy; **EventBridge** rules capture CodeDeploy state changes to notifications and dashboards. ([Grafana Labs](https://grafana.com/docs/grafana/latest/dashboards/build-dashboards/annotate-visualizations/?utm_source=chatgpt.com))

* **Schema change runbook** finalized and rehearsed using **expand/contract** under B/G; zero-downtime verified. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/blue-green-deployments/best-practices-for-managing-data-synchronization-and-schema-changes.html?utm_source=chatgpt.com))

* **Rollback game day** completed with findings logged and playbooks updated. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel_testing_resiliency_game_days_resiliency.html?utm_source=chatgpt.com))

# **Week 32 — Disaster recovery (RDS snapshots, restore drills)**

**week mission/plan:**  
 Design and validate a **database DR plan** for Veltr on **Amazon RDS for PostgreSQL**: define **RTO/RPO**, enable **automated backups with PITR**, turn on **cross-Region automated backup replication** (snapshots \+ logs), set up **cross-account snapshot sharing** for break-glass, and implement **scheduled restore drills** (in-Region PITR \+ cross-Region restore) with measured timings and pass/fail gates. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html?utm_source=chatgpt.com))

**core concepts:**

* **RTO/RPO fundamentals:** Establish business **Recovery Time Objective** and **Recovery Point Objective** before tooling; DR strategy (backup/restore vs standby vs active/active) is chosen to meet them. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html?utm_source=chatgpt.com))

* **Automated backups & PITR:** RDS automated backups (retention up to 35 days) \+ transaction logs enable **restore to a specific time**; restores create a **new DB instance**. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html?utm_source=chatgpt.com))

* **Cross-Region backup replication:** RDS can **replicate snapshots and logs to another Region** for DR; supported for RDS for PostgreSQL Multi-AZ **DB instances** (not Multi-AZ **DB clusters**). ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReplicateBackups.html))

* **Snapshot copy & sharing:** You can **copy** snapshots across Regions/accounts and **share** **manual** snapshots cross-account; encrypted copies require a **KMS key in the destination Region**. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CopySnapshot.html?utm_source=chatgpt.com))

* **Multi-AZ ≠ multi-Region DR:** Multi-AZ improves **in-Region** availability/failover; **DR** needs **cross-Region** backups/replicas. ([Amazon Web Services, Inc.](https://aws.amazon.com/rds/features/multi-az/?utm_source=chatgpt.com))

* **Warm standby (optional):** Cross-Region **read replicas** can serve as DR and be **promoted** on disaster; choose based on tighter RTO/RPO needs. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.Replication.ReadReplicas.Xregion.html?utm_source=chatgpt.com))

* **Automated restore testing:** **AWS Backup Restore testing** can schedule periodic restores and report durations/compliance. ([AWS Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html?utm_source=chatgpt.com))

**learning agenda:**

* **Define objectives & scope**

  * Document **RTO/RPO** targets for database tiers (Auth, Posts, Timeline). Map to **backup/restore** (lower cost) or **standby** (faster) per Well-Architected guidance. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_planning_for_recovery_disaster_recovery.html?utm_source=chatgpt.com))

* **Enable backups for PITR**

  * Confirm **automated backups** and retention (e.g., 7–14–35 days) on prod; record **LatestRestorableTime** for monitoring. Prepare **PITR runbook** (console/CLI). ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.html?utm_source=chatgpt.com))

* **Cross-Region protection**

  * **Turn on cross-Region automated backup replication** to the chosen DR Region; verify **engine/Region support** and note **Multi-AZ DB cluster** limitation. Schedule regular integrity checks of replicated artifacts. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReplicateBackups.html))

  * **KMS & encryption:** Ensure a **CMK in destination Region** and reference it when copying encrypted snapshots. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/APIReference/API_CopyDBSnapshot.html?utm_source=chatgpt.com))

  * **Cross-account break-glass:** Policy to **share manual snapshots** with a designated DR account; document KMS permissions and the **ModifyDBSnapshotAttribute** flow. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ShareSnapshot.html?utm_source=chatgpt.com))

* **Prereqs for restore**

  * Record **parameter group/option group/security group/subnet group** requirements in DR Region so restores don’t fall back to unwanted defaults. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_RestoreFromSnapshot.html?utm_source=chatgpt.com))

* **Drills & measurement**

  * **Drill A (in-Region PITR):** Restore to a timestamp within retention; validate app boot against the restored instance; capture **RTO** and **effective RPO**. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html?utm_source=chatgpt.com))

  * **Drill B (cross-Region restore):** From **replicated automated backup** or **copied snapshot**, restore in DR Region; confirm connectivity and read-only smoke. Measure **restore duration** and DNS/secret re-point steps. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReplicateBackups.html))

  * **Automate tests:** Configure **AWS Backup Restore testing** monthly for non-prod snapshots; publish timings to dashboards and enforce SLOs. ([AWS Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html?utm_source=chatgpt.com))

* **Warm standby option (decision point)**

  * If RTO/RPO require faster recovery, plan **cross-Region read replica** and **promotion** playbook; capture data transfer/cost trade-offs. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.Replication.ReadReplicas.Xregion.html?utm_source=chatgpt.com))

* **Runbooks & evidence**

  * Create **step-by-step runbooks** (PITR, cross-Region restore, snapshot sharing). Archive **evidence** (ARNs, timestamps, durations) per drill and tag snapshots for audit. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/managing-backup-restore.html?utm_source=chatgpt.com))

**exit criteria (Week 32):**

* **RTO/RPO** documented and mapped to DR approach per service; **backup retention** and **backup windows** set. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/plan-for-disaster-recovery-dr.html?utm_source=chatgpt.com))

* **Cross-Region automated backup replication** enabled and verified; **destination KMS** configured; **monitoring** in place for replication/LatestRestorableTime. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReplicateBackups.html))

* **Snapshot copy \+ cross-account sharing** runbook proven (manual snapshot copied/shared and restorable in DR account/Region). ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_CopySnapshot.html?utm_source=chatgpt.com))

* **Two successful drills** with timings: (A) **in-Region PITR**; (B) **cross-Region restore**; results logged and compared against targets. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html?utm_source=chatgpt.com))

* **(Optional) Warm standby** decision captured; if chosen, **read replica promotion** procedure drafted. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PostgreSQL.Replication.ReadReplicas.Xregion.html?utm_source=chatgpt.com))

* **Runbooks** finalized for PITR, cross-Region restore, and snapshot sharing; **scheduled restore testing** enabled via **AWS Backup**. ([AWS Documentation](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing.html?utm_source=chatgpt.com))

# **Week 33 — WebSocket notifications & fan-out tuning**

**week mission/plan:**  
 Design and ship a **real-time notifications gateway** over **WebSockets** for Veltr: Fastify-based WS gateway behind **AWS ALB** (native WebSocket upgrade), authenticated connections with heartbeats, **channel/room fan-out** wired to **Redpanda (Kafka-API)** and optional **Redis** for low-latency broadcast, **backpressure & drop/coalesce policies**, **permessage-deflate** compression, and **load-tested fan-out** with k6. Validate **idle timeout/heartbeat**, **fan-out latency SLOs**, and **observability** (connect counts, drop rates, p99 fan-out). ([AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html?utm_source=chatgpt.com))

**core concepts:**

* **Protocol & frames:** WebSocket RFC 6455 handshake, control frames (Close 0x8 / Ping 0x9 / Pong 0xA) for liveness. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc6455?utm_source=chatgpt.com))

* **ALB support & routing:** **ALB natively supports WebSockets** via HTTP/1.1 upgrade; after upgrade, normal HTTP routing/WAF behaviors change—authorize at connect and per-message. **WebSockets are inherently sticky** (no LB stickiness strategy needed). ([AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html?utm_source=chatgpt.com))

* **Fastify WS basics:** Register **@fastify/websocket** early; handlers follow Fastify lifecycle. ([GitHub](https://github.com/fastify/fastify-websocket?utm_source=chatgpt.com))

* **Fan-out architectures:** Pub/Sub fan-out patterns (channels/rooms), two-tier fan-out across WS nodes; Kafka/Redpanda topics for durable distribution; Redis Pub/Sub/Streams for transient vs. resumable delivery. ([WebSocket.org](https://websocket.org/guides/websockets-at-scale/?utm_source=chatgpt.com))

* **Scale in the wild:** Slack’s real-time architecture (channel/gateway/presence servers) for WS broadcast at scale. ([slack.engineering](https://slack.engineering/real-time-messaging/?utm_source=chatgpt.com))

* **Backpressure:** Browser `WebSocket` lacks built-in backpressure; monitor `bufferedAmount` and apply flow control; understand Node stream backpressure concepts for server-side send queues. ([MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket?utm_source=chatgpt.com))

* **Compression trade-offs:** **permessage-deflate** (RFC 7692\) cuts bandwidth with CPU/memory cost; tune window bits/context takeover. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7692?utm_source=chatgpt.com))

* **Heartbeats & timeouts:** ALB **idle timeout** (1–4000 s) demands periodic ping/pong to keep connections alive. ([AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html?utm_source=chatgpt.com))

**learning agenda:**

* **Gateway design & security**

  * Expose `/ws` via Fastify WS; authenticate on connect (JWT) and authorize **channel subscriptions** per user. Register plugin before HTTP routes. ([GitHub](https://github.com/fastify/fastify-websocket?utm_source=chatgpt.com))

  * Define **channel taxonomy**: `user:{id}`, `community:{id}`, `post:{id}`, `alerts`, etc.; map to Kafka topics/keys for consumer-side filtering. ([IBM Developer](https://developer.ibm.com/articles/awb-event-driven-architectures-with-kafka-and-kafka-streams/?utm_source=chatgpt.com))

  * Document **message envelope**: `{type, channel, ts, seq, payload, v}` with versioning and size budgets. (Inference from pub/sub best practice.) ([WebSocket.org](https://websocket.org/guides/websockets-at-scale/?utm_source=chatgpt.com))

* **LB & network correctness**

  * Put WS behind **ALB** (HTTPS listener, HTTP/1.1 upgrade). Set **connection idle timeout** ≥ 120 s and implement **server-side ping/pong** \< idle timeout. Note altered WAF/routing post-upgrade. ([AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html?utm_source=chatgpt.com))

  * Confirm **no stickiness needed** for pure WS; document exception if using fallbacks like long-polling. ([AWS Documentation](https://docs.aws.amazon.com/prescriptive-guidance/latest/load-balancer-stickiness/options.html?utm_source=chatgpt.com))

* **Fan-out plumbing**

  * **Core path:** Redpanda topics → WS fan-out workers (consumer groups) → channel registries on each node → targeted sends. Use **keyed partitions** (e.g., userId/communityId) to preserve order within a channel. ([IBM Developer](https://developer.ibm.com/articles/awb-event-driven-architectures-with-kafka-and-kafka-streams/?utm_source=chatgpt.com))

  * **Hot broadcast path (optional):** Redis Pub/Sub for ultra-low latency fan-out where durability isn’t needed; switch to **Redis Streams** if resumability is required. ([Redis](https://redis.io/glossary/pub-sub/?utm_source=chatgpt.com))

  * **Two-tier fan-out** when channels span many nodes: broker → nodes with subscribers → local delivery. ([Ably Realtime](https://ably.com/docs/platform/architecture/platform-scalability?utm_source=chatgpt.com))

* **Backpressure & drop policy**

  * On server, maintain per-connection send queue with **high-water marks**; if queue grows, **coalesce** notifications (collapse multiple counters), **sample**, or **drop non-critical** updates. Align with Node stream backpressure concepts. ([Node.js](https://nodejs.org/en/learn/modules/backpressuring-in-streams?utm_source=chatgpt.com))

  * On client, monitor **`bufferedAmount`** to throttle sends; document limits and backoff. ([MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/WebSocket/bufferedAmount?utm_source=chatgpt.com))

* **Reliability semantics**

  * Classify notification classes: **ephemeral** (at-most-once over WS) vs **persisted** (write to DB; WS is a push hint). Route persisted events via Redpanda for replay; ephemeral may use Redis Pub/Sub. ([IBM Developer](https://developer.ibm.com/articles/awb-event-driven-architectures-with-kafka-and-kafka-streams/?utm_source=chatgpt.com))

  * Reconnect strategy with jitter; **resubscribe** channels and fetch missed persisted items via REST on resume. (Combines WS with durable store best practice.) ([WebSocket.org](https://websocket.org/guides/websockets-at-scale/?utm_source=chatgpt.com))

* **Compression & framing**

  * Enable **permessage-deflate**; tune `{client,server}_max_window_bits` and `{no_context_takeover}` to manage CPU/memory, documenting trade-offs. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7692?utm_source=chatgpt.com))

* **Observability & SLOs**

  * Metrics: connections per node, channels per node, fan-out queue depth, **p50/p95/p99 fan-out latency**, message size distribution, drop/coalesce counters, ping RTT. (General WS scale best practices.) ([videosdk.live](https://www.videosdk.live/developer-hub/websocket/websocket-scale?utm_source=chatgpt.com))

  * Logs/traces around connect/auth, subscribe/unsubscribe, backpressure triggers. (General WS scale best practices.) ([videosdk.live](https://www.videosdk.live/developer-hub/websocket/websocket-scale?utm_source=chatgpt.com))

* **Load testing & tuning**

  * Use **Grafana k6 WebSocket** API to simulate *N* connections, subscribe to *M* channels, and broadcast bursts; assert **latency SLOs** and connection stability over **ALB idle timeout**. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/protocols/websockets/?utm_source=chatgpt.com))

  * Run **fan-out stress** (e.g., 10k clients, 100 subs/client, burst publishes) and iterate on partition keys, worker concurrency, and queue thresholds. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/protocols/websockets/?utm_source=chatgpt.com))

* **Prior art & patterns**

  * Study **Slack** RTM fan-out (channel/gateway/presence split) for design cues. ([slack.engineering](https://slack.engineering/real-time-messaging/?utm_source=chatgpt.com))

**exit criteria (Week 33):**

* **WS gateway** live behind **ALB**; connect/auth/subscribe flows documented; **heartbeat** and **reconnect** behaviors verified under ALB idle timeout. ([AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-listeners.html?utm_source=chatgpt.com))

* **Fan-out path** implemented: Redpanda → WS workers → channel routing; optional Redis path gated by config; ordering guarantees defined per channel. ([IBM Developer](https://developer.ibm.com/articles/awb-event-driven-architectures-with-kafka-and-kafka-streams/?utm_source=chatgpt.com))

* **Backpressure policy** enforced with measured thresholds; **drop/coalesce** rules active; dashboards show queue depth and drop counts. ([Node.js](https://nodejs.org/en/learn/modules/backpressuring-in-streams?utm_source=chatgpt.com))

* **Compression** enabled and tuned (RFC 7692 params captured) with before/after bandwidth/CPU metrics. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc7692?utm_source=chatgpt.com))

* **k6 WS tests** in CI with thresholds for **fan-out latency** and **error rate**; results exported to Grafana. ([Grafana Labs](https://grafana.com/docs/k6/latest/using-k6/protocols/websockets/?utm_source=chatgpt.com))

* **Risk notes** recorded: post-upgrade **ALB/WAF nuances** and mitigations (auth at connect \+ per-message ACLs). ([AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/how-elastic-load-balancing-works.html?utm_source=chatgpt.com))

# **Week 34 — Data retention & S3 lifecycle policies**

**week mission/plan:**  
 Define and enforce a **data-retention policy** for all S3 buckets (media originals/derivatives, temporary uploads, logs, inventory/analytics, exports), implement **S3 Lifecycle** transitions/expirations (including **versioned** objects and **delete markers**), clean up **incomplete multipart uploads**, apply **Object Lock** where immutability is required, and wire **monitoring & evidence** via **Storage Lens** and **S3 Inventory**. Include **cross-Region replication** posture and retention alignment for DR buckets. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/best-practice-3.7---implement-data-retention-policies-for-each-class-of-data-in-the-analytics-workload..html?utm_source=chatgpt.com))

**core concepts:**

* **Lifecycle rules:** Use S3 **Lifecycle** to **transition** (e.g., Standard→Intelligent-Tiering/Glacier tiers) and **expire** objects; filter by **prefix** and **tags**; combine with AND. Document cost/behavior notes. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html?utm_source=chatgpt.com))

* **Versioned buckets:** Manage **noncurrent versions** and **expired object delete markers** explicitly to really reclaim space. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html?utm_source=chatgpt.com))

* **Multipart hygiene:** Abort **incomplete multipart uploads** after N days to avoid orphaned parts. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html?utm_source=chatgpt.com))

* **Storage classes:** Pick classes by access profile—**Intelligent-Tiering** for unknown/variable, **Glacier Flexible/Deep Archive** for long-term with minimum storage periods. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html?utm_source=chatgpt.com))

* **Object Lock (WORM):** For immutable logs/evidence, enable **Object Lock** (governance/compliance mode), retention and/or **legal holds**. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html?utm_source=chatgpt.com))

* **Compliance principle:** Align with **storage limitation** (keep personal data no longer than necessary); publish a retention schedule. ([GDPR](https://gdpr-info.eu/art-5-gdpr/?utm_source=chatgpt.com))

* **Replication:** If using **S3 Replication (RTC)** across Regions/accounts, align lifecycle on **both** sides; RTC offers SLA’d replication time. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html?utm_source=chatgpt.com))

* **Visibility:** Use **S3 Storage Lens** for org-wide metrics and **S3 Inventory** for auditable object lists/metadata. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens_basics_metrics_recommendations.html?utm_source=chatgpt.com))

**learning agenda:**

* **Retention matrix (by data class)**

  * Define classes: *media-originals*, *media-derivatives*, *temp-uploads*, *access logs*, *app logs*, *backups/exports*. Map each to **RTO/RPO** & legal needs; set **keep/transition/delete** timelines per class (GDPR storage-limitation principle baseline). ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/analytics-lens/best-practice-3.7---implement-data-retention-policies-for-each-class-of-data-in-the-analytics-workload..html?utm_source=chatgpt.com))

* **Lifecycle rule design**

  * **Filters:** per **prefix** (e.g., `logs/`, `tmp/`) and **tags** (e.g., `class=derivative`, `pii=true`). Use logical AND for tag+prefix scopes. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html?utm_source=chatgpt.com))

  * **Transitions:**

    * Unknown/variable access → **Intelligent-Tiering** (auto-tiering across frequent/IA/rare tiers). ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html?utm_source=chatgpt.com))

    * Long-term archive → **Glacier Flexible Retrieval** / **Deep Archive** with awareness of **90/180-day** minimum storage periods. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/glacier-storage-classes.html?utm_source=chatgpt.com))

  * **Expirations:**

    * Current versions after policy period; **NoncurrentVersionExpiration** for versioned buckets; **ExpiredObjectDeleteMarker** cleanup to remove empty markers. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-configuration-examples.html?utm_source=chatgpt.com))

  * **Multipart:** add **AbortIncompleteMultipartUpload** (e.g., 7 days). ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpu-abort-incomplete-mpu-lifecycle-config.html?utm_source=chatgpt.com))

  * **Ordering/conflicts:** ensure overlapping rules are unambiguous per AWS lifecycle interactions guidance. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html?utm_source=chatgpt.com))

* **Immutability & evidentiary stores**

  * Buckets needing **WORM**: enable **Object Lock** (governance for most, **compliance** for strict regulatory immutability); use **legal holds** for investigations. Note enablement and retention semantics. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html?utm_source=chatgpt.com))

  * (If creating new buckets) enable Object Lock during creation; (where supported) confirm enablement on existing buckets per AWS doc. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-configure.html?utm_source=chatgpt.com))

* **Replication & DR alignment**

  * For DR buckets, enable **S3 Replication** (optionally **RTC** for 15-min SLA) and **mirror lifecycle** so retention/expiration is consistent in both Regions. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html?utm_source=chatgpt.com))

* **Monitoring, evidence & audits**

  * Enable **S3 Storage Lens** (org- or account-level) to track growth, object counts by class, and lifecycle action impact. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens_basics_metrics_recommendations.html?utm_source=chatgpt.com))

  * Configure **S3 Inventory** (daily/weekly) exporting to a reporting bucket for **evidence** of retention conformance; include fields like size, storage class, noncurrent status. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-inventory.html?utm_source=chatgpt.com))

  * Monitor lifecycle operations per AWS guidance (CloudWatch/notifications) to verify transitions/expirations. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html?utm_source=chatgpt.com))

* **Operational notes**

  * Educate teams on **minimum storage duration** charges for Glacier classes and **per-request** costs for lifecycle transitions. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/archival-storage.html?utm_source=chatgpt.com))

  * For privacy: document **erasure timelines** and time-boxed IDs to meet storage-limitation expectations. ([gdpr-text.com](https://gdpr-text.com/en/read/article-5/?utm_source=chatgpt.com))

**exit criteria (Week 34):**

* **Published retention matrix** (per data class) aligned to **storage limitation** and business needs. ([GDPR](https://gdpr-info.eu/art-5-gdpr/?utm_source=chatgpt.com))

* **Lifecycle policies** deployed to all buckets: transitions (Intelligent-Tiering/Glacier), expirations (current & noncurrent), **delete-marker cleanup**, and **multipart abort** rules. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intelligent-tiering-overview.html?utm_source=chatgpt.com))

* **Object Lock** enabled and tested on designated buckets (governance/compliance/holds), with documented retention defaults. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html?utm_source=chatgpt.com))

* **Replication posture** documented and validated (S3 **RTC** where required) with **mirrored lifecycle** in DR Region. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html?utm_source=chatgpt.com))

* **Evidence & monitoring** operational: **Storage Lens** dashboards live; **S3 Inventory** reports land on schedule; lifecycle action monitoring enabled. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage_lens_basics_metrics_recommendations.html?utm_source=chatgpt.com))

# **Week 35 — Perf campaign (p95/p99 targets; cache hit-rate)**

**week mission/plan:**  
 Drive a focused **performance campaign**: set **per-endpoint p95/p99 latency SLOs** and **cache hit-rate targets**, instrument true percentiles (histograms, OTel), baseline and hunt regressions, and ship **tail-latency mitigations** plus **cache effectiveness** improvements (stampede controls, TTL/eviction tuning). Produce dashboards, runbooks, and a before/after report tied to SLOs. ([Google SRE](https://sre.google/workbook/implementing-slos/?utm_source=chatgpt.com))

**core concepts:**

* **Tail matters:** Small slowdowns at large fan-out explode end-to-end latency—optimize **p95/p99**, not averages. Build **tail-tolerance** into services. ([Barroso](https://www.barroso.org/publications/TheTailAtScale.pdf?utm_source=chatgpt.com))

* **Measure percentiles correctly:** Use **histograms** (Prometheus/OTel **exponential histograms**) for aggregatable p95/p99; avoid summary-quantile blind spots. Beware **coordinated omission** in load tests. ([Prometheus](https://prometheus.io/docs/practices/histograms/?utm_source=chatgpt.com))

* **SLO framing:** Define SLIs \+ multi-threshold SLOs (e.g., p90 and p99) to capture typical and long-tail user experience. Tie error-budget policy to SLO breaches. ([Google SRE](https://sre.google/sre-book/service-level-objectives/?utm_source=chatgpt.com))

* **Cache effectiveness:** Track **request hit ratio** and **byte hit ratio**; improve with correct **cache-aside** usage and directives. ([Cloudflare](https://www.cloudflare.com/learning/cdn/what-is-a-cache-hit-ratio/?utm_source=chatgpt.com))

* **Stampede control:** Use **stale-while-revalidate** \+ **request coalescing** to prevent dogpile on expiry. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc5861?utm_source=chatgpt.com))

* **Eviction & TTLs:** Tune Redis **LFU/LRU** eviction and memory caps; align TTLs with freshness needs to raise hit-rate without staleness surprises. ([Redis](https://redis.io/docs/latest/develop/reference/eviction/?utm_source=chatgpt.com))

**learning agenda:**

* **Targets & baselines**

  * Pick **per-surface SLOs** (e.g., `GET /timeline`: p95 ≤ X ms, p99 ≤ Y ms, error rate ≤ Z%) using last 30 days and product expectations; approve with owners. ([Google SRE](https://sre.google/workbook/implementing-slos/?utm_source=chatgpt.com))

  * Baseline **p50/p95/p99** via **OTel→Prometheus** histograms (seconds), not averages; enable **native/exponential histograms** for high dynamic range. ([OpenTelemetry](https://opentelemetry.io/docs/specs/otel/metrics/data-model/?utm_source=chatgpt.com))

  * Confirm Prometheus **histogram vs summary** trade-offs and standardize on histograms for aggregation. ([Prometheus](https://prometheus.io/docs/practices/histograms/?utm_source=chatgpt.com))

* **Instrumentation & dashboards**

  * Ensure every endpoint emits `http.server.request.duration` (histogram), request rate, and error ratio; panel p95/p99 and tail-spread. (OTel HTTP semconv \+ Prom histograms.) ([Prometheus](https://prometheus.io/docs/practices/histograms/?utm_source=chatgpt.com))

  * Add **tail drill-downs**: exemplars to slow traces; per-dependency (DB/queue) latency slices. (OTel/Prom best practice.) ([OpenTelemetry](https://opentelemetry.io/docs/specs/otel/metrics/data-model/?utm_source=chatgpt.com))

* **Load testing method**

  * Use **open-model** generators (constant/ramping arrival rate) to avoid coordinated omission; validate at SLO RPS and headroom. (k6 guidance \+ latency pitfalls.) ([Prometheus](https://prometheus.io/docs/practices/histograms/?utm_source=chatgpt.com))

* **Tail-latency mitigations**

  * Remove N+1s, add **timeouts/budgets** on subcalls, and reduce **variance** in hot paths (parallelize independent calls; precompute counters). (Tail-tolerant patterns.) ([Google Research](https://research.google/pubs/the-tail-at-scale/?utm_source=chatgpt.com))

* **Cache plan**

  * **Instrument cache SLIs**: request/byte **hit ratio**, miss reasons, evictions, stampede/coalesced counts. Formalize formulas per CDN industry docs. ([Cloudflare](https://www.cloudflare.com/learning/cdn/what-is-a-cache-hit-ratio/?utm_source=chatgpt.com))

  * Enforce **cache-aside** for read-mostly data (timeline slices, user profiles). Add **stale-while-revalidate** where acceptable to hide revalidation latency. ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/patterns/cache-aside?utm_source=chatgpt.com))

  * Implement **request coalescing/dedup** so one producer populates a cold key while others await; document locking scope. (Reddit/Vercel patterns.) ([Reddit](https://www.reddit.com/r/RedditEng/comments/obqtfm/solving_the_three_stooges_problem/?utm_source=chatgpt.com))

  * Tune Redis **eviction policy** (prefer **LFU** for skewed keys) and memory; monitor evictions vs. hit-rate. ([AWS Documentation](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/evictions.html?utm_source=chatgpt.com))

* **Headers & freshness**

  * Standardize `Cache-Control` directives (`max-age`, `stale-while-revalidate`, `stale-if-error`) where safe; verify client/CDN support. ([MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cache-Control?utm_source=chatgpt.com))

* **Review loops**

  * Weekly perf review: rank endpoints by **tail pain** (p99 x traffic) and by **cache opportunity** (miss volume). Convert top 5 into work items with measurable deltas.

**exit criteria (Week 35):**

* **SLOs published** per key endpoints (p95/p99 & error rate) with histogram-based SLIs and dashboards; alert thresholds tied to error budget. ([Google SRE](https://sre.google/workbook/implementing-slos/?utm_source=chatgpt.com))

* **Tail improvements demonstrated**: compared to baseline, p99 improved on ≥3 highest-traffic endpoints; supporting traces show removed outliers. (Tail-tolerance techniques.) ([Google Research](https://research.google/pubs/the-tail-at-scale/?utm_source=chatgpt.com))

* **Cache effectiveness up**: request and byte **hit ratios** increased with clear attribution (SwR, coalescing, TTL/eviction tuning); stampede metrics declining. ([Cloudflare](https://www.cloudflare.com/learning/cdn/what-is-a-cache-hit-ratio/?utm_source=chatgpt.com))

* **Load tests** (open-model) at target RPS pass with percentile SLOs; methodology documented to avoid **coordinated omission**. ([Google Groups](https://groups.google.com/g/mechanical-sympathy/c/icNZJejUHfE/m/BfDekfBEs_sJ?utm_source=chatgpt.com))

* **Runbooks**: “Tail-latency triage,” “Cache stampede response,” and “SLO breach → rollback/mitigation” finalized and linked from dashboards.

# **Week 36 — Security pass (ASVS checklist sweep) (OWASP Foundation)**

**week mission/plan:**  
 Execute a full **OWASP ASVS v5.0.0** verification sweep across Veltr services: select target **assurance level (L2 baseline, L3 for auth/session)**, build a **control register** from ASVS 5 identifiers, map each control to tests (unit/integration/DAST), run **targeted WSTG tests**, check **OWASP API Top 10 (2023)** risks, and remediate/prioritize findings. Bake in **secure headers**, **JWT/Session hardening**, **SSRF guardrails**, **secrets management**, and **security logging**. Automate **SCA** and **DAST** in CI and publish a signed **security report** with evidence. ([GitHub](https://github.com/OWASP/ASVS/tree/v5.0.0))

**core concepts:**

* **ASVS 5.0.0 scope & levels**: use ASVS as the authoritative control set; L2 for most apps, L3 for critical flows (auth/session/crypto). ([GitHub](https://github.com/OWASP/ASVS/tree/v5.0.0))

* **ASVS↔Cheat-Sheets mapping**: leverage the official **Index ASVS** to pull precise remediation guidance per section. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/IndexASVS.html?utm_source=chatgpt.com))

* **Web testing methodology**: apply **OWASP WSTG** techniques (latest) to verify controls pragmatically. ([OWASP Foundation](https://owasp.org/www-project-web-security-testing-guide/latest/?utm_source=chatgpt.com))

* **API risk lens**: validate against **OWASP API Top 10 (2023)** (BOLA/BOPLA, broken auth, unrestricted consumption, etc.). ([OWASP Foundation](https://owasp.org/API-Security/editions/2023/en/0x00-header/?utm_source=chatgpt.com))

* **JWT & session security**: follow OWASP **JWT guidance** and WSTG JWT tests. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Secure headers**: HSTS, CSP, X-Content-Type-Options, Referrer-Policy, Permissions-Policy. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Secrets & key management**: centralized storage, rotation, least privilege. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html?utm_source=chatgpt.com))

* **SSRF defenses**: strict egress policies, URL allow-lists, metadata protections. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Node.js hardening**: Node/npm security and Docker image hygiene. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Automation**: **SCA** with OWASP Dependency-Check (where applicable) and **DAST** with OWASP **ZAP** (baseline \+ targeted). ([OWASP Foundation](https://owasp.org/www-project-dependency-check/?utm_source=chatgpt.com))

**learning agenda:**

* **1\) Set assurance scope**

  * Declare **ASVS L2** baseline for all services; elevate **auth/session/crypto** controls to **L3**. Record rationale in the register. ([OWASP Developer Guide](https://devguide.owasp.org/en/03-requirements/05-asvs/?utm_source=chatgpt.com))

* **2\) Build the control register**

  * Pull **ASVS 5.0.0 CSV**/IDs (e.g., `1.11.3` format), import to a sheet, add columns: *Service*, *Evidence*, *Test Type*, *Status*, *Risk*. ([GitHub](https://github.com/OWASP/ASVS/tree/v5.0.0))

  * For each ASVS area, attach the mapped **Cheat Sheets** via **Index ASVS**. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/IndexASVS.html?utm_source=chatgpt.com))

* **3\) Authentication & session (L3)**

  * Verify password storage & policies (Argon2id), MFA readiness, session lifecycle, refresh rotation, token invalidation. Use **Password/Crypto** cheat sheets \+ **JWT tests**. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html?utm_source=chatgpt.com))

* **4\) Access control & APIs**

  * Validate object/field/functional authorization (BOLA/BOPLA/BFLA); design consistent **deny-by-default** checks and ID scoping. Cross-check against **API Top 10 (2023)**. ([OWASP Foundation](https://owasp.org/API-Security/editions/2023/en/0x00-header/?utm_source=chatgpt.com))

* **5\) Input handling & encoding**

  * Centralize validation/encoding; ensure parameterized DB access; document unsafe sinks. (Use ASVS \+ related sheets via Index.) ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/IndexASVS.html?utm_source=chatgpt.com))

* **6\) Transport/crypto & headers**

  * Enforce TLS config and **security headers** (HSTS, CSP, etc.), measure header coverage in staging. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html?utm_source=chatgpt.com))

* **7\) Secrets & key management**

  * Inventory all secrets, move to managed store; define rotation, scoping, and access audit. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html?utm_source=chatgpt.com))

* **8\) SSRF protections**

  * Lock down egress from services, implement URL parsing/allow-lists for webhooks/fetchers, block cloud metadata access. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html?utm_source=chatgpt.com))

* **9\) Logging & privacy**

  * Adopt **Logging** \+ **Logging Vocabulary** cheat sheets: no secrets/PII in logs; high-value event taxonomy. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html?utm_source=chatgpt.com))

* **10\) Platform hardening (Node.js & containers)**

  * Apply **Node.js** and **npm** checklists; enforce Docker best practices for Node images. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Nodejs_Security_Cheat_Sheet.html?utm_source=chatgpt.com))

* **11\) Automate testing**

  * **SCA**: integrate **Dependency-Check** (and/or ecosystem SCA) into CI; publish SBOM \+ CVE report. ([OWASP Foundation](https://owasp.org/www-project-dependency-check/?utm_source=chatgpt.com))

  * **DAST**: run **ZAP** baseline and targeted scans in CI at preview/staging; attach HTML reports to builds. ([ZAP](https://www.zaproxy.org/?utm_source=chatgpt.com))

* **12\) Evidence & reporting**

  * For every ASVS control: link **test evidence** (logs, headers snapshot, ZAP/SCA reports) and set remediation tickets with priority.

**exit criteria (Week 36):**

* **ASVS 5.0.0 control register** complete with **L2/L3** scoping and mapped Cheat Sheets; ≥95% controls assessed, gaps ticketed with owners/dates. ([GitHub](https://github.com/OWASP/ASVS/tree/v5.0.0))

* **API Top 10 (2023) review** completed with proofs (BOLA/BOPLA tests) and fixes planned/merged for criticals. ([OWASP Foundation](https://owasp.org/API-Security/editions/2023/en/0x00-header/?utm_source=chatgpt.com))

* **Security headers** enabled and verified across gateways (HSTS/CSP/etc.); **JWT/session** tests pass per WSTG guidance. ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html?utm_source=chatgpt.com))

* **Secrets/SSRF posture** documented and enforced (store, rotation, egress controls, metadata protection). ([OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html?utm_source=chatgpt.com))

* **CI security**: **SCA (Dependency-Check)** and **DAST (ZAP)** jobs green with artifacts published; baseline established for ongoing gates. ([OWASP Foundation](https://owasp.org/www-project-dependency-check/?utm_source=chatgpt.com))

# **Week 37 — Observability v2 (trace sampling, log enrichment) (OpenTelemetry)**

**week mission/plan:**  
 Roll out a **two-tier tracing strategy**—**Head sampling** in SDKs (ParentBased \+ TraceIdRatio) and **Tail sampling** in the Collector (keep errors/slow traces, sample by attributes)—and implement **log enrichment & correlation** so every log carries `trace_id`/`span_id`, rich **resource attributes** (service, version, k8s), and redaction rules. Wire **Grafana correlations** (logs⇄traces), tune **cost/coverage** with dashboards, and document a **sampling & logging runbook**. ([OpenTelemetry](https://opentelemetry.io/docs/concepts/sampling/?utm_source=chatgpt.com))

**core concepts:**

* **Head vs Tail sampling:** Head (SDK) makes early, deterministic decisions (e.g., `traceidratio`, ParentBased); Tail (Collector) samples after seeing the whole trace—ideal to **always keep error/slow traces** or traces matching policies. Use both to balance **cost vs signal**. ([OpenTelemetry](https://opentelemetry.io/docs/concepts/sampling/?utm_source=chatgpt.com))

* **Parent-based semantics:** Respect upstream sampling with **ParentBased** so child spans follow the parent’s decision; combine with a root sampler (TraceIdRatio). ([OpenTelemetry](https://opentelemetry.io/docs/specs/otel/trace/sdk/?utm_source=chatgpt.com))

* **Tail-sampling policies:** Collector **`tailsamplingprocessor`** supports policy-based keep/drop (errors, latency, attribute match, service/route buckets). ([GitHub](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor?utm_source=chatgpt.com))

* **Trace context & correlation:** **W3C Trace Context** (`traceparent`, `tracestate`) must flow across services; logs should include **`TraceId`/`SpanId`** per the OTel **Logs Data Model** to enable click-through **logs⇄traces**. ([W3C](https://www.w3.org/TR/trace-context/?utm_source=chatgpt.com))

* **Log enrichment:** Use the Collector **attributes/transform** processors to add resource/k8s attributes, normalize fields, and **redact sensitive data** before export. ([OpenTelemetry](https://opentelemetry.io/docs/collector/transforming-telemetry/?utm_source=chatgpt.com))

* **Pipelines & backends:** Standardize on **OTLP** for traces/metrics/logs; configure Grafana **log⇄trace correlations** (Tempo↔Loki) so percentiles and exemplars jump to traces, and traces pivot to logs. ([OpenTelemetry](https://opentelemetry.io/docs/specs/otlp/?utm_source=chatgpt.com))

* **Node logging integration:** Use **OTel-aware Pino instrumentation** to inject trace context into logs automatically (no fragile regex). ([npm](https://www.npmjs.com/package/%40opentelemetry/instrumentation-pino?utm_source=chatgpt.com))

**learning agenda:**

* **A) Head sampling (SDK) policy**

  * Set per-service defaults: **ParentBased(TraceIdRatio)** with env overrides (e.g., `OTEL_TRACES_SAMPLER=traceidratio`, `OTEL_TRACES_SAMPLER_ARG=0.1`). Define higher ratios for low-traffic services; 100% for canaries. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/sampling/?utm_source=chatgpt.com))

  * Confirm span semantics and HTTP conventions remain intact for sampled spans (semconv alignment). ([OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/http/?utm_source=chatgpt.com))

* **B) Tail sampling (Collector) policy**

  * Enable **`tailsamplingprocessor`** with policies: **always keep** traces with `status=ERROR`; **keep** top-latency percentiles; **boost** newly deployed `service.version`; **sample** high-volume routes to fixed budgets. Document expected keep rates. ([GitHub](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor?utm_source=chatgpt.com))

  * Validate that upstream SDKs don’t pre-drop (ParentBased respects incoming sampled parents). ([OpenTelemetry](https://opentelemetry.io/docs/languages/go/sampling/?utm_source=chatgpt.com))

* **C) Log enrichment & hygiene**

  * Ingest app logs via OTLP and Collector; ensure each log record includes **`trace_id`/`span_id`** per OTel logs model; correlate automatically in backend. ([OpenTelemetry](https://opentelemetry.io/docs/concepts/signals/logs/?utm_source=chatgpt.com))

  * Add **resource attributes**: `service.name`, `service.version`, `service.namespace`, plus **k8s** (`k8s.cluster.name`, `k8s.namespace.name`, `k8s.pod.name`, `k8s.container.name`) via k8s attributes processor for uniform correlation across signals. ([OpenTelemetry](https://opentelemetry.io/docs/concepts/resources/?utm_source=chatgpt.com))

  * Apply **attributes/transform processors** to normalize keys, drop PII, and redact secrets; document rules. ([GitHub](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/processor/attributesprocessor/README.md?plain=1&utm_source=chatgpt.com))

  * Instrument Node with **@opentelemetry/instrumentation-pino** so Pino logs carry correlation IDs without manual glue. ([npm](https://www.npmjs.com/package/%40opentelemetry/instrumentation-pino?utm_source=chatgpt.com))

* **D) Correlations & UX**

  * Configure Grafana **trace↔log correlations** (Tempo ↔ Loki) so logs show “View trace” by `trace_id`, and traces show “Related logs.” Verify with sample flows. ([Grafana Labs](https://grafana.com/docs/grafana/latest/datasources/tempo/traces-in-grafana/trace-correlations/?utm_source=chatgpt.com))

  * Ensure HTTP semantic metric `http.server.request.duration` histograms still expose exemplars to traces for tail hunts. ([OpenTelemetry](https://opentelemetry.io/docs/specs/semconv/http/http-metrics/?utm_source=chatgpt.com))

* **E) Cost & coverage dashboards**

  * Build panels for **kept vs total traces**, **policy hits** (error, latency, attribute), **per-service sampling rate**, **log volume by severity**, and **redaction counters**. (Collector transform/attributes \+ backend.) ([OpenTelemetry](https://opentelemetry.io/docs/collector/transforming-telemetry/?utm_source=chatgpt.com))

  * Review monthly to adjust **TraceIdRatio** per service and tail policies to stay within budget while maintaining SLO visibility. ([Goutham City](https://www.gouthamve.dev/sampling-at-scale-with-opentelemetry/?utm_source=chatgpt.com))

* **F) Compliance & transport**

  * Standardize **OTLP** endpoints for all signals; confirm encryption in transit and retention in line with Week 34’s lifecycle. ([OpenTelemetry](https://opentelemetry.io/docs/specs/otlp/?utm_source=chatgpt.com))

* **G) Validation drills**

  * Inject synthetic errors/slowdowns; confirm **tail policies** keep those traces; verify logs show correct `trace_id`/`span_id` and resource context end-to-end. ([OpenTelemetry](https://opentelemetry.io/docs/languages/dotnet/logs/correlation/?utm_source=chatgpt.com))

**exit criteria (Week 37):**

* **Head sampling** active (ParentBased \+ TraceIdRatio) with documented per-service ratios; upstream sampled parents are honored. ([OpenTelemetry](https://opentelemetry.io/docs/languages/js/sampling/?utm_source=chatgpt.com))

* **Tail sampling** live in Collector with policies for **errors**, **latency**, and **attribute-based boosts**; dashboards show **kept-rate** and **policy hit** counts. ([GitHub](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor?utm_source=chatgpt.com))

* **Logs correlated**: every log includes **`trace_id`/`span_id`** (OTel Logs Data Model); Grafana **logs⇄traces** correlation works from both sides. ([OpenTelemetry](https://opentelemetry.io/docs/specs/otel/logs/data-model/?utm_source=chatgpt.com))

* **Enrichment in place**: resource & k8s attributes added uniformly across logs/traces/metrics; **redaction** rules operational in Collector. ([OpenTelemetry](https://opentelemetry.io/docs/concepts/resources/?utm_source=chatgpt.com))

* **Runbook & guardrails**: sampling matrix, cost targets, and change procedure published; OTLP endpoints standardized; validation drill evidence recorded. ([OpenTelemetry](https://opentelemetry.io/docs/specs/otlp/?utm_source=chatgpt.com))

# **Week 38 — Multi-environment promotions (staging → prod)**

**week mission/plan:**  
 Stand up a **repeatable, auditable promotion flow** that moves an already-built, **immutable artifact** from **staging → production** via **GitOps**: environment-specific manifests live in a **config repo** (separate from app code), promotion happens by **PR that bumps the image *digest*** (not a mutable tag), is **gated** by checks (e2e \+ health \+ SLSA provenance verification), and is executed with **progressive delivery** (blue/green or canary) and an optional **manual approval** before full cutover. ([Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/?utm_source=chatgpt.com))

**core concepts:**

* **GitOps environment modeling:** Keep deployment config in a **separate repo**; represent environments by **folders** (e.g., `envs/staging`, `envs/prod`) so promotion is a file change (copy/bump digest) rather than a rebuild. Tools like Argo CD/ApplicationSet or Flux track these folders. ([Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/?utm_source=chatgpt.com))

* **Artifact immutability & digest pinning:** Deploy **by digest** to guarantee the exact image (no “tag drift”); promotion copies the **same digest** from staging to prod. ([Docker Documentation](https://docs.docker.com/dhi/core-concepts/digests/?utm_source=chatgpt.com))

* **Image update automation:** Use **Flux ImageUpdateAutomation** (or equivalent) to raise PRs that bump image digests; wire policies to stage → prod upon gate success. ([fluxcd.io](https://fluxcd.io/flux/components/image/imageupdateautomations/?utm_source=chatgpt.com))

* **Progressive delivery during promotion:** Roll prod via **Argo Rollouts** strategies (**canary/blue-green**) to limit blast radius and auto-abort on bad metrics. ([Argo Rollouts](https://argo-rollouts.readthedocs.io/?utm_source=chatgpt.com))

* **Approvals & release controls:** Insert a **manual approval** before prod to satisfy change control; integrate SNS/notifications and rollback-on-alarm where applicable. ([AWS Documentation](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals-action-add.html?utm_source=chatgpt.com))

* **Supply-chain gate (SLSA):** Verify **SLSA provenance**/attestations for the artifact at promotion time; fail the promotion if provenance is missing/invalid. ([SLSA](https://slsa.dev/spec/latest/levels?utm_source=chatgpt.com))

**learning agenda:**

* **Promotion topology (repos & branches)**

  * Create/configure a **config repo** with `envs/staging/` and `envs/prod/` kustomizations/Helm values; Argo CD/Flux watches these paths. Prefer **folders over branches** for environments to keep history and diffs simple. ([Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/?utm_source=chatgpt.com))

* **Staging auto-update; prod gated**

  * Enable **Flux ImageUpdateAutomation** (or equivalent) to auto-bump **staging** to the newest digest that passed CI. For **prod**, require a **PR** (digest bump copied from staging) and run promotion checks. ([fluxcd.io](https://fluxcd.io/flux/components/image/imageupdateautomations/?utm_source=chatgpt.com))

* **Digest-only deployments**

  * Enforce **digest pinning** in manifests (`image: repo@sha256:…`), not tags. Document why digests prevent drift and ensure reproducibility across envs. ([Docker Documentation](https://docs.docker.com/dhi/core-concepts/digests/?utm_source=chatgpt.com))

* **Supply-chain verification gate**

  * In the promotion workflow, **verify SLSA provenance** (e.g., in the deploy stage): confirm the image digest matches a signed build attestation from the trusted CI; block if missing/invalid. ([SLSA](https://slsa.dev/spec/latest/levels?utm_source=chatgpt.com))

* **Progressive delivery plan**

  * Wire **Argo Rollouts** to the prod app for **canary or blue/green** traffic shifting; define success metrics/analysis and automatic rollback on failure. ([Argo Rollouts](https://argo-rollouts.readthedocs.io/?utm_source=chatgpt.com))

* **Approval & notifications**

  * If using AWS pipelines, add a **CodePipeline manual approval** step for prod with SNS notifications and documented approvers. ([AWS Documentation](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals-action-add.html?utm_source=chatgpt.com))

* **GitOps promotion UX**

  * Adopt a simple **“copy/bump digest from staging → prod”** PR workflow (single commit that updates image digests/values files). Keep prod **auto-sync OFF** until approval, then merge to trigger deploy. (Argo/Flux GitOps promotion patterns.) ([Codefresh](https://codefresh.io/blog/how-to-model-your-gitops-environments-and-promote-releases-between-them/?utm_source=chatgpt.com))

* **Registry/“promotion” mechanics**

  * If your registry enforces lanes, use **promotion APIs/retagging** to copy the same digest into a prod repo lane (Artifactory/ECR), then reference that **prod digest** in manifests. ([JFrog](https://jfrog.com/help/r/jfrog-artifactory-documentation/promote-docker-images?utm_source=chatgpt.com))

* **Runbooks & evidence**

  * Produce **release notes** (commit range, SBOM link, provenance evidence), **rollback steps**, and link to **Rollouts/ALB** dashboards. (General GitOps \+ progressive delivery good practice.) ([akuity.io](https://akuity.io/blog/automating-blue-green-and-canary-deployments-with-argo-rollouts?utm_source=chatgpt.com))

**exit criteria (Week 38):**

* **Config repo** in place with **env folders**; Argo CD/Flux apps point to `staging/` and `prod/`. Promotion is a **PR that bumps digests**—no rebuilds. ([Argo CD](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/?utm_source=chatgpt.com))

* **Staging auto-promotes** via **ImageUpdateAutomation**; **prod** PR requires **SLSA provenance verification** and **progressive delivery** rollout. ([fluxcd.io](https://fluxcd.io/flux/components/image/imageupdateautomations/?utm_source=chatgpt.com))

* **Manual approval** enforced before prod, with alerts; failed health/metrics **auto-rollback**. ([AWS Documentation](https://docs.aws.amazon.com/codepipeline/latest/userguide/approvals-action-add.html?utm_source=chatgpt.com))

* **All prod manifests pinned to image digests**; policy documented and checked in CI. ([Docker Documentation](https://docs.docker.com/dhi/core-concepts/digests/?utm_source=chatgpt.com))

* **Promotion runbook** (steps, approvers, metrics to watch, rollback) and **audit trail** (PR \+ checks \+ provenance) captured for each release. ([Google Cloud](https://cloud.google.com/software-supply-chain-security/docs/safeguard-deploys?utm_source=chatgpt.com))

# **Week 39 — Feature toggles & migrations without downtime**

**week mission/plan:**  
 Stand up a **standards-based feature flag layer** (OpenFeature) with flag taxonomy, governance, and rollout controls, and pair it with a **zero-downtime migration playbook** (expand/contract) for PostgreSQL. Deliver: flag types/ownership/lifecycle, dark-launch and canary patterns, kill-switches, **branch-by-abstraction** guidance, and a Postgres runbook covering **CONCURRENT** indexes, **NOT VALID → VALIDATE** constraints, and safe defaults—plus **lock/statement timeout** policies and rollback drills. ([openfeature.dev](https://openfeature.dev/?utm_source=chatgpt.com))

**core concepts:**

* **Feature flags (a.k.a. toggles):** Control code paths at runtime to decouple deploy from release; classify flags (release, experiment, ops, permission) and manage their debt. ([martinfowler.com](https://martinfowler.com/bliki/FeatureFlag.html?utm_source=chatgpt.com))

* **OpenFeature standard:** Vendor-agnostic API/SDKs for flag evaluation and portability; CNCF-incubating project. ([openfeature.dev](https://openfeature.dev/?utm_source=chatgpt.com))

* **Dark launching & gradual exposure:** Release to small cohorts, ramp percentages/segments, and maintain kill-switches for safety. ([LaunchDarkly](https://launchdarkly.com/blog/guide-to-dark-launching/?utm_source=chatgpt.com))

* **Branch by abstraction:** Hide new implementations behind an interface and flip via flags—supports large changes without long-lived branches. ([AWS Documentation](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-decomposing-monoliths/branch-by-abstraction.html?utm_source=chatgpt.com))

* **Expand/contract (parallel change):** Make **additive** changes first, migrate data, then remove old paths—foundation for zero-downtime schema/interface changes. ([martinfowler.com](https://martinfowler.com/bliki/ParallelChange.html?utm_source=chatgpt.com))

* **PostgreSQL online techniques:**

  * **CREATE INDEX CONCURRENTLY** to avoid blocking writes. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-createindex.html?utm_source=chatgpt.com))

  * **Add column with constant DEFAULT** is non-rewriting since PG 11\. ([EDB](https://www.enterprisedb.com/blog/adding-new-table-columns-default-values-postgresql-11?utm_source=chatgpt.com))

  * Add constraints **NOT VALID** and later **VALIDATE CONSTRAINT** to defer full scans and heavy locks. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-altertable.html?utm_source=chatgpt.com))

  * Use **lock\_timeout/statement\_timeout** and split DDL to avoid long stalls. ([GoCardless](https://gocardless.com/blog/zero-downtime-postgres-migrations-the-hard-parts/?utm_source=chatgpt.com))

**learning agenda:**

* **A) Flag platform & governance (OpenFeature)**

  * Adopt **OpenFeature** SDKs and define providers; document **flag taxonomy** (release/experiment/ops/permission) and **ownership/expiry** rules to curb debt. ([openfeature.dev](https://openfeature.dev/?utm_source=chatgpt.com))

  * Codify **flag lifecycle** (create → target → ramp → 100% → **remove**); add debt reports and cleanup SOPs. ([LaunchDarkly](https://launchdarkly.com/blog/release-management-flags-best-practices/?utm_source=chatgpt.com))

  * Require **audit logs** and surface flag metadata in logs/traces for post-mortems. (Aligns with ops-flag best practices.) ([LaunchDarkly](https://launchdarkly.com/blog/what-are-feature-flags/?utm_source=chatgpt.com))

* **B) Release patterns**

  * **Dark launch**: ship latent code behind flags; ramp cohorts/percentages; maintain instant **kill-switches**. ([LaunchDarkly](https://launchdarkly.com/blog/guide-to-dark-launching/?utm_source=chatgpt.com))

  * **Branch-by-abstraction**: introduce a façade, dual-implementations behind it, and flip via flag when parity is proven. ([AWS Documentation](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-decomposing-monoliths/branch-by-abstraction.html?utm_source=chatgpt.com))

* **C) Zero-downtime DB playbook (Postgres)**

  * **Indexes:** always use **`CREATE INDEX CONCURRENTLY`**; verify readiness before switching queries to rely on the new index. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-createindex.html?utm_source=chatgpt.com))

  * **Columns:** add with **constant DEFAULT** (PG 11+ non-rewriting) and nullable first; backfill separately; enforce NOT NULL only after validation. ([EDB](https://www.enterprisedb.com/blog/adding-new-table-columns-default-values-postgresql-11?utm_source=chatgpt.com))

  * **Constraints:** add **`NOT VALID`**, enforce on new writes, then **`VALIDATE CONSTRAINT`** to check historic rows with lighter locks. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-altertable.html?utm_source=chatgpt.com))

  * **Risk controls:** set **`lock_timeout`** and **`statement_timeout`** in migration jobs; abort safely instead of stalling production. ([GoCardless](https://gocardless.com/blog/zero-downtime-postgres-migrations-the-hard-parts/?utm_source=chatgpt.com))

  * **Migrate with flags:** for breaking changes (renames/splits), **dual-write** behind a flag, backfill, **dual-read & compare**, then switch reads and retire legacy. (Pattern per expand/contract \+ vendor guidance.) ([martinfowler.com](https://martinfowler.com/bliki/ParallelChange.html?utm_source=chatgpt.com))

  * Reference large-scale guides (GitLab) for operations that *seem* to need downtime and how to avoid it. ([GitLab Docs](https://docs.gitlab.com/development/database/avoiding_downtime_in_migrations/?utm_source=chatgpt.com))

* **D) Rollout & rollback mechanics**

  * Define **ramp schedule** (e.g., 1% → 5% → 25% → 50% → 100%) with automated rollback on error/latency alarms; flags act as **circuit breakers** for features and data paths. ([LaunchDarkly](https://launchdarkly.com/blog/what-are-feature-flags/?utm_source=chatgpt.com))

  * Pair app rollout with **schema expand/contract** steps and validation gates at each phase. ([martinfowler.com](https://martinfowler.com/bliki/ParallelChange.html?utm_source=chatgpt.com))

* **E) Drills & evidence**

  * Run **tabletop \+ live drills**: toggle a bad feature off instantly; perform a **NOT VALID → VALIDATE** constraint add under load; simulate index builds with **CONCURRENTLY**; record timings and locks hit. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-createindex.html?utm_source=chatgpt.com))

**exit criteria (Week 39):**

* **OpenFeature-based flag layer** live with taxonomy, ownership, TTLs, audits, and dashboards; **dark-launch and kill-switch** patterns documented. ([openfeature.dev](https://openfeature.dev/?utm_source=chatgpt.com))

* **Branch-by-abstraction** guide published; at least one subsystem behind an abstraction toggled in staging. ([AWS Documentation](https://docs.aws.amazon.com/prescriptive-guidance/latest/modernization-decomposing-monoliths/branch-by-abstraction.html?utm_source=chatgpt.com))

* **Postgres runbook** finalized: **CONCURRENT indexes**, **NOT VALID → VALIDATE** constraints, **PG 11 default** behavior, and **timeouts**—with example sequences and lock expectations. ([PostgreSQL](https://www.postgresql.org/docs/current/sql-createindex.html?utm_source=chatgpt.com))

* **Migration rehearsal** completed for one breaking change using **expand/contract** with dual-write/read and flag-controlled cutover; rollback verified. ([martinfowler.com](https://martinfowler.com/bliki/ParallelChange.html?utm_source=chatgpt.com))

* **Debt controls** in place: stale-flag reports and removal SOPs enforced to prevent toggle sprawl. ([docs.getunleash.io](https://docs.getunleash.io/reference/technical-debt?utm_source=chatgpt.com))

# **Week 40: Production hardening (WAF, rate-limit policies review)**

**week mission/plan:**  
 Harden Veltr’s public edge with AWS WAF (on ALB and, if used, CloudFront), enable managed rule groups, tune rate-based rules with custom keys, add bot/ATO protections where justified, wire full WAF logging \+ dashboards, and align application-level throttling (429/`Retry-After` \+ RateLimit headers) with business quotas. Validate with drills and rollback paths. ([AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-integrations.html?utm_source=chatgpt.com))

**core concepts:**

* **WAF placement & association**: ALB integration, fail-open option, and resource association rules; CloudFront edge option if in front. ([AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-integrations.html?utm_source=chatgpt.com))

* **Managed protections**: AWS Managed Rules baseline; scope-down statements to reduce cost/FPs; Security Automations reference. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-list.html?utm_source=chatgpt.com))

* **Rate-based rules**: per-IP and **custom keys** (headers/cookies/method/args) for granular limits (e.g., `/login`, `/signup`). ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html?utm_source=chatgpt.com))

* **Bot & fraud controls**: Bot Control (Common/Targeted, optional ML), ATP (Account Takeover Prevention), ACFP (Account Creation Fraud Prevention), plus **CAPTCHA/Challenge** actions. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-bot-control.html?utm_source=chatgpt.com))

* **Shield Advanced interplay**: automatic L7 mitigation with WAF rate-based rules during events. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-app-layer-protections.html?utm_source=chatgpt.com))

* **Testing & tuning**: count-mode rollout, staging→prod promotion, false-positive review with logs/metrics. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing.html?utm_source=chatgpt.com))

* **Observability**: WAF logs via Firehose → CW Logs/S3/analytics; key WAF CloudWatch metrics. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/logging-kinesis.html?utm_source=chatgpt.com))

* **App-level rate limiting**: token-bucket semantics; local vs global RLS at gateway (Envoy). ([Wikipedia](https://en.wikipedia.org/wiki/Token_bucket?utm_source=chatgpt.com))

* **HTTP contract**: 429 semantics \+ `Retry-After`; advertise limits with emerging `RateLimit-*` headers. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc6585?utm_source=chatgpt.com))

* **Risk rationale**: OWASP API4:2023 (unrestricted resource consumption) and DoS guidance. ([OWASP Foundation](https://owasp.org/API-Security/editions/2023/en/0xa4-unrestricted-resource-consumption/?utm_source=chatgpt.com))

**learning agenda:**

* Read: ALB↔️WAF integration & association matrix; decide fail-open vs fail-closed for Veltr. ([AWS Documentation](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-integrations.html?utm_source=chatgpt.com))

* Read: Managed rule groups catalog; apply baseline (Core, SQLi/XSS, IP reputation) with **scope-down** for only public routes. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-list.html?utm_source=chatgpt.com))

* Design: **Rate-limit policy** tiers (anonymous/IP, authenticated userId, route-class). Map to WAF **rate-based custom keys** and app gateway limits. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html?utm_source=chatgpt.com))

* Implement: WAF **logging** to Firehose → CW Logs/S3; create Logs Insights queries & dashboard for allow/block/count, top offenders, rule hit-rate. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/logging-kinesis.html?utm_source=chatgpt.com))

* Pilot: **Count-mode** in staging for new rules; promote to block after FP review; maintain change record. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing.html?utm_source=chatgpt.com))

* Optional add-ons (justify by risk): **Bot Control** (start Common), **ATP** on `/auth/login`, **ACFP** on `/auth/register`; add **CAPTCHA/Challenge** on anomalous flows. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-bot-control.html?utm_source=chatgpt.com))

* Configure: Shield Advanced L7 auto-mitigation for protected resources (if subscribed). ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/ddos-app-layer-protections.html?utm_source=chatgpt.com))

* Align app responses: return **429** with `Retry-After`, and emit **RateLimit** headers per draft; document per-client quotas. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc6585?utm_source=chatgpt.com))

* Gateway layer: enable local token-bucket to absorb bursts; (optional) wire **Envoy RLS** for global quotas. ([Wikipedia](https://en.wikipedia.org/wiki/Token_bucket?utm_source=chatgpt.com))

* (If CloudFront is in path) confirm WAF at edge and token forwarding requirements between CF and ALB. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/cloudfront-features.html?utm_source=chatgpt.com))

**exit criteria:**

* Web ACL associated with ALB (and CloudFront if applicable); baseline managed rules active with documented scope-down. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-associating-aws-resource.html?utm_source=chatgpt.com))

* At least **two** rate-based protections in place: (a) global IP-scoped, (b) custom-key per user/token on sensitive routes; verified by logs. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-rule-statement-type-rate-based-aggregation-options.html?utm_source=chatgpt.com))

* Bot/ATO controls decisioned and, if enabled, producing labels/metrics without undue FPs; CAPTCHA/Challenge enforced on risky flows. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/waf-bot-control.html?utm_source=chatgpt.com))

* WAF logging to Firehose→CW Logs working; dashboards show allow/block trends, top rules, and offender dimensions. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/logging-kinesis.html?utm_source=chatgpt.com))

* Application responses **standardized**: 429 with `Retry-After`; RateLimit headers present on throttled endpoints; smoke tests pass. ([IETF Datatracker](https://datatracker.ietf.org/doc/html/rfc6585?utm_source=chatgpt.com))

* Drill results recorded: synthetic flood on `/auth/login` and `/posts` triggers WAF/block or 429 as designed; no collateral damage observed in 24h canary. ([AWS Documentation](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-testing.html?utm_source=chatgpt.com))

# **Week 41 — Final perf \+ chaos drills**

**week mission/plan:**  
 Prove Veltr meets **p95/p99 latency SLOs** and **error-budget** policies **under failure** by running **chaos experiments under load** (GameDay). Use **AWS FIS** to inject faults (ECS network faults/CPU/kill, RDS failover, Redis Multi-AZ failover) while k6 drives realistic traffic; validate **multi-window, multi-burn-rate alerts** and publish a signed **resilience report** with RTO/RPO timings, p95/p99 deltas, and runbook fixes. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_testing_resiliency_failure_injection_resiliency.html?utm_source=chatgpt.com))

**core concepts:**

* **Chaos engineering discipline & GameDays:** Design **hypotheses**, run **controlled experiments**, and iterate; schedule **regular GameDays** to exercise people, runbooks, and tooling. ([Principles of Chaos Engineering](https://principlesofchaos.org/?utm_source=chatgpt.com))

* **AWS FIS fault surface:** ECS task **network latency/packet loss/blackhole**, **CPU/I/O stress**, and **process kill**; orchestrate **RDS failovers**; scope with IAM-guarded experiments. ([AWS Documentation](https://docs.aws.amazon.com/fis/latest/userguide/ecs-task-actions.html?utm_source=chatgpt.com))

* **Stateful deps behavior:**

  * **RDS Multi-AZ**: failover typically **35–120s** depending on cluster type and workload. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-failover.html?utm_source=chatgpt.com))

  * **ElastiCache Redis**: Multi-AZ **automatic failover** promotes a replica in **seconds**; ensure it’s enabled. ([AWS Documentation](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/AutoFailover.html?utm_source=chatgpt.com))

  * **Redpanda (Kafka-API)**: Raft replication & **leader re-election** with Multi-AZ placement; replication factor policies matter. ([Redpanda Documentation](https://docs.redpanda.com/current/get-started/architecture/?utm_source=chatgpt.com))

* **Load \+ chaos together:** Run chaos **under steady load** (k6) and watch SLOs; avoid **coordinated omission** mistakes when assessing p95/p99. ([Grafana Labs](https://grafana.com/docs/k6/latest/?utm_source=chatgpt.com))

* **SLO burn-rate alerting:** Validate **multi-window, multi-burn-rate** alerts to catch fast/slow budget burns during faults. ([Google SRE](https://sre.google/workbook/alerting-on-slos/?utm_source=chatgpt.com))

* **Instance termination drills:** (Optional) Chaos-Monkey-style **instance kill** to verify autoscaling/rollbacks. ([Netflix Open Source](https://netflix.github.io/chaosmonkey/?utm_source=chatgpt.com))

**learning agenda:**

* **A) Pre-GameDay checklist**

  * Freeze deploys; confirm dashboards (latency histograms, errors, saturation), SLO alerts, and on-call. Define **pass/fail** per experiment (e.g., p99 ≤ target, error rate ≤ budget). (SRE workbook patterns.) ([Google SRE](https://sre.google/workbook/alerting-on-slos/?utm_source=chatgpt.com))

* **B) Experiments under load (k6)**

  * **ECS network turbulence:** Inject **latency/jitter**, **packet loss**, and **blackhole** on selected services; observe retries, timeouts, circuit breakers, and p99 deltas. ([AWS Documentation](https://docs.aws.amazon.com/fis/latest/userguide/ecs-task-actions.html?utm_source=chatgpt.com))

  * **ECS resource stress:** Apply **CPU/I/O stress** to a task group to validate autoscaling and backpressure behavior. ([Amazon Web Services, Inc.](https://aws.amazon.com/about-aws/whats-new/2024/12/amazon-ecs-network-fault-injection-experiments-fargate/?utm_source=chatgpt.com))

  * **RDS failover drill:** Trigger **Multi-AZ** failover during peak RPS; capture **RTO** and user-visible impact; confirm connection retry logic. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.Failover.html?utm_source=chatgpt.com))

  * **Redis failover drill:** Force **Multi-AZ failover**; confirm cache clients re-resolve endpoints and write path health. ([AWS Documentation](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/AutoFailover.html?utm_source=chatgpt.com))

  * **Redpanda broker loss:** Kill one broker; verify **leader re-election**, throughput recovery, and consumer lag SLOs. ([Redpanda Documentation](https://docs.redpanda.com/current/manage/cluster-maintenance/cluster-balancing/?utm_source=chatgpt.com))

* **C) Optional app-level fault injection**

  * Use **Toxiproxy** to script per-dependency latency/loss in CI for deterministic reproductions and regression tests. ([GitHub](https://github.com/Shopify/toxiproxy?utm_source=chatgpt.com))

* **D) Alerting proofs**

  * Trip **multi-burn-rate** alerts (short/long windows) during induced faults; verify **page vs ticket** routing and auto-rollback hooks. ([Google SRE](https://sre.google/workbook/alerting-on-slos/?utm_source=chatgpt.com))

* **E) Measurement hygiene**

  * Ensure latency measurement accounts for **coordinated omission**; rely on histogram percentiles and open-model load. (Gil Tene guidance.) ([www.slideshare.net](https://www.slideshare.net/slideshow/how-not-to-measure-latency-60111840/60111840?utm_source=chatgpt.com))

* **F) People & process**

  * Time the **detect → diagnose → mitigate** loop; run **blameless postmortems**; update runbooks and GameDay scripts. (Well-Architected reliability practice.) ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/reliability.html?utm_source=chatgpt.com))

**exit criteria (Week 41):**

* **Resilience report** delivered: per-experiment **RTO/RPO**, **p95/p99 deltas**, error-budget burn, and **SLO outcome** (pass/fail) with Grafana screenshots. ([Google SRE](https://sre.google/workbook/alerting-on-slos/?utm_source=chatgpt.com))

* **AWS FIS experiment catalog** committed (ECS network faults, CPU/I/O stress, **RDS failover**, Redis failover), with IAM policies and blast-radius guardrails. ([AWS Documentation](https://docs.aws.amazon.com/fis/latest/userguide/fis-actions-reference.html?utm_source=chatgpt.com))

* **Alerting validated:** **Multi-window, multi-burn-rate** alerts fire appropriately; paging thresholds & runbooks confirmed. ([Google SRE](https://sre.google/workbook/alerting-on-slos/?utm_source=chatgpt.com))

* **Data-layer drills passed:** **RDS** failover observed within documented ranges; **Redis** Multi-AZ failover verified; **Redpanda** leader re-elections recover throughput as designed. ([AWS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/multi-az-db-clusters-concepts-failover.html?utm_source=chatgpt.com))

* **Regression harness** in CI: k6 load \+ **Toxiproxy** scenarios codified for repeatable perf/chaos tests. ([Grafana Labs](https://grafana.com/docs/k6/latest/?utm_source=chatgpt.com))

* **Runbooks & gaps** updated from postmortems; next GameDay scheduled and scope approved (per Well-Architected). ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_testing_resiliency_game_days_resiliency.html?utm_source=chatgpt.com))

# **Week 42 — Ops polish (runbooks, on-call rotations—brief and practical)**

**week mission/plan:**  
 Finalize **lean, executable runbooks** for top incidents and a **sane on-call rotation** with clear expectations, escalation paths, and severity taxonomy. Ensure alerts are **actionable, symptom-based**, promotion-ready from staging, and that **ownership, schedules, and evidence** (post-incident notes) are easy to find. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/ops_ready_to_support_use_playbooks.html?utm_source=chatgpt.com))

**core concepts:**

* **Runbooks vs playbooks:** Runbooks \= prescriptive “how-to” steps to mitigate; playbooks \= investigative flows to scope and find root cause—keep both, but bias to **short checklists**. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/ops_ready_to_support_use_playbooks.html?utm_source=chatgpt.com))

* **Actionable alerting:** Page on **user-visible symptoms**, not internal causes; alerts must be timely and actionable. ([Google SRE](https://sre.google/resources/practices-and-processes/incident-management-guide/?utm_source=chatgpt.com))

* **On-call sustainability:** Balance rotation load; aim for predictable schedules (primary/secondary). Use established patterns and review workload regularly to avoid burnout. ([Google SRE](https://sre.google/sre-book/being-on-call/?utm_source=chatgpt.com))

* **Severity model & prioritization:** Define Sev1–SevN criteria up front to drive routing and urgency. ([Atlassian](https://www.atlassian.com/incident-management/kpis/severity-levels?utm_source=chatgpt.com))

* **Incident lifecycle:** Align runbooks with a standard lifecycle (prepare → detect/analyze → contain/eradicate/recover → post-incident). ([NIST Publications](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf?utm_source=chatgpt.com))

**learning agenda:**

* **Runbook pack (top 6):** Create/refresh concise (≤1–2 pages) runbooks for: API error-rate spike; latency SLO breach; DB failover/PITR verify; cache cluster failover; queue backlog; WAF/rate-limit misfire. Each includes: scope, **first five checks**, decision tree, rollback, comms template, and links to dashboards. ([PagerDuty](https://www.pagerduty.com/resources/automation/learn/what-is-a-runbook/?utm_source=chatgpt.com))

* **On-call rotation & escalation:** Publish a lightweight policy: roles (primary/secondary), handoff ritual, paging hours, **ack/resolve targets**, quiet hours & swap rules, and an escalation tree (L1→L2→owner). Use a schedule pattern from proven examples (weekly primary with overlapping secondary; or follow-the-sun if available). ([PagerDuty](https://support.pagerduty.com/main/docs/schedule-examples?utm_source=chatgpt.com))

* **Alert hygiene pass:** For each pager rule, verify: mapped to a **symptom SLI** (availability/latency/errors), has clear runbook link, and auto-silences on recovery. Remove noisy/non-actionable pages. ([Google SRE](https://sre.google/resources/practices-and-processes/incident-management-guide/?utm_source=chatgpt.com))

* **Severity & comms:** Adopt Sev criteria and routing (Sev1 \= customer-visible outage; Sev2 \= major degradation; etc.), update incident channel/naming and ticket templates accordingly. ([Atlassian](https://www.atlassian.com/incident-management/kpis/severity-levels?utm_source=chatgpt.com))

* **Post-incident cadence:** Standardize brief, blameless summaries with action items; store alongside runbooks for easy discovery. (Lifecycle close-out.) ([NIST Publications](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-61r3.pdf?utm_source=chatgpt.com))

* **Evidence & readiness:** For each runbook and on-call policy, add owner, last-review date, and drill frequency; keep everything in a single “ops hub” repo/page for quick access. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/operational-excellence.html?utm_source=chatgpt.com))

**exit criteria (Week 42):**

* **Runbooks shipped** for the top 6 scenarios, each with: scope, first-five-minutes checklist, decision tree, rollback steps, dashboards/commands, and comms snippets. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/ops_ready_to_support_use_playbooks.html?utm_source=chatgpt.com))

* **On-call guide published**: rotation pattern (primary/secondary), schedule, handoff checklist, escalation tree, and **ack/resolve targets**; schedules created using a proven template. ([PagerDuty](https://support.pagerduty.com/main/docs/schedule-examples?utm_source=chatgpt.com))

* **Alert set cleaned**: all pages map to **symptom-based SLIs** and link to runbooks; non-actionable alerts removed or downgraded. ([Google SRE](https://sre.google/resources/practices-and-processes/incident-management-guide/?utm_source=chatgpt.com))

* **Severity taxonomy live** with routing rules and message templates; incident tickets reflect agreed Sev levels. ([Atlassian](https://www.atlassian.com/incident-management/kpis/severity-levels?utm_source=chatgpt.com))

* **Ops hub** (repo/page) contains runbooks, on-call policy, schedules, severity matrix, and post-incident template; owners and review dates recorded. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/framework/operational-excellence.html?utm_source=chatgpt.com))

# **Week 43 — Public demo dataset & replay scripts (no fluff)**

**week mission/plan:**  
 Publish a **clean, license-safe demo dataset** (posts, comments, users, follows, communities, events) and **deterministic replay scripts** that can drive Veltr via **HTTP/WS** and **Kafka (Redpanda)** at controlled rates. Use **BigQuery Hacker News** for posts/comments, **Wikimedia EventStreams** for live-change firehose, and **SNAP Reddit graphs** for social edges. Provide **rate-controlled replayers** (k6 \+ Redpanda tools) and a README describing schema, timetables, and reproducible runs. ([Google Cloud](https://cloud.google.com/bigquery/public-data?utm_source=chatgpt.com))

**core concepts:**

* **Source mix (license-aware):**

  * **Hacker News (BigQuery public dataset)** for structured posts/comments; easily exportable sample slices. ([Google Cloud](https://cloud.google.com/bigquery/public-data?utm_source=chatgpt.com))

  * **Wikimedia EventStreams** (SSE over HTTP) for a real-time stream with clear reuse terms under CC BY-SA 4.0. ([MediaWiki](https://www.mediawiki.org/wiki/EventStreams?utm_source=chatgpt.com))

  * **SNAP social graphs** (e.g., Reddit Hyperlinks / user-interaction networks) to model follows/communities at scale. ([SNAP](https://snap.stanford.edu/data/?utm_source=chatgpt.com))

* **Replay modalities:**

  * **HTTP & WebSocket** user traffic via **k6** with **data parameterization** and **WS** scenarios. ([Grafana Labs](https://grafana.com/docs/k6/latest/examples/data-parameterization/?utm_source=chatgpt.com))

  * **Event bus** traffic via **Redpanda** using **rpk produce** (keyed records) and/or **Redpanda Connect** (CSV/NDJSON in → Kafka out) with **rate\_limit** control. ([Redpanda Documentation](https://docs.redpanda.com/current/reference/rpk/rpk-topic/rpk-topic-produce/?utm_source=chatgpt.com))

* **Determinism & timing:** Fixed seeds for data generators and **time-dilation schedules** (e.g., X× faster than wall clock) to make runs repeatable; throttle with pipeline **rate limits** rather than sleeps. ([Redpanda Documentation](https://docs.redpanda.com/redpanda-connect/components/rate_limits/about/?utm_source=chatgpt.com))

* **Synthetic fill-ins:** Use **Faker/Falso** only to enrich non-identifying profile fields (avatars, bios), keeping primary content from public sources. ([fakerjs.dev](https://fakerjs.dev/guide/?utm_source=chatgpt.com))

**learning agenda:**

* **A) Dataset assembly (static batch):**

  * Curate **Hacker News** slices (stories/comments) for a recent window; retain ids, parent relations, authors, timestamps, and scores; drop PII beyond usernames. Map to Veltr’s **Post**, **Reply**, **User**. Document table/field lineage in README. ([popsql.com](https://popsql.com/learn-sql/bigquery/accessing-bigquery-public-datasets?utm_source=chatgpt.com))

  * Build **social edges** from **SNAP** (e.g., subreddit-to-subreddit links or user interaction graphs) and translate to **Follow**, **Community**, **Membership** stubs. ([SNAP](https://snap.stanford.edu/data/soc-RedditHyperlinks.html?utm_source=chatgpt.com))

* **B) Live stream track:**

  * Wire **Wikimedia EventStreams** (RecentChanges) as a “live firehose” to validate ingestion, streaming, and notifications paths; capture a controlled **NDJSON snapshot** for offline replay. ([Wikitech](https://wikitech.wikimedia.org/wiki/Event_Platform/EventStreams_HTTP_Service?utm_source=chatgpt.com))

* **C) Shaping & anonymization:**

  * Replace source usernames with **stable pseudonymous ids**; enrich with **Faker/Falso** attributes for profiles; log a **provenance matrix** (which fields from where). ([fakerjs.dev](https://fakerjs.dev/guide/?utm_source=chatgpt.com))

* **D) Storage layout:**

  * Publish **/dataset/** as partitioned **NDJSON/CSV** by entity and day (e.g., posts/2025-10-\*.ndjson) plus checksums and a schema file (entities, required fields, indexes). (General BigQuery program guidance for public datasets aligns with export/consumption practices.) ([Google Cloud](https://cloud.google.com/bigquery/public-data?utm_source=chatgpt.com))

* **E) Replay scripts (HTTP/WS):**

  * Provide **k6** scripts for: signup/login, timeline fetch, create post/reply, react, follow/unfollow, WS notifications subscribe; feed with **CSV/JSON** parameter files; include **data parameterization** notes. ([Grafana Labs](https://grafana.com/docs/k6/latest/examples/data-parameterization/?utm_source=chatgpt.com))

* **F) Replay pipelines (Kafka):**

  * **Redpanda CLI** track: topic-per-entity; keyed by userId/postId to ensure partition affinity; **rpk produce** for quick sends. ([Redpanda Documentation](https://docs.redpanda.com/current/reference/rpk/rpk-topic/rpk-topic-produce/?utm_source=chatgpt.com))

  * **Redpanda Connect** track: **csv/json input → processors → kafka output** with **rate\_limit** resource for precise EPS pacing; provide one config per scenario (posts, reactions, follows). ([Redpanda Documentation](https://docs.redpanda.com/redpanda-connect/components/inputs/csv/?utm_source=chatgpt.com))

* **G) Validation & observability:**

  * For each replay, capture **ingest → persist → index** timing and WS delivery latencies; export k6 **CSV output** for trend charts and archive with the run artifacts. ([Grafana Labs](https://grafana.com/docs/k6/latest/results-output/real-time/csv/?utm_source=chatgpt.com))

* **H) Licensing & ethics notes:**

  * Note **CC BY-SA 4.0** for Wikimedia streams and public-dataset nature of HN in BigQuery; avoid redistribution of raw third-party content beyond permitted scope; publish only **transformed/derived** demo subsets and synthetic enrichments. ([Creative Commons](https://creativecommons.org/2023/06/29/wikipedia-moves-to-cc-4-0-licenses/?utm_source=chatgpt.com))

**exit criteria (Week 43):**

* **/dataset/** folder published with: entities (users, posts, replies, reactions, follows, communities, events), partitioned files, **schema.md**, **provenance.md**, and **checksums**. (HN via BigQuery public dataset; SNAP graphs; Wikimedia EventStreams snapshot.) ([Google Cloud](https://cloud.google.com/bigquery/public-data?utm_source=chatgpt.com))

* **/replay/** pack shipped with:

  * **k6** HTTP & **WebSocket** scenarios, **data parameterization** instructions, and result export steps. ([Grafana Labs](https://grafana.com/docs/k6/latest/examples/data-parameterization/?utm_source=chatgpt.com))

  * **Redpanda** replayers: **rpk** one-shot producer notes and **Redpanda Connect** configs (CSV/JSON inputs, **rate\_limit** resource). ([Redpanda Documentation](https://docs.redpanda.com/current/reference/rpk/rpk-topic/rpk-topic-produce/?utm_source=chatgpt.com))

* **Determinism proof:** seed values, fixed time-dilation factors, and repeatable run notebooks/logs included; rerunning produces identical key counts and near-identical latency distributions (within tolerance). (k6 CSV outputs archived for diffing.) ([Grafana Labs](https://grafana.com/docs/k6/latest/results-output/real-time/csv/?utm_source=chatgpt.com))

* **License memo** checked in (one page): source licenses/terms (HN public dataset via BigQuery program; Wikimedia CC BY-SA 4.0), what we publish, and what we avoid (no raw mass redistribution). ([Google Cloud](https://cloud.google.com/bigquery/public-data?utm_source=chatgpt.com))

# **Week 44 — Final pass & ship checklist**

**week mission/plan:**  
 Run a single **go-live gate** that merges Google SRE **PRR/launch checklist** with AWS **ORR**. Verify **artifact provenance (SLSA)**, **OpenAPI 3.1** contract quality, **security (ASVS)**, **observability SLOs**, **DR readiness**, and **rollback** paths. Produce a signed **Ship Checklist** and cut the **prod release** using digest-pinned images. ([Google SRE](https://sre.google/sre-book/launch-checklist/?utm_source=chatgpt.com))

**core concepts:**

* **Production/Operational Readiness:** Formal PRR/launch checklist (SRE) \+ ORR (AWS) to catch GA-blocking risks; base questions on past incidents. ([Google SRE](https://sre.google/sre-book/launch-checklist/?utm_source=chatgpt.com))

* **Supply chain assurance:** Verify **SLSA provenance** for released images/artifacts at promotion time. Deploy by **digest** only. ([SLSA](https://slsa.dev/spec/v1.0/verifying-artifacts?utm_source=chatgpt.com))

* **API contract quality:** **OpenAPI 3.1** spec checked into source, validated, and published; style-guide \+ versioning rules applied. ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

* **Security baseline:** Sweep against **OWASP ASVS** requirements as the final gate. ([OWASP Foundation](https://owasp.org/www-project-application-security-verification-standard/?utm_source=chatgpt.com))

* **Rollback assurance:** Blue/green deployment rollback documented and tested (CodeDeploy/ECS). ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html?utm_source=chatgpt.com))

* **Data retention/compliance:** Confirm **storage limitation** principle adherence in retention settings before go-live. ([ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-protection-principles/a-guide-to-the-data-protection-principles/storage-limitation/?utm_source=chatgpt.com))

* **Observability & logs:** Traces/logs correlated; sampling/cost posture documented (OTel best practices). ([Elastic](https://www.elastic.co/observability-labs/blog/best-practices-instrumenting-opentelemetry?utm_source=chatgpt.com))

**learning agenda:**

* **A. Readiness review (one table, one owner):**

  * Compile a **PRR/ORR checklist**: reliability, failover, monitoring, security, automation, growth, and external dependencies. Mark GA-blockers only. ([Google SRE](https://sre.google/sre-book/launch-checklist/?utm_source=chatgpt.com))

  * Gate \= “all GA-blockers closed, waivers documented.” ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/operational-readiness-reviews/the-orr-tool.html?utm_source=chatgpt.com))

* **B. Artifact & supply chain gate:**

  * Verify **SLSA provenance** for release images/bundles; enforce policy that prod manifests reference **image digests** seen in staging. ([SLSA](https://slsa.dev/spec/v1.0/verifying-artifacts?utm_source=chatgpt.com))

* **C. API contract & docs readiness:**

  * Validate **OpenAPI 3.1** (lint, semantic checks), ensure single source of truth in VCS, and publish docs; confirm versioning, pagination, error model, and examples meet style guide. ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

  * Run an API docs **quality checklist** (coverage of schema, examples, errors). ([Level 250](https://www.level250.com/s/Build-AI-Ready-APIs-Checklist.pdf?utm_source=chatgpt.com))

* **D. Security sweep (final):**

  * Reconfirm **ASVS** control coverage for auth/session/crypto, API access control, headers, and logging; attach evidence. ([OWASP Foundation](https://owasp.org/www-project-application-security-verification-standard/?utm_source=chatgpt.com))

* **E. Rollback & deployment controls:**

  * Ensure **blue/green** config has test/prod listeners and alarm-based auto-rollback; document **bake time** and manual rollback steps. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html?utm_source=chatgpt.com))

* **F. Observability/SLO sign-off:**

  * Dashboards show p95/p99 within targets; logs⇄traces correlation and sampling policies recorded (cost vs. signal). ([Elastic](https://www.elastic.co/observability-labs/blog/best-practices-instrumenting-opentelemetry?utm_source=chatgpt.com))

* **G. DR/Risk posture:**

  * Note **RTO/RPO** and last restorable time; link to restore drill evidence; confirm alarms on backup lag. (ORR lens expects this.) ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/operational-readiness-reviews/wa-operational-readiness-reviews.html?utm_source=chatgpt.com))

* **H. Data & privacy confirmations:**

  * Verify **retention** and delete/expiry jobs align to **storage limitation**; document exceptions. ([ICO](https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-protection-principles/a-guide-to-the-data-protection-principles/storage-limitation/?utm_source=chatgpt.com))

* **I. Public interface packaging:**

  * README “How to use the API,” rate limits, auth flows, changelog, and **OpenAPI** source link published. ([OpenAPI Documentation](https://learn.openapis.org/best-practices.html?utm_source=chatgpt.com))

**exit criteria (Week 44):**

* **Signed Ship Checklist** (PRR/ORR) with no GA-blockers; waivers tracked. ([Google SRE](https://sre.google/sre-book/launch-checklist/?utm_source=chatgpt.com))

* **Supply chain pass:** All prod artifacts verified against **SLSA provenance**; manifests pinned to **digests** used in staging. ([SLSA](https://slsa.dev/spec/v1.0/verifying-artifacts?utm_source=chatgpt.com))

* **API contract ready:** **OpenAPI 3.1** validated, versioned, and published with style-guide compliance and complete error/ pagination docs. ([OpenAPI Initiative Publications](https://spec.openapis.org/oas/v3.1.0.html?utm_source=chatgpt.com))

* **Security pass:** **ASVS** checklist evidence attached; no critical findings. ([OWASP Foundation](https://owasp.org/www-project-application-security-verification-standard/?utm_source=chatgpt.com))

* **Rollback proven:** Recent **blue/green** deploy with alarm-triggered rollback drill recorded; bake time documented. ([AWS Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-type-bluegreen.html?utm_source=chatgpt.com))

* **Observability green:** p95/p99 SLOs met; logs⇄traces correlation verified; sampling policy and cost dashboard checked in. ([Elastic](https://www.elastic.co/observability-labs/blog/best-practices-instrumenting-opentelemetry?utm_source=chatgpt.com))

* **DR/compliance green:** RTO/RPO & retention confirmed; storage-limitation policy linked; latest restore point visible. ([AWS Documentation](https://docs.aws.amazon.com/wellarchitected/latest/operational-readiness-reviews/wa-operational-readiness-reviews.html?utm_source=chatgpt.com))

