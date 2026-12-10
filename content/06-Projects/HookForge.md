# HookForge — Webhook Delivery Engine

> A backend service that receives events and reliably delivers them as signed HTTP webhooks to other servers, with automatic retries, full delivery logs, and production-grade deployment.

---

## Table of Contents

1. [[HookForge#1. What is this project?|What is this project?]]
2. [[HookForge#2. Why this project|Why this project (and not a CRUD app)]]
3. [[HookForge#3. Core concepts|Core concepts you must understand]]
4. [[HookForge#4. Architecture|Architecture]]
5. [[HookForge#5. Tech stack|Tech stack]]
6. [[HookForge#6. Data model|Data model]]
7. [[HookForge#7. API design|API design]]
8. [[HookForge#8. Roadmap|Roadmap: 5 releases]]
9. [[HookForge#9. Rules of engagement|Rules of engagement (how to not fail)]]
10. [[HookForge#10. Definition of done|Definition of done]]
11. [[HookForge#11. Interview talking points|Interview talking points]]

---

## 1. What is this project?

HookForge is a **webhook delivery service**.

Imagine a shop that wants to notify an accounting server every time an order is paid. Calling that server once is easy. The hard part is everything that can go wrong:

- The accounting server is down (`502`, `503`).
- The request hangs (timeout).
- The network drops the packet.
- The receiver wants proof the message really came from the shop (security).
- The same event gets sent twice by accident (duplicates).

HookForge solves this. The flow:

1. A client **registers a target** (a URL that should receive webhooks).
2. A client **sends an event** to HookForge (`POST /events`).
3. HookForge stores the event and creates a **delivery job** for each target.
4. A separate **worker** picks up jobs and sends the HTTP request to the target, **signed with HMAC-SHA256**.
5. If delivery fails, the worker **retries with exponential backoff** (10s → 30s → 90s → ...).
6. After the max attempts, the job moves to **DEAD_LETTER** so a human can inspect it.
7. Every attempt (time, status code, response body, duration) is **logged in PostgreSQL**.

This is the same idea that powers webhooks in **Stripe** and **GitHub**.

![[Pasted image 20261210162455.png]]
![[Pasted image 20261210162525.png]]
---

## 2. Why this project

|Typical CRUD project (To-Do, URL shortener)|HookForge|
|---|---|
|Teaches routing + database basics|Teaches **reliability, concurrency, security, deployment**|
|Looks like every other CV|Looks like real infrastructure|
|No interesting failure modes|Failure handling **is** the product|
|Interviewers skim it|Interviewers ask deep questions about it|

It also covers your exact learning path in one project:

- **Backend:** FastAPI, PostgreSQL, SQLAlchemy, Alembic, auth, validation, testing.
- **DevOps:** Docker, docker-compose, GitHub Actions CI/CD, Nginx.
- **Cloud:** Azure VM, Network Security Groups, HTTPS.
- **Fundamentals you already studied:** HTTP status codes, timeouts, TLS, Linux processes and permissions.

---

## 3. Core concepts

Read this section before writing any code. Each concept is a feature of the project.

### 3.1 Webhook

A webhook is an HTTP `POST` that a server sends to _your_ URL when something happens, instead of you polling it repeatedly.

### 3.2 Retry with exponential backoff

When a delivery fails, wait before trying again, and wait **longer each time**: 10s, 30s, 90s, 270s, ... Why: if the receiver is overloaded, hammering it every second makes things worse. Adding a small random **jitter** avoids all retries firing at the same instant.

> Hardware analogy: this is the same principle as Ethernet's CSMA/CD collision handling. After a collision, each station waits a random time that grows with every collision.

### 3.3 Dead letter

A job that failed all its attempts. It is not deleted. It is moved to a `DEAD_LETTER` state so you can inspect it and optionally re-send it manually.

### 3.4 HMAC signature

Proves the message came from HookForge and was not modified.

- HookForge and the receiver share a **secret**.
- HookForge computes `HMAC-SHA256(secret, timestamp + "." + body)` and sends it in a header (e.g. `X-HookForge-Signature`).
- The receiver recomputes it and compares using a **constant-time comparison**.
- Including the **timestamp** in the signed content protects against replay attacks.

### 3.5 Idempotency

Doing the same operation twice has the same effect as doing it once.

- **Inbound:** a client may send the same event twice (its own network retry). The `Idempotency-Key` header lets HookForge detect this and not create a duplicate.
- **Outbound:** every webhook carries a stable `event_id`, so the receiver can deduplicate on its side too.

Note: HookForge gives **at-least-once** delivery (it may deliver twice, never zero times on success paths). Exactly-once is not realistically achievable over HTTP. Be able to explain this.

### 3.6 Row locking with `SKIP LOCKED`

If you run 2+ workers, they must not pick the same job. PostgreSQL solves this:

```sql
SELECT * FROM delivery_jobs
WHERE status = 'PENDING' AND next_attempt_at <= now()
ORDER BY next_attempt_at
LIMIT 10
FOR UPDATE SKIP LOCKED;
```

`FOR UPDATE` locks the selected rows. `SKIP LOCKED` makes other workers skip locked rows instead of waiting. The database itself becomes your job queue.

> Systems analogy: this is a lock around a shared resource, the same idea as a mutex in OS concurrency (OSTEP).

### 3.7 API key authentication

Clients authenticate with an API key. You store only a **hash** of the key (like a password), never the plain key. The plain key is shown **once** at creation.

### 3.8 Observability

Three cheap things that make a service operable: **structured JSON logs**, a **`/health`** endpoint, and a basic **`/metrics`** endpoint.

---

## 4. Architecture

```
                 +------------------+
  Client  --->   |   API (FastAPI)  |  ---> PostgreSQL <---+
  (events,       +------------------+       (events,      |
   targets)                                  jobs, logs)   |
                                                           |
                 +------------------+                      |
                 |  Worker (Python) | ---------------------+
                 +--------+---------+   polls due jobs with SKIP LOCKED
                          |
                          | signed HTTP POST (httpx)
                          v
                 +------------------+
                 | Target servers   |  (customer endpoints)
                 +------------------+
```

- **API** and **Worker** are separate processes, sharing one PostgreSQL database.
- The API never delivers webhooks itself. It only writes to the database and returns quickly (`202 Accepted`).
- You can run **multiple workers** safely thanks to `SKIP LOCKED`.

### Job state machine

```
PENDING --> IN_PROGRESS --> DELIVERED
               |
               +--> (failure, attempts left) --> PENDING (next_attempt_at set by backoff)
               |
               +--> (failure, no attempts left) --> DEAD_LETTER
```

---

## 5. Tech stack

|Area|Choice|Notes|
|---|---|---|
|Language|Python 3.12||
|API framework|FastAPI|Pydantic for validation|
|Database|PostgreSQL||
|ORM / migrations|SQLAlchemy (**sync**) + Alembic||
|HTTP client|`httpx` (**sync**)||
|Testing|pytest||
|Lint|ruff||
|Containers|Docker, docker-compose||
|CI/CD|GitHub Actions, GHCR||
|Cloud|Azure VM (Ubuntu), NSG||
|Reverse proxy / TLS|Nginx + Let's Encrypt (Certbot)||

**Why sync, not async?** You are still learning FastAPI. Async adds complexity (event loop, async sessions, pitfalls) without benefit here, since the worker is a polling loop, not a high-concurrency server. Build it working in sync first. Converting later is optional.

---

## 6. Data model

Starting point (adjust as you learn):

**`api_keys`**

- `id`, `name`, `key_hash`, `created_at`, `revoked_at`

**`targets`** (where webhooks are sent)

- `id`, `api_key_id`, `url`, `secret`, `is_active`, `created_at`

**`events`**

- `id`, `api_key_id`, `type`, `payload` (JSONB), `idempotency_key` (unique per api key), `created_at`

**`delivery_jobs`** (one per event per target)

- `id`, `event_id`, `target_id`, `status` (`PENDING`, `IN_PROGRESS`, `DELIVERED`, `DEAD_LETTER`), `attempt_count`, `next_attempt_at`, `last_error`, `created_at`, `updated_at`

**`delivery_attempts`** (the log of every try)

- `id`, `job_id`, `attempted_at`, `status_code`, `response_body` (truncated), `duration_ms`, `error`

Index suggestion: `delivery_jobs (status, next_attempt_at)` because the worker queries it constantly.

---

## 7. API design

|Method|Path|Purpose|
|---|---|---|
|`POST`|`/targets`|Register a target URL (returns the signing secret once)|
|`GET`|`/targets`|List your targets|
|`DELETE`|`/targets/{id}`|Deactivate a target|
|`POST`|`/events`|Submit an event. Returns `202 Accepted`. Supports `Idempotency-Key` header|
|`GET`|`/events/{id}`|Event details + job statuses|
|`GET`|`/jobs/{id}/attempts`|Delivery log for a job|
|`POST`|`/jobs/{id}/retry`|Manually re-queue a `DEAD_LETTER` job|
|`GET`|`/health`|Liveness + DB check|
|`GET`|`/metrics`|Basic counters (jobs by status, attempts, failures)|

All endpoints except `/health` require `Authorization: Bearer <api_key>`.

### Outgoing webhook format (what the target receives)

Headers:

```
Content-Type: application/json
X-HookForge-Event-Id: <event_id>
X-HookForge-Timestamp: <unix_timestamp>
X-HookForge-Signature: sha256=<hex_hmac>
```

Body: the event JSON payload.

---

## 8. Roadmap

Five releases. **Do not open a full course for any stage.** Learn only what the current stage needs (just-in-time learning).

**Time budget:** max **2 weeks per release**. If you hit the limit, ship what you have and move on.

### v0.1: Core API + PostgreSQL

**Build**

- FastAPI app with `POST /events`, `POST /targets`, `GET /events/{id}`, `GET /jobs/{id}/attempts`.
- PostgreSQL storage with SQLAlchemy models and Alembic migrations.
- API key authentication (store the **hash** only).
- `Idempotency-Key` support on `POST /events`.
- Basic Pydantic validation (valid URL, JSON payload size limit).

**Learn (only this)**

- FastAPI: routing, Pydantic models, dependency injection.
- SQLAlchemy (sync) + Alembic basics.
- Password/key hashing basics (e.g. SHA-256 for high-entropy API keys).

**Done when:** you can create a target, send an event twice with the same idempotency key, and see exactly one event stored.

---

### v0.2: Worker and Retry Engine (the heart of the project)

**Build**

- A separate worker process that polls for due jobs using `FOR UPDATE SKIP LOCKED`.
- Delivery via `httpx` (sync) with explicit connect/read timeouts.
- Retry schedule: 10s, 30s, 90s, 270s, then `DEAD_LETTER` (add small jitter).
- HMAC-SHA256 signing with timestamp.
- Write a `delivery_attempts` row for every attempt.
- `POST /jobs/{id}/retry` for dead-lettered jobs.

**Learn (only this)**

- `httpx` timeouts and exception types.
- Row locking in PostgreSQL (`SKIP LOCKED`).
- pytest basics, fixtures, and mocking HTTP responses.

**Tests to write**

- Success on first attempt marks job `DELIVERED`.
- A `502` schedules a retry with the correct `next_attempt_at`.
- After max attempts the job becomes `DEAD_LETTER`.
- Signature verifies correctly against a known secret.
- Two workers running together never deliver the same job twice.

**Done when:** you can kill a fake receiver, watch retries happen in the logs, bring it back up, and see the job get delivered.

---

### v0.3: Containerization (Linux and Docker playground)

**Build**

- Multi-stage `Dockerfile` that runs as a **non-root user**.
- `docker-compose.yml` with three services: `api`, `worker`, `postgres`.
- Healthchecks, an internal network, a named volume for Postgres data.
- Configuration via environment variables (no secrets in the image).
- Structured JSON logging and the `/health` and `/metrics` endpoints.

**Learn (only this)**

- Writing a clean Dockerfile, `CMD` vs `ENTRYPOINT`.
- Docker networks and volumes.
- Compose `depends_on` with healthchecks.

**Done when:** `docker compose up` on a fresh machine gives you a working system, and you can scale the worker with `--scale worker=3`.

---

### v0.4: CI Pipeline (GitHub Actions)

**Build**

- Workflow triggered on every push and pull request:
    1. Lint with `ruff`.
    2. Start a PostgreSQL service container.
    3. Run migrations and `pytest`.
    4. If everything passes (on `main`), build the Docker image and push it to **GHCR**.

**Learn (only this)**

- GitHub Actions YAML syntax.
- The `services:` key for databases in CI.
- GitHub Secrets and `GITHUB_TOKEN` for GHCR.

**Done when:** a broken test blocks the pipeline, and a passing push produces a new image in GHCR.

---

### v1.0: Deploy and Harden on Azure (AZ-104 playground)

**Build**

- Ubuntu **Azure VM**.
- **NSG** rules: allow only SSH (ideally restricted to your IP) and HTTP/HTTPS.
- **Nginx** as a reverse proxy in front of the API.
- **HTTPS** with Let's Encrypt (Certbot).
- **Auto-deploy**: after a successful CI build, GitHub Actions connects over SSH and pulls/restarts the containers.

**Learn (only this)**

- A minimal `nginx.conf` reverse proxy.
- SSH-key based deploy from GitHub Actions using Secrets.
- Basic server hardening (disable password SSH login, firewall).

**Done when:** `https://your-domain/health` works from the internet and a `git push` to `main` updates the live service automatically.

---

### v1.1 (optional, after v1.0 is live): Scheduled Jobs

Only start this **after** v1.0 is deployed.

- Add cron-style schedules (e.g. "send this event every day at 09:00").
- A scheduler loop that creates events from schedule definitions.
- Learn: cron expression parsing, avoiding duplicate firing with multiple schedulers.

---

## 9. Rules of engagement

1. **Ship ugly, then improve.** Working and slightly incomplete beats perfect and unfinished.
2. **Two weeks per release, hard cap.** Overrun means you move on with what exists.
3. **Commit daily.** No commits for a week means you slipped back into preparation mode.
4. **Just-in-time learning.** Open the docs for the thing you need _now_, then close them.
5. **Write the README as you go.** Not at the end. Include the architecture diagram and a "How retries work" section.
6. **Do not add features** that are not in this document until v1.0 is deployed.
7. **Study alongside, but time-boxed.** OSTEP 30 to 45 minutes daily, DSA/PS about 1 hour daily. The project gets the rest of your focused time.

---

## 10. Definition of done

The project is finished (v1.0) when all of these are true:

- [ ] Public GitHub repo with a clear README and architecture diagram
- [ ] API with API-key auth and idempotency
- [ ] Worker with retries, backoff, dead letter, HMAC signing
- [ ] Multiple workers run safely at the same time
- [ ] Meaningful pytest suite covering the retry logic
- [ ] Dockerized with docker-compose (non-root, healthchecks)
- [ ] CI pipeline: lint, test, build, push to GHCR
- [ ] Deployed on an Azure VM with HTTPS and a locked-down NSG
- [ ] Auto-deploy on push to `main`
- [ ] `/health`, `/metrics`, structured logs

---

## 11. Interview talking points

Be ready to explain these clearly. This is where the project pays off.

- Why exponential backoff and jitter instead of fixed-interval retries?
- What is the difference between **at-least-once** and **exactly-once** delivery, and why is exactly-once impractical?
- How does `FOR UPDATE SKIP LOCKED` prevent double delivery? What if a worker crashes mid-job? (Hint: a "stuck IN_PROGRESS" recovery strategy using a lock timeout.)
- Why HMAC with a timestamp? What attack does the timestamp prevent?
- Why compare signatures in constant time?
- Why store API keys hashed?
- How would you scale this to 10x the traffic? (Multiple workers, indexing, partitioning logs, a real queue like Redis/RabbitMQ.)
- Why a database as a queue here, and when would you move to a dedicated message broker?
- What does your NSG allow and why?

---
