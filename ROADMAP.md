# Roadmap

This roadmap describes the planned evolution of `url-shortener` into a single, focused system design demo.

The project should not become three separate half-finished systems. Instead, it should use URL shortener as the main product line, then grow into two deeper engineering layers:

1. **URL Shortener Core** — low-latency redirect path, caching, database design.
2. **Edge Networking Lab** — DNS, TLS/SNI, Host headers, reverse proxying, CDN-style edge cache.
3. **Async Reliability Layer** — click analytics, notification subsystem, idempotency, retry, state machine, worker processing.

An optional final layer can add a lightweight LLM assistant for natural-language tool orchestration, but only after the core backend system is solid.

---

## Project Positioning

`url-shortener` is a Docker Compose based URL shortener and modern web infrastructure lab.

It starts with a simple short-link redirect service, then expands into a production-inspired request path covering:

- DNS and CNAME resolution
- TLS, SNI, and Host headers
- Edge proxying and CDN-style redirect caching
- Nginx reverse proxying
- Redis cache and negative cache
- PostgreSQL as source of truth
- WAF-style checks and rate limiting
- Asynchronous click analytics
- Reliable notification delivery
- Observability and latency breakdown

The goal is not cloud deployment. The goal is to deeply understand how real web requests travel through modern infrastructure and how backend systems balance latency, reliability, consistency, and observability.

---

## Final Target Architecture

```text
Browser / curl
  ↓
Local DNS
  ↓
Edge Proxy
  - TLS / SNI
  - Host header routing
  - WAF-style checks
  - Rate limiting
  - CDN-style edge cache
  ↓
Nginx Reverse Proxy
  ↓
URL Shortener Service
  ↓
Redis Cache
  ↓
PostgreSQL
  ↓
Async Click Event Queue
  ↓
Analytics Worker
  ↓
Notification Subsystem
  ↓
Fake Email / SMS / Webhook Provider
```

Optional extension:

```text
LLM Assistant
  ↓
Tool call: create short URL
  ↓
Tool call: create notification rule
  ↓
Tool call: summarize analytics
```

---

## High-Level Learning Goals

By completing this project, the developer should be able to explain:

```text
How a browser reaches a backend service through DNS and edge routing.
How TLS/SNI and Host headers fit into the request path.
How HTTP redirects work, especially 301 vs 302.
How browser cache, edge cache, Redis cache, and PostgreSQL interact.
How to reduce redirect latency with caching.
How to avoid losing click analytics while keeping redirect fast.
How to design reliable async notification delivery.
How idempotency, retries, state machines, and DLQ protect reliability.
How WAF, anti-bot checks, and rate limiting protect the system.
How to observe p50, p95, p99 latency across the full request path.
```

---

# Phase 1: Project Skeleton

## Goal

Create a clean local development foundation using Docker Compose.

## Planned Work

- Initialize repository structure.
- Add Docker Compose.
- Add Makefile.
- Add basic folders:

```text
url-shortener/
  docker-compose.yml
  Makefile
  README.md
  ROADMAP.md

  coredns/
  edge-proxy/
  nginx/
  url-service/
  analytics-worker/
  notification-service/
  fake-provider/
  db/
  scripts/
  notes/
```

## Acceptance Criteria

- `make up` starts the local stack.
- `make down` stops the local stack.
- The repository structure clearly separates networking, core service, analytics, and notification components.

---

# Phase 2: URL Shortener MVP

## Goal

Implement the core product: create short links and redirect users.

## Planned APIs

### Create Short URL

```http
POST /api/shorten
Content-Type: application/json

{
  "url": "https://example.com/some/very/long/path"
}
```

Response:

```json
{
  "code": "abc123",
  "shortUrl": "https://sho.rt/abc123"
}
```

### Redirect

```http
GET /abc123
```

Response:

```http
302 Found
Location: https://example.com/some/very/long/path
```

## Planned Work

- Implement short-code generation.
- Store short-code mappings in PostgreSQL.
- Return `302 Found` for redirects.
- Return `404 Not Found` for unknown codes.
- Return `410 Gone` for expired codes.
- Add integration tests.

## Data Model

```sql
CREATE TABLE short_urls (
  id BIGSERIAL PRIMARY KEY,
  code TEXT UNIQUE NOT NULL,
  long_url TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at TIMESTAMPTZ,
  status TEXT NOT NULL DEFAULT 'ACTIVE'
);
```

