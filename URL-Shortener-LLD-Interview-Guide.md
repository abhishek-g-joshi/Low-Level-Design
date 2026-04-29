# URL Shortener — Complete LLD Interview Guide

> A single, end-to-end study guide for an Amazon-style LLD round. Designs a **URL Shortener** (think bit.ly / tinyurl) — generate compact, collision-free short codes, redirect at scale, support custom aliases, expirations, analytics, and a clean separation between the **library/service** core and the **storage** layer. Covers requirement gathering, entities, services, code-generation strategies, design patterns, full Java skeleton, scaling to billions of URLs, and an interview delivery playbook.

---

## Table of Contents

1. [How to Start: Requirement Gathering](#1-how-to-start-requirement-gathering)
2. [User Experience / Use Cases](#2-user-experience--use-cases)
3. [Core Entities](#3-core-entities)
4. [Service / Manager Classes](#4-service--manager-classes)
5. [Class Design & Entity Relationships](#5-class-design--entity-relationships)
6. [Design Patterns Used](#6-design-patterns-used)
7. [Short-Code Generation Strategies (the heart)](#7-short-code-generation-strategies-the-heart)
8. [Capacity Math (always asked)](#8-capacity-math-always-asked)
9. [Concurrency & Collision Handling](#9-concurrency--collision-handling)
10. [Read Path: The Hot Path (Redirect)](#10-read-path-the-hot-path-redirect)
11. [UML Class Diagram](#11-uml-class-diagram)
12. [Sequence Diagrams](#12-sequence-diagrams)
13. [Complete Java Skeleton](#13-complete-java-skeleton)
14. [Scalability (single node → billions of URLs)](#14-scalability-single-node--billions-of-urls)
15. [Extensibility](#15-extensibility)
16. [Interview Delivery Playbook](#16-interview-delivery-playbook)
17. [Common Pitfalls to Avoid](#17-common-pitfalls-to-avoid)
18. [Closing Pitch & Cheat-Sheet](#18-closing-pitch--cheat-sheet)

---

## 1. How to Start: Requirement Gathering

Don't draw classes yet. Drive the conversation in three buckets.

### A. Functional Questions
- "What's the **input** — any URL, or restricted to http(s)? Maximum length?"
- "What's the **output** — a 6-7 char alphanumeric code on `https://sho.rt/{code}`? Custom domain support?"
- "Should users be able to **pick a custom alias** (`sho.rt/my-blog`)?"
- "Do short URLs have an **expiration**? TTL? Or permanent?"
- "**Authentication** — anonymous or per-user? If per-user, can users see / list / revoke their own URLs?"
- "**One long URL → many short codes** (different users shorten the same URL) or **deduped** (always same code)?"
- "**Analytics** — click counts, geo, device, referrer? Real-time or batched?"
- "**Edit / delete** existing short codes?"
- "**Disallowed URLs** — blocklist for malware, phishing? Safe-browsing check?"
- "Redirect type — **301 (permanent)** or **302 (temporary)**?"

### B. Non-Functional Questions
- "**Read:write ratio** — typically **100:1** or higher for URL shorteners (lots of clicks per shorten)."
- "**Throughput** — peak read RPS? (e.g., 10k QPS reads, 100 QPS writes)"
- "**Latency** — redirect must be < **50 ms** p99 (it's blocking the user's browser)."
- "**Availability** — **99.99%** for redirects (broken links destroy product trust). 99.9% acceptable for create."
- "**Durability** — once shortened, a code must never be reassigned to a different URL."
- "**Capacity** — how many URLs total? (e.g., 100B over 5 years)"
- "**Code length** — 6–7 chars feels right; let's check the math (Section 8)."

### C. Scope Boundary
- "Should I focus on **create + redirect + storage**, or also **analytics + per-user dashboard + safe-browsing + custom domains**?"
- "Are we designing the **service tier** or also the **edge cache / CDN integration**?"

> **Pro tip — state assumptions explicitly:**
> *"I'll design a service that supports anonymous + authenticated short URLs, custom aliases, optional TTL, 7-char base62 codes (62⁷ ≈ 3.5 trillion ids), 100B URLs over 5 years, 10k redirect QPS p99 < 50 ms, eventual-consistent click analytics. Skip safe-browsing and custom domains for the core."*

---

## 2. User Experience / Use Cases

Walk through who interacts with the system:

1. **Shorten** — User submits a long URL → service returns `https://sho.rt/aZ9kQ2x`.
2. **Custom alias** — User submits `(longUrl, alias="my-blog")` → if free, returns `sho.rt/my-blog`; if taken, `409 CONFLICT`.
3. **Redirect** — Browser hits `https://sho.rt/aZ9kQ2x` → service returns `301` / `302` to the long URL. (The hot path.)
4. **Lookup** — Authenticated user lists their URLs with click counts.
5. **Edit** — Owner updates the destination of an existing code (only owner can; audit logged).
6. **Delete / Expire** — Owner marks code expired; future redirects return `410 GONE` (or `404`).
7. **Analytics** — Each click is recorded asynchronously: timestamp, IP, user-agent, referrer, geo.
8. **Bulk shorten** — API client submits 1000 URLs at once → batched response.
9. **Reserved codes** — Admin reserves prefixes like `admin-*` so users can't grab them.
10. **Blocklist hit** — Submit a known malware URL → rejected with `400 BLOCKED`.

Each use case maps directly to a service method.

---

## 3. Core Entities

```java
// ---------- the public contract ----------
public interface UrlShortenerService {
    ShortUrl shorten(ShortenRequest req);
    Optional<ShortUrl> resolve(String code);             // hot path: redirect
    void delete(String code, Principal owner);
    void update(String code, String newLongUrl, Principal owner);
    Page<ShortUrl> listForUser(String userId, PageRequest p);
}

// ---------- request / response ----------
public record ShortenRequest(
    String         longUrl,
    Optional<String> customAlias,
    Optional<Duration> ttl,
    Optional<String> userId
) {}

public record ShortUrl(
    String   code,             // "aZ9kQ2x" — globally unique, immutable
    String   longUrl,
    String   ownerId,          // null for anonymous
    Instant  createdAt,
    Instant  expiresAt,        // null = never
    long     clickCount,       // denormalised; updated async
    Status   status            // ACTIVE, EXPIRED, DELETED, BLOCKED
) {}

public enum Status { ACTIVE, EXPIRED, DELETED, BLOCKED }

// ---------- code generation ----------
public interface CodeGenerator {
    /** Returns a code that has *not yet been persisted*. Persistence is the caller's job. */
    String nextCode();
}

public final class Base62 {
    public static final char[] ALPHABET =
        "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz".toCharArray();
    public static String encode(long n) { /* ... */ }
    public static long decode(String s) { /* ... */ }
}

// ---------- repository ----------
public interface ShortUrlRepository {
    Optional<ShortUrl> findByCode(String code);          // most common read
    boolean putIfAbsent(ShortUrl url);                   // atomic insert; false on conflict
    void update(ShortUrl url);
    void incrementClickCount(String code, long delta);   // batched
    Page<ShortUrl> findByOwner(String ownerId, PageRequest p);
}

// ---------- analytics ----------
public record ClickEvent(
    String   code,
    Instant  at,
    String   ipHash,
    String   userAgent,
    String   referrer,
    String   country
) {}

public interface ClickEventSink {
    void publish(ClickEvent e);                          // async, fire-and-forget
}

// ---------- policies ----------
public interface UrlValidator   { void validate(String longUrl); }   // throws on bad input
public interface BlocklistFilter { boolean isBlocked(String longUrl); }
public interface AliasReserver  { boolean isReserved(String alias); }
```

> **Why `CodeGenerator` is a small interface:** it has *one* responsibility — produce the next candidate code. Whether that's base62-of-a-counter, MD5-of-URL, KGS-prefetch, or random-with-retry is a swappable strategy. This is the single most-tested design decision in URL-shortener interviews.

> **Why `ShortUrl` is a record (immutable):** it's a snapshot returned from the repository, frequently cached in Redis and CDNs. Immutability means safe sharing across threads and predictable cache semantics.

> **Why `ShortUrlRepository.putIfAbsent` and not `save`:** the create path *requires atomicity* on the code column. A unique-constraint insert that returns true/false is the cleanest contract; allows the service to retry with a new code on collision without leaking DB exceptions.

---

## 4. Service / Manager Classes

| Class | Responsibility |
|---|---|
| `UrlShortenerService` *(interface)* | Public façade — shorten / resolve / update / delete / list. |
| `DefaultUrlShortenerService` | Default impl: orchestrates validators → generator → repo → cache → events. |
| `CodeGenerator` *(interface)* | Strategy for producing the next short code. |
| `Base62CounterGenerator`, `RandomBase62Generator`, `KgsPrefetchGenerator`, `HashBasedGenerator`, `SnowflakeBase62Generator` | Concrete strategies. |
| `ShortUrlRepository` *(interface)* | Persistence; atomic `putIfAbsent`. |
| `SqlShortUrlRepository`, `DynamoShortUrlRepository`, `CassandraShortUrlRepository` | Concrete impls. |
| `CacheLayer` *(interface)* | L1 (Caffeine) + L2 (Redis) read-through cache for the hot path. |
| `ClickEventSink` *(interface)* | Async pipeline for click analytics. |
| `KafkaClickSink`, `BatchingClickSink` | Concrete impls. |
| `UrlValidator` | Format / scheme / length / SSRF-safe checks. |
| `BlocklistFilter` | Safe-browsing / malware list lookup. |
| `AliasReserver` | Owns reserved prefixes (admin, api, www…). |
| `RateLimiter` | Per-IP / per-user shorten rate limit (reuse from Rate Limiter LLD). |
| `EventBus` | `ShortUrlCreated`, `ShortUrlDeleted`, `ShortUrlExpired` — consumed by audit, search index, analytics. |
| `ClickAggregator` | Stream consumer that rolls up per-code click counts and writes back to repo. |
| `ExpiryReaper` | Background job that marks expired URLs as `EXPIRED` and evicts from cache. |

> **SRP:** the service orchestrates. The generator only generates. The repo only persists. The cache only caches. Validators only validate. Mixing these (e.g., generator that also writes to DB) is the #1 design smell.

---

## 5. Class Design & Entity Relationships

> Interviewers grade you heavily on **how classes are wired together**, not just which classes you list. Be explicit about the relationship type (composition / aggregation / inheritance / association / realization) and *why*.

### 5.1 Class Design Principles (SOLID applied here)

| Principle | Where it shows up in this design |
|---|---|
| **S — Single Responsibility** | `CodeGenerator` only generates. `ShortUrlRepository` only persists. `CacheLayer` only caches. `UrlValidator` only validates. `DefaultUrlShortenerService` only orchestrates. |
| **O — Open/Closed** | New code-generation strategy, new storage backend, new validator, new analytics sink = **add a class**, do not modify existing ones. |
| **L — Liskov Substitution** | Any `CodeGenerator` impl is a drop-in. Any `ShortUrlRepository` impl works without the service knowing the storage technology. |
| **I — Interface Segregation** | `CodeGenerator` exposes one method. `CacheLayer`, `ClickEventSink`, `UrlValidator`, `BlocklistFilter` are small focused contracts. |
| **D — Dependency Inversion** | `DefaultUrlShortenerService` depends on **interfaces** (generator, repo, cache, sink, validators), not concrete classes. Wired by DI/factory at boot. |

**Composition over inheritance — the rule I follow:**
1. If two classes "differ only in algorithm" → use **Strategy** (composition), not subclassing. → `CodeGenerator`, `ShortUrlRepository`, `CacheLayer`.
2. Inheritance is for **specialization of state + behavior** (rare here — most variants are stateless strategies).
3. Prefer **interfaces over abstract classes** at the seams (generator, repo, cache, sink, validator) — keeps the system testable and the hierarchy shallow.
4. Composition lets us **decorate** the real service with `MetricsService`, `LoggingService`, `RateLimitedService` without touching the core.

### 5.2 UML Notation Legend

| Symbol | Relationship | Meaning | Lifecycle |
|---|---|---|---|
| `◆──` (filled diamond) | **Composition** | Strong "owns-a". Part cannot exist without the whole. | Whole creates and destroys part. |
| `◇──` (hollow diamond) | **Aggregation** | Weak "has-a". Part can exist independently. | Part outlives the whole. |
| `──▶` (solid arrow) | **Association** | "Uses" or "knows about" (often by id/reference). | Independent. |
| `──△` (hollow triangle, solid line) | **Inheritance (is-a)** | Subclass extends concrete/abstract base. | N/A |
| `──◁` (hollow triangle, dashed line) | **Realization (implements)** | Class implements an interface. | N/A |
| `─ ─ ─▶` (dashed arrow) | **Dependency** | Transient use (parameter, local variable). | Short-lived. |

### 5.3 Relationship Map for the URL Shortener

| Owner | Relationship | Member | Why this choice |
|---|---|---|---|
| `DefaultUrlShortenerService` | ◇ Aggregation | `CodeGenerator` *(interface)* | Strategy injected at boot; generator outlives any single shorten request; swappable per environment. |
| `DefaultUrlShortenerService` | ◇ Aggregation | `ShortUrlRepository` *(interface)* | Storage injected; can be SQL, DynamoDB, Cassandra — service doesn't care. |
| `DefaultUrlShortenerService` | ◇ Aggregation | `CacheLayer`, `ClickEventSink`, `UrlValidator`, `BlocklistFilter`, `AliasReserver`, `EventBus` | Collaborators wired by DI, not owned. |
| `KgsPrefetchGenerator` | ◆ Composition | `KeyBuffer` (in-memory queue of pre-generated codes) | The buffer is meaningless outside its generator; tear down the generator, the buffer goes. |
| `KgsPrefetchGenerator` | ◇ Aggregation | `KeyGenerationService` *(remote)* | Reaches out to a separate KGS over network; KGS outlives any one generator instance. |
| `CacheLayer` | ◆ Composition | L1 cache (`Caffeine`) | Owned by the cache layer; per-process. |
| `CacheLayer` | ◇ Aggregation | L2 cache (`RedisClient`) | Shared across processes; injected. |
| `ShortUrl` | ──▶ Association | `User` (by `ownerId`) | Short URL *references* an owner by id, but doesn't own the user. |
| `ClickEvent` | ──▶ Association | `ShortUrl` (by `code`) | Click events live independently in the analytics pipeline. |
| `MetricsShortenerService` (decorator) | ◆ Composition + ◁ Realization | wraps `UrlShortenerService` | Decorator pattern — wraps the real service for cross-cutting concerns. |
| `RateLimitedShortenerService` (decorator) | ◆ Composition + ◁ Realization | wraps `UrlShortenerService` | Same — adds rate limiting without touching the core. |
| `CodeGenerator` *(interface)* | ◁ Realization | `Base62CounterGenerator`, `RandomBase62Generator`, `KgsPrefetchGenerator`, `HashBasedGenerator`, `SnowflakeBase62Generator` | Strategy pattern. |
| `ShortUrlRepository` *(interface)* | ◁ Realization | `SqlShortUrlRepository`, `DynamoShortUrlRepository`, `CassandraShortUrlRepository` | Adapter / Strategy — pluggable backend. |

### 5.4 Visual ER (with relationship symbols)

```
UrlShortenerService (interface)
    ▲
    ├─◁── DefaultUrlShortenerService ◇── CodeGenerator   ──◁── Base62Counter | Random |
    │                                  ◇── ShortUrlRepo   ──◁── KgsPrefetch | Hash | Snowflake
    │                                  ◇── CacheLayer
    │                                  ◇── ClickEventSink, UrlValidator,
    │                                  ◇── BlocklistFilter, AliasReserver, EventBus
    │
    ├─◁── MetricsShortenerService     ◆── UrlShortenerService    (Decorator)
    ├─◁── LoggingShortenerService     ◆── UrlShortenerService    (Decorator)
    └─◁── RateLimitedShortenerService ◆── UrlShortenerService    (Decorator)

CacheLayer ◆── Caffeine (L1)
           ◇── RedisClient (L2)

KgsPrefetchGenerator ◆── KeyBuffer (in-process queue)
                     ◇── KeyGenerationService (remote)

ShortUrl ──▶ User (by ownerId)
ClickEvent ──▶ ShortUrl (by code)
```

### 5.5 The "why composition here, why inheritance there" call-out

> *"Why is `CodeGenerator` an interface injected into the service instead of `DefaultUrlShortenerService` extending an `AbstractCounterBasedShortenerService`?"*

Because the generation policy is **the single most variable part of the design** — counter for single-region simple deployments, KGS-prefetch for multi-region scale, hash-based for deterministic dedup, Snowflake for distributed monotonic ids. It must be **swappable per environment** (test = `Random`, prod = `KGS`) and **decoratable** (a `LoggingCodeGenerator` wrapping the real one for debugging). Subclassing would explode into one service per generator and prevent runtime swap.

> *"Why are validators / blocklist / alias-reserver separate small interfaces, not methods on the service?"*

Because each one **has its own data source and lifecycle** — the blocklist is updated hourly from a third-party feed, the alias-reserver reads admin config, the URL validator is pure code. Bundling them would couple the service's release cycle to the blocklist refresh pipeline. Small interfaces let each evolve independently (ISP).

> *"Why are metrics / logging / rate-limiting decorators, not features baked into the service?"*

Because they're **cross-cutting**: every service variant wants metrics, but only the public-facing tier wants rate-limiting (internal callers should bypass). With decorators, deployment composes `new MetricsShortenerService(new RateLimitedShortenerService(coreService))` at boot — no edits to the core. This is OCP and DIP working together.

### 5.6 Lifecycle invariants (a direct consequence of composition choices)

- A `ShortUrl` is **immutable in its `code` and `longUrl` fields** once written (well, `longUrl` may be edited by the owner, but the `code → longUrl` mapping is logged for audit).
- Once a `code` is allocated, **it never gets reassigned to a different URL** — even after delete. (The row may be marked `DELETED`; the code is "burned".)
- The `KeyBuffer` inside `KgsPrefetchGenerator` is **lost on process restart** — that's OK because the KGS hands out *ranges* of ids, never reuses them, and a small batch loss is acceptable (we'll skip a few codes, never duplicate).
- The `CacheLayer` is **eventually consistent** with the repository — TTL'd entries; on miss, read-through fills it.
- A `ClickEvent` is **fire-and-forget**; losing 0.01% of clicks during a Kafka outage is acceptable. The denormalised `clickCount` is a *best-effort* counter, not a billing meter.

### 5.7 Cardinality summary

```
DefaultUrlShortenerService (1) ◇──── (1) CodeGenerator
DefaultUrlShortenerService (1) ◇──── (1) ShortUrlRepository
DefaultUrlShortenerService (1) ◇──── (1) CacheLayer
DefaultUrlShortenerService (1) ◇──── (1) ClickEventSink

ShortUrlRepository  (1) ──< (N) ShortUrl
User                (1) ──< (N) ShortUrl                     (ownership; nullable for anonymous)
ShortUrl            (1) ──< (N) ClickEvent                   (analytics; lives in separate store)

KgsPrefetchGenerator (1) ◆──── (1) KeyBuffer (size ~1000)
KgsPrefetchGenerator (1) ◇──── (1) KeyGenerationService      (remote)
```

Key invariants:
- **`code` is globally unique and immutable** — enforced by a unique constraint in the repo + `putIfAbsent` semantics.
- **At most one ACTIVE `ShortUrl` per `code`** — but the `code` row may transition `ACTIVE → EXPIRED → DELETED`; never reused for a different URL.
- The L1 cache may be stale by up to its TTL (typically minutes for redirects — long URLs rarely change).

---

## 6. Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | `CodeGenerator`, `ShortUrlRepository`, `CacheLayer`, `ClickEventSink` | Swap algorithm / backend without touching the orchestrator. |
| **Decorator** | `MetricsShortenerService`, `LoggingShortenerService`, `RateLimitedShortenerService` wrapping the real service | Cross-cutting concerns added without modifying the core. |
| **Adapter** | `DynamoShortUrlRepository`, `RedisCacheLayer` adapt vendor SDKs to internal interfaces | Hide vendor differences. |
| **Factory** | `CodeGeneratorFactory.create(config)` → returns the right impl | Centralize selection logic. |
| **Repository** | `ShortUrlRepository` for ShortUrl CRUD | Hide persistence; allow swap (SQL ↔ Dynamo). |
| **Singleton** | `DefaultUrlShortenerService`, `EventBus`, `CodeGenerator` (after init) | Single instance per process; injected via DI for testability. |
| **Observer / Event Bus** | `ShortUrlCreated`, `ShortUrlDeleted`, `ShortUrlExpired` → audit, search index, analytics subscribe | Decouple side-effects from the create path. |
| **Producer-Consumer** | `KgsPrefetchGenerator.KeyBuffer` is filled async by background fetcher | Hot path never blocks on KGS RTT. |
| **Chain of Responsibility** | Pre-shorten pipeline: `RateLimiter` → `UrlValidator` → `BlocklistFilter` → `AliasReserver` → core | Each can short-circuit. |
| **Read-Through Cache** | `CacheLayer.get(code)` falls through to repo on miss, populates cache | Hides the cache from the service code path. |
| **Builder** | `ShortenRequest.Builder()`, `ShortUrl.Builder()` with optional fields | Immutable + readable. |
| **Bloom Filter** | Pre-check `code` existence cheaply before `putIfAbsent` (optional optimisation) | Reduce wasted DB work on collision-prone generators. |

### 6.1 Pattern ↔ Relationship ↔ SOLID (the "why" interviewers want)

| Pattern | Relationship it creates | SOLID principle it enforces |
|---|---|---|
| Strategy (`CodeGenerator`, `Repository`) | Aggregation + Realization | **OCP** (add a new algorithm/backend without touching the orchestrator), **DIP** (orchestrator depends on the interface) |
| Decorator (`MetricsShortenerService`) | Composition + Realization (same interface) | **OCP** (cross-cutting concerns added without modifying the wrapped class), **SRP** |
| Adapter (`DynamoShortUrlRepository`) | Composition + Realization | Hides vendor SDK differences; service depends on the interface, not the SDK |
| Producer-Consumer (`KeyBuffer`) | Composition (queue inside generator) | Decouples the slow KGS RTT from the hot create path; SRP per role |
| Chain of Responsibility (pre-shorten pipeline) | Composition (each filter holds the next) | **OCP** (insert a new filter without touching others), **SRP** (one filter, one rule) |
| Observer / Event Bus | Aggregation (subscribers) + Realization (`Subscriber` interface) | **OCP** (new subscriber, no producer change), decouples side-effects |
| Repository | Aggregation + Realization | **DIP** (service depends on repo interface, not on JDBC/JPA) |
| Read-Through Cache | Composition (cache wraps repo conceptually) | Hides caching from callers; SRP for cache ops |
| Factory (`CodeGeneratorFactory`) | Dependency | Centralises construction; hides constructor complexity |
| Singleton (`EventBus`) | — | Single shared resource per process; inject through DI to keep it testable |
| Bloom Filter | Composition (inside generator or repo) | Performance optimisation that doesn't change semantics — can be added/removed transparently |

---

## 7. Short-Code Generation Strategies (the heart)

```java
public interface CodeGenerator { String nextCode(); }
```

This is the single most-tested design decision. Five candidates; trade-offs matter.

### A. Base62-of-Auto-Increment Counter

- DB has an `AUTO_INCREMENT` `BIGINT id`. Encode `id` in base62 → 7 chars supports up to 62⁷ ≈ 3.5T ids.
- **Pros:** Trivially unique. Monotonic (helpful for B-tree indexes). No collisions ever.
- **Cons:**
  - **Predictable / enumerable** — anyone can iterate `aaa, aab, aac, …` and scrape your URLs. Big privacy/security concern.
  - **Single-DB bottleneck** — auto-increment is a serializing primary; doesn't shard cleanly.
  - **Race on insert** — auto-increment + insert is two steps in some DBs; need careful tx semantics.

```java
class Base62CounterGenerator implements CodeGenerator {
    private final IdSequence seq;                  // backed by DB sequence
    public String nextCode() { return Base62.encode(seq.next()); }
}
```

### B. Random Base62 with Retry

- Generate a random 7-char base62 string; `putIfAbsent` to repo; retry on conflict.
- **Pros:** Non-enumerable. Stateless generator. Trivial to scale (no central counter).
- **Cons:**
  - **Collisions grow as space fills** — at 50% capacity, ~50% collision rate. Birthday paradox: even at 1% utilization (~35B URLs), collisions are non-zero and waste DB writes.
  - **Bounded retry** — after N retries, fail. Need monitoring.

```java
class RandomBase62Generator implements CodeGenerator {
    private final SecureRandom rng = new SecureRandom();
    private final int len;
    public String nextCode() {
        char[] c = new char[len];
        for (int i = 0; i < len; i++) c[i] = Base62.ALPHABET[rng.nextInt(62)];
        return new String(c);
    }
}
```

### C. Hash-Based (e.g., MD5 / SHA-256 truncated)

- `code = base62(truncate(MD5(longUrl + salt), 7))`.
- **Pros:** Same long URL → same short code (natural dedup).
- **Cons:**
  - **Truncation collisions** — different URLs hash to the same 7-char prefix; need conflict resolution (re-salt + retry).
  - **Dedup is rarely what users want** — two users shortening the same URL want their *own* code (so per-user analytics work).
  - **Slow** — hashing is more CPU than a counter.

### D. Key Generation Service (KGS) with Pre-fetch Buffer (the production answer)

- A separate **KGS** generates random codes in batches and stores them in a `keys_unused` table. Each shortener instance **leases a batch of N codes** (e.g., 1000) into a local buffer. The hot path pops from the buffer — no DB roundtrip, no collision possible.

```
[Background fetcher]                  KGS                    DB
       │ low-water (< 200) ──────▶  lease 1000 ──▶  UPDATE keys SET leased=true
       │ ◀────── 1000 codes ────────                WHERE leased=false LIMIT 1000
       ▼
   KeyBuffer (in-process, size ~1000)
       │ poll ──▶  ShortenerService.nextCode()
```

**Pros:**
- **No collisions** by construction — KGS guarantees uniqueness.
- **Hot path is local** — sub-microsecond.
- **Non-enumerable** — KGS generates random codes.
- Survives KGS restart — leased codes are tracked in DB.

**Cons:**
- **Operational complexity** — extra service to run.
- **Lost codes on instance crash** — leased but unused codes are wasted (~1000 per crash, negligible).
- **KGS itself must be HA** — typically active/standby with state in DB.

```java
class KgsPrefetchGenerator implements CodeGenerator {
    private final BlockingQueue<String> buffer = new ArrayBlockingQueue<>(1000);
    private final KgsClient kgs;
    private static final int LOW_WATER = 200;

    public KgsPrefetchGenerator(KgsClient kgs, ScheduledExecutorService refiller) {
        this.kgs = kgs;
        refiller.scheduleWithFixedDelay(this::refillIfNeeded, 0, 100, TimeUnit.MILLISECONDS);
    }

    public String nextCode() {
        try { return buffer.take(); }                   // blocks if empty (rare)
        catch (InterruptedException e) { Thread.currentThread().interrupt(); throw new RuntimeException(e); }
    }

    private void refillIfNeeded() {
        if (buffer.size() < LOW_WATER) {
            int need = buffer.remainingCapacity();
            kgs.lease(need).forEach(buffer::offer);
        }
    }
}
```

### E. Snowflake-Style Distributed ID + Base62

- 64-bit id = `[timestamp:41 | nodeId:10 | seq:12]`. Each node generates locally; encode in base62.
- **Pros:** Fully distributed, no coordination, monotonic per node, very fast.
- **Cons:**
  - **First char is biased** (timestamp dominates) — predictable to a degree.
  - 64-bit id encodes to 11 base62 chars — longer than the 7-char target.
  - More effort than KGS for marginal benefit unless you're at Twitter scale.

### Decision matrix (interview-grade)

| Need | Pick |
|---|---|
| Toy / single-process / first iteration | **Random Base62** with retry |
| Single region, simple, OK with enumerability | **Base62-of-Counter** |
| URLs must dedup (same long URL = same short) | **Hash-Based** |
| Production, multi-region, no collisions, hot path is local | **KGS + Pre-fetch** ✅ |
| Massive scale, no central anything | **Snowflake + Base62** |

> The interviewer wants you to **end up at KGS + Pre-fetch** but only after you've justified rejecting the others. Walk the tree.

---

## 8. Capacity Math (always asked)

This is the second-most-asked follow-up. Have it memorised.

### Code length vs key space

| Length | Alphabet | Total ids | When you hit 50% (collision danger zone) |
|---|---|---|---|
| 6 | base62 | 56.8 B | ~28 B URLs |
| 7 | base62 | 3.5 T | ~1.75 T URLs |
| 8 | base62 | 218 T | ~109 T URLs |
| 6 | base64 (URL-safe) | 68.7 B | ~34 B URLs |

Rule of thumb: 6 chars = "small startup", 7 chars = "billion-scale", 8+ = "Google scale".

### Storage math (back of envelope)

Assume:
- 7-char code = 7 bytes (ASCII)
- avg long URL = 100 bytes
- metadata (timestamps, owner id, status, click count) = ~50 bytes
- **per row ≈ 200 bytes** (including indexes and overhead, call it 500 bytes)

For **100B URLs**: `100B × 500B = 50 TB`. Fits comfortably in a sharded SQL or Dynamo cluster. Add an index on `code` (the only required index for the hot path).

### Throughput math

Assume **100B URLs over 5 years**:
- writes: `100B / (5 × 365 × 86400)` ≈ **635 writes/sec average**, peak ~6k/sec.
- reads (100:1 ratio): peak **~600k reads/sec**. → must serve from cache + CDN.

Cache sizing:
- Hot 20% of URLs serve 80% of clicks (Pareto). 20B × 200B per cached entry = 4 TB *if* caching everything; use Caffeine for top-N hottest (say, 1M entries × 200B = 200 MB per node) + Redis cluster for the rest.

### Click events math

- 600k reads/sec × 200 bytes per click event ≈ **120 MB/sec** into Kafka. Trivial for a multi-broker cluster.
- Daily volume: ~10 TB raw → tiered storage to S3 + summarised in OLAP warehouse.

> Bring this math up *before* the interviewer asks. It demonstrates engineering instinct and shifts the conversation toward concrete trade-offs.

---

## 9. Concurrency & Collision Handling

### 9.1 Create path

Multiple shortener instances may try to insert the same code simultaneously (more relevant for `Random` generator than KGS).

```java
public ShortUrl shorten(ShortenRequest req) {
    validators.forEach(v -> v.validate(req.longUrl()));
    if (blocklist.isBlocked(req.longUrl())) throw new BlockedUrlException();

    if (req.customAlias().isPresent()) {
        String alias = req.customAlias().get();
        if (reserver.isReserved(alias)) throw new AliasReservedException();
        return persist(alias, req);                              // direct putIfAbsent
    }

    int attempts = 0;
    while (attempts++ < MAX_ATTEMPTS) {
        String code = generator.nextCode();
        try {
            return persist(code, req);
        } catch (CodeAlreadyExistsException e) {
            metrics.inc("code.collision");                       // observability
        }
    }
    throw new CodeGenerationException("exhausted retries");
}

private ShortUrl persist(String code, ShortenRequest req) {
    ShortUrl url = new ShortUrl(code, req.longUrl(), req.userId().orElse(null),
        Instant.now(), req.ttl().map(t -> Instant.now().plus(t)).orElse(null),
        0, Status.ACTIVE);
    if (!repo.putIfAbsent(url)) throw new CodeAlreadyExistsException(code);
    cache.put(code, url);
    bus.publish(new ShortUrlCreated(url));
    return url;
}
```

The single source of truth for uniqueness is the **DB unique constraint on `code`** + `putIfAbsent` semantics. Everything else (Bloom filters, in-process dedup) is an optimisation.

### 9.2 Read path concurrency

The hot path is essentially read-only. Cache hits are lock-free (`Caffeine` is concurrent). The L2 (Redis) is also concurrent. The repo is hit only on cache miss.

### 9.3 Click count writes

Click counts are written **per-redirect** — that's hundreds of thousands per second for popular codes. Never write directly to the URL row:

- **Option 1 — async aggregation**: each redirect publishes a `ClickEvent` to Kafka. A consumer (`ClickAggregator`) windows by code (e.g., 10 seconds), sums counts, writes back to the repo with `UPDATE … SET click_count = click_count + ?`.
- **Option 2 — Redis counter**: `INCR clicks:{code}`; flushed to DB every minute.

Either way, the redirect path **never blocks on a write**. This is the key insight that separates a 5k QPS toy from a 500k QPS production design.

### 9.4 Distributed: KGS scaling

When KGS is the bottleneck (rare):
- Run multiple KGS instances, each owning a **disjoint key range** allocated at boot (e.g., KGS-1 owns codes starting with `0–9`, KGS-2 owns `A–Z`, KGS-3 owns `a–z`). Coordinator gives ranges via Zookeeper / etcd.
- Each KGS leases batches from its own range — no cross-KGS coordination per shorten.

---

## 10. Read Path: The Hot Path (Redirect)

```
Browser    CDN       Gateway      ShortenerService     CacheLayer (L1+L2)    Repository
  │         │           │                │                     │                  │
  ├ GET /aZ9kQ2x ─▶ │   │                │                     │                  │
  │         │ (CDN cache hit) ◀─ (95% case)                    │                  │
  │ ◀─ 301 ─┤       │                    │                     │                  │
  │         │       │                    │                     │                  │
  │         │ (CDN miss) ─▶ │            │                     │                  │
  │         │           ├ resolve("aZ9kQ2x") ─▶                │                  │
  │         │           │                ├ cache.get(code) ──▶ │                  │
  │         │           │                │ ◀── L1 hit ──────── │                  │
  │         │           │ ◀── ShortUrl ──┤                     │                  │
  │         │ ◀── 301 + Cache-Control ───┤                     │                  │
  │ ◀─ 301 ─┤                                                                     │
  │         │                                                                     │
                                ├ async: clickSink.publish(ClickEvent) ─▶ Kafka
```

**Key decisions on the redirect path:**
- **Use 301 (permanent)** if the long URL never changes — browser caches forever, lowest latency. Use **302** if you want to count every click or if URLs may be edited.
- **Set `Cache-Control: max-age=86400`** (or longer) on 301 responses — let the CDN do the heavy lifting.
- **Do not block on click logging** — fire-and-forget into Kafka.
- **Cache TTL** in L1/L2 should be > the typical edit window — if no edits, infinite TTL with explicit invalidation on update/delete.

---

## 11. UML Class Diagram

```
                       <<interface>>
                       +----------------------+
                       | UrlShortenerService  |
                       +----------------------+
                       | shorten(req)         |
                       | resolve(code)        |
                       | update / delete      |
                       +----------+-----------+
                                  ▲
        ┌─────────────────────────┼─────────────────────────┐
        |                         |                         |
+------------------+   +-------------------+   +----------------------+
| DefaultUrl       |   | MetricsShortener  |   | RateLimitedShortener |
| ShortenerService |   | Service (decor.)  |   | Service (decor.)     |
+------------------+   +-------------------+   +----------------------+
| codeGenerator    |   | wrapped, metrics  |   | wrapped, rateLimiter |
| repository       |   +-------------------+   +----------------------+
| cache            |
| clickSink        |
| validators[]     |
| blocklist        |
| reserver         |
| eventBus         |
+--------+---------+
         |
         | uses
         ▼
   <<interface>> CodeGenerator              <<interface>> ShortUrlRepository
        ▲                                              ▲
        |                                              |
   Base62Counter, RandomBase62,              SqlShortUrlRepository,
   KgsPrefetch, HashBased,                   DynamoShortUrlRepository,
   SnowflakeBase62                           CassandraShortUrlRepository

   <<interface>> CacheLayer                  <<interface>> ClickEventSink
        ▲                                              ▲
        |                                              |
   InMemoryCacheLayer (L1 only),              KafkaClickSink,
   TwoTierCacheLayer (Caffeine + Redis)       BatchingClickSink

   ShortUrl (record) ──▶ User (by ownerId)
   ClickEvent (record) ──▶ ShortUrl (by code)
```

---

## 12. Sequence Diagrams

### A. Shorten with KGS-prefetch generator

```
Client   Service    Validators   Blocklist   KgsPrefetchGen   KeyBuffer   Repo (SQL)   Cache    EventBus
  │         │            │           │              │              │            │          │         │
  ├ POST ─▶ │            │           │              │              │            │          │         │
  │         ├ validate ─▶│           │              │              │            │          │         │
  │         │ ◀── ok ────┤           │              │              │            │          │         │
  │         ├ blocked? ─────────────▶│              │              │            │          │         │
  │         │ ◀── no ────────────────┤              │              │            │          │         │
  │         ├ nextCode() ─────────▶  │              │              │            │          │         │
  │         │                        ├ poll ──────▶ │              │            │          │         │
  │         │                        │ ◀ "aZ9kQ2x" ─┤              │            │          │         │
  │         │ ◀── "aZ9kQ2x" ──────── │              │              │            │          │         │
  │         ├ putIfAbsent(ShortUrl) ────────────────────────────▶  │            │          │         │
  │         │ ◀── true ─────────────────────────────────────────── │            │          │         │
  │         ├ cache.put ─────────────────────────────────────────────────────▶  │          │         │
  │         ├ publish(ShortUrlCreated) ────────────────────────────────────────────────────▶│         │
  │ ◀── 200 + ShortUrl ──┤                                                                 │
```

### B. Redirect (cache hit, the 95% path)

```
Browser   CDN     Gateway     Service       CacheLayer (L1)    ClickSink (async)
  │        │         │           │                │                   │
  ├ GET ─▶ │ (miss)  │           │                │                   │
  │        ├ ─────▶ │            │                │                   │
  │        │         ├ resolve("aZ9kQ2x") ─▶      │                   │
  │        │         │           ├ get ──────────▶│                   │
  │        │         │           │ ◀── ShortUrl ──┤                   │
  │        │         │           ├ async publish(ClickEvent) ────────▶│
  │        │         │ ◀── ShortUrl                                   │
  │        │ ◀── 301 + Cache-Control: max-age=86400                   │
  │ ◀── 301 ─┤                                                        │
```

### C. Redirect (cache miss → repo → backfill cache)

```
Browser   Gateway    Service     CacheLayer (L1)    CacheLayer (L2)    Repository
  │          │          │              │                   │                │
  ├ GET ──▶  │          │              │                   │                │
  │          ├ resolve("aZ9kQ2x") ─▶   │                   │                │
  │          │          ├ get ────────▶│                   │                │
  │          │          │ ◀── miss ─── │                   │                │
  │          │          ├ get from L2 ─────────────────▶   │                │
  │          │          │ ◀── miss ───────────────────────  │                │
  │          │          ├ findByCode("aZ9kQ2x") ────────────────────────▶  │
  │          │          │ ◀── ShortUrl ──────────────────────────────────  │
  │          │          ├ L2.put + L1.put                                  │
  │          │ ◀── ShortUrl                                                 │
  │          │ ◀── 301
```

---

## 13. Complete Java Skeleton

```java
// ---------- value objects ----------
public record ShortenRequest(String longUrl, Optional<String> customAlias,
                             Optional<Duration> ttl, Optional<String> userId) {
    public static class Builder { /* ... */ }
}

public record ShortUrl(String code, String longUrl, String ownerId,
                       Instant createdAt, Instant expiresAt,
                       long clickCount, Status status) {
    public boolean isExpired(Instant now) {
        return expiresAt != null && now.isAfter(expiresAt);
    }
}

public enum Status { ACTIVE, EXPIRED, DELETED, BLOCKED }

// ---------- the public contract ----------
public interface UrlShortenerService {
    ShortUrl shorten(ShortenRequest req);
    Optional<ShortUrl> resolve(String code);
    void delete(String code, Principal owner);
    void update(String code, String newLongUrl, Principal owner);
    Page<ShortUrl> listForUser(String userId, PageRequest p);
}

// ---------- generator strategy ----------
public interface CodeGenerator { String nextCode(); }

public final class Base62 {
    public static final char[] ALPHABET =
        "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz".toCharArray();

    public static String encode(long n) {
        if (n == 0) return "0";
        var sb = new StringBuilder();
        while (n > 0) { sb.append(ALPHABET[(int) (n % 62)]); n /= 62; }
        return sb.reverse().toString();
    }
}

public class KgsPrefetchGenerator implements CodeGenerator {
    private static final int CAPACITY  = 1000;
    private static final int LOW_WATER = 200;

    private final BlockingQueue<String> buffer = new ArrayBlockingQueue<>(CAPACITY);
    private final KgsClient kgs;

    public KgsPrefetchGenerator(KgsClient kgs, ScheduledExecutorService scheduler) {
        this.kgs = kgs;
        scheduler.scheduleWithFixedDelay(this::refillIfNeeded, 0, 100, TimeUnit.MILLISECONDS);
    }

    public String nextCode() {
        try { return buffer.take(); }
        catch (InterruptedException e) { Thread.currentThread().interrupt(); throw new RuntimeException(e); }
    }

    private void refillIfNeeded() {
        if (buffer.size() < LOW_WATER) {
            int need = buffer.remainingCapacity();
            kgs.lease(need).forEach(buffer::offer);
        }
    }
}

// ---------- repository ----------
public interface ShortUrlRepository {
    Optional<ShortUrl> findByCode(String code);
    boolean putIfAbsent(ShortUrl url);
    void update(ShortUrl url);
    void incrementClickCount(String code, long delta);
    Page<ShortUrl> findByOwner(String ownerId, PageRequest p);
}

public class SqlShortUrlRepository implements ShortUrlRepository {
    private final JdbcTemplate jdbc;

    public boolean putIfAbsent(ShortUrl u) {
        try {
            jdbc.update("""
                INSERT INTO short_url (code, long_url, owner_id, created_at, expires_at, status)
                VALUES (?, ?, ?, ?, ?, ?)
                """, u.code(), u.longUrl(), u.ownerId(),
                Timestamp.from(u.createdAt()),
                u.expiresAt() == null ? null : Timestamp.from(u.expiresAt()),
                u.status().name());
            return true;
        } catch (DuplicateKeyException e) {
            return false;
        }
    }

    public Optional<ShortUrl> findByCode(String code) {
        return jdbc.query("SELECT * FROM short_url WHERE code = ?",
            new Object[]{code}, ROW_MAPPER).stream().findFirst();
    }
    /* update, incrementClickCount, findByOwner ... */
}

// ---------- cache ----------
public interface CacheLayer {
    Optional<ShortUrl> get(String code);
    void put(String code, ShortUrl url);
    void invalidate(String code);
}

public class TwoTierCacheLayer implements CacheLayer {
    private final Cache<String, ShortUrl> l1;          // Caffeine, per-process
    private final RedisClient l2;                      // shared
    private final Duration l1Ttl, l2Ttl;

    public Optional<ShortUrl> get(String code) {
        var hit1 = l1.getIfPresent(code);
        if (hit1 != null) return Optional.of(hit1);
        var hit2 = l2.getJson(code, ShortUrl.class);
        hit2.ifPresent(u -> l1.put(code, u));          // promote
        return hit2;
    }

    public void put(String code, ShortUrl url) {
        l1.put(code, url);
        l2.setJson(code, url, l2Ttl);
    }

    public void invalidate(String code) {
        l1.invalidate(code);
        l2.del(code);
    }
}

// ---------- click sink ----------
public interface ClickEventSink { void publish(ClickEvent e); }

public class KafkaClickSink implements ClickEventSink {
    private final KafkaProducer<String, byte[]> producer;
    public void publish(ClickEvent e) {
        producer.send(new ProducerRecord<>("clicks", e.code(), serialize(e)));
        // fire-and-forget; producer config: acks=1, linger.ms=5
    }
}

// ---------- the orchestrator ----------
public class DefaultUrlShortenerService implements UrlShortenerService {

    private static final int MAX_ATTEMPTS = 5;

    private final CodeGenerator generator;
    private final ShortUrlRepository repo;
    private final CacheLayer cache;
    private final ClickEventSink clickSink;
    private final List<UrlValidator> validators;
    private final BlocklistFilter blocklist;
    private final AliasReserver reserver;
    private final EventBus bus;
    private final ClockSource clock;

    public ShortUrl shorten(ShortenRequest req) {
        validators.forEach(v -> v.validate(req.longUrl()));
        if (blocklist.isBlocked(req.longUrl())) throw new BlockedUrlException();

        if (req.customAlias().isPresent()) {
            String alias = req.customAlias().get();
            if (reserver.isReserved(alias)) throw new AliasReservedException(alias);
            return persist(alias, req);
        }

        for (int i = 0; i < MAX_ATTEMPTS; i++) {
            String code = generator.nextCode();
            try { return persist(code, req); }
            catch (CodeAlreadyExistsException ignored) { /* retry */ }
        }
        throw new CodeGenerationException("exhausted retries");
    }

    private ShortUrl persist(String code, ShortenRequest req) {
        var url = new ShortUrl(code, req.longUrl(),
            req.userId().orElse(null), clock.now(),
            req.ttl().map(t -> clock.now().plus(t)).orElse(null),
            0, Status.ACTIVE);
        if (!repo.putIfAbsent(url)) throw new CodeAlreadyExistsException(code);
        cache.put(code, url);
        bus.publish(new ShortUrlCreated(url));
        return url;
    }

    public Optional<ShortUrl> resolve(String code) {
        var cached = cache.get(code);
        var url = cached.or(() -> {
            var fromRepo = repo.findByCode(code);
            fromRepo.ifPresent(u -> cache.put(code, u));
            return fromRepo;
        });
        return url.filter(u -> u.status() == Status.ACTIVE && !u.isExpired(clock.now()));
    }

    public void delete(String code, Principal owner) {
        var url = repo.findByCode(code).orElseThrow(NotFoundException::new);
        if (!url.ownerId().equals(owner.id())) throw new ForbiddenException();
        repo.update(new ShortUrl(url.code(), url.longUrl(), url.ownerId(),
            url.createdAt(), url.expiresAt(), url.clickCount(), Status.DELETED));
        cache.invalidate(code);
        bus.publish(new ShortUrlDeleted(code));
    }

    /* update, listForUser ... */
}

// ---------- decorator: rate-limited variant ----------
public class RateLimitedShortenerService implements UrlShortenerService {
    private final UrlShortenerService wrapped;
    private final RateLimiter limiter;        // from your Rate Limiter LLD :)

    public ShortUrl shorten(ShortenRequest req) {
        var key = new LimitKey("api", "user",
            req.userId().orElse("anon"), "POST /shorten");
        var d = limiter.tryAcquire(key, 1);
        if (!d.allowed()) throw new RateLimitExceededException(d.retryAfter());
        return wrapped.shorten(req);
    }
    /* delegates resolve, update, delete, list to wrapped */
}

// ---------- the redirect controller (hot path) ----------
@RestController
public class RedirectController {
    private final UrlShortenerService svc;
    private final ClickEventSink clicks;

    @GetMapping("/{code}")
    public ResponseEntity<Void> redirect(@PathVariable String code,
                                         HttpServletRequest req) {
        var url = svc.resolve(code).orElseThrow(NotFoundException::new);

        // fire-and-forget click logging
        clicks.publish(new ClickEvent(code, Instant.now(),
            hashIp(req.getRemoteAddr()), req.getHeader("User-Agent"),
            req.getHeader("Referer"), geoLookup(req.getRemoteAddr())));

        return ResponseEntity.status(HttpStatus.MOVED_PERMANENTLY)
            .cacheControl(CacheControl.maxAge(Duration.ofDays(1)))
            .location(URI.create(url.longUrl()))
            .build();
    }
}
```

> In the interview, write **`UrlShortenerService`, `CodeGenerator`, `ShortUrlRepository`** interfaces first, then a fully-coded `shorten()` to demonstrate the retry-on-collision loop, and a fully-coded `resolve()` to demonstrate the read-through cache. Don't try to type everything.

---

## 14. Scalability (single node → billions of URLs)

A single node serves a small product. The interesting scale is **100B URLs, 600k QPS reads, 6k QPS writes**.

| Layer | Bottleneck | Scale strategy |
|---|---|---|
| **Redirect (read)** | 600k QPS | **CDN in front** — `Cache-Control: max-age=86400` on 301 responses. CDN absorbs 90%+ of reads. |
| **App tier** | CPU per redirect | Stateless services behind ALB; horizontal scale; auto-scale on QPS. |
| **L1 cache (Caffeine)** | Per-node memory | Top-N hottest keys (~1M entries × 200B = 200 MB) per node. |
| **L2 cache (Redis)** | Fan-out | Redis Cluster sharded by `code` (consistent hashing). 16 shards × 64 GB = 1 TB hot set. |
| **DB writes** | 6k writes/sec peak | Sharded primary by `code` prefix (e.g., 64 shards). Each shard ~100 writes/sec — trivial. |
| **DB reads (cache miss)** | Fall-through | ~1% of total = 6k reads/sec, sharded → < 100 QPS per shard. |
| **Click events** | 600k events/sec | Kafka cluster, partitioned by `code`. Aggregator consumer windows by 10s, batched UPDATE on click_count. |
| **KGS** | Rate of code allocation | Multiple KGS instances, each owning a disjoint key range (Zookeeper for coordination). |
| **Analytics queries** | Long scans | Stream from Kafka → S3 → Athena/BigQuery. Never scan the OLTP DB. |
| **Multi-region** | RTT for global users | Active-active per region; each region has its own KGS range so codes never collide. |

### 14.1 Sharding the URL table

- Shard key: `code` (hash-based). Even distribution; lookups hit one shard.
- 64 logical shards → can re-shard online via consistent hashing.
- Per-owner queries (`listForUser`) need a secondary index on `owner_id` — typically backed by a separate **read model** (e.g., DynamoDB GSI or a denormalised "user → codes" table) since the primary table is sharded by code.

### 14.2 Multi-region

- Active-active. Each region runs its own KGS over a disjoint key prefix range (e.g., region-us = `[0, 9]`-prefixed codes; region-eu = `[A, P]`; region-ap = `[Q, z]`). No cross-region writes for codes.
- The URL table is **replicated globally** (eventually consistent) — DynamoDB Global Tables or Cassandra multi-DC. Reads always go local.
- Updates / deletes are eventually consistent across regions; that's fine for short URLs.

### 14.3 The 99.99% redirect SLO

- The redirect path is the SLO that matters. Strategies:
  - CDN does most of the work — the service tier outage doesn't break already-cached redirects.
  - Two-tier cache means a Redis outage degrades but doesn't kill: L1 still serves hot keys; cold keys fall through to DB.
  - Multi-region active-active means a region outage shifts traffic.
- Click logging being async means a Kafka outage **does not impact redirects** — clicks are dropped (or buffered locally with a ring buffer); analytics has a brief gap.

---

## 15. Extensibility

Every "future change" maps cleanly to one of the relationships/patterns from Section 5–6. **No change touches `DefaultUrlShortenerService`** unless orchestration itself changes — that's OCP working.

| Future change | Where you add code | Where you do **not** touch | Pattern / SOLID lever |
|---|---|---|---|
| New code-gen strategy (Snowflake, hash-based) | New class implementing `CodeGenerator` | Service, repo, cache | **Strategy** + **DIP** |
| New backend (SQL → Dynamo) | New `ShortUrlRepository` impl | Service, generator | **Adapter** + **DIP** |
| New cache (Memcached, in-region L3) | New `CacheLayer` impl | Service, repo | **Strategy** + **DIP** |
| Custom domains (`mybrand.co/abc`) | Add `domainId` field to `ShortUrl`; route by `Host` header | Generator, cache | New field, no class redesign |
| Cross-cutting metrics, logging, rate-limiting | New decorator implementing `UrlShortenerService` | Real service | **Decorator** + **OCP** |
| Per-tenant rate tiers | `TenantTieredResolver` injected into `RateLimitedShortenerService` | Service, generator | Composition |
| Bulk shorten (batch API) | New endpoint that loops over `shorten()` (or batches into single `putAllIfAbsent`) | Service core | New endpoint only |
| Safe-browsing integration | New `BlocklistFilter` impl backed by Google Safe Browsing API | Validators chain | **Strategy** |
| QR code generation | New endpoint `/qr/{code}` that calls `resolve()` then renders | Service, repo | New endpoint only |
| Per-click analytics dashboard | New `@Subscribe` consumer on `clicks` Kafka topic → ClickHouse | Producers | **Observer** + **OCP** |
| URL preview (snapshot of destination) | Async worker subscribes to `ShortUrlCreated`, fetches preview, stores in side table | Hot path | **Observer** |
| Expiry sweeping | `ExpiryReaper` background job; updates status; invalidates cache | Service, generator | Cron + invalidation event |
| Soft-delete vs hard-delete | New `Status.DELETED` already supported; hard-delete = repo method | Service core | Existing FSM |
| New ID encoding (base64, base58) | New `Base64.encode/decode` and a generator that uses it | Other generators | **Strategy** |

**The litmus test in the interview:** when asked *"how would you add X?"*, your answer should be **"add one new class implementing `Y`"** — never *"modify ABC, then DEF, then GHI."* If your answer requires editing 3+ existing files, you have an OCP smell — go back and re-extract a strategy/decorator/repository.

---

## 16. Interview Delivery Playbook

1. **Clarify** — 3-4 minutes of functional + non-functional questions (Section 1). Specifically pin down:
   - read:write ratio (forces the cache + CDN conversation),
   - capacity (forces the code-length / KGS conversation),
   - custom alias support (forces alias-reserver + composability),
   - 301 vs 302 (forces the click-counting conversation).
2. **State assumptions** explicitly. Write them on the board.
3. **Do the capacity math early** (Section 8) — interviewers love this. It demonstrates engineering instinct and grounds the rest of the conversation.
4. **List use cases** (Section 2). Mention bulk shorten, custom alias, and analytics — interviewers may pivot to one of these.
5. **Draw entities & relationships** (Sections 3 & 5). Be explicit: "this is **aggregation** because the generator is injected; this is **composition** because the cache owns its L1; this is **realization** because every generator implements the same one-method interface."
6. **Pull out Strategy** for `CodeGenerator` and `ShortUrlRepository` early — this is the senior-engineer signal.
7. **Walk the code-generation tree in Section 7** — present all 5 candidates, justify why you reject 4 of them, end at **KGS + Pre-fetch**. This is *the* discriminator.
8. **Talk concurrency** (Section 9) — `putIfAbsent` + retry loop is the cleanest pattern. Mention DB unique constraint as the source of truth.
9. **Show the hot path and emphasise it's mostly served by the CDN** (Section 10). The redirect path code is 5 lines; the architecture is everything.
10. **Code one path end-to-end** — `shorten()` with retry loop, *or* `resolve()` with two-tier cache.
11. **Async click logging** — interviewers will ask "what about analytics?" Answer with Kafka + windowed aggregator before they finish the question.
12. **Close with scaling (CDN + sharding + multi-region) & extensibility** — 2 minutes each. Frame each extension as "add one class implementing X" (Section 15) to demonstrate OCP.

Time budget for 60-min round: 5 / 5 / 25 / 15 / 10.

---

## 17. Common Pitfalls to Avoid

- **Picking one code-generation strategy without justifying** — interviewers want to hear the *trade-off tree*, not your favorite.
- **Generating sequential codes without disclosing the enumerability problem** — instant red flag.
- **Random generator without a retry-on-collision loop and bounded retries** — at scale, collisions are guaranteed; pretending otherwise is sloppy.
- **Hashing the URL and treating two-different-URLs-same-code as "rare"** — at billions of URLs and a 7-char prefix, collisions are non-negligible. Need conflict resolution.
- **Putting the click count `UPDATE` on the redirect path** — kills throughput. Always async.
- **Treating the cache as authoritative** — invalidate on update/delete; never mutate the cache without DB confirmation.
- **No CDN in the architecture** — your 600k QPS becomes 600k QPS of app servers. Always front with CDN + `Cache-Control`.
- **301 vs 302 confusion** — 301 is permanent (browser caches forever, you lose click counts after first hit per browser). Default 302 if you want to count every click.
- **Storing long URLs as `VARCHAR(255)`** — many real URLs are longer (Google search URLs can hit 2 KB). Use `TEXT` / `VARCHAR(2048)`.
- **No unique constraint on `code`** — relies on application-level dedup; race conditions guaranteed.
- **Using `String.format("%07d", ...)` for the code** — that's not base62, that's decimal. Lower entropy, longer than needed.
- **Reusing deleted codes** — privacy disaster (a deleted phishing URL's code now resolves to a legitimate site, but old links still point to it).
- **No expiry mechanism** — DB grows unbounded. Even "permanent" URLs benefit from soft-archive after N years.
- **Synchronously calling Safe-Browsing on every shorten** — adds ~100 ms latency. Either async-then-block-future-redirects or pre-check from a local mirror.
- **No rate limiting on `/shorten`** — a script can fill your DB. Compose with a `RateLimiter` (see the Rate Limiter LLD).
- **Not encoding the IP for analytics** — privacy / GDPR. Hash + truncate or store the /24 only.

---

## 18. Closing Pitch & Cheat-Sheet

> "I designed a URL Shortener around three invariants: **the `code` is globally unique and never reassigned**, **the redirect path serves from a CDN + two-tier cache so the app tier is on the cold path**, and **all expensive work (click logging, analytics, safe-browsing) is asynchronous**.
>
> The core is `DefaultUrlShortenerService` that orchestrates a `CodeGenerator` (Strategy — production uses KGS-prefetch with a local key buffer for sub-µs hot-path), a `ShortUrlRepository` (DB unique constraint + `putIfAbsent` is the source of truth for code uniqueness), and a `CacheLayer` (Caffeine L1 + Redis L2, read-through). Cross-cutting concerns like metrics, logging, and rate-limiting are added by **decorators**, never baked into the core.
>
> The redirect path returns `301` with a long `Cache-Control` so the CDN absorbs ~95% of traffic; the rare cache miss falls through L1 → L2 → repo and back-fills both layers. Click events are fire-and-forget into Kafka, aggregated in 10-second windows, and written back to the URL row in batches — the redirect never blocks on a write.
>
> The system extends naturally: new generation strategy = new class implementing `CodeGenerator`; new backend = new `ShortUrlRepository`; new analytics consumer = new subscriber on the Kafka topic. Multi-region scales out by giving each region a disjoint KGS key range, eliminating cross-region coordination on the write path."

### One-page cheat-sheet

| Topic | Answer |
|---|---|
| Public contract | `UrlShortenerService.shorten(req) → ShortUrl`; `resolve(code) → Optional<ShortUrl>` |
| Composition (◆) | `CacheLayer` ◆ Caffeine; `KgsPrefetchGenerator` ◆ KeyBuffer; `MetricsService` ◆ wrapped service |
| Aggregation (◇) | `DefaultUrlShortenerService` ◇ `CodeGenerator`, `Repository`, `Cache`, `Sink`, `Bus` (all injected) |
| Realization (◁) | `CodeGenerator` and `ShortUrlRepository` impls (Strategy pattern) |
| Composition over inheritance | Generator/repo/cache are injected interfaces, not base classes |
| Code length | 7 chars base62 → 3.5 T ids → safe for ≤ 100 B URLs (well below 50% danger zone) |
| Code-gen strategies | Counter / Random+retry / Hash / **KGS+Prefetch** / Snowflake. Production = KGS+Prefetch. |
| Why not counter | Enumerable; single-DB bottleneck |
| Why not random | Collisions grow with fill rate; wasted DB writes |
| Why not hash | Truncation collisions; users want their own code per shorten, not dedup |
| Why KGS wins | No collisions, hot path is local (sub-µs), non-enumerable, multi-region via disjoint ranges |
| Concurrency | DB unique constraint + `putIfAbsent` + bounded retry loop on collision |
| Read path | CDN (95%) → L1 Caffeine → L2 Redis → repo (1%); back-fill on miss |
| Write path | Validate → blocklist → reserver → generator → `putIfAbsent` → cache → publish event |
| Click counting | Async to Kafka; 10s windowed aggregator; batched `UPDATE click_count += ?` |
| Redirect | `301` + `Cache-Control: max-age=86400` for permanent; `302` if click-per-hit needed |
| Sharding | Hash on `code`; 64 logical shards; secondary index on `owner_id` via separate read model |
| Multi-region | Active-active; disjoint KGS ranges per region; eventual consistency for replication |
| Failure modes | CDN outage → app tier still serves; Redis outage → degrade to L1 + repo; Kafka outage → drop clicks (don't break redirect) |
| Storage math | 100 B URLs × 500 B = ~50 TB; trivially sharded |
| Throughput | 6k writes/sec peak, 600k reads/sec peak (90% absorbed by CDN) |
| Patterns | Strategy, Decorator, Adapter, Producer-Consumer, Chain of Responsibility, Observer, Repository, Read-Through Cache, Builder, Factory |

— *End of guide.* Use this as your single source while preparing.
