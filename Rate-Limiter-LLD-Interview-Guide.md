# Rate Limiter — Complete LLD Interview Guide

> A single, end-to-end study guide for an Amazon-style LLD round. Designs a **Rate Limiter** library + service that protects APIs from abuse, supports multiple algorithms (Token Bucket, Leaky Bucket, Fixed Window, Sliding Window Log, Sliding Window Counter), and scales from a single process to a distributed multi-region deployment. Two follow-ups are answered in depth: **Sliding Window vs Token Bucket** (Section 8) and **Distributed Rate Limiting** (Section 14).

---

## Table of Contents

1. [How to Start: Requirement Gathering](#1-how-to-start-requirement-gathering)
2. [User Experience / Use Cases](#2-user-experience--use-cases)
3. [Core Entities](#3-core-entities)
4. [Service / Manager Classes](#4-service--manager-classes)
5. [Class Design & Entity Relationships](#5-class-design--entity-relationships)
6. [Design Patterns Used](#6-design-patterns-used)
7. [Rate Limiting Algorithms (deep dive)](#7-rate-limiting-algorithms-deep-dive)
8. [Sliding Window vs Token Bucket (the comparison)](#8-sliding-window-vs-token-bucket-the-comparison)
9. [Concurrency: The Hard Part](#9-concurrency-the-hard-part)
10. [Request Flow & Response Contract](#10-request-flow--response-contract)
11. [UML Class Diagram](#11-uml-class-diagram)
12. [Sequence Diagrams](#12-sequence-diagrams)
13. [Complete Java Skeleton](#13-complete-java-skeleton)
14. [Distributed Rate Limiting (the second follow-up)](#14-distributed-rate-limiting-the-second-follow-up)
15. [Extensibility](#15-extensibility)
16. [Interview Delivery Playbook](#16-interview-delivery-playbook)
17. [Common Pitfalls to Avoid](#17-common-pitfalls-to-avoid)
18. [Closing Pitch & Cheat-Sheet](#18-closing-pitch--cheat-sheet)

---

## 1. How to Start: Requirement Gathering

Don't write code yet. Drive the conversation in three buckets.

### A. Functional Questions
- "What's being limited — **API requests**, **login attempts**, **SMS sends**, **DB queries**, **bandwidth**?"
- "Limit **per what** — per user, per IP, per API key, per endpoint, per tenant, per geography? Composite (e.g., per user + per endpoint)?"
- "What **rate spec** — `100 req/min`? Multiple tiers (free vs paid)?"
- "**Per-endpoint differentiation** — `/login` is `5/min`, `/search` is `100/min`?"
- "What happens on **deny** — `429 Too Many Requests`? Queue? Reject silently? Return `Retry-After`?"
- "**Burst tolerance** — should a quiet user be allowed a brief spike (token bucket) or strictly capped (sliding window)?"
- "**Dynamic limits** — can limits change at runtime via config? Per-tenant overrides?"
- "**Bypass list** — internal services / health-checks / admin?"
- "**Observability** — metrics on allow/deny rate, headers like `X-RateLimit-Remaining`?"

### B. Non-Functional Questions
- "**Throughput** — peak req/sec the limiter must handle? (e.g., 1M RPS edge gateway)"
- "**Latency budget** — limiter check must add < 1 ms p99."
- "**Availability** — if the limiter backend is down, **fail-open** (allow) or **fail-closed** (deny)? Most production systems choose fail-open at the edge to avoid cascading outages."
- "**Accuracy** — strict (no over-allowance) vs approximate (slight over-allowance OK for performance)?"
- "**Distributed** — single process, or many gateway nodes that must agree?"
- "**Persistence** — survives restart? Or in-memory is fine?"

### C. Scope Boundary
- "Should I focus on the **algorithms + library API**, or also **distributed coordination + admin plane**?"
- "Are we designing the **edge gateway component** (close to user) or **per-service quota enforcement** (close to service)?"

> **Pro tip — state assumptions explicitly:**
> *"I'll design a rate-limiter library that supports pluggable algorithms (Token Bucket default, Sliding Window Counter for strict accuracy), pluggable storage (in-memory for single-process, Redis for distributed), per-key composable limits (user + endpoint), p99 < 1 ms, fail-open on backend failure, and emits standard `X-RateLimit-*` headers."*

---

## 2. User Experience / Use Cases

Walk through who interacts with the system:

1. **API request** arrives at the gateway → limiter is asked `tryAcquire(key, cost=1)`.
2. **Allowed** → request proceeds; response headers include `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.
3. **Denied** → gateway returns `429` with `Retry-After: <seconds>` header; metrics counter `denied{reason=quota}` increments.
4. **Burst** — quiet user makes 20 quick calls; token-bucket allows the burst up to `capacity`, then throttles to `refillRate`.
5. **Dynamic config** — admin updates `/login` limit from 5/min to 10/min; new limit takes effect within seconds (config push).
6. **Tenant tier upgrade** — a free-tier customer upgrades; their key now uses the `paid` tier rule without code change.
7. **Backend failure** — Redis cluster degraded; limiter falls back to local in-memory mode and emits `BackendDegraded` metric. Requests keep flowing (fail-open).
8. **Cost-weighted requests** — a `/bulk-export` call costs `10` tokens; a normal call costs `1`. Same algorithm, different cost.
9. **Bypass** — internal health check (`/healthz`) skips the limiter entirely (allow-list rule).
10. **Observability** — operator queries Grafana to see denied rate per endpoint per tenant in last 5 min.

Each use case maps directly to a service method or a configuration knob.

---

## 3. Core Entities

```java
// ---------- the public contract ----------
public interface RateLimiter {
    /** Try to consume `cost` permits for this key. */
    Decision tryAcquire(String key, int cost);
}

public record Decision(
    boolean allowed,
    long    remaining,         // permits left in current window
    long    limit,             // total limit
    Instant resetAt,           // when the window/refill resets fully
    Duration retryAfter        // null if allowed
) {
    public static Decision allow(long rem, long lim, Instant reset) { ... }
    public static Decision deny(long lim, Instant reset, Duration retry) { ... }
}

// ---------- key model ----------
public record LimitKey(
    String namespace,          // e.g., "api"
    String dimension,          // e.g., "userId" / "ip" / "apiKey"
    String identifier,         // the actual user/ip/key
    String resource            // e.g., "POST /login"  (optional)
) {
    public String asString() { return namespace + ":" + dimension + ":" + identifier + ":" + resource; }
}

// ---------- the rule applied to a key ----------
public record RateLimitRule(
    String          ruleId,
    long            limit,       // e.g., 100
    Duration        window,      // e.g., 1 minute
    long            burst,       // capacity (token-bucket only); often == limit
    Algorithm       algorithm,   // TOKEN_BUCKET, SLIDING_WINDOW_COUNTER, etc.
    Set<String>     applyTo,     // matchers: tenant ids, endpoints, etc.
    int             priority     // higher wins when multiple rules match
) {}

public enum Algorithm {
    FIXED_WINDOW,
    SLIDING_WINDOW_LOG,
    SLIDING_WINDOW_COUNTER,
    TOKEN_BUCKET,
    LEAKY_BUCKET
}

// ---------- per-algorithm state ----------
public abstract class LimiterState {
    protected final String key;
    protected volatile long lastUpdatedAt;        // millis
}

public class TokenBucketState extends LimiterState {
    AtomicLong tokensTimes1000;                   // scaled int for fractional refill
    long       capacity;
    double     refillRatePerMs;
}

public class SlidingWindowCounterState extends LimiterState {
    AtomicLong currentWindowCount;
    AtomicLong previousWindowCount;
    long       currentWindowStartMs;
    long       windowSizeMs;
}

public class FixedWindowState extends LimiterState {
    AtomicLong count;
    long       windowStartMs;
}

public class SlidingWindowLogState extends LimiterState {
    Deque<Long> requestTimestampsMs;              // guarded by per-key lock
}

// ---------- storage abstraction ----------
public interface LimiterStore {
    /** Atomic read-modify-write on the key's state. Returns the resulting Decision. */
    Decision applyAlgorithm(LimitKey key, RateLimitRule rule, int cost, AlgorithmFn fn);
}

public class InMemoryStore  implements LimiterStore { /* ConcurrentHashMap<String, LimiterState> */ }
public class RedisStore     implements LimiterStore { /* Lua script for atomicity */ }

// ---------- rule resolution ----------
public interface RuleResolver {
    Optional<RateLimitRule> resolve(LimitKey key, RequestContext ctx);
}
```

> **Why `LimiterState` is abstract:** each algorithm has a fundamentally different state shape (tokens vs counts vs deque of timestamps). Polymorphism keeps the storage layer free of `if (algorithm == ...)` ladders.

> **Why `Decision` is a record (immutable):** it's returned to many threads concurrently; immutability means no defensive copies and no race on the response.

---

## 4. Service / Manager Classes

| Class | Responsibility |
|---|---|
| `RateLimiter` *(interface)* | The public façade. One method: `tryAcquire(key, cost)`. |
| `DefaultRateLimiter` | Default impl: resolves rule → delegates to algorithm via store. |
| `Algorithm` *(interface)* | Encapsulates one algorithm's logic (token-bucket, sliding-window, etc.). |
| `TokenBucketAlgorithm`, `SlidingWindowCounterAlgorithm`, `FixedWindowAlgorithm`, `LeakyBucketAlgorithm`, `SlidingWindowLogAlgorithm` | Concrete strategies. |
| `LimiterStore` *(interface)* | Atomic read-modify-write of state per key. |
| `InMemoryStore`, `RedisStore`, `MemcachedStore` | Concrete stores. |
| `RuleResolver` *(interface)* | Pick the highest-priority rule that matches a key + request context. |
| `ConfigurableRuleResolver` | Reads rules from `RuleRepository` (DB / config server) with hot reload. |
| `RuleRepository` | CRUD on rules; backed by Postgres / etcd / config server. |
| `BypassPolicy` | Allow-list (health checks, internal service-to-service). |
| `MetricsRecorder` | Emits `allowed`, `denied`, `latency`, `backend_failure` to Prometheus. |
| `EventBus` | `LimitExceeded`, `RuleUpdated`, `BackendDegraded` consumed by alerting/audit. |
| `ClockSource` | Abstracted clock; injected for testability. |
| `FailoverDecider` | If backend store fails → fall back to local store + record event. |
| `RateLimitHeaderWriter` | Builds `X-RateLimit-*` headers from `Decision`. |

> **SRP:** the limiter façade orchestrates. The algorithm computes. The store persists atomically. The resolver picks rules. Mixing these is the #1 design smell in candidate solutions.

---

## 5. Class Design & Entity Relationships

> Interviewers grade you heavily on **how classes are wired together**, not just which classes you list. Be explicit about the relationship type (composition / aggregation / inheritance / association / realization) and *why*.

### 5.1 Class Design Principles (SOLID applied here)

| Principle | Where it shows up in this design |
|---|---|
| **S — Single Responsibility** | `Algorithm` only computes allow/deny + new state. `LimiterStore` only persists. `RuleResolver` only picks rules. `DefaultRateLimiter` only orchestrates. |
| **O — Open/Closed** | New algorithm, new storage backend, new rule source = **add a class**, do not modify existing ones. |
| **L — Liskov Substitution** | Any `Algorithm` impl is a drop-in for the limiter. Any `LimiterStore` impl works without the limiter knowing. |
| **I — Interface Segregation** | `RateLimiter` exposes one method. `LimiterStore`, `Algorithm`, `RuleResolver`, `MetricsRecorder` are small focused contracts. |
| **D — Dependency Inversion** | `DefaultRateLimiter` depends on the **interfaces** (`Algorithm`, `LimiterStore`, `RuleResolver`, `ClockSource`, `EventBus`), not concrete classes. Wired by DI/factory at boot. |

**Composition over inheritance — the rule I follow:**
1. If two classes "differ only in algorithm" → use **Strategy** (composition), not subclassing. → `Algorithm`, `LimiterStore`, `RuleResolver`.
2. Inheritance is for **specialization of state shape**. → `LimiterState` subclasses (TokenBucket vs SlidingWindow have genuinely different fields).
3. Prefer **interfaces over abstract classes** at the seams (algorithm, store, resolver, clock, bus) — keeps the system testable and the hierarchy shallow.
4. Composition lets us **decorate** a real limiter with `MetricsRateLimiter`, `LoggingRateLimiter`, `FailoverRateLimiter` without touching the core.

### 5.2 UML Notation Legend

| Symbol | Relationship | Meaning | Lifecycle |
|---|---|---|---|
| `◆──` (filled diamond) | **Composition** | Strong "owns-a". Part cannot exist without the whole. | Whole creates and destroys part. |
| `◇──` (hollow diamond) | **Aggregation** | Weak "has-a". Part can exist independently. | Part outlives the whole. |
| `──▶` (solid arrow) | **Association** | "Uses" or "knows about" (often by id/reference). | Independent. |
| `──△` (hollow triangle, solid line) | **Inheritance (is-a)** | Subclass extends concrete/abstract base. | N/A |
| `──◁` (hollow triangle, dashed line) | **Realization (implements)** | Class implements an interface. | N/A |
| `─ ─ ─▶` (dashed arrow) | **Dependency** | Transient use (parameter, local variable). | Short-lived. |

### 5.3 Relationship Map for the Rate Limiter

| Owner | Relationship | Member | Why this choice |
|---|---|---|---|
| `DefaultRateLimiter` | ◇ Aggregation | `Algorithm` *(interface)* | Strategy injected at boot; algorithm outlives any single request; swappable per rule. |
| `DefaultRateLimiter` | ◇ Aggregation | `LimiterStore` *(interface)* | Storage injected; can be in-mem, Redis, or custom — limiter doesn't care. |
| `DefaultRateLimiter` | ◇ Aggregation | `RuleResolver`, `ClockSource`, `EventBus`, `MetricsRecorder` | Collaborators wired by DI, not owned. |
| `LimiterStore` | ◆ Composition | `LimiterState[]` (per-key) | Store owns the state map; tearing down the store invalidates state. |
| `LimiterState` | △ Inheritance | `TokenBucketState`, `SlidingWindowCounterState`, `FixedWindowState`, `LeakyBucketState`, `SlidingWindowLogState` | True is-a; each subclass has a different state shape (LSP holds because the algorithm and state come as a matched pair). |
| `Algorithm` *(interface)* | ◁ Realization | `TokenBucketAlgorithm`, `SlidingWindowCounterAlgorithm`, `FixedWindowAlgorithm`, `LeakyBucketAlgorithm`, `SlidingWindowLogAlgorithm` | Strategy pattern — interchangeable implementations of one contract. |
| `LimiterStore` *(interface)* | ◁ Realization | `InMemoryStore`, `RedisStore`, `MemcachedStore` | Strategy / Adapter — pluggable backend. |
| `RuleResolver` *(interface)* | ◁ Realization | `StaticRuleResolver`, `ConfigurableRuleResolver`, `TenantTieredResolver` | Strategy — different sources & matching logic. |
| `RateLimitRule` | ──▶ Association | `Algorithm` (by enum) | Rule references which algorithm to use, by id, not by ownership. |
| `Decision` | ──▶ Association | `RateLimitRule` (by id, optional) | Returned to caller along with rule context. |
| `MetricsRateLimiter` (decorator) | ◆ Composition + ◁ Realization | wraps `RateLimiter` | Decorator pattern — wraps the real limiter for cross-cutting concerns. |
| `FailoverRateLimiter` (decorator) | ◆ Composition + ◁ Realization | wraps `RateLimiter` (primary + fallback) | Same — adds resilience without touching the core. |
| `BypassPolicy` | ──▶ Association | `LimitKey`, `RequestContext` | Read-only; consulted before the limiter is invoked. |

### 5.4 Visual ER (with relationship symbols)

```
RateLimiter (interface)
    ▲
    ├─◁── DefaultRateLimiter ◇── Algorithm        ──◁── TokenBucket | SlidingWindowCounter |
    │                       ◇── LimiterStore     ──◁── InMemory | Redis | Memcached
    │                       ◇── RuleResolver     ──◁── Static | Configurable | TenantTiered
    │                       ◇── ClockSource, EventBus, MetricsRecorder
    │
    ├─◁── MetricsRateLimiter   ◆── RateLimiter    (Decorator)
    ├─◁── LoggingRateLimiter   ◆── RateLimiter    (Decorator)
    └─◁── FailoverRateLimiter  ◆── RateLimiter (primary)
                               ◆── RateLimiter (fallback)

LimiterStore ◆── LimiterState ──△── TokenBucketState | SlidingWindowCounterState |
                                    FixedWindowState | LeakyBucketState | SlidingWindowLogState

RateLimitRule ──▶ Algorithm (by enum)
RuleResolver  ──▶ RateLimitRule
Decision      ──▶ RateLimitRule (optional, for headers)
```

### 5.5 The "why composition here, why inheritance there" call-out

> *"Why is `Algorithm` an interface injected into `DefaultRateLimiter` instead of `DefaultRateLimiter` extending an `AbstractTokenBucketLimiter`?"*

Because algorithm choice **varies per rule** (some endpoints want token-bucket for burst tolerance, some want sliding-window for strict accuracy), can be **changed at runtime via config push**, and the same algorithm can be **wrapped with decorators** (metrics, logging, failover). Subclassing would explode into `TokenBucketRateLimiter`, `SlidingWindowRateLimiter`, … and would prevent combining rules. Composition keeps the orchestrator stable and the policies pluggable — that's the **Open/Closed Principle** in practice.

> *"Why is `LimiterState` inheritance instead of one giant class with all fields?"*

Because the state shape is **fundamentally different** per algorithm — tokens are not counts are not timestamp deques. A god-class would carry unused fields (waste memory at high cardinality) and force every algorithm to know how to ignore the irrelevant ones (violates SRP). Subclassing aligns each state with its algorithm and lets the JVM allocate exactly what's needed.

> *"Why are `MetricsRateLimiter` / `FailoverRateLimiter` decorators, not features baked into `DefaultRateLimiter`?"*

Because metrics and failover are **cross-cutting**: every limiter benefits from them, and not every deployment wants both. With decorators, a developer composes `new MetricsRateLimiter(new FailoverRateLimiter(redisLimiter, localLimiter))` at boot — no edits to the core. This is OCP and DIP working together.

### 5.6 Lifecycle invariants (a direct consequence of composition choices)

- The `LimiterStore` owns per-key `LimiterState` and may **evict** stale entries (LRU + TTL). Eviction is safe because state is reconstructible (next request creates a fresh full bucket).
- A `RateLimitRule` is **immutable**; updates create a new revision. The `RuleResolver` swaps the active version atomically (`AtomicReference<Map<MatchKey, Rule>>`).
- `Decision` is immutable — safe to share across threads / serialize to response headers.
- The `Algorithm` is **stateless** — it operates on `LimiterState` passed in. This is critical: a single `TokenBucketAlgorithm` instance serves millions of keys.

### 5.7 Cardinality summary

```
DefaultRateLimiter (1) ◇──< (N) Algorithm registry  (one per Algorithm enum)
DefaultRateLimiter (1) ◇──── (1) LimiterStore       (active backend)
DefaultRateLimiter (1) ◇──── (1) RuleResolver
LimiterStore       (1) ◆──< (N) LimiterState        (one per active LimitKey)

RuleResolver       (1) ──< (N) RateLimitRule
RateLimitRule      (1) ──> (1) Algorithm            (by enum)
LimitKey           (1) ──> (0..1) RateLimitRule     (highest-priority match)
```

Key invariants:
- **At most one in-flight read-modify-write per key** — guaranteed by the store's atomic operation (CAS for in-mem, Lua script for Redis).
- A `LimiterState` may be evicted at any time; the next request rebuilds it from the rule's defaults — *correctness is not affected*, only burst behavior immediately after eviction.
- The `Algorithm` is stateless and thread-safe; only the `LimiterState` it operates on needs synchronization.

---

## 6. Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | `Algorithm`, `LimiterStore`, `RuleResolver` | Swap algorithm / backend / rule source independently. |
| **Decorator** | `MetricsRateLimiter`, `LoggingRateLimiter`, `FailoverRateLimiter` wrapping the real one | Cross-cutting concerns added without modifying the core. |
| **Adapter** | `RedisStore`, `MemcachedStore` adapt vendor SDKs to `LimiterStore` | Hide vendor differences behind one interface. |
| **Factory** | `AlgorithmFactory.create(rule)` → returns the right algorithm impl | Centralize selection logic. |
| **Singleton** | `DefaultRateLimiter`, `EventBus` | Single instance per process; injected via DI for testability. |
| **Observer / Event Bus** | `LimitExceeded`, `RuleUpdated`, `BackendDegraded` → alerting, dashboards, audit subscribe | Decouple side-effects from the hot path. |
| **Template Method** | `AbstractAlgorithm.apply(state, cost)` skeleton with `tick()` and `tryConsume()` hooks | Reuse update-then-decide logic. |
| **Chain of Responsibility** | Pre-check pipeline: `BypassPolicy` → `BlocklistPolicy` → `Limiter` | Each can short-circuit. |
| **Repository** | `RuleRepository` for rule CRUD | Hide persistence; allow swap (DB / etcd / file). |
| **Command** | `IncrementCommand`, `RefillCommand` (when batched for distributed mode) | Queueable, retryable. |
| **Builder** | `RateLimitRule.Builder()`, `Decision.Builder()` with many optional fields | Immutable + readable construction. |
| **Null Object** | `NoopRateLimiter` for "unprotected" routes; `AlwaysAllowAlgorithm` for testing | Avoid `if (limiter != null)` everywhere. |

### 6.1 Pattern ↔ Relationship ↔ SOLID (the "why" interviewers want)

| Pattern | Relationship it creates | SOLID principle it enforces |
|---|---|---|
| Strategy (`Algorithm`, `LimiterStore`) | Aggregation + Realization | **OCP** (add a new algorithm/backend without touching the orchestrator), **DIP** (orchestrator depends on the interface) |
| Decorator (`MetricsRateLimiter`, `FailoverRateLimiter`) | Composition + Realization (same interface) | **OCP** (cross-cutting concerns added without modifying the wrapped class), **SRP** (each decorator owns one concern) |
| Adapter (`RedisStore`, `MemcachedStore`) | Composition + Realization | Hides vendor SDK differences; limiter depends on the interface, not the SDK |
| Template Method (`AbstractAlgorithm`) | Inheritance | DRY for the read-modify-write skeleton; subclasses fill the variant step |
| Chain of Responsibility (pre-check pipeline) | Composition (each filter holds the next) | **OCP** (insert a new filter without touching others), **SRP** (one filter, one rule) |
| Observer / Event Bus | Aggregation (subscribers) + Realization (`Subscriber` interface) | **OCP** (new subscriber, no producer change), decouples side-effects |
| Repository (`RuleRepository`) | Aggregation + Realization | **DIP** (resolver depends on repo interface, not on JDBC/JPA) |
| Factory (`AlgorithmFactory`) | Dependency | Hides constructor complexity; centralises rule → algorithm mapping |
| Builder (`RateLimitRule`) | Composition (builder owns the partial object) | Immutability + readable construction with many optional fields |
| Singleton (`EventBus`) | — | Single shared resource; inject through DI to keep it testable |
| Null Object (`NoopRateLimiter`) | Realization | Avoids null-checks at every caller; cleaner tests |

---

## 7. Rate Limiting Algorithms (deep dive)

```java
public interface Algorithm {
    /** Mutates state in-place (atomically) and returns a Decision. */
    Decision apply(LimiterState state, RateLimitRule rule, int cost, long nowMs);
}
```

The store guarantees the call is atomic per key. Algorithms are stateless.

### A. Fixed Window Counter
- Bucket by floor(`now / window`). Counter resets each window.
- **Pros:** trivial — one counter, one timestamp. O(1) memory, O(1) time.
- **Cons:** **boundary burst problem** — 100 req at second 59 of window 1 + 100 req at second 1 of window 2 = 200 req in 2 seconds for a "100/min" limit.

```java
class FixedWindowAlgorithm implements Algorithm {
    public Decision apply(LimiterState s, RateLimitRule r, int cost, long now) {
        var st = (FixedWindowState) s;
        long bucket = now / r.window().toMillis();
        if (bucket != st.windowStartMs / r.window().toMillis()) {
            st.windowStartMs = bucket * r.window().toMillis();
            st.count.set(0);
        }
        long after = st.count.addAndGet(cost);
        if (after > r.limit()) {
            st.count.addAndGet(-cost);          // rollback
            return Decision.deny(...);
        }
        return Decision.allow(r.limit() - after, ...);
    }
}
```

### B. Sliding Window Log (most accurate, most expensive)
- Store every request's timestamp. On each request, drop timestamps older than `now - window`, count the rest, allow if count < limit.
- **Pros:** **exact** — no boundary burst, no approximation.
- **Cons:** O(N) memory per key where N = limit. At 1000 req/min/user × 10M users = 10B timestamps. Killer for popular keys.

```java
class SlidingWindowLogAlgorithm implements Algorithm {
    public Decision apply(LimiterState s, RateLimitRule r, int cost, long now) {
        var st = (SlidingWindowLogState) s;
        synchronized (st) {                                   // per-key lock
            long cutoff = now - r.window().toMillis();
            while (!st.requestTimestampsMs.isEmpty()
                && st.requestTimestampsMs.peekFirst() < cutoff) {
                st.requestTimestampsMs.pollFirst();
            }
            if (st.requestTimestampsMs.size() + cost > r.limit())
                return Decision.deny(...);
            for (int i = 0; i < cost; i++) st.requestTimestampsMs.addLast(now);
            return Decision.allow(r.limit() - st.requestTimestampsMs.size(), ...);
        }
    }
}
```

### C. Sliding Window Counter (the practical sweet spot)
- Keep a counter for the **current** window and **previous** window. Estimate via weighted blend:
  `effective = previous * (1 - elapsedInCurrent / window) + current`.
- **Pros:** O(1) memory, O(1) time, **near-exact** (worst-case error ≈ rate at the boundary, typically < 1%).
- **Cons:** approximation; not strict.

```java
class SlidingWindowCounterAlgorithm implements Algorithm {
    public Decision apply(LimiterState s, RateLimitRule r, int cost, long now) {
        var st = (SlidingWindowCounterState) s;
        long winSize = r.window().toMillis();
        long curStart = (now / winSize) * winSize;
        if (curStart != st.currentWindowStartMs) {
            // Slide: previous := current; current := 0
            st.previousWindowCount.set(st.currentWindowCount.get());
            st.currentWindowCount.set(0);
            st.currentWindowStartMs = curStart;
        }
        double elapsed = (now - curStart) / (double) winSize;
        double weighted = st.previousWindowCount.get() * (1 - elapsed)
                        + st.currentWindowCount.get() + cost;
        if (weighted > r.limit())
            return Decision.deny(...);
        st.currentWindowCount.addAndGet(cost);
        return Decision.allow(r.limit() - (long) weighted, ...);
    }
}
```

### D. Token Bucket (the most popular for APIs)
- Bucket of capacity `B` tokens; refilled at `R` tokens/sec; each request consumes `cost` tokens.
- Allows **bursts** up to `B` and steady-state rate `R`. Industry default (AWS, GCP, NGINX, Stripe).
- O(1) memory and time.

```java
class TokenBucketAlgorithm implements Algorithm {
    public Decision apply(LimiterState s, RateLimitRule r, int cost, long now) {
        var st = (TokenBucketState) s;
        // refill based on elapsed time
        long elapsed = now - st.lastUpdatedAt;
        long refilled = (long) (elapsed * st.refillRatePerMs * 1000);   // x1000 for fractional
        long tokens = Math.min(st.capacity * 1000L,
                               st.tokensTimes1000.get() + refilled);
        st.lastUpdatedAt = now;

        long needed = cost * 1000L;
        if (tokens < needed) {
            st.tokensTimes1000.set(tokens);
            long waitMs = (long) ((needed - tokens) / (st.refillRatePerMs * 1000));
            return Decision.deny(r.limit(), Instant.ofEpochMilli(now + waitMs),
                                 Duration.ofMillis(waitMs));
        }
        st.tokensTimes1000.set(tokens - needed);
        return Decision.allow((tokens - needed) / 1000, r.limit(), ...);
    }
}
```

### E. Leaky Bucket (queue model)
- Requests enter a FIFO queue; the queue is drained at fixed rate `R`. If full, deny.
- Smooths bursts into a constant output rate (great for downstream services with hard capacity).
- More commonly implemented as a counter-based variant ("leaky bucket as a meter") which behaves like token bucket but conceptually inverted (we track "water level" rising; it leaks out at rate R).

---

## 8. Sliding Window vs Token Bucket (the comparison)

> This is the single most-asked follow-up. Have a crisp answer ready.

### 8.1 Side-by-side

| Aspect | Token Bucket | Sliding Window Counter |
|---|---|---|
| **State per key** | `tokens`, `lastUpdatedAt` (~16 bytes) | `currentCount`, `previousCount`, `currentWindowStart` (~24 bytes) |
| **Time complexity** | O(1) per request | O(1) per request |
| **Burst tolerance** | **Yes** — up to `capacity` tokens at once | **No** — strictly enforces rate over the window |
| **Steady-state rate** | `refillRate` (smooth) | `limit / window` (smooth, but can oscillate near boundary) |
| **Boundary burst** | None (continuous time model) | Mitigated (weighted), still ~1% error worst case |
| **Strictness** | "Allows up to `B` then `R/sec`" | "Never more than `limit` per `window`" |
| **User experience** | Friendly — quiet users get a small spike for free | Harsh — quiet users still capped strictly |
| **Backpressure semantics** | `Retry-After = (cost - tokens) / R` is exact | `Retry-After` is a window-based estimate |
| **Distributed cost** | One Redis call (`HINCRBY` + `HSET`) | One Redis call (Lua to read prev+cur, blend, increment) |
| **Common use** | API gateways (AWS, Stripe, GitHub), CDN edge | Strict quotas (login attempts, OTP sends, billing meters) |

### 8.2 When to pick which (interview-grade rule of thumb)

- **Pick Token Bucket when:**
  - User-facing APIs where occasional bursts are desirable (autocomplete, dashboard refresh).
  - You can express the limit as "B burst + R sustained" naturally.
  - You want exact `Retry-After` so clients can back off precisely.
  - Industry compatibility — most rate-limit headers (`X-RateLimit-Reset`) match the token-bucket mental model.

- **Pick Sliding Window Counter when:**
  - Strict quotas with hard ceilings (e.g., "max 5 OTP per phone per hour" — regulators don't care about your burst story).
  - Billing meters where over-counting costs money.
  - You want O(1) memory + better-than-fixed-window accuracy without the cost of sliding-window-log.

- **Pick Sliding Window Log only when:**
  - You need **exact** accuracy AND keys are low-cardinality OR limits are small.
  - Audit / forensics needs the timestamp trail anyway.

- **Avoid Fixed Window** in production unless boundary burst is acceptable. It's a teaching algorithm.

### 8.3 The "two-level" pro tip

Many production gateways layer **both**:
1. **Token bucket** at the edge per-IP for DDoS protection (allows brief spikes, smooths flooding).
2. **Sliding window counter** per-API-key per-endpoint for billing/quota correctness (strict ceiling).

The two limiters compose — each request must pass both. State this in the interview to score senior-engineer points.

### 8.4 Worked example to sell the difference

Suppose limit = `10 req / 10s`. A user is silent for 9 seconds, then sends 15 requests in 1 second.

| Algorithm | Behavior |
|---|---|
| **Fixed Window** (window aligned at second 0) | All 15 allowed if it falls in one window; first 10 of 15 allowed if it crosses boundary. Worst case: 20 allowed in 2 seconds. |
| **Sliding Window Counter** | Allows ~10 (weighted blend will deny excess). |
| **Sliding Window Log** | Allows exactly 10. |
| **Token Bucket** (capacity=10, refill=1/s) | Allows all 10 tokens immediately (burst), then denies until tokens refill 1/s. Net: ~10 in the burst, then 1/s. |

Token bucket is **friendlier** (the user got 10 instantly), sliding window is **stricter** (no burst). Both end up at the same long-run rate.

---

## 9. Concurrency: The Hard Part

Two requests arrive for the **same key** at the **same instant**. Both want the last token. Exactly one must succeed.

### 9.1 Single process

#### Options (worst → best)

1. **`synchronized` on a global lock** — works, kills throughput. ❌
2. **Per-key `synchronized`** — better, requires interning the key string. ⚠️
3. **`ConcurrentHashMap.compute(key, fn)`** — atomic per-key remap; the function runs under the bucket lock. ✅
4. **Lock-free CAS on `AtomicLong`** — fastest for token-bucket where state is one number. ✅✅

```java
// option 3: ConcurrentHashMap.compute - clean and correct
class InMemoryStore implements LimiterStore {
    private final ConcurrentHashMap<String, LimiterState> states = new ConcurrentHashMap<>();

    public Decision applyAlgorithm(LimitKey key, RateLimitRule rule, int cost, AlgorithmFn fn) {
        AtomicReference<Decision> out = new AtomicReference<>();
        states.compute(key.asString(), (k, existing) -> {
            LimiterState st = (existing != null) ? existing : newStateFor(rule);
            out.set(fn.apply(st, rule, cost, clock.nowMs()));
            return st;
        });
        return out.get();
    }
}
```

```java
// option 4: lock-free CAS for token-bucket (hottest path)
class TokenBucketAlgorithm implements Algorithm {
    public Decision apply(LimiterState s, RateLimitRule r, int cost, long now) {
        var st = (TokenBucketState) s;
        while (true) {
            long current = st.tokensTimes1000.get();
            long lastUpdate = st.lastUpdatedAt;
            long refilled = Math.min(r.burst() * 1000L,
                                     current + (long)((now - lastUpdate) * r.refillPerMs() * 1000));
            long needed = cost * 1000L;
            if (refilled < needed)
                return Decision.deny(...);
            if (st.tokensTimes1000.compareAndSet(current, refilled - needed)) {
                st.lastUpdatedAt = now;       // benign race: monotonic; small skew OK
                return Decision.allow(...);
            }
            // CAS failed: retry
        }
    }
}
```

### 9.2 Eviction & memory

`ConcurrentHashMap<String, LimiterState>` will grow unbounded across millions of users. Use:
- **Caffeine** with size + TTL eviction (`maximumSize=1M, expireAfterAccess=10*window`).
- Eviction is safe — the next request rebuilds a fresh full bucket; small over-allowance is acceptable.

### 9.3 The hot-key problem

A single popular key (one celebrity user, one bot IP) gets thousands of req/sec. Even per-key locks become contended.

- **Sharded counters** — split the bucket into N stripes; each request hashes to a stripe. Sum stripes for the limit check. Trades exactness for throughput (slight over-allowance).
- **Local pre-check + Redis fan-in** — see Section 14.

> See Section 14 for the distributed concurrency story.

---

## 10. Request Flow & Response Contract

### Inbound flow

```
1. RequestFilter intercepts request.
2. BypassPolicy.shouldBypass(req)?  yes → forward, skip limiter.
3. LimitKey key = keyExtractor.extract(req)         // e.g., user:42:POST /search
4. RateLimitRule rule = ruleResolver.resolve(key, ctx)
   if absent → forward, skip limiter (default-allow).
5. Decision d = limiter.tryAcquire(key, cost=1)
6. headerWriter.writeHeaders(response, d)
7. if d.allowed → forward
   else → respond 429 with body { "retryAfterMs": d.retryAfter, "limit": d.limit }
8. metrics.record(rule.id, d.allowed)
9. if !d.allowed → bus.publish(LimitExceeded(key, rule, ctx))
```

### Standard response headers

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | The full limit (e.g., 100) |
| `X-RateLimit-Remaining` | Permits remaining in the window/bucket |
| `X-RateLimit-Reset` | Unix seconds when the bucket fully refills / window resets |
| `Retry-After` *(on 429 only)* | Seconds the client should wait before retrying |

Following IETF draft `draft-ietf-httpapi-ratelimit-headers` keeps clients (SDKs, ELB, Cloudflare) interoperable.

### Cost-weighted requests

Not every request is equal. `cost` is a parameter on `tryAcquire`:
- Default `cost = 1`.
- Heavy endpoints (bulk export, ML inference) declare `cost = 10` via annotation/metadata.
- Token bucket and sliding-window counter both handle `cost > 1` natively.

---

## 11. UML Class Diagram

```
                    <<interface>>
                    +----------------------+
                    |    RateLimiter       |
                    +----------------------+
                    | tryAcquire(key, cost)|
                    +----------+-----------+
                               ▲
        ┌──────────────────────┼──────────────────────┬──────────────────────┐
        |                      |                      |                      |
+-----------------+   +------------------+    +------------------+   +-------------------+
| DefaultRate     |   | MetricsRate      |    | LoggingRate      |   | FailoverRate      |
| Limiter         |   | Limiter (decor.) |    | Limiter (decor.) |   | Limiter (decor.)  |
+-----------------+   +------------------+    +------------------+   +-------------------+
| algorithm       |   | wrapped          |    | wrapped          |   | primary, fallback |
| store           |   | metrics          |    | logger           |   | failureDecider    |
| ruleResolver    |   +------------------+    +------------------+   +-------------------+
| clock, bus      |
+--------+--------+
         |
         | uses
         ▼
   <<interface>> Algorithm                    <<interface>> LimiterStore
        ▲                                              ▲
        |                                              |
   TokenBucket, SlidingWindowCounter,            InMemoryStore, RedisStore,
   SlidingWindowLog, FixedWindow,                MemcachedStore
   LeakyBucket
        |
        | operates on
        ▼
   LimiterState ──△── TokenBucketState | SlidingWindowCounterState |
                      FixedWindowState | LeakyBucketState | SlidingWindowLogState

   <<interface>> RuleResolver         RateLimitRule
        ▲                              | ruleId, limit, window, burst,
        |                              | algorithm, applyTo, priority
   StaticRuleResolver,                 +-----------------------------+
   ConfigurableRuleResolver,
   TenantTieredResolver
```

---

## 12. Sequence Diagrams

### A. Allowed request (in-memory store, token bucket)

```
Client   Filter   RateLimiter   RuleResolver   InMemoryStore   TokenBucketAlgo   MetricsRecorder
  │         │           │             │              │                 │                │
  ├ req ──▶ │           │             │              │                 │                │
  │         ├ tryAcquire(key,1)─▶     │              │                 │                │
  │         │           ├ resolve(key)▶              │                 │                │
  │         │           │ ◀── rule ───┤              │                 │                │
  │         │           ├ apply(key, rule, 1) ─────▶ │                 │                │
  │         │           │             │              ├ compute(key, ▶) │                │
  │         │           │             │              │ apply(state, rule, 1, now) ─────▶│
  │         │           │             │              │ ◀── allow(99, 100, reset) ─────  │
  │         │           │ ◀── Decision(allow) ─────  │                 │                │
  │         ├ writeHeaders(X-RateLimit-*)            │                 │                │
  │         ├ forward ──▶                            │                 │                │
  │         │           │             │              │                 │                ├ inc(allowed)
```

### B. Denied request (sliding window counter)

```
Client   Filter   RateLimiter   RedisStore       Lua Script (server-side)   EventBus
  │         │           │             │                       │                  │
  ├ req ──▶ │           │             │                       │                  │
  │         ├ tryAcquire(key,1) ─▶    │                       │                  │
  │         │           ├ EVAL ─────▶ │                       │                  │
  │         │           │             ├ HMGET prev,curr,start │                  │
  │         │           │             ├ slide if needed       │                  │
  │         │           │             ├ blend = prev*(1-e)+curr+1                │
  │         │           │             ├ if blend>limit → return DENY              │
  │         │           │ ◀── DENY,retryAfter ───              │                  │
  │         │           ├ publish(LimitExceeded) ─────────────────────────────▶ │
  │         ├ 429 + Retry-After ──▶                            │                  │
  │ ◀───── 429                       │                         │                  │
```

### C. Backend failure → fallback

```
Client   Filter   FailoverRateLimiter   RedisStore (primary)   InMemoryStore (fallback)   EventBus
  │         │           │                       │                         │                 │
  ├ req ──▶ │           │                       │                         │                 │
  │         ├ tryAcquire ─▶                     │                         │                 │
  │         │           ├ try primary ────────▶ │                         │                 │
  │         │           │ ◀── timeout/error ─── │                         │                 │
  │         │           ├ publish(BackendDegraded) ────────────────────────────────────────▶│
  │         │           ├ failover → fallback ─────────────────────────▶  │                 │
  │         │           │ ◀── allow ────────────────────────────────────  │                 │
  │         ├ forward ──▶                                                                   │
```

---

## 13. Complete Java Skeleton

```java
// ---------- value objects ----------
public record Decision(boolean allowed, long remaining, long limit,
                       Instant resetAt, Duration retryAfter) {
    public static Decision allow(long rem, long lim, Instant reset) {
        return new Decision(true, rem, lim, reset, null);
    }
    public static Decision deny(long lim, Instant reset, Duration retry) {
        return new Decision(false, 0, lim, reset, retry);
    }
}

public record LimitKey(String namespace, String dimension,
                       String identifier, String resource) {
    public String asString() {
        return namespace + ":" + dimension + ":" + identifier + ":" + resource;
    }
}

public record RateLimitRule(String ruleId, long limit, Duration window,
                            long burst, Algorithm algorithm,
                            Set<String> applyTo, int priority) {
    public double refillPerMs() { return (double) limit / window.toMillis(); }
}

public enum Algorithm { FIXED_WINDOW, SLIDING_WINDOW_LOG,
                        SLIDING_WINDOW_COUNTER, TOKEN_BUCKET, LEAKY_BUCKET }

// ---------- the public contract ----------
public interface RateLimiter {
    Decision tryAcquire(LimitKey key, int cost);
    default Decision tryAcquire(LimitKey key) { return tryAcquire(key, 1); }
}

// ---------- algorithm contract ----------
public interface AlgorithmStrategy {
    Decision apply(LimiterState state, RateLimitRule rule, int cost, long nowMs);
    LimiterState newState(RateLimitRule rule);
}

// ---------- state hierarchy ----------
public abstract class LimiterState {
    protected volatile long lastUpdatedAt;
}

public class TokenBucketState extends LimiterState {
    final AtomicLong tokensTimes1000;
    public TokenBucketState(long initialTokensX1000, long now) {
        this.tokensTimes1000 = new AtomicLong(initialTokensX1000);
        this.lastUpdatedAt   = now;
    }
}

public class SlidingWindowCounterState extends LimiterState {
    final AtomicLong currentWindowCount  = new AtomicLong();
    final AtomicLong previousWindowCount = new AtomicLong();
    volatile long currentWindowStartMs;
}

// ---------- store contract ----------
public interface LimiterStore {
    Decision applyAlgorithm(LimitKey key, RateLimitRule rule, int cost,
                            AlgorithmStrategy strategy, long nowMs);
}

// ---------- in-memory store ----------
public class InMemoryStore implements LimiterStore {
    private final Cache<String, LimiterState> states;     // Caffeine
    private final ClockSource clock;

    public InMemoryStore(long maxKeys, Duration ttl, ClockSource clock) {
        this.states = Caffeine.newBuilder()
            .maximumSize(maxKeys)
            .expireAfterAccess(ttl)
            .build();
        this.clock = clock;
    }

    public Decision applyAlgorithm(LimitKey key, RateLimitRule rule, int cost,
                                   AlgorithmStrategy strategy, long nowMs) {
        AtomicReference<Decision> out = new AtomicReference<>();
        states.asMap().compute(key.asString(), (k, existing) -> {
            LimiterState st = (existing != null) ? existing : strategy.newState(rule);
            out.set(strategy.apply(st, rule, cost, nowMs));
            return st;
        });
        return out.get();
    }
}

// ---------- token bucket impl ----------
public class TokenBucketAlgorithm implements AlgorithmStrategy {

    public LimiterState newState(RateLimitRule r) {
        return new TokenBucketState(r.burst() * 1000L, System.currentTimeMillis());
    }

    public Decision apply(LimiterState s, RateLimitRule r, int cost, long now) {
        var st = (TokenBucketState) s;
        while (true) {
            long current = st.tokensTimes1000.get();
            long lastUpdate = st.lastUpdatedAt;
            long refilled = Math.min(r.burst() * 1000L,
                current + (long)((now - lastUpdate) * r.refillPerMs() * 1000));
            long needed = cost * 1000L;
            if (refilled < needed) {
                long waitMs = (long)((needed - refilled) / (r.refillPerMs() * 1000));
                return Decision.deny(r.limit(),
                    Instant.ofEpochMilli(now + waitMs), Duration.ofMillis(waitMs));
            }
            if (st.tokensTimes1000.compareAndSet(current, refilled - needed)) {
                st.lastUpdatedAt = now;
                long remaining = (refilled - needed) / 1000;
                return Decision.allow(remaining, r.limit(),
                    Instant.ofEpochMilli(now + (long)((r.burst() * 1000L - (refilled - needed))
                                                       / (r.refillPerMs() * 1000))));
            }
        }
    }
}

// ---------- sliding window counter impl ----------
public class SlidingWindowCounterAlgorithm implements AlgorithmStrategy {

    public LimiterState newState(RateLimitRule r) {
        var s = new SlidingWindowCounterState();
        s.currentWindowStartMs = (System.currentTimeMillis() / r.window().toMillis())
                                 * r.window().toMillis();
        return s;
    }

    public Decision apply(LimiterState s, RateLimitRule r, int cost, long now) {
        var st = (SlidingWindowCounterState) s;
        long winSize  = r.window().toMillis();
        long curStart = (now / winSize) * winSize;

        synchronized (st) {                                  // small critical section
            if (curStart != st.currentWindowStartMs) {
                long gap = (curStart - st.currentWindowStartMs) / winSize;
                if (gap == 1) {
                    st.previousWindowCount.set(st.currentWindowCount.get());
                } else {
                    st.previousWindowCount.set(0);          // gap > 1 → previous lost
                }
                st.currentWindowCount.set(0);
                st.currentWindowStartMs = curStart;
            }
            double elapsed = (now - curStart) / (double) winSize;
            double weighted = st.previousWindowCount.get() * (1 - elapsed)
                            + st.currentWindowCount.get() + cost;
            if (weighted > r.limit()) {
                long resetAt = curStart + winSize;
                return Decision.deny(r.limit(), Instant.ofEpochMilli(resetAt),
                    Duration.ofMillis(resetAt - now));
            }
            st.currentWindowCount.addAndGet(cost);
            return Decision.allow(r.limit() - (long) weighted, r.limit(),
                Instant.ofEpochMilli(curStart + winSize));
        }
    }
}

// ---------- the orchestrator ----------
public class DefaultRateLimiter implements RateLimiter {

    private final LimiterStore store;
    private final RuleResolver resolver;
    private final Map<Algorithm, AlgorithmStrategy> strategies;
    private final ClockSource clock;
    private final EventBus bus;

    public Decision tryAcquire(LimitKey key, int cost) {
        var rule = resolver.resolve(key).orElse(null);
        if (rule == null) return Decision.allow(Long.MAX_VALUE, Long.MAX_VALUE, Instant.MAX);
        var strategy = strategies.get(rule.algorithm());
        var d = store.applyAlgorithm(key, rule, cost, strategy, clock.nowMs());
        if (!d.allowed()) bus.publish(new LimitExceeded(key, rule));
        return d;
    }
}

// ---------- failover decorator ----------
public class FailoverRateLimiter implements RateLimiter {
    private final RateLimiter primary;
    private final RateLimiter fallback;
    private final FailoverDecider decider;
    private final EventBus bus;

    public Decision tryAcquire(LimitKey key, int cost) {
        try {
            return primary.tryAcquire(key, cost);
        } catch (Exception e) {
            decider.recordFailure(e);
            if (decider.shouldFailOver()) {
                bus.publish(new BackendDegraded(e));
                return fallback.tryAcquire(key, cost);
            }
            // configurable: fail-open vs fail-closed
            return Decision.allow(0, 0, Instant.now());     // fail-open default
        }
    }
}

// ---------- metrics decorator ----------
public class MetricsRateLimiter implements RateLimiter {
    private final RateLimiter wrapped;
    private final MetricsRecorder metrics;

    public Decision tryAcquire(LimitKey key, int cost) {
        long start = System.nanoTime();
        Decision d = wrapped.tryAcquire(key, cost);
        metrics.recordLatency(System.nanoTime() - start);
        metrics.recordOutcome(key.namespace(), d.allowed());
        return d;
    }
}
```

> In the interview, write **`RateLimiter`, `AlgorithmStrategy`, `LimiterStore`** interfaces first, then a single fully-coded `TokenBucketAlgorithm.apply()` to demonstrate concurrency-safe CAS. Don't try to type all of it.

---

## 14. Distributed Rate Limiting (the second follow-up)

> The single most-asked follow-up after "sliding window vs token bucket". Have a deep answer ready.

When you have **N gateway nodes** and one user's requests can land on any of them, in-process limits are wrong — N nodes × 100 req/min = 100·N effective limit. You need **shared state**.

### 14.1 Approach 1 — Centralized counter (Redis, the default)

Each node calls Redis on every request. Redis is the single source of truth.

**Token bucket via Redis Lua** (atomic, ~0.5 ms RTT in same AZ):

```lua
-- KEYS[1] = bucket key
-- ARGV[1] = capacity, ARGV[2] = refillPerMs, ARGV[3] = nowMs, ARGV[4] = cost
local bucket = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(bucket[1]) or tonumber(ARGV[1])
local ts     = tonumber(bucket[2]) or tonumber(ARGV[3])
local refilled = math.min(tonumber(ARGV[1]),
                          tokens + (tonumber(ARGV[3]) - ts) * tonumber(ARGV[2]))
local cost = tonumber(ARGV[4])
if refilled < cost then
  redis.call('HMSET', KEYS[1], 'tokens', refilled, 'ts', ARGV[3])
  redis.call('PEXPIRE', KEYS[1], 60000)
  return {0, refilled}                     -- denied
end
redis.call('HMSET', KEYS[1], 'tokens', refilled - cost, 'ts', ARGV[3])
redis.call('PEXPIRE', KEYS[1], 60000)
return {1, refilled - cost}                -- allowed
```

| Pro | Con |
|---|---|
| Simple, exact, well-trodden. | Network hop on every request (latency floor ~0.5–2 ms). |
| Lua makes it atomic — no race. | Redis is a SPOF unless clustered (and clustered Redis adds complexity for cross-slot keys). |
| Mature libs: `bucket4j-redis`, `redis-cell`, `envoy ratelimit`. | Hot keys hammer one Redis shard. |

### 14.2 Approach 2 — Local cache + async sync (eventual consistency)

Each node keeps a local token-bucket and asynchronously flushes to a central store. Periodically pulls back the global state.

| Pro | Con |
|---|---|
| Sub-microsecond hot-path (no network). | Over-allowance possible during sync intervals. |
| Survives Redis outage trivially. | Not suitable for strict quotas. |

Use when: edge DDoS protection, throttling at high RPS, accuracy is "soft" (10% drift OK).

### 14.3 Approach 3 — Sharded local counters with quota leasing

Central authority **pre-allocates a slice of the limit** to each node ("you may issue 20 of the 100 tokens"). Node uses the slice locally; refills from central when low.

| Pro | Con |
|---|---|
| Hot-path is local; central is consulted only on slice exhaustion. | Slice drift if traffic is uneven across nodes. |
| Survives central outages briefly (until slice runs out). | Complex; needs careful slice size tuning. |

This is what production systems like **Stripe** and **Lyft (envoy `ratelimit`)** evolve toward.

### 14.4 Approach 4 — Gossip / CRDT (rare, exotic)

Nodes gossip counter increments; converges via CRDT semantics. Used by some edge networks (Cloudflare-style). Eventual consistency, no central bottleneck, but the math is ugly and over-allowance is non-trivial.

### 14.5 The decision matrix

| Need | Pick |
|---|---|
| Strict quota, billing meter | **Centralized Redis with Lua** |
| API gateway, p99 < 1 ms, soft limit | **Local cache + async sync** OR **quota leasing** |
| Edge DDoS at multi-Tbps scale | **Sharded local + quota leasing** OR **CRDT** |
| Single-region simple service | **Centralized Redis** is almost always the right answer |

### 14.6 Multi-region considerations

- Per-region Redis is the simplest. Allow the limit to be **per region** (most products do this — "1000 RPM per region per key").
- True global limit (one number worldwide) needs a global serializer (DynamoDB Global Tables + conditional writes, or a single-region authoritative shard for the key). Latency ≥ inter-region RTT. Avoid unless billing forces it.

### 14.7 Failure modes & policies

| Failure | Behavior |
|---|---|
| Redis unreachable | Fail-open by default; record `BackendDegraded`; fall back to local cache. (Prefer fail-open at the edge to avoid cascading outages.) |
| Redis returns wrong answer (split-brain) | Tolerate slight over-allowance; alert on anomaly. |
| Node-local Caffeine evicts a hot key | Next request rebuilds from rule defaults — small over-allowance for one cycle, acceptable. |
| Clock skew between nodes | Use Redis server time inside the Lua script — single clock source. |

### 14.8 The "two-layer" production architecture

```
Client ──▶ Edge (CDN: token bucket per IP, local memory)
              │ if pass:
              ▼
          Gateway (token bucket per API key, Redis-backed)
              │ if pass:
              ▼
          Service (sliding-window-counter per tenant per endpoint, Redis-backed)
```

Each layer protects the next. This is the most common production pattern; mention it to score senior-engineer points.

---

## 15. Extensibility

Every "future change" maps cleanly to one of the relationships/patterns from Section 5–6. **No change touches `DefaultRateLimiter`** unless orchestration itself changes — that's OCP working.

| Future change | Where you add code | Where you do **not** touch | Pattern / SOLID lever |
|---|---|---|---|
| New algorithm (GCRA, EWMA-based adaptive) | New class implementing `AlgorithmStrategy` + `LimiterState` subclass + register in factory | Orchestrator, store, resolver | **Strategy** + **Inheritance** for state |
| New backend (DynamoDB, Memcached, etcd) | New `LimiterStore` impl | Orchestrator, algorithms | **Adapter** + **DIP** |
| New rule source (gRPC config server, file watcher) | New `RuleResolver` / `RuleRepository` impl | Orchestrator, algorithms | **Strategy** + **Repository** |
| Cross-cutting metrics, tracing, logging | New decorator implementing `RateLimiter` and wrapping the real one | Real limiter | **Decorator** + **OCP** |
| Failover policy change (fail-closed for billing endpoints) | New `FailoverRateLimiter` configured per route | Real limiter | **Decorator** + DI config |
| Per-tenant tiered limits | `TenantTieredResolver` reads tenant tier from request context | Algorithms, store | **Strategy** + composition |
| Cost-weighted endpoints | Use existing `cost` parameter; annotate endpoints with `@RateLimit(cost=10)` | Algorithms, store | Already a first-class parameter |
| Sharded local counters for hot keys | Wrap `Algorithm` in a `ShardedAlgorithm` decorator | Store, orchestrator | **Decorator** + **Strategy** |
| Quota leasing for distributed mode | New `LeasedRedisStore` implementing `LimiterStore` | Algorithm, orchestrator | **Strategy** + **Adapter** |
| New consumer of limit events (anti-fraud ML, alerting) | New `@Subscribe` class on `EventBus` | Producers | **Observer** + **OCP** |
| Bypass new internal route | Add to `BypassPolicy` config | Limiter, algorithms | Configuration |
| Standardised IETF rate-limit headers | Replace `RateLimitHeaderWriter` impl | Limiter | **Strategy** + **DIP** |

**The litmus test in the interview:** when asked *"how would you add X?"*, your answer should be **"add one new class implementing `Y`"** — never *"modify ABC, then DEF, then GHI."* If your answer requires editing 3+ existing files, you have an OCP smell — go back and re-extract a strategy/decorator/repository.

---

## 16. Interview Delivery Playbook

1. **Clarify** — 3-4 minutes of functional + non-functional questions (Section 1). Specifically pin down:
   - per what (user/IP/key/composite),
   - strict vs burst-tolerant,
   - single-process vs distributed,
   - fail-open vs fail-closed.
2. **State assumptions** explicitly. Write them on the board.
3. **List use cases** (Section 2). Always mention cost-weighted requests and dynamic config — interviewers love these.
4. **Draw entities & relationships** (Sections 3 & 5). Be explicit: "this is **aggregation** because the algorithm is injected and outlives any single request; this is **composition** because the store owns its state map; this is **inheritance** because each algorithm needs a fundamentally different state shape."
5. **Pull out Strategy** for `Algorithm` and `LimiterStore` early — that's the senior-engineer signal. (Section 5.5.)
6. **Sketch all 5 algorithms briefly, then go deep on Token Bucket and Sliding Window Counter** (Section 7).
7. **When asked the first follow-up (sliding vs token bucket), use the table in Section 8.1** — interviewers grade you on a crisp, comparative answer, not a one-sided rant. End with the "two-layer" pro tip.
8. **Talk concurrency** (Section 9). Show the `ConcurrentHashMap.compute` pattern *or* the lock-free CAS retry loop for token bucket.
9. **When asked the second follow-up (distributed), walk through the 4 approaches in Section 14**, then nail the decision matrix in 14.5. End with the "two-layer" production architecture in 14.8.
10. **Code one path end-to-end** — token-bucket `apply()` with CAS is the showcase. Or the Redis Lua script for distributed.
11. **Mention the standard headers** (`X-RateLimit-*`, `Retry-After`) — small but signals production experience.
12. **Close with extensibility & failure modes** — 2 minutes each. Frame each extension as "add one class implementing X" (Section 15) to demonstrate OCP.

Time budget for 60-min round: 5 / 5 / 25 / 15 / 10.

---

## 17. Common Pitfalls to Avoid

- **Picking one algorithm without justifying** — interviewers want to hear the *trade-off*, not your favorite.
- **`synchronized` on the global limiter** — kills throughput. Use per-key atomicity.
- **Storing state as `int count` only** — can't represent a sliding window or token bucket without `lastUpdatedAt`.
- **Forgetting `lastUpdatedAt` on the bucket** — without it, you can't refill correctly.
- **Resetting fixed-window counter on read** — must reset on the *first request after the boundary*, atomically.
- **Sliding-window-log with no eviction** — unbounded memory; OOM under load.
- **Sliding-window-log without per-key locking** — concurrent appends corrupt the deque.
- **Using `double` for tokens** — non-atomic, precision drift. Use scaled `long` (e.g., tokens × 1000).
- **Reading current time inside the algorithm with no `ClockSource`** — untestable.
- **No fail-open / fail-closed policy** — a Redis outage cascades into a global outage.
- **Treating Redis as if it's free** — at 1M RPS, even 1 ms RTT = 1M concurrent connections worth of work. Use pipelining, Lua, or local pre-check.
- **Global lock for hot keys** — celebrity user hammers one shard. Use sharded counters or quota leasing.
- **Headers missing or non-standard** — clients (SDKs, CDNs) can't back off intelligently.
- **No metrics** — you'll never know your limit is wrong (too tight = revenue loss; too loose = abuse). Always emit `allowed`, `denied`, `latency`, `backend_failure`.
- **Bypass list as `if/else` in code** — make it a `BypassPolicy` strategy, configurable at runtime.

---

## 18. Closing Pitch & Cheat-Sheet

> "I designed a Rate Limiter around three invariants: **the algorithm, the storage, and the rule source are all pluggable strategies**, so the same orchestrator works for an in-process library *and* a globally-distributed gateway; **the hot path is lock-free or per-key atomic** so we hit p99 < 1 ms; and **the system fails open by default** so a backend outage degrades capacity, not availability.
>
> The core is `DefaultRateLimiter` that resolves a `RateLimitRule`, picks the right `AlgorithmStrategy`, and delegates the atomic read-modify-write to a `LimiterStore`. Algorithms (Token Bucket, Sliding Window Counter, Sliding Window Log, Fixed Window, Leaky Bucket) are stateless — each operates on a polymorphic `LimiterState` matched to its shape. Cross-cutting concerns (metrics, logging, failover) are added by **decorators**, not baked into the core.
>
> For single-process, the in-memory store uses `ConcurrentHashMap.compute` or atomic CAS for lock-free updates. For distributed mode, the same orchestrator points at a Redis-backed store that runs an atomic Lua script — and for ultra-high RPS edges, a quota-leasing variant pre-allocates slices to each node, falling back to local counters during central outages.
>
> The system extends naturally: new algorithms = new strategy class; new backends = new store class; new rule sources = new resolver class. Every feature in production today (cost-weighted requests, per-tenant tiers, dynamic config, IETF-standard headers) was added without touching the core orchestrator."

### One-page cheat-sheet

| Topic | Answer |
|---|---|
| Public contract | `RateLimiter.tryAcquire(LimitKey, cost) → Decision` |
| Composition (◆) | `LimiterStore` ◆ `LimiterState`; `MetricsRateLimiter` ◆ wrapped `RateLimiter` |
| Aggregation (◇) | `DefaultRateLimiter` ◇ `Algorithm`, `Store`, `Resolver`, `Bus`, `Clock` (all injected) |
| Inheritance (△) | `LimiterState` subtypes (token-bucket vs sliding-window have different fields) |
| Realization (◁) | `Algorithm` and `LimiterStore` impls (Strategy pattern) |
| Composition over inheritance | Algorithms/stores/resolvers are injected interfaces, not base classes |
| Algorithms | Fixed Window / Sliding Window Log / Sliding Window Counter / Token Bucket / Leaky Bucket |
| Default pick | Token Bucket (burst-friendly, industry standard); Sliding Window Counter for strict quotas |
| Sliding vs Token | Token = burst-friendly + smooth refill; Sliding Window = strict ceiling. Use both layered in production. |
| Concurrency | `ConcurrentHashMap.compute` or lock-free CAS on `AtomicLong tokensTimes1000` |
| Memory | Caffeine cache: `maximumSize` + `expireAfterAccess`; eviction is safe (state is reconstructible) |
| Distributed | (1) Centralized Redis + Lua (default); (2) local cache + async sync; (3) quota leasing; (4) CRDT/gossip |
| Multi-region | Per-region limit by default; global limit only when billing requires it |
| Hot keys | Sharded counters or quota leasing |
| Fail-open vs closed | Fail-open at edge (avoid cascade); fail-closed for billing/security endpoints |
| Cost weighting | `cost` parameter on `tryAcquire`; works natively for token-bucket and sliding-window |
| Headers | `X-RateLimit-Limit/Remaining/Reset`, `Retry-After` (IETF draft) |
| Decorators | `MetricsRateLimiter`, `LoggingRateLimiter`, `FailoverRateLimiter` |
| Patterns | Strategy, Decorator, Adapter, Template Method, Chain of Responsibility, Observer, Repository, Factory, Builder, Null Object |

— *End of guide.* Use this as your single source while preparing.