## Acceptance Criteria

- A long URL can be shortened.
- A short URL redirects to the correct destination.
- Unknown and expired short codes are handled correctly.
- Documentation explains why `302` is preferred over `301` for most short-link redirects.

---

# Phase 3: Redis Cache and Negative Cache

## Goal

Reduce database reads on the redirect path.

## Request Flow

```text
GET /abc123
  ↓
Redis lookup
  ├─ hit  → return 302
  └─ miss → query PostgreSQL → populate Redis → return 302
```

## Planned Work

- Add Redis to Docker Compose.
- Cache `code -> long_url`.
- Add TTL.
- Add negative cache for unknown short codes.
- Add cache-related response headers:

```http
X-Cache: HIT
X-Cache: MISS
X-Cache: NEGATIVE_HIT
```

## Key Concepts

- Redis cache is application-level cache.
- Negative cache protects the database from random short-code enumeration.
- PostgreSQL remains the source of truth.
- TTL must not exceed the short link's remaining lifetime.

## Acceptance Criteria

- First redirect request for a code hits PostgreSQL.
- Second redirect request for the same code hits Redis.
- Unknown codes are temporarily negative-cached.
- Tests cover cache hit, cache miss, negative hit, expired link, and unknown link.

---

# Phase 4: Local DNS Lab

## Goal

Understand how a custom hostname resolves to an edge layer.

## Planned Work

- Add CoreDNS to Docker Compose.
- Configure local domains:

```text
sho.rt
edge.local
origin.local
api.local
```

- Configure `sho.rt` as a CNAME to `edge.local`.
- Add DNS test script.

## Example DNS Flow

```text
sho.rt
  → CNAME edge.local
  → A 127.0.0.1
```

## Test Command

```bash
dig @127.0.0.1 -p 1053 sho.rt
dig @127.0.0.1 -p 1053 edge.local
```

## Acceptance Criteria

- `dig` shows the expected CNAME chain.
- Documentation explains:
  - recursive resolver
  - authoritative DNS
  - CNAME
  - A record
  - TTL
  - why the browser hostname is not actually rewritten

---

# Phase 5: HTTPS Edge Proxy, TLS/SNI, and Host Header

## Goal

Build a local edge proxy that demonstrates the browser-to-edge part of a modern request path.

## Planned Work

- Implement HTTPS edge proxy.
- Generate local self-signed certificate for `sho.rt`.
- Log TLS SNI.
- Log HTTP Host header.
- Add `/health` endpoint.
- Add test scripts using:
  - `curl`
  - `openssl s_client`

## Test Commands

```bash
openssl s_client -connect localhost:8443 -servername sho.rt
curl -k -H "Host: sho.rt" https://localhost:8443/health
```

## Acceptance Criteria

- Edge proxy logs:

```text
SNI=sho.rt
Host=sho.rt
```

- Documentation explains:
  - SNI happens during TLS handshake.
  - Host header happens during HTTP request handling.
  - TLS certificates prove that the server is authorized for the hostname.

---

# Phase 6: Nginx Reverse Proxy

## Goal

Place the URL service behind an internal reverse proxy.

## Request Flow

```text
Client
  ↓
Edge Proxy
  ↓
Nginx
  ↓
URL Shortener Service
```

## Planned Work

- Add Nginx to Docker Compose.
- Forward requests from Nginx to URL service.
- Preserve Host header.
- Add `X-Forwarded-For`.
- Add `X-Request-ID`.

## Example Nginx Config

```nginx
events {}

http {
  upstream url_backend {
    server url-service:8080;
  }

  server {
    listen 80;

    location / {
      proxy_pass http://url_backend;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Request-ID $request_id;
    }
  }
}
```

## Acceptance Criteria

- Requests pass through Edge Proxy and Nginx before reaching URL service.
- URL service can log:
  - Host header
  - forwarded client IP
  - request ID
- Documentation explains the difference between CDN/edge proxy and Nginx reverse proxy.

---

# Phase 7: CDN-Style Edge Cache

## Goal

Simulate CDN-style caching for stable redirect responses.

## Request Flow

```text
Browser
  ↓
Edge Cache
  ├─ HIT  → return 302 directly
  └─ MISS → Nginx → URL Service → Redis/PostgreSQL
```

## Planned Work

- Add in-memory edge cache to Edge Proxy.
- Cache selected `302` responses.
- Respect:

```http
Cache-Control: public, max-age=N
```

- Add response headers:

```http
X-Edge-Cache: HIT
X-Edge-Cache: MISS
Age: 12
```

- Add a test-only purge endpoint.

## Key Trade-Off

Caching redirects reduces latency and origin load, but it can reduce analytics accuracy because edge cache hits may not reach the URL service.

This is one of the most important trade-offs in the project:

```text
Low latency and low origin load
  vs
Accurate per-click analytics
```

## Acceptance Criteria

- First request to a cacheable short URL returns `X-Edge-Cache: MISS`.
- Second request returns `X-Edge-Cache: HIT`.
- Purging edge cache forces a new origin request.
- Documentation explains cache hit, cache miss, and origin fetch.

---

# Phase 8: Asynchronous Click Analytics

## Goal

Collect click analytics without slowing down redirects.

## Redirect Path

```text
GET /abc123
  ↓
resolve long URL
  ↓
emit click event asynchronously
  ↓
return 302 immediately
```

## Worker Path

```text
Click Event Queue
  ↓
Analytics Worker
  ↓
click_stats table
```

## Planned Work

- Emit click events on redirect.
- Use Redis Streams or another local queue abstraction.
- Add analytics worker.
- Aggregate total clicks per short code.
- Add endpoint:

```http
GET /api/analytics/{code}
```

## Data Model

```sql
CREATE TABLE click_stats (
  code TEXT PRIMARY KEY,
  total_clicks BIGINT NOT NULL DEFAULT 0,
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Acceptance Criteria

- Redirect response does not wait for analytics aggregation.
- Click count updates eventually.
- Analytics worker can be stopped without breaking redirects.
- Documentation explains:
  - critical path
  - async processing
  - eventual consistency
  - why analytics should not block redirect

---

# Phase 9: Notification Subsystem

## Goal

Add a reliable async notification system triggered by URL shortener events.

Example use case:

```text
When a short link reaches 1,000 clicks,
send a notification to the owner.
```

## Request/Event Flow

```text
Redirect happens
  ↓
Click event emitted
  ↓
Analytics worker updates click count
  ↓
Threshold rule matched
  ↓
Notification task created
  ↓
Notification worker sends email/SMS/webhook
```

## Planned Work

- Add notification task table.
- Add notification worker.
- Add fake provider service for local testing.
- Support idempotency key.
- Support retry with backoff.
- Support final failure state.
- Add status query endpoint.

## Data Model

```sql
CREATE TABLE notification_tasks (
  id BIGSERIAL PRIMARY KEY,
  idempotency_key TEXT UNIQUE NOT NULL,

  channel TEXT NOT NULL,
  recipient TEXT NOT NULL,

  template_id TEXT,
  payload JSONB,

  status TEXT NOT NULL,
  retry_count INT NOT NULL DEFAULT 0,
  max_retries INT NOT NULL DEFAULT 3,
  next_retry_at TIMESTAMPTZ,

  provider TEXT,
  provider_message_id TEXT,
  last_error TEXT,

  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## State Machine

```text
PENDING
  ↓
SENDING
  ↓
SENT

Failure path:
SENDING
  ↓
RETRYABLE_FAILED
  ↓
PENDING

Final failure:
FAILED
```

## Fake Provider Behavior

The fake provider should support simulated outcomes:

```text
success
timeout
500 error
429 rate limit
permanent failure
```

## Acceptance Criteria

- Notification tasks are created idempotently.
- Worker sends tasks asynchronously.
- Temporary failures are retried.
- Permanent failures are not retried forever.
- Failed tasks are inspectable.
- Documentation explains:
  - idempotency
  - state machine
  - retry
  - backoff
  - DLQ/final failure
  - provider adapter pattern

---

# Phase 10: WAF-Style Checks and Rate Limiting

## Goal

Add basic protection against abuse.

## Threats to Demonstrate

- Short-code brute force
- Bot traffic
- Spam link creation
- Malicious destination URLs
- HTTP flood
- Suspicious User-Agent patterns

## Planned Work

- Add WAF-style middleware to Edge Proxy.
- Add simple SQL-injection-like pattern blocking.
- Add suspicious User-Agent blocking.
- Add IP-based rate limiting.
- Add malicious destination domain blocklist.
- Add optional preview behavior for suspicious links.

## Rate Limit Behavior

```text
Each IP has N tokens per time window.
Each request consumes one token.
If no tokens remain, return 429 Too Many Requests.
```

## Response Headers

```http
X-RateLimit-Remaining: 42
Retry-After: 10
```

## Acceptance Criteria

- Normal requests pass.
- Suspicious requests are blocked.
- Excessive requests are rate-limited.
- Documentation explains:
  - WAF
  - anti-bot
  - rate limiting
  - why safety checks add latency but protect the system

---

# Phase 11: Observability and Latency Breakdown

## Goal

Make latency visible across the full request path.

## Planned Work

- Propagate `X-Request-ID`.
- Add structured JSON logs.
- Add timing headers:

```http
X-Request-ID
X-Edge-Cache
X-Cache
X-Total-Time
X-Upstream-Time
X-Redis-Time
X-DB-Time
X-Queue-Time
```

- Add load testing scripts using `hey` or `wrk`.

## Test Scenarios

- Edge cache hit
- Edge cache miss + Redis hit
- Redis miss + PostgreSQL hit
- Unknown code + negative cache
- Expired link
- Rate-limited request
- Slow fake provider
- Notification retry
- Analytics worker stopped
- High-concurrency redirect traffic

## Acceptance Criteria

- Logs can reconstruct a full request path.
- p50, p95, and p99 latency can be compared across scenarios.
- Documentation explains:
  - request queueing
  - tail latency
  - cache hit ratio
  - upstream latency
  - why async processing shortens the critical path

---

# Phase 12: Final System Design Write-up

## Goal

Turn the project into a portfolio-ready system design demo.

Create:

```text
notes/final-system-design.md
```

## Required Sections

### 1. Requirements

Functional:

```text
Create short URL
Redirect short URL
Expire short URL
Preview suspicious URL
Track click analytics
Notify owner on threshold events
```

Non-functional:

```text
Low redirect latency
High read scalability
Reliable async notification delivery
Abuse prevention
Observability
Eventually consistent analytics
```

### 2. Architecture

Include the full architecture diagram:

```text
Client
 ↓
DNS
 ↓
Edge Proxy
 ↓
WAF / Rate Limit
 ↓
Nginx
 ↓
URL Service
 ↓
Redis
 ↓
PostgreSQL
 ↓
Click Event Queue
 ↓
Analytics Worker
 ↓
Notification Worker
 ↓
Fake Provider
```

### 3. Request Flows

Document:

```text
Create short URL flow
Redirect edge cache hit flow
Redirect Redis hit flow
Redirect PostgreSQL miss flow
Unknown code flow
Expired code flow
Click analytics flow
Notification threshold flow
Notification retry flow
```

### 4. Caching Strategy

Cover:

```text
Browser cache
Edge cache
Redis cache
Negative cache
PostgreSQL source of truth
TTL
Invalidation
Analytics accuracy trade-off
```

### 5. Reliability Strategy

Cover:

```text
Idempotency key
Worker retry
Backoff
Final failure
Provider adapter
Fake provider failure simulation
```

### 6. Latency Breakdown

Cover:

```text
DNS time
TLS time
Edge processing time
WAF/rate limit time
Edge cache lookup time
Redis time
PostgreSQL time
Queue time
Worker processing time
Provider time
```

### 7. Failure Modes

Cover:

```text
Redis down
PostgreSQL down
Edge cache stale
Analytics worker down
Notification worker down
Fake provider timeout
Fake provider 429
Rate limit false positive
Hot short code
Cache stampede
Malformed URL
Malicious URL
```

### 8. Trade-offs

Cover:

```text
302 vs 301
Random short code vs Base62 auto-increment
Edge cache vs accurate analytics
Redis cache vs PostgreSQL source of truth
Strong consistency vs low latency
Exact click count vs eventual analytics
Long TTL vs stale redirect risk
Queue vs database polling
Retry aggressively vs avoid retry storm
Single project depth vs multiple shallow projects
```

## Acceptance Criteria

- The system can be explained in a system design interview.
- The local demo supports the explanation with runnable code.
- README links to the final system design document.
- The project clearly demonstrates both:
  - low-latency read path
  - reliable async processing path

---

# Optional Phase 13: Lightweight LLM Assistant

## Goal

Add a small LLM/tool-calling layer only after the backend system is solid.

This layer should not replace the core project. It should demonstrate how an LLM system can orchestrate existing backend tools.

## Example User Commands

```text
Create a short link for this URL.
Notify me when this link reaches 1,000 clicks.
Summarize yesterday's click analytics.
Disable suspicious links created today.
```

## Planned Tools

```text
createShortUrl(url)
createNotificationRule(code, threshold)
getAnalytics(code)
disableShortUrl(code)
```

## Request Flow

```text
User natural language request
  ↓
LLM Assistant
  ↓
Tool selection
  ↓
Backend API call
  ↓
Result summary
```

## Key Concepts

- LLM system is not the source of truth.
- LLM orchestrates existing APIs.
- Tool calls need validation.
- Mutating operations need idempotency.
- Dangerous actions should require confirmation.
- LLM output should be grounded in actual tool results.

## Acceptance Criteria

- LLM layer can create a short URL through tool calling.
- LLM layer can create a notification rule.
- LLM layer can summarize real analytics data.
- LLM layer does not bypass backend validation.

---

# Suggested Implementation Order

```text
1. Project skeleton
2. URL Shortener MVP
3. Redis cache and negative cache
4. Local DNS lab
5. HTTPS edge proxy with SNI and Host logging
6. Nginx reverse proxy
7. CDN-style edge cache
8. Async click analytics
9. Notification subsystem
10. WAF and rate limiting
11. Observability and load testing
12. Final system design write-up
13. Optional LLM assistant
```

This order intentionally starts with the product core first, then adds infrastructure depth.

---

# Makefile Targets

Suggested commands:

```makefile
up:
	docker compose up --build

down:
	docker compose down -v

logs:
	docker compose logs -f edge-proxy nginx url-service analytics-worker notification-worker fake-provider

dns:
	./scripts/test-dns.sh

tls:
	./scripts/test-tls.sh

shorten:
	./scripts/create-short-url.sh

redirect:
	./scripts/test-redirect.sh

analytics:
	./scripts/test-analytics.sh

notify:
	./scripts/test-notification.sh

load:
	./scripts/load-test.sh

reset:
	docker compose down -v && docker compose up --build
```

---

# Recommended Notes

Write one note per major learning area:

```text
notes/01-url-shortener-core.md
notes/02-dns-cname-ttl.md
notes/03-tls-sni-host.md
notes/04-edge-cache.md
notes/05-redis-cache-negative-cache.md
notes/06-async-analytics.md
notes/07-notification-system.md
notes/08-waf-rate-limit.md
notes/09-observability-latency.md
notes/10-final-system-design.md
```

Each note should answer:

```text
What problem does this component solve?
What latency does it add?
What latency or load does it reduce?
What can go wrong?
How do we observe it?
What trade-off does it introduce?
```

---

# Success Criteria

The project is successful when the following request path can be demonstrated locally:

```text
sho.rt/abc123
  ↓
DNS resolves to edge
  ↓
TLS uses SNI
  ↓
HTTP uses Host header
  ↓
Edge checks WAF and rate limit
  ↓
Edge checks redirect cache
  ↓
Nginx forwards to URL service
  ↓
URL service checks Redis
  ↓
PostgreSQL is used as source of truth
  ↓
Click event is emitted asynchronously
  ↓
Analytics worker updates click count
  ↓
Notification worker sends threshold notification
  ↓
Browser receives 302 redirect
```

The final project should show two senior-level backend capabilities:

```text
1. Low-latency read path:
   DNS + TLS + edge cache + Redis + redirect

2. Reliable async processing path:
   analytics + notification + idempotency + retry + worker state machine
```

Optional bonus:

```text
3. LLM orchestration path:
   natural language → tool call → backend action → grounded response
```

---

# Final Positioning Statement

This repository is not just a URL shortener.

It is a compact, runnable system design lab that uses URL shortening as the product core and expands into modern web infrastructure, low-latency request routing, asynchronous analytics, and reliable notification delivery.

In one project, it demonstrates:

```text
How to make a request fast.
How to make a task reliable.
How to observe and explain the full system path.
```
