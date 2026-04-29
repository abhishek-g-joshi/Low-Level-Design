# Multi-Channel Notification System — Complete LLD Interview Guide

> A single, end-to-end study guide for an Amazon-style LLD round. Designs a **Notification System** that delivers messages over **Email, SMS, and Push** (extensible to WhatsApp, Slack, in-app, voice, webhook). Covers requirement gathering, entities, services, delivery strategies, design patterns, full Java skeleton, scaling to billions of notifications/day, and an interview delivery playbook.

---

## Table of Contents

1. [How to Start: Requirement Gathering](#1-how-to-start-requirement-gathering)
2. [User Experience / Use Cases](#2-user-experience--use-cases)
3. [Core Entities](#3-core-entities)
4. [Service / Manager Classes](#4-service--manager-classes)
5. [Class Design & Entity Relationships](#5-class-design--entity-relationships)
6. [Design Patterns Used](#6-design-patterns-used)
7. [Channel & Delivery Strategies (the heart)](#7-channel--delivery-strategies-the-heart)
8. [Delivery Guarantees, Retries & Idempotency (the deep dive)](#8-delivery-guarantees-retries--idempotency-the-deep-dive)
9. [Concurrency: The Hard Part](#9-concurrency-the-hard-part)
10. [End-to-End Request Flow](#10-end-to-end-request-flow)
11. [UML Class Diagram](#11-uml-class-diagram)
12. [Sequence Diagrams](#12-sequence-diagrams)
13. [Complete Java Skeleton](#13-complete-java-skeleton)
14. [Scalability (single node → billions/day)](#14-scalability-single-node--billionsday)
15. [Extensibility](#15-extensibility)
16. [Interview Delivery Playbook](#16-interview-delivery-playbook)
17. [Common Pitfalls to Avoid](#17-common-pitfalls-to-avoid)
18. [Closing Pitch & Cheat-Sheet](#18-closing-pitch--cheat-sheet)

---

## 1. How to Start: Requirement Gathering

Don't draw classes yet. Drive the conversation in three buckets.

### A. Functional Questions
- "Which **channels** — Email, SMS, Push (iOS/Android), WhatsApp, in-app, voice, webhook?"
- "Who's the **producer** — internal services (`OrderShipped`), external API clients, or both?"
- "**Templating** — does the producer send raw content, or a `templateId + variables`?"
- "**Localization** — multiple languages per template?"
- "**User preferences** — can users opt out of channels? Per-category opt-out (marketing vs transactional)?"
- "**Quiet hours / DND** — respect time-zones?"
- "**Scheduling** — send now, send at time T, or send recurring?"
- "**Priority** — transactional (OTP, password reset) vs bulk (marketing)?"
- "**Multi-channel for one event** — one event sends Email + Push; if Push fails fall back to SMS?"
- "**Status tracking** — must we track per-recipient delivery status (queued / sent / delivered / opened / failed)?"
- "**Bulk send** — broadcast to 10M users at once?"

### B. Non-Functional Questions
- "**Throughput** — peak send rate? (e.g., 100k notifications/sec for a flash-sale push)"
- "**Latency** — transactional notifications must dispatch within **5 seconds**; bulk can be minutes."
- "**Delivery guarantee** — at-least-once (with idempotency) is the standard. Exactly-once is usually a lie."
- "**Availability** — 99.95% (a missed notification often costs more than a missed API call)."
- "**Provider resilience** — what if Twilio/SendGrid is down for 1 hour? Failover to backup provider?"
- "**Cost-aware** — SMS is ~$0.01/msg, email is ~$0.0001/msg, push is ~free. Avoid waste."
- "**Compliance** — GDPR (right to unsubscribe), TCPA (US SMS), CAN-SPAM. Audit trail required."

### C. Scope Boundary
- "Should I focus on **the dispatch pipeline (request → channel → provider)**, or also **template management, user preferences, and analytics dashboard**?"
- "Are we building the **notification service** itself, or also the **producer SDKs** that publish events?"

> **Pro tip — state assumptions explicitly:**
> *"I'll design the notification service core: producer API → templating → user-preference resolution → channel selection → provider dispatch → status tracking. Supports Email/SMS/Push out of the box, pluggable providers per channel (SendGrid + SES for email, Twilio + Plivo for SMS, FCM + APNS for push), at-least-once with idempotency, retry with exponential backoff and dead-letter queue, transactional vs bulk priority lanes, and per-user channel preferences. Skip template authoring UI."*

---

## 2. User Experience / Use Cases

Walk through who interacts with the system:

1. **Send transactional** — `OrderService` calls `notify(userId="u42", templateId="ORDER_SHIPPED", vars={"orderId":"O1"})` → system picks Email + Push per user prefs → both dispatched within 5s.
2. **Send OTP** — `AuthService` calls `notify(userId, templateId="OTP_LOGIN", vars={"code":"483921"}, priority=CRITICAL, channels=[SMS])` → bypasses normal queue, sub-second dispatch.
3. **Bulk marketing** — `MarketingService` calls `notifyBulk(segmentId="all_premium", templateId="WEEKLY_DIGEST")` → fanned out to 10M recipients over the next hour.
4. **User opts out** — User toggles "no marketing email" → next bulk skip them automatically.
5. **Quiet hours** — User in IST set DND `22:00–07:00` → notification queued, dispatched at 07:00 next day.
6. **Provider failover** — Twilio returns 503 → retry on Plivo → marked sent.
7. **Failed delivery** — Recipient's email bounces → status = `BOUNCED`, no further retries, alert producer.
8. **Scheduled send** — `notify(..., sendAt=tomorrow 9am)` → message held in scheduled-store until time.
9. **Idempotent retry** — Producer retries the same `requestId` → system dedups, doesn't double-send.
10. **Status webhook** — Twilio sends "delivered" webhook → updates per-recipient status to `DELIVERED`.
11. **Audit query** — Support agent looks up "what notifications did u42 receive in last 7 days?".

Each use case maps directly to a service method or a configuration knob.

---

## 3. Core Entities

```java
// ---------- the public contract ----------
public interface NotificationService {
    NotificationReceipt notify(NotifyRequest req);                  // single recipient
    BulkReceipt         notifyBulk(BulkNotifyRequest req);          // segment / many recipients
    NotificationStatus  status(String notificationId);
}

// ---------- request/response ----------
public record NotifyRequest(
    String              requestId,        // idempotency key from producer
    String              userId,
    String              templateId,
    Map<String,Object>  variables,
    Optional<Set<Channel>> channelOverride,   // null → use user prefs
    Priority            priority,         // CRITICAL, TRANSACTIONAL, BULK
    Optional<Instant>   sendAt,           // null → now
    Optional<String>    category          // for opt-out granularity
) {}

public record NotificationReceipt(
    String           notificationId,
    Status           status,              // ACCEPTED, DEDUPED, REJECTED
    Set<Channel>     channelsTargeted,
    Instant          acceptedAt
) {}

// ---------- domain entities ----------
public enum Channel    { EMAIL, SMS, PUSH, WHATSAPP, IN_APP, VOICE, WEBHOOK }
public enum Priority   { CRITICAL, TRANSACTIONAL, BULK }
public enum Status     { ACCEPTED, DEDUPED, REJECTED, QUEUED, SENT, DELIVERED, FAILED, BOUNCED }

public record User(
    String userId,
    Map<Channel,String>     contacts,         // EMAIL → "x@y.com", SMS → "+9198...", PUSH → deviceTokens csv
    NotificationPreferences prefs,
    String                  locale,           // "en-IN"
    String                  timezone          // "Asia/Kolkata"
) {}

public record NotificationPreferences(
    Set<Channel>      enabledChannels,        // user-allowed channels
    Set<String>       optedOutCategories,     // e.g., {"marketing"}
    QuietHours        quietHours              // null = none
) {}

public record QuietHours(LocalTime start, LocalTime end, ZoneId zone) {}

public record Template(
    String                 templateId,
    Map<String,String>     subjectByLocale,           // for email
    Map<Channel, Map<String,String>> bodyByChannelLocale,
    Set<Channel>           supportedChannels,
    String                 category                   // "transactional" | "marketing"
) {
    String render(Channel ch, String locale, Map<String,Object> vars) { /* mustache/handlebars */ }
}

// ---------- the unit of work flowing through the pipeline ----------
public class Notification {
    String           notificationId;
    String           requestId;
    String           userId;
    Channel          channel;                 // exactly one channel per Notification
    String           recipientAddress;        // resolved contact
    String           renderedSubject;
    String           renderedBody;
    Priority         priority;
    Status           status;
    int              attemptCount;
    Instant          createdAt;
    Instant          nextAttemptAt;
    String           providerMessageId;       // returned by Twilio/SendGrid/FCM
    String           failureReason;
}

// ---------- channel sender abstraction ----------
public interface ChannelSender {
    Channel channel();
    SendResult send(Notification n);          // synchronous call to provider SDK
}

public record SendResult(boolean success, String providerMessageId,
                         String failureCode, boolean retryable) {}

// ---------- repositories ----------
public interface NotificationRepository {
    void save(Notification n);
    Optional<Notification> findById(String id);
    Optional<NotificationReceipt> findByRequestId(String requestId);   // idempotency lookup
    void updateStatus(String id, Status s, String providerId, String reason);
}

public interface UserRepository    { Optional<User> findById(String userId); }
public interface TemplateRepository{ Optional<Template> findById(String templateId); }
```

> **Why `ChannelSender` is a small interface:** it encapsulates **one provider on one channel** (e.g., `TwilioSmsSender`, `SesEmailSender`). The dispatch worker doesn't know if it's calling Twilio, Plivo, or a mock — it calls `send(notification)`. New provider = new class. Strategy + Adapter rolled into one.

> **Why `Notification` (not `NotifyRequest`) is the unit of work:** one request can fan out to multiple channels. The pipeline operates on per-channel `Notification` objects so each can be retried, tracked, and delivered independently.

> **Why `requestId` is mandatory and indexed:** deduplication is the **only** way to give producers safe retry semantics. Without it, a network blip causes duplicate notifications — which for SMS means duplicate charges and angry users.

---

## 4. Service / Manager Classes

| Class | Responsibility |
|---|---|
| `NotificationService` *(interface)* | The public façade — `notify`, `notifyBulk`, `status`. |
| `DefaultNotificationService` | Orchestrates: idempotency check → resolve user/template → fan out to channel queues. |
| `IdempotencyStore` | Maps `requestId → notificationId`; backed by Redis/DB. |
| `PreferenceResolver` | Given `(user, request, template)` → returns the set of `Channel`s to actually use (after opt-out, DND, quiet-hours, override). |
| `TemplateRenderer` | Renders a template with variables for a given `(channel, locale)`. |
| `Scheduler` | Holds future-dated and quiet-hour-deferred notifications; releases them at the right time. |
| `DispatchQueue` *(per channel + priority)* | Buffers `Notification`s for downstream workers; backed by Kafka / SQS. |
| `ChannelDispatchWorker` | Polls one queue, calls the right `ChannelSender`, updates status. |
| `ChannelSender` *(interface)* | Adapter to one provider on one channel. |
| `EmailSender(Sendgrid/Ses)`, `SmsSender(Twilio/Plivo)`, `PushSender(Fcm/Apns)` | Concrete sender impls. |
| `ProviderRouter` *(per channel)* | Selects which provider to use (round-robin / cost-based / failover). |
| `RetryPolicy` *(interface)* | Decides if/when to retry a failed `Notification`. |
| `DeadLetterStore` | Holds notifications that exhausted retries — for ops triage. |
| `WebhookHandler` | Receives delivery callbacks from providers (Twilio "delivered", SendGrid "bounced") and updates status. |
| `RateLimiter` *(per provider)* | Respects provider QPS contracts (e.g., SES = 14 emails/sec). Reuse the Rate Limiter LLD. |
| `CircuitBreaker` *(per provider)* | Opens when provider error-rate spikes; routes to backup provider. |
| `AuditLog` | Append-only log for compliance — every send + status change. |
| `EventBus` | `NotificationAccepted`, `NotificationDispatched`, `NotificationDelivered`, `NotificationFailed`, `ProviderDegraded`. |
| `BulkExpander` | Takes a `BulkNotifyRequest` (segmentId) → enumerates user IDs → emits one `notify()` per user, throttled. |

> **SRP:** the service orchestrates. The renderer renders. The resolver decides channels. The router picks providers. The sender talks to the provider. The retry policy decides retries. Mixing any two of these is the #1 design smell.

---

## 5. Class Design & Entity Relationships

> Interviewers grade you heavily on **how classes are wired together**, not just which classes you list. Be explicit about the relationship type and *why*.

### 5.1 Class Design Principles (SOLID applied here)

| Principle | Where it shows up in this design |
|---|---|
| **S — Single Responsibility** | `ChannelSender` only talks to one provider. `PreferenceResolver` only filters channels. `TemplateRenderer` only renders. `DispatchWorker` only consumes a queue and calls senders. |
| **O — Open/Closed** | New channel (WhatsApp), new provider (MessageBird), new retry policy, new template engine = **add a class**, do not modify existing ones. |
| **L — Liskov Substitution** | Any `ChannelSender` impl drops in. Any `RetryPolicy` impl drops in. Any `ProviderRouter` impl drops in. |
| **I — Interface Segregation** | `ChannelSender`, `RetryPolicy`, `PreferenceResolver`, `TemplateRenderer`, `IdempotencyStore` are small focused contracts. |
| **D — Dependency Inversion** | `DefaultNotificationService` depends on **interfaces** (resolver, renderer, queue, store), not on Twilio/SendGrid SDKs. Wired by DI/factory at boot. |

**Composition over inheritance — the rule I follow:**
1. If two classes "differ only in algorithm/provider" → use **Strategy** (composition), not subclassing. → `ChannelSender`, `RetryPolicy`, `ProviderRouter`.
2. Inheritance is for **specialization of state + behavior** when subtypes carry different fields. → `Notification` is *not* subclassed per channel — channel is a field, not a type, because the pipeline doesn't care.
3. Prefer **interfaces over abstract classes** at the seams (sender, router, retry, queue, store) — keeps the system testable and the hierarchy shallow.
4. Composition lets us **decorate** any sender with `MetricsSender`, `RateLimitedSender`, `CircuitBreakerSender`, `RetryingSender` — each adds one cross-cutting concern.

### 5.2 UML Notation Legend

| Symbol | Relationship | Meaning | Lifecycle |
|---|---|---|---|
| `◆──` (filled diamond) | **Composition** | Strong "owns-a". Part cannot exist without the whole. | Whole creates and destroys part. |
| `◇──` (hollow diamond) | **Aggregation** | Weak "has-a". Part can exist independently. | Part outlives the whole. |
| `──▶` (solid arrow) | **Association** | "Uses" or "knows about" (often by id/reference). | Independent. |
| `──△` (hollow triangle, solid line) | **Inheritance (is-a)** | Subclass extends concrete/abstract base. | N/A |
| `──◁` (hollow triangle, dashed line) | **Realization (implements)** | Class implements an interface. | N/A |
| `─ ─ ─▶` (dashed arrow) | **Dependency** | Transient use (parameter, local variable). | Short-lived. |

### 5.3 Relationship Map for the Notification System

| Owner | Relationship | Member | Why this choice |
|---|---|---|---|
| `DefaultNotificationService` | ◇ Aggregation | `IdempotencyStore`, `PreferenceResolver`, `TemplateRenderer`, `Scheduler`, `DispatchQueue`, `EventBus` | All injected at boot; outlive any single request; swappable in tests. |
| `ChannelDispatchWorker` | ◇ Aggregation | `DispatchQueue` (one per channel/priority lane) | Worker is bound to one queue at boot but doesn't own it. |
| `ChannelDispatchWorker` | ◇ Aggregation | `ProviderRouter` *(per channel)* | Router selects sender per dispatch. |
| `ProviderRouter` | ◇ Aggregation | `ChannelSender[]` (the candidate providers) | Multiple providers for one channel; router picks one per call. |
| `ChannelSender` (e.g., `RetryingSender`) | ◆ Composition + ◁ Realization | wraps another `ChannelSender` | Decorator chain — `Retrying(CircuitBreaker(RateLimited(Twilio)))`. |
| `Notification` | ──▶ Association | `User` (by `userId`), `Template` (by `templateId`) | Notification *references* user and template by id, doesn't own them. |
| `User` | ◆ Composition | `NotificationPreferences` ◆ `QuietHours` | Prefs exist only inside a User. |
| `Template` | ◆ Composition | `bodyByChannelLocale` (Map of variants) | Variants are part of the template. |
| `BulkExpander` | ──▶ Association | `NotificationService` | Calls back into `notify()` per recipient — fan-out. |
| `WebhookHandler` | ──▶ Association | `NotificationRepository` | Updates per-notification status from provider callbacks. |
| `RetryPolicy` *(interface)* | ◁ Realization | `ExponentialBackoffRetry`, `FixedDelayRetry`, `NoRetry`, `JitteredBackoffRetry` | Strategy — different policies per priority/channel. |
| `ChannelSender` *(interface)* | ◁ Realization | `SendgridEmailSender`, `SesEmailSender`, `TwilioSmsSender`, `PlivoSmsSender`, `FcmPushSender`, `ApnsPushSender` | Strategy + Adapter — one per provider. |
| `ProviderRouter` *(interface)* | ◁ Realization | `RoundRobinRouter`, `WeightedCostRouter`, `FailoverRouter`, `HealthAwareRouter` | Strategy — different selection algorithms. |
| `CircuitBreakerSender` (decorator) | ◆ Composition + ◁ Realization | wraps `ChannelSender` | Cross-cutting; wraps the real sender to short-circuit calls when provider is unhealthy. |

### 5.4 Visual ER (with relationship symbols)

```
NotificationService (interface)
    ▲
    └─◁── DefaultNotificationService ◇── IdempotencyStore
                                     ◇── PreferenceResolver
                                     ◇── TemplateRenderer
                                     ◇── Scheduler
                                     ◇── DispatchQueue (per channel × priority)
                                     ◇── EventBus, AuditLog

DispatchQueue ──▶ ChannelDispatchWorker (consumer pool)
                          ◇── ProviderRouter ──◁── RoundRobin | WeightedCost |
                                                   Failover | HealthAware
                          ◇── RetryPolicy    ──◁── ExpBackoff | Fixed | Jittered | NoRetry

ProviderRouter ◇── ChannelSender[]

ChannelSender (interface)
    ▲
    ├─◁── SendgridEmailSender, SesEmailSender              (EMAIL)
    ├─◁── TwilioSmsSender, PlivoSmsSender                  (SMS)
    ├─◁── FcmPushSender, ApnsPushSender                    (PUSH)
    │
    └── Decorators (compose around any concrete sender):
        ◁── RetryingSender         ◆── ChannelSender
        ◁── CircuitBreakerSender   ◆── ChannelSender
        ◁── RateLimitedSender      ◆── ChannelSender
        ◁── MetricsSender          ◆── ChannelSender

User ◆── NotificationPreferences ◆── QuietHours
Template ◆── bodyByChannelLocale (Map)

Notification ──▶ User (by userId)
Notification ──▶ Template (by templateId)
Notification ──▶ providerMessageId (set after dispatch)

WebhookHandler ──▶ NotificationRepository.updateStatus(...)
BulkExpander   ──▶ NotificationService.notify(...)  (fan-out)
```

### 5.5 The "why composition here, why inheritance there" call-out

> *"Why is `ChannelSender` an interface with one impl per provider, instead of an abstract `EmailSender` base extended by `SendgridEmailSender` / `SesEmailSender`?"*

Because two providers on the same channel **share zero behavior** beyond the contract — the SendGrid SDK is nothing like the SES SDK, and an abstract base would be empty. Worse, it would force every email impl to inherit through that base, making it impossible to write a generic decorator like `MetricsSender` that wraps any sender on any channel. The flat interface lets us **stack decorators uniformly** across channels: `Metrics(Retrying(CircuitBreaker(RateLimited(Twilio))))` works identically for SMS and Email. That's OCP and DIP working together.

> *"Why isn't `Notification` subclassed per channel (e.g., `EmailNotification extends Notification`)?"*

Because the **pipeline doesn't care** about the channel after rendering — the worker sees a `Notification` with `channel`, `recipientAddress`, and `renderedBody`, and dispatches it. Subclassing would force `instanceof` checks in workers, the queue, the repo, and the audit log — all the places that handle `Notification` polymorphically. Channel is **data**, not type. The only place that cares about channel-specific behavior is the `ChannelSender`, where polymorphism naturally lives.

> *"Why are `RetryingSender` / `CircuitBreakerSender` / `RateLimitedSender` decorators, not features baked into a base sender class?"*

Because they're **cross-cutting and independently composable**: a CRITICAL OTP path wants `RateLimited + Retrying` but no circuit breaker (must always try); a marketing path wants all four. With decorators you compose at boot per channel/priority. A god-base-class would have flags like `enableRetry, enableCircuitBreaker` — every config combination must be tested, and adding a new concern requires modifying the base. With decorators, adding `MetricsSender` is one new class and zero edits.

### 5.6 Lifecycle invariants (a direct consequence of composition choices)

- A `Notification` is **created in `ACCEPTED` state, lives through `QUEUED → SENT → DELIVERED`** (or `FAILED`/`BOUNCED`), and is **never deleted** — retained for audit (typically 90 days), then archived to cold storage.
- An `IdempotencyStore` entry has a **TTL** (e.g., 24 hours) — after that, the same `requestId` will create a new notification. Producers must retry within that window.
- A `Template` is **versioned and immutable** — updating a template creates a new version. In-flight notifications use the version they were rendered with.
- `User` preferences are **read at dispatch time, not at notification creation** — so if a user opts out between accept and send, we honor the opt-out. (Trade-off: slight inconsistency; preferred over sending unwanted messages.)
- A `CircuitBreakerSender` keeps state per provider; it **outlives individual requests** but is **per-process** (no distributed circuit breaker by default — keep it simple).

### 5.7 Cardinality summary

```
NotifyRequest (1)            ──< (1..N) Notification         (one per resolved channel)
User           (1)           ──< (N)    Notification         (history)
Template       (1)           ──< (N)    Notification         (renderings)
Notification   (1)           ──< (N)    StatusEvent          (status changes over time)
Notification   (1)           ──> (0..1) providerMessageId    (set after first successful send)

DefaultNotificationService (1) ◇── (1) IdempotencyStore, PreferenceResolver, TemplateRenderer
DefaultNotificationService (1) ◇── (N) DispatchQueue          (Channel × Priority matrix; e.g., 3 × 3 = 9 queues)

DispatchQueue   (1) ──< (N)  ChannelDispatchWorker            (worker pool per queue)
ChannelDispatchWorker (1) ◇── (1) ProviderRouter
ProviderRouter  (1) ◇── (1..N) ChannelSender                  (candidate providers)

ChannelSender   (decorated) ◆── (1) ChannelSender (wrapped)   (chain of decorators)

User           (1) ◆── (1) NotificationPreferences
NotificationPreferences (1) ◆── (0..1) QuietHours
```

Key invariants:
- **Exactly one `notificationId` per (request, channel)** — fan-out is recorded; each fan-out is independently trackable.
- **`requestId + userId` is unique within the idempotency window** — second call returns the original `notificationId` without re-sending.
- A `Notification` may have **N status events** (`QUEUED`, `SENT`, `DELIVERED`, `OPENED`, `BOUNCED`) but only the **latest** is canonical.
- **Channel × Priority is the sharding axis for queues** — `(EMAIL, CRITICAL)` and `(EMAIL, BULK)` are separate queues so bulk never blocks transactional.

---

## 6. Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | `ChannelSender`, `ProviderRouter`, `RetryPolicy`, `PreferenceResolver` | Swap algorithms / providers / policies independently. |
| **Adapter** | Each concrete `ChannelSender` adapts a vendor SDK (Twilio/SendGrid/FCM) to the internal interface | Hide vendor differences. |
| **Decorator** | `RetryingSender`, `CircuitBreakerSender`, `RateLimitedSender`, `MetricsSender` wrap any `ChannelSender` | Cross-cutting concerns added without modifying the wrapped class. |
| **Chain of Responsibility** | Pre-dispatch pipeline: `Idempotency → Validation → PreferenceResolver → QuietHoursFilter → CategoryOptOut → Dispatcher` | Each step can short-circuit. |
| **Producer-Consumer** | `DefaultNotificationService` produces into queues; `ChannelDispatchWorker` consumes | Decouple acceptance from delivery; backpressure via queue depth. |
| **Observer / Event Bus** | `NotificationAccepted/Dispatched/Delivered/Failed`, `ProviderDegraded` → audit, analytics, webhook subscribers | Decouple side-effects. |
| **Template Method** | `AbstractChannelSender.send()` skeleton with `doSend()` and `mapResult()` hooks | DRY for tracing / metrics / error mapping. |
| **State** | `Notification.status` FSM (ACCEPTED → QUEUED → SENT → DELIVERED / FAILED / BOUNCED) | Prevent illegal moves (DELIVERED → QUEUED). |
| **Factory** | `ChannelSenderFactory.create(channel, providerName, config)` | Centralize construction with config. |
| **Repository** | `NotificationRepository`, `UserRepository`, `TemplateRepository` | Hide persistence. |
| **Circuit Breaker** | `CircuitBreakerSender` per provider | Stop hammering an unhealthy provider. |
| **Bulkhead** | Separate worker pools per `(Channel, Priority)` lane | Bulk failures can't starve transactional. |
| **Builder** | `NotifyRequest.Builder()` with optional fields | Immutable + readable. |
| **Singleton** | `EventBus`, `IdempotencyStore` (per process); injected via DI for testability | Single shared resource. |

### 6.1 Pattern ↔ Relationship ↔ SOLID (the "why" interviewers want)

| Pattern | Relationship it creates | SOLID principle it enforces |
|---|---|---|
| Strategy (`ChannelSender`, `ProviderRouter`, `RetryPolicy`) | Aggregation + Realization | **OCP** (add a new sender/router/policy without touching the orchestrator), **DIP** (orchestrator depends on the interface) |
| Adapter (`SendgridEmailSender`, `TwilioSmsSender`) | Composition + Realization | Hides vendor SDK differences; service depends on the interface, not the SDK |
| Decorator (`RetryingSender`, `CircuitBreakerSender`) | Composition + Realization (same interface) | **OCP** (cross-cutting concerns added without modifying the wrapped class), **SRP** (each decorator owns one concern) |
| Chain of Responsibility (pre-dispatch pipeline) | Composition (each handler holds the next) | **OCP** (insert a new filter without touching others), **SRP** (one filter, one rule) |
| Producer-Consumer (queues + workers) | Aggregation (worker holds queue ref) | **SRP** (production decoupled from consumption); enables independent scaling and backpressure |
| Observer / Event Bus | Aggregation (subscribers) + Realization | **OCP** (new subscriber, no producer change), decouples side-effects |
| Template Method (`AbstractChannelSender`) | Inheritance | DRY for the metrics/tracing skeleton; subclasses fill `doSend()` |
| State (`Notification` FSM) | Composition (status object inside notification) | **SRP** (each state owns its valid transitions); prevents `DELIVERED → QUEUED` |
| Repository (`NotificationRepository`) | Aggregation + Realization | **DIP** (service depends on repo interface, not on JDBC) |
| Circuit Breaker (per provider) | Composition (wrapped around sender) | Resilience without touching the real sender; **OCP** |
| Bulkhead (per-lane worker pools) | Composition (separate executor per lane) | **SRP** (each lane has its own resources); failure isolation |
| Factory (`ChannelSenderFactory`) | Dependency | Hides constructor complexity; centralises channel→sender selection |
| Builder (`NotifyRequest`) | Composition (builder owns partial object) | Immutability + readable construction |
| Singleton (`EventBus`) | — | Single shared resource per process; inject through DI for testability |

---

## 7. Channel & Delivery Strategies (the heart)

Three layers of "strategy" stacked: **channel selection → provider selection → retry policy**.

### 7.1 Channel selection (`PreferenceResolver`)

Given `(NotifyRequest, User, Template)`, return the set of `Channel`s to actually use:

```java
public Set<Channel> resolve(NotifyRequest req, User user, Template tpl, Instant now) {
    Set<Channel> candidate = req.channelOverride()
        .orElseGet(tpl::supportedChannels);

    return candidate.stream()
        .filter(user.prefs().enabledChannels()::contains)            // user hasn't disabled
        .filter(ch -> !user.prefs().optedOutCategories().contains(tpl.category()))
        .filter(ch -> req.priority() == Priority.CRITICAL ||         // CRITICAL bypasses DND
                      !inQuietHours(user, now))
        .filter(ch -> user.contacts().containsKey(ch))               // user has a contact for it
        .collect(Collectors.toSet());
}
```

Notice the priority **CRITICAL** bypasses quiet hours (an OTP at 3 AM still goes). This is policy, not implementation; encode it explicitly.

### 7.2 Provider selection (`ProviderRouter`)

Given a channel, pick which provider to use *for this dispatch*. Multiple strategies:

- **A. Round-Robin** — distribute load evenly. Simple, no awareness.
- **B. Weighted (cost-based)** — 90% via cheap provider, 10% via premium for redundancy. Tunable.
- **C. Failover** — primary for all calls; on `5xx` retry on backup. Backup is cold standby.
- **D. Health-Aware** — track per-provider success rate over a rolling window; route away from the unhealthy one.

```java
public class HealthAwareRouter implements ProviderRouter {
    private final List<ChannelSender> candidates;
    private final Map<String, HealthStats> stats;        // per provider name

    public ChannelSender pick() {
        return candidates.stream()
            .max(Comparator.comparingDouble(s -> stats.get(s.name()).successRate()))
            .orElseThrow();
    }
}
```

> **The Decorator + Router combination is the killer feature:** the router holds `[Twilio, Plivo]`, where each is itself `Metrics(CircuitBreaker(RateLimited(real provider)))`. Health-aware routing + circuit breaking + rate limiting compose cleanly without any one class knowing about the others.

### 7.3 Retry policy (`RetryPolicy`)

Decides if/when to retry a failed `Notification`:

- **A. NoRetry** — fire and forget (CRITICAL OTP often: if it fails, fail fast and surface to user).
- **B. FixedDelay** — retry every N seconds, max M attempts (rare).
- **C. ExponentialBackoff** — `delay = base × 2^attempt`, max M attempts. Most common.
- **D. JitteredBackoff** — exponential + random jitter to avoid thundering herd. Production default.

```java
public class JitteredExponentialBackoff implements RetryPolicy {
    public Optional<Duration> nextRetry(int attempt, Duration base, int maxAttempts) {
        if (attempt >= maxAttempts) return Optional.empty();
        long expMs = (long) (base.toMillis() * Math.pow(2, attempt));
        long jitter = ThreadLocalRandom.current().nextLong(expMs / 2);
        return Optional.of(Duration.ofMillis(expMs + jitter));
    }
}
```

> **Critical rule:** **only retry on retryable failures** (5xx, timeouts, throttling). **Never retry** on 4xx client errors (invalid phone number, unsubscribed) — these will never succeed and waste budget.

### 7.4 Priority lanes

Each `(Channel, Priority)` tuple gets **its own queue + its own worker pool**. This is the **Bulkhead pattern** — a flood of bulk marketing emails cannot starve transactional OTPs.

```
Queues:
  (EMAIL, CRITICAL)        → 50 workers,  unbounded queue depth alert at 10
  (EMAIL, TRANSACTIONAL)   → 100 workers, alert at 1000
  (EMAIL, BULK)            → 20 workers,  alert at 1M
  (SMS,   CRITICAL)        → 50 workers,  alert at 10
  (SMS,   TRANSACTIONAL)   → 50 workers,  alert at 1000
  (SMS,   BULK)            → 10 workers,  alert at 100k
  (PUSH,  *)               → 200 workers each (push is cheap)
```

Lane budgets ensure CRITICAL traffic always has dedicated resources.

---

## 8. Delivery Guarantees, Retries & Idempotency (the deep dive)

> The single most-asked follow-up: *"How do you guarantee delivery? How do you handle duplicates?"* Have a crisp answer.

### 8.1 The honest delivery-guarantee story

| Guarantee | What it means | Achievable? | Cost |
|---|---|---|---|
| **At-most-once** | Send 0 or 1 times. Lose on failure. | Trivial. | Lost notifications. |
| **At-least-once** | Send ≥ 1 time. **Duplicates possible**. Caller must dedupe downstream. | **Yes — this is the standard.** | Possible duplicates if a provider acks late after a retry. |
| **Exactly-once delivery** | Send exactly 1 time. | **No, not over an unreliable network.** Only "exactly-once *processing*" inside our system is achievable; the wire to the provider is at-least-once. | Marketing claim, not engineering reality. |

We commit to **at-least-once on our side + idempotency keys end-to-end** so duplicates are detectable and benign.

### 8.2 Idempotency end-to-end

Three layers of idempotency work together:

| Layer | Key | Behavior |
|---|---|---|
| **Producer → service** | `requestId` (producer-supplied UUID) | `IdempotencyStore.putIfAbsent(requestId, notificationId)`. Duplicate → return original `notificationId` without re-processing. TTL = 24 h. |
| **Service → provider** | Provider-specific (e.g., SendGrid `X-Smtpapi` header, Twilio `Idempotency-Key`) | Provider dedupes within their own window. Many providers support this. |
| **Provider → recipient** | None. Wire is unreliable. | Recipient app or SMS gateway may dedupe by message body + recency, but it's outside our control. |

```java
public NotificationReceipt notify(NotifyRequest req) {
    var existing = idempotencyStore.findByRequestId(req.requestId());
    if (existing.isPresent()) {
        metrics.inc("notification.deduped");
        return existing.get();                          // safe replay
    }
    // ... continue with normal flow ...
    var receipt = createAndEnqueue(req);
    idempotencyStore.put(req.requestId(), receipt);     // commit *after* enqueue
    return receipt;
}
```

The order matters: **enqueue first, store idempotency key second**. If we crash between, the next retry re-enqueues — at-least-once. Safe because the consumer is also idempotent (it sees `notificationId` in the message and won't re-send if already `SENT`).

### 8.3 The retry FSM

```
                   ┌────────── retryable failure ──────────┐
                   │                                       │
ACCEPTED ─▶ QUEUED ─▶ SENT ─provider webhook─▶ DELIVERED  │
                   │     │                                 │
                   │     └─ non-retryable (4xx, bounce) ──▶ BOUNCED / FAILED
                   │
                   └─ retries exhausted ──▶ DEAD_LETTER (manual triage)
```

`RetryingSender` decorator implements the loop:

```java
public class RetryingSender implements ChannelSender {
    private final ChannelSender delegate;
    private final RetryPolicy policy;
    private final Scheduler scheduler;          // for delayed re-enqueue

    public SendResult send(Notification n) {
        var result = delegate.send(n);
        if (result.success()) return result;
        if (!result.retryable()) {
            n.setStatus(Status.FAILED);
            return result;
        }
        var nextDelay = policy.nextRetry(n.attemptCount(), BASE_DELAY, MAX_ATTEMPTS);
        if (nextDelay.isEmpty()) {
            deadLetterStore.put(n);
            n.setStatus(Status.FAILED);
            return result;
        }
        scheduler.scheduleRetry(n, nextDelay.get());     // re-enqueue with delay
        return result;
    }
}
```

### 8.4 Provider webhooks (closing the loop)

Providers asynchronously POST delivery status. The `WebhookHandler` updates `Notification.status`:

```java
@PostMapping("/webhooks/twilio")
public void twilio(@RequestBody TwilioCallback cb) {
    var status = mapTwilioStatus(cb.messageStatus());          // delivered/failed/undelivered
    notificationRepo.updateStatus(cb.providerMessageId(), status, cb.messageSid(), cb.errorCode());
    bus.publish(new StatusUpdated(cb.providerMessageId(), status));
}
```

Webhooks **must verify provider signatures** (Twilio sends `X-Twilio-Signature`) — otherwise anyone can spoof statuses.

### 8.5 Dead-letter and ops

Notifications that exhaust retries land in `DeadLetterStore` with the full failure context. An ops dashboard surfaces:
- Top failure reasons by channel/provider.
- Per-provider error-rate trend.
- Notifications stuck > N hours.

Manual replay endpoint: `POST /admin/dlq/{id}/replay` re-enqueues with attempt count reset.

---

## 9. Concurrency: The Hard Part

### 9.1 The acceptance path (single instance)

`notify()` is called concurrently from many threads. The hot operations:

1. **Idempotency check + insert** — must be atomic. Use Redis `SET requestId notificationId NX EX 86400`.
2. **Enqueue to Kafka/SQS** — naturally thread-safe (the broker handles concurrency).

No locks needed in the service code; Redis and the broker do the heavy lifting.

### 9.2 The dispatch path (worker pool)

Each `(Channel, Priority)` lane has a fixed worker pool consuming from its queue. Per worker:

```java
while (running) {
    var batch = queue.pollBatch(100, Duration.ofMillis(500));    // micro-batch
    for (var n : batch) {
        try {
            var sender = router.pick();
            var result = sender.send(n);                          // may call decorator chain
            updateStatus(n, result);
        } catch (RuntimeException e) {
            handleSenderException(n, e);
        }
    }
    queue.commit(batch);                                          // ack only after processing
}
```

**Key concurrency choices:**
- **Workers are stateless** — pure function from `Notification → SendResult`. Trivially horizontally scalable.
- **Consumer group per lane** — Kafka/SQS distributes partitions across workers; each partition is single-threaded → ordering preserved per partition (useful when the same user gets multiple notifications in sequence).
- **Commit after processing** — if a worker crashes mid-batch, the broker redelivers; idempotency on `notificationId` makes redelivery safe.
- **No shared mutable state** — no locks. Per-provider rate-limit and circuit-breaker state lives **inside** the decorator chain, scoped per process.

### 9.3 Per-provider rate limiting

Providers enforce strict QPS contracts (e.g., SES = 14 emails/sec for new accounts, Twilio = 100 SMS/sec). Per-process rate limiting with N worker processes overshoots by a factor of N.

**Solution: distributed token bucket via Redis** (reuse the Rate Limiter LLD's Redis-Lua approach). The `RateLimitedSender` decorator wraps the provider sender:

```java
public class RateLimitedSender implements ChannelSender {
    private final ChannelSender delegate;
    private final RateLimiter limiter;        // distributed, shared across all workers

    public SendResult send(Notification n) {
        var d = limiter.tryAcquire(new LimitKey("provider", "name", delegate.name(), ""), 1);
        if (!d.allowed()) {
            return SendResult.retryable("provider rate limited, retry in " + d.retryAfter());
        }
        return delegate.send(n);
    }
}
```

If denied, the retry mechanism re-enqueues with backoff — natural pressure release.

### 9.4 Circuit breaker (per provider, per process)

When a provider's error rate spikes, `CircuitBreakerSender` short-circuits calls:

```java
public class CircuitBreakerSender implements ChannelSender {
    private final ChannelSender delegate;
    private final CircuitBreaker cb;          // CLOSED → OPEN → HALF_OPEN

    public SendResult send(Notification n) {
        if (cb.isOpen())
            return SendResult.retryable("circuit open for " + delegate.name());
        try {
            var r = delegate.send(n);
            if (!r.success()) cb.recordFailure(); else cb.recordSuccess();
            return r;
        } catch (RuntimeException e) {
            cb.recordFailure();
            throw e;
        }
    }
}
```

Per-process state is acceptable here — when the breaker opens, the router should pick a **different provider** (via `HealthAwareRouter`), achieving global failover even with local breakers.

### 9.5 Hot-recipient problem

A celebrity getting 1M push notifications in a minute concentrates load on one Kafka partition (if partitioned by `userId`).

- **Push:** repartition by `(userId, deviceToken)` so multi-device users distribute.
- **Bulk:** use a separate bulk lane partitioned by `notificationId` — eliminates user-skew entirely.
- **For small percentage of skewed keys:** a Kafka-side "sticky partitioner" or app-side fan-out shim can split.

---

## 10. End-to-End Request Flow

### 10.1 Acceptance (synchronous, ~50 ms)

```
1. Producer → POST /notify with NotifyRequest (requestId, userId, templateId, vars, priority)
2. Validate request (schema, required fields, priority allowlist).
3. IdempotencyStore.lookup(requestId) — if found, return cached receipt.
4. UserRepository.findById(userId) — load user + preferences.
5. TemplateRepository.findById(templateId) — load template + version.
6. PreferenceResolver.resolve(req, user, template, now) — compute set of channels.
   - If empty → respond ACCEPTED with status=REJECTED(reason=no_eligible_channels).
7. For each channel in set:
   a. TemplateRenderer.render(template, channel, user.locale, vars) → subject + body.
   b. Create Notification(notificationId, channel, recipientAddress, body, priority).
   c. NotificationRepository.save(n).
   d. If sendAt is in future or quiet-hours apply → Scheduler.schedule(n).
      Else → DispatchQueue(channel, priority).enqueue(n).
8. IdempotencyStore.put(requestId → receipt).
9. Bus.publish(NotificationAccepted).
10. Return NotificationReceipt(notificationId, ACCEPTED, channels).
```

### 10.2 Dispatch (async, per-worker)

```
1. ChannelDispatchWorker.poll() → batch of Notifications.
2. For each n:
   a. ProviderRouter.pick() → ChannelSender (decorated chain).
   b. RateLimitedSender → may deny → re-enqueue with backoff, continue.
   c. CircuitBreakerSender → may short-circuit → re-enqueue, continue.
   d. RetryingSender → invokes the underlying Adapter (e.g., TwilioSmsSender).
   e. Adapter calls vendor SDK → returns SendResult(success, providerMessageId, retryable).
   f. NotificationRepository.updateStatus(n, SENT or FAILED, providerMessageId).
   g. Bus.publish(NotificationDispatched or NotificationFailed).
3. Commit offsets to broker.
```

### 10.3 Webhook (async, per provider callback)

```
1. Provider POSTs to /webhooks/{provider} with delivery status.
2. WebhookHandler verifies signature.
3. Maps provider status → internal Status (DELIVERED/BOUNCED/FAILED).
4. NotificationRepository.updateStatus by providerMessageId.
5. Bus.publish(NotificationDelivered or NotificationBounced).
6. AuditLog appends event.
```

---

## 11. UML Class Diagram

```
                           <<interface>>
                           +----------------------+
                           | NotificationService  |
                           +----------------------+
                           | notify(req)          |
                           | notifyBulk(req)      |
                           | status(id)           |
                           +----------+-----------+
                                      ▲
                                      |
                           +----------------------+
                           | DefaultNotification  |
                           | Service              |
                           +----------------------+
                           | idempotencyStore     |
                           | preferenceResolver   |
                           | templateRenderer     |
                           | scheduler            |
                           | dispatchQueues[]     |
                           | eventBus, auditLog   |
                           +----------+-----------+
                                      |
                                      | enqueues
                                      ▼
                           +----------------------+
                           |   DispatchQueue      |  (one per (Channel, Priority))
                           +----------------------+
                                      ▲
                                      | consumes
                                      |
                           +----------------------+
                           | ChannelDispatchWorker|
                           +----------------------+
                           | router, retryPolicy  |
                           +----------+-----------+
                                      |
                                      | uses
                                      ▼
                           <<interface>>
                           +----------------------+
                           |   ProviderRouter     |
                           +----------------------+
                                      ▲
       ┌──────────────────┬───────────┼───────────┬──────────────────┐
   RoundRobin       WeightedCost   Failover   HealthAware
                                      |
                                      | picks
                                      ▼
                           <<interface>>
                           +----------------------+
                           |   ChannelSender      |
                           +----------------------+
                           | channel()            |
                           | send(n)              |
                           +----------+-----------+
                                      ▲
        ┌─────────────────────────────┼─────────────────────────────┐
        |                             |                             |
+------------------+        +------------------+         +-----------------+
| Email senders    |        | SMS senders      |         | Push senders    |
|  - Sendgrid      |        |  - Twilio        |         |  - FCM          |
|  - SES           |        |  - Plivo         |         |  - APNS         |
+------------------+        +------------------+         +-----------------+

   Decorators (compose around any ChannelSender):
       MetricsSender   ◆── ChannelSender
       RateLimitedSender ◆── ChannelSender
       CircuitBreakerSender ◆── ChannelSender
       RetryingSender   ◆── ChannelSender
       LoggingSender    ◆── ChannelSender

   Notification (entity) ──▶ User (by userId)
                          ──▶ Template (by templateId)
                          ──▶ providerMessageId (set after dispatch)
                          ── Status FSM: ACCEPTED → QUEUED → SENT → DELIVERED / FAILED / BOUNCED

   User ◆── NotificationPreferences ◆── QuietHours
   Template ◆── Map<Channel, Map<Locale, body>>

   WebhookHandler ──▶ NotificationRepository.updateStatus(...)
   BulkExpander   ──▶ NotificationService.notify(...)  (fan-out)
```

---

## 12. Sequence Diagrams

### A. Single-recipient transactional notify (happy path)

```
Producer  Service   IdemStore  UserRepo  TplRepo   Resolver  Renderer  Repo   Queue(EMAIL,TXN)  Bus
   │         │          │         │         │         │         │        │          │           │
   ├ notify ▶│          │         │         │         │         │        │          │           │
   │         ├ lookup ─▶│         │         │         │         │        │          │           │
   │         │ ◀ miss ──┤         │         │         │         │        │          │           │
   │         ├ findById ──────▶   │         │         │         │        │          │           │
   │         │ ◀ user ────────────┤         │         │         │        │          │           │
   │         ├ findById ──────────────────▶ │         │         │        │          │           │
   │         │ ◀ template ──────────────────┤         │         │        │          │           │
   │         ├ resolve(req,user,tpl) ───────────────▶ │         │        │          │           │
   │         │ ◀── {EMAIL, PUSH} ───────────────────  │         │        │          │           │
   │         ├ render(EMAIL) ───────────────────────────────▶   │        │          │           │
   │         │ ◀── (subject, body) ─────────────────────────────┤        │          │           │
   │         ├ save(Notification email) ─────────────────────────────▶   │          │           │
   │         ├ enqueue(email) ─────────────────────────────────────────────────▶    │           │
   │         ├ render(PUSH)  ───────────────────────────────▶                       │           │
   │         ├ save(Notification push) ──────────────────────▶                      │           │
   │         ├ enqueue(push) ─────────────────────────────────▶ (Queue(PUSH,TXN))  │           │
   │         ├ idem.put(reqId → receipt) ─▶                                         │           │
   │         ├ publish(NotificationAccepted) ──────────────────────────────────────────────────▶│
   │ ◀ rcpt ─┤
```

### B. Worker dispatch with provider failover

```
Worker  Router      RateLimited  CircuitBreaker  RetryingSender  TwilioSender   Repo    Bus
  │       │             │              │                │              │             │       │
  ├ poll → batch                                                                              │
  ├ pick() ▶│ HealthAwareRouter chooses Twilio (success rate 99.5%)                           │
  │       ◀ TwilioSender (decorated)                                                          │
  ├ send(n) ─────────────▶                                                                    │
  │             ├ tryAcquire(rate)──▶│                                                        │
  │             │ ◀ ok ─────────────┤                                                        │
  │             ├ check breaker ──▶ │                                                        │
  │             │ ◀ closed ─────── │                                                        │
  │             ├ delegate.send ──▶ │                                                        │
  │             │                   ├ delegate.send ──▶                                       │
  │             │                   │              ├ vendor SDK ──▶ (network)                 │
  │             │                   │              │ ◀ 503 timeout                            │
  │             │                   │ ◀ retryable=true                                        │
  │             │                   ├ schedule retry (delay 2s) ─────────────▶ (Scheduler)    │
  │             │                   │ ◀ deferred                                              │
  │             │ ◀ retryable                                                                 │
  │             │ cb.recordFailure                                                            │
  │ ◀ retryable                                                                               │
  ├ updateStatus(QUEUED) ───────────────────────────────────────────────────────────────▶ │   │
  ├ commit batch                                                                              │
  ...later, after retry exhausts on Twilio, router routes to Plivo, success...                │
  ├ updateStatus(SENT, providerMessageId=PL-xyz) ───────────────────────────────────────▶ │   │
  ├ publish(NotificationDispatched) ─────────────────────────────────────────────────────────▶│
```

### C. Provider webhook → status update

```
Provider (Twilio)   /webhooks/twilio   WebhookHandler   Repo    Bus    AuditLog
       │                  │                   │           │       │        │
       ├ POST status ────▶│                   │           │       │        │
       │                  ├ verifySignature ─▶│           │       │        │
       │                  │ ◀ ok              │           │       │        │
       │                  ├ map status        │           │       │        │
       │                  ├ updateStatus(providerMsgId, DELIVERED) ──▶│   │        │
       │                  ├ publish(NotificationDelivered) ───────────────▶│        │
       │                  ├ append(audit)                                            ▶│
       │ ◀ 200 OK ────────┤
```

---

## 13. Complete Java Skeleton

```java
// ---------- enums ----------
public enum Channel  { EMAIL, SMS, PUSH, WHATSAPP, IN_APP, VOICE, WEBHOOK }
public enum Priority { CRITICAL, TRANSACTIONAL, BULK }
public enum Status   { ACCEPTED, DEDUPED, REJECTED, QUEUED, SENT, DELIVERED, FAILED, BOUNCED }

// ---------- value objects ----------
public record NotifyRequest(String requestId, String userId, String templateId,
                            Map<String,Object> variables,
                            Optional<Set<Channel>> channelOverride,
                            Priority priority,
                            Optional<Instant> sendAt,
                            Optional<String> category) {}

public record NotificationReceipt(String notificationId, Status status,
                                  Set<Channel> channelsTargeted, Instant acceptedAt) {}

public record SendResult(boolean success, String providerMessageId,
                         String failureCode, boolean retryable) {
    public static SendResult ok(String id) { return new SendResult(true, id, null, false); }
    public static SendResult retryable(String code) { return new SendResult(false, null, code, true); }
    public static SendResult fatal(String code) { return new SendResult(false, null, code, false); }
}

public record QuietHours(LocalTime start, LocalTime end, ZoneId zone) {}

public record NotificationPreferences(Set<Channel> enabledChannels,
                                      Set<String> optedOutCategories,
                                      QuietHours quietHours) {}

public record User(String userId, Map<Channel,String> contacts,
                   NotificationPreferences prefs, String locale, String timezone) {}

// ---------- entity ----------
public class Notification {
    public final String notificationId;
    public final String requestId;
    public final String userId;
    public final Channel channel;
    public final String recipientAddress;
    public final String renderedSubject;
    public final String renderedBody;
    public final Priority priority;
    public volatile Status status;
    public final AtomicInteger attemptCount = new AtomicInteger(0);
    public final Instant createdAt;
    public volatile Instant nextAttemptAt;
    public volatile String providerMessageId;
    public volatile String failureReason;
    /* constructor + getters */
}

// ---------- public contract ----------
public interface NotificationService {
    NotificationReceipt notify(NotifyRequest req);
    BulkReceipt notifyBulk(BulkNotifyRequest req);
    Optional<NotificationStatus> status(String notificationId);
}

// ---------- channel sender (Strategy + Adapter) ----------
public interface ChannelSender {
    Channel channel();
    String  name();
    SendResult send(Notification n);
}

public class TwilioSmsSender implements ChannelSender {
    private final TwilioClient twilio;        // vendor SDK
    public Channel channel() { return Channel.SMS; }
    public String  name()    { return "twilio"; }
    public SendResult send(Notification n) {
        try {
            var msg = twilio.messages().create(
                n.recipientAddress, FROM_NUMBER, n.renderedBody);
            return SendResult.ok(msg.getSid());
        } catch (TwilioRateLimitException e)   { return SendResult.retryable("rate_limit"); }
        catch (TwilioServerException e)        { return SendResult.retryable("5xx"); }
        catch (TwilioInvalidNumberException e) { return SendResult.fatal("invalid_number"); }
    }
}

// ---------- decorator chain ----------
public class CircuitBreakerSender implements ChannelSender {
    private final ChannelSender delegate;
    private final CircuitBreaker cb;

    public Channel channel() { return delegate.channel(); }
    public String  name()    { return delegate.name(); }
    public SendResult send(Notification n) {
        if (cb.isOpen())
            return SendResult.retryable("circuit_open:" + delegate.name());
        try {
            var r = delegate.send(n);
            if (r.success()) cb.recordSuccess(); else cb.recordFailure();
            return r;
        } catch (RuntimeException e) { cb.recordFailure(); throw e; }
    }
}

public class RateLimitedSender implements ChannelSender {
    private final ChannelSender delegate;
    private final RateLimiter limiter;        // shared/distributed

    public Channel channel() { return delegate.channel(); }
    public String  name()    { return delegate.name(); }
    public SendResult send(Notification n) {
        var d = limiter.tryAcquire(
            new LimitKey("provider", "name", delegate.name(), ""), 1);
        if (!d.allowed()) return SendResult.retryable("provider_rate_limit");
        return delegate.send(n);
    }
}

public class MetricsSender implements ChannelSender {
    private final ChannelSender delegate;
    private final MetricsRecorder metrics;

    public Channel channel() { return delegate.channel(); }
    public String  name()    { return delegate.name(); }
    public SendResult send(Notification n) {
        long t0 = System.nanoTime();
        try {
            var r = delegate.send(n);
            metrics.recordOutcome(delegate.name(), r.success());
            return r;
        } finally {
            metrics.recordLatency(delegate.name(), System.nanoTime() - t0);
        }
    }
}

// ---------- provider router (Strategy) ----------
public interface ProviderRouter { ChannelSender pick(); }

public class HealthAwareRouter implements ProviderRouter {
    private final List<ChannelSender> candidates;
    private final HealthStats stats;
    public ChannelSender pick() {
        return candidates.stream()
            .filter(s -> stats.isHealthy(s.name()))
            .findFirst()
            .orElseGet(() -> candidates.get(0));   // last resort
    }
}

// ---------- retry policy (Strategy) ----------
public interface RetryPolicy {
    Optional<Duration> nextRetry(int attempt, Duration base, int maxAttempts);
}

public class JitteredExponentialBackoff implements RetryPolicy {
    public Optional<Duration> nextRetry(int attempt, Duration base, int max) {
        if (attempt >= max) return Optional.empty();
        long expMs   = (long) (base.toMillis() * Math.pow(2, attempt));
        long jitter  = ThreadLocalRandom.current().nextLong(expMs / 2);
        return Optional.of(Duration.ofMillis(expMs + jitter));
    }
}

// ---------- preference resolver ----------
public class DefaultPreferenceResolver implements PreferenceResolver {
    public Set<Channel> resolve(NotifyRequest req, User user, Template tpl, Instant now) {
        Set<Channel> candidates = req.channelOverride().orElseGet(tpl::supportedChannels);
        return candidates.stream()
            .filter(user.prefs().enabledChannels()::contains)
            .filter(ch -> !user.prefs().optedOutCategories().contains(tpl.category()))
            .filter(ch -> req.priority() == Priority.CRITICAL || !inQuietHours(user, now))
            .filter(ch -> user.contacts().containsKey(ch))
            .collect(Collectors.toSet());
    }
    private boolean inQuietHours(User u, Instant now) {
        if (u.prefs().quietHours() == null) return false;
        var local = now.atZone(u.prefs().quietHours().zone()).toLocalTime();
        var qh = u.prefs().quietHours();
        return qh.start().isBefore(qh.end())
            ? !local.isBefore(qh.start()) && local.isBefore(qh.end())
            :  local.isAfter(qh.start())  || local.isBefore(qh.end());
    }
}

// ---------- the orchestrator ----------
public class DefaultNotificationService implements NotificationService {

    private final IdempotencyStore idem;
    private final UserRepository userRepo;
    private final TemplateRepository tplRepo;
    private final NotificationRepository notifRepo;
    private final PreferenceResolver resolver;
    private final TemplateRenderer renderer;
    private final Scheduler scheduler;
    private final Map<LaneKey, DispatchQueue> queues;       // (Channel, Priority) → queue
    private final EventBus bus;
    private final ClockSource clock;

    public NotificationReceipt notify(NotifyRequest req) {
        // idempotency
        var existing = idem.findByRequestId(req.requestId());
        if (existing.isPresent()) return existing.get();

        // resolve user, template, channels
        var user = userRepo.findById(req.userId())
            .orElseThrow(() -> new NotFoundException("user"));
        var tpl  = tplRepo.findById(req.templateId())
            .orElseThrow(() -> new NotFoundException("template"));
        var channels = resolver.resolve(req, user, tpl, clock.now());

        if (channels.isEmpty()) {
            var receipt = new NotificationReceipt(
                UUID.randomUUID().toString(), Status.REJECTED, Set.of(), clock.now());
            idem.put(req.requestId(), receipt);
            return receipt;
        }

        // fan out — one Notification per channel
        Set<Channel> targeted = new HashSet<>();
        for (var ch : channels) {
            var rendered = renderer.render(tpl, ch, user.locale(), req.variables());
            var n = new Notification(
                UUID.randomUUID().toString(), req.requestId(), user.userId(),
                ch, user.contacts().get(ch),
                rendered.subject(), rendered.body(),
                req.priority(), Status.ACCEPTED, clock.now());
            notifRepo.save(n);

            if (req.sendAt().isPresent() && req.sendAt().get().isAfter(clock.now())) {
                scheduler.schedule(n, req.sendAt().get());
            } else {
                queues.get(new LaneKey(ch, req.priority())).enqueue(n);
            }
            targeted.add(ch);
        }

        var receipt = new NotificationReceipt(
            UUID.randomUUID().toString(), Status.ACCEPTED, targeted, clock.now());
        idem.put(req.requestId(), receipt);
        bus.publish(new NotificationAccepted(receipt));
        return receipt;
    }
    // notifyBulk, status, etc.
}

// ---------- worker (per lane) ----------
public class ChannelDispatchWorker implements Runnable {
    private final DispatchQueue queue;
    private final ProviderRouter router;
    private final RetryPolicy retryPolicy;
    private final NotificationRepository repo;
    private final DeadLetterStore dlq;
    private final Scheduler scheduler;
    private final EventBus bus;

    public void run() {
        while (!Thread.interrupted()) {
            var batch = queue.poll(100, Duration.ofMillis(500));
            for (var n : batch) processOne(n);
            queue.commit(batch);
        }
    }

    private void processOne(Notification n) {
        if (n.status == Status.SENT || n.status == Status.DELIVERED) return;  // idempotent
        n.attemptCount.incrementAndGet();

        var sender = router.pick();
        SendResult result;
        try { result = sender.send(n); }
        catch (RuntimeException e) {
            result = SendResult.retryable(e.getClass().getSimpleName());
        }

        if (result.success()) {
            n.providerMessageId = result.providerMessageId();
            n.status = Status.SENT;
            repo.updateStatus(n.notificationId, Status.SENT, result.providerMessageId(), null);
            bus.publish(new NotificationDispatched(n));
            return;
        }

        if (!result.retryable()) {
            n.status = Status.FAILED;
            n.failureReason = result.failureCode();
            repo.updateStatus(n.notificationId, Status.FAILED, null, result.failureCode());
            bus.publish(new NotificationFailed(n));
            return;
        }

        var nextDelay = retryPolicy.nextRetry(
            n.attemptCount.get(), Duration.ofSeconds(2), MAX_ATTEMPTS);
        if (nextDelay.isEmpty()) {
            dlq.put(n);
            n.status = Status.FAILED;
            repo.updateStatus(n.notificationId, Status.FAILED, null, "dlq:" + result.failureCode());
            bus.publish(new NotificationFailed(n));
        } else {
            scheduler.scheduleRetry(n, nextDelay.get());
        }
    }
}

// ---------- webhook ----------
@RestController
public class WebhookController {
    private final NotificationRepository repo;
    private final EventBus bus;
    private final Map<String, WebhookSignatureVerifier> verifiers;

    @PostMapping("/webhooks/{provider}")
    public ResponseEntity<Void> handle(@PathVariable String provider,
                                       @RequestBody String body,
                                       @RequestHeader Map<String,String> headers) {
        if (!verifiers.get(provider).verify(body, headers))
            return ResponseEntity.status(403).build();

        var event = WebhookParser.parse(provider, body);
        repo.updateStatus(event.providerMessageId(), event.status(), null, event.errorCode());
        bus.publish(new StatusUpdated(event.providerMessageId(), event.status()));
        return ResponseEntity.ok().build();
    }
}
```

> In the interview, write the **interfaces first** (`NotificationService`, `ChannelSender`, `ProviderRouter`, `RetryPolicy`), then **`notify()`** end-to-end (showcases idempotency + fan-out), then **`processOne()`** (showcases retry + DLQ + decorator chain). Don't try to type everything.

---

## 14. Scalability (single node → billions/day)

A single node does ~10k notif/sec. The scale is **1B notifications/day ≈ 12k average / 100k peak per second**.

| Layer | Bottleneck | Scale strategy |
|---|---|---|
| **Acceptance API** | CPU per request | Stateless; ALB; horizontal autoscale on QPS. |
| **Idempotency** | Redis lookups | Redis Cluster sharded by `requestId` hash; TTL = 24h limits memory. |
| **User/Template repo** | Read-heavy | Caffeine L1 + Redis L2; templates rarely change. |
| **Dispatch queues** | Throughput | Kafka with partitioning on `userId` (preserves ordering per user). One topic per `(Channel, Priority)` lane. |
| **Worker pool** | Provider QPS limits | Workers are stateless; scale per lane based on queue depth. Provider rate limit is the real ceiling, not workers. |
| **Provider rate limits** | Vendor caps | Distributed token bucket via Redis (reuse Rate Limiter LLD). |
| **Status writes** | DB write rate | Per-status events go to Kafka → batch UPDATE every 5s. The `notifications` table is sharded by `notificationId`. |
| **Webhooks** | Provider callbacks at high QPS | Stateless handlers behind ALB; just write to DB / publish event. |
| **Scheduling** | Future-dated messages | Time-bucketed schedule store (Redis sorted set by `epoch_seconds`); a sweeper enqueues due messages. |
| **Bulk fan-out** | 10M recipients | `BulkExpander` reads segment in pages, throttled enqueue to bulk lane. Don't overwhelm transactional lane. |
| **Multi-region** | Geo latency | Per-region service + per-region providers (geo-affinity for SMS). User data replicated globally; idempotency store per-region (most producers retry to the same region). |

### 14.1 Capacity math

- **1B notifications/day** ÷ 86400s = **~12k avg/sec**, **100k peak/sec**.
- Storage per `Notification` row ≈ 1 KB (with rendered body + status history) → 1B × 1KB = **~1 TB/day**. 90-day retention = 90 TB → tiered: hot (30d in OLTP), warm (60d compressed in OLAP), cold (S3 + Glacier).
- Kafka throughput: 100k × 1KB = **100 MB/sec** — trivial for a multi-broker cluster.
- Worker pool: at provider QPS limits, **SMS** at 100/sec/provider × 4 providers = 400/sec → need fan-out across many user-numbers; **Push** at 10k/sec/connection × 50 connections = 500k/sec — easy. **Email** at 1k/sec/SES sub-account × 10 sub-accounts = 10k/sec.

### 14.2 Multi-region

- Each region runs the full stack independently.
- User data + templates replicated globally (eventual consistency is fine).
- Producers send to their nearest region.
- Idempotency is **per-region** — if producer retries to a different region, you may get a duplicate. Acceptable trade-off; alternative is global idempotency store with cross-region latency.
- Provider selection is **geo-aware** — Indian phone numbers go via Indian SMS providers (regulatory + cost).

---

## 15. Extensibility

Every "future change" maps cleanly to one of the relationships/patterns from Section 5–6. **No change touches `DefaultNotificationService`** unless orchestration itself changes — that's OCP working.

| Future change | Where you add code | Where you do **not** touch | Pattern / SOLID lever |
|---|---|---|---|
| New channel (WhatsApp) | New `ChannelSender` impl(s) + add to `Channel` enum + queue lanes | Service, resolver, retry | **Strategy** + **Adapter** |
| New provider for existing channel | New `ChannelSender` impl + register with router | Workers, decorators | **Strategy** + **Adapter** |
| New retry policy (deadline-based) | New `RetryPolicy` impl | Worker, sender | **Strategy** + **DIP** |
| New routing strategy (cost-min, SLA-aware) | New `ProviderRouter` impl | Senders, workers | **Strategy** |
| Cross-cutting metrics / tracing / encryption | New decorator implementing `ChannelSender` | All real senders | **Decorator** + **OCP** |
| New template engine (Liquid instead of Mustache) | New `TemplateRenderer` impl | Service, workers | **Strategy** + **DIP** |
| User-segment fan-out | New `BulkExpander` impl reading from a different segment store | Service core | **Strategy** + composition |
| New compliance check (TCPA quiet hours) | New filter in `PreferenceResolver` chain | Other filters, service | **Chain of Responsibility** |
| Per-tenant provider routing (each customer's own SES account) | `TenantAwareRouter` reads tenant context | Senders | **Strategy** + composition |
| Notification preview / dry-run | Add `dryRun=true` flag → renderer returns; skip enqueue | Workers | New flag, no new class |
| New consumer of events (analytics, ML for send-time optimization) | New `@Subscribe` class on bus | Producers | **Observer** + **OCP** |
| Server-side templating updates with rollback | Versioned `Template` (already in design) + admin endpoint | Renderer, service | Already supported |
| Replace Kafka with SQS | New `DispatchQueue` impl | Service, workers | **Adapter** + **DIP** |
| Distributed circuit breaker | Replace `CircuitBreakerSender` impl with one backed by Redis-shared state | Other decorators | **Decorator** + **DIP** |

**The litmus test in the interview:** when asked *"how would you add X?"*, your answer should be **"add one new class implementing `Y`"** — never *"modify ABC, then DEF, then GHI."* If your answer requires editing 3+ existing files, you have an OCP smell — go back and re-extract a strategy/decorator.

---

## 16. Interview Delivery Playbook

1. **Clarify** — 3-4 minutes of functional + non-functional questions (Section 1). Specifically pin down:
   - which channels (forces the multi-channel fan-out conversation),
   - delivery guarantee (forces the at-least-once + idempotency conversation),
   - transactional vs bulk (forces the bulkhead/lanes conversation),
   - provider failover (forces the router + circuit breaker conversation).
2. **State assumptions** explicitly. Write them on the board.
3. **List use cases** (Section 2). Always mention idempotent retry, quiet hours, and bulk send — interviewers love these edge cases.
4. **Draw entities & relationships** (Sections 3 & 5). Be explicit about composition/aggregation/inheritance — and especially **why `ChannelSender` is a flat interface, not subclassed per channel**.
5. **Pull out three layered Strategies early**: channel selection (resolver), provider selection (router), retry (policy). This is the senior-engineer signal.
6. **Show the decorator chain** — `Metrics(Retrying(CircuitBreaker(RateLimited(Twilio))))`. Interviewers grade on this kind of compositional thinking.
7. **Talk delivery guarantees + idempotency** (Section 8). State plainly: *"exactly-once delivery is a marketing term. We do at-least-once with end-to-end idempotency."* That earns trust.
8. **Bulkhead lanes** — separate `(Channel, Priority)` queues so bulk doesn't starve OTPs.
9. **Provider rate limits as a distributed token bucket** — chain back to the Rate Limiter LLD if you have it.
10. **Code one path end-to-end** — `notify()` (idempotency + fan-out) or `processOne()` (decorator chain + retry + DLQ).
11. **Webhook closing the loop** — providers asynchronously update status; verify signatures.
12. **Close with scaling (lanes + sharding + multi-region) & extensibility** — frame each extension as "add one class implementing X" (Section 15).

Time budget for 60-min round: 5 / 5 / 25 / 15 / 10.

---

## 17. Common Pitfalls to Avoid

- **Claiming "exactly-once delivery"** — interviewers smell this immediately. Say "at-least-once with idempotency" and move on.
- **No `requestId` / idempotency key** — producer retries → duplicate SMS → real money lost. Make it mandatory.
- **One queue for everything** — bulk floods starve transactional. Always lane by `(Channel, Priority)`.
- **Synchronous provider calls from the API path** — kills latency and couples acceptance to provider availability. Always queue + worker.
- **Retrying on 4xx** — invalid phone number won't become valid. Only retry on retryable failures (5xx, timeout, throttling).
- **No backoff or jitter** — thundering herd hits the provider when it recovers. Always exponential + jitter.
- **Skipping circuit breaker** — keeps hammering a dead provider, wastes budget, delays user notifications.
- **No DLQ** — failed notifications disappear; ops has no triage path.
- **No webhook signature verification** — anyone can spoof "delivered" status. Always verify.
- **Storing user preferences inside the producer** — every producer ends up with its own opt-out logic. Centralize in the notification service.
- **Reading user prefs at acceptance, not at dispatch** — opt-out within the queue window doesn't take effect.
- **Ignoring quiet hours** — sending OTP at 3 AM is *correct*; sending marketing at 3 AM gets you sued. Encode the policy explicitly per priority.
- **Hardcoding provider in the worker** — can't swap or A/B test. Always go through a `ProviderRouter`.
- **Treating `Notification` as the same entity as `NotifyRequest`** — fan-out gets messy. One request → N notifications (one per channel).
- **No status webhook handling** — you'll never know what was actually delivered vs sent. Half the value of the system.
- **Templates stored as strings inline in code** — non-technical teams can't update copy. Externalize to a template store.
- **Bulk send through the transactional path** — you'll DDoS yourself. Separate bulk lane with throttled `BulkExpander`.
- **No per-tenant rate limit** — one noisy customer can exhaust shared provider quota for everyone.

---

## 18. Closing Pitch & Cheat-Sheet

> "I designed a multi-channel notification system around three invariants: **at-least-once delivery with end-to-end idempotency** so producer retries are safe; **bulkhead lanes per `(Channel, Priority)`** so bulk traffic can never starve transactional OTPs; and **a Strategy-Decorator-Strategy stack** at the heart — channel selection (`PreferenceResolver`) → provider selection (`ProviderRouter`) → wrapped by decorators (`Metrics(Retrying(CircuitBreaker(RateLimited(real provider))))`) — so every cross-cutting concern is added as one class without touching the core.
>
> The acceptance API is a thin synchronous layer that does idempotency, preference resolution, template rendering, fan-out, and enqueue — typically < 50 ms. Workers per lane consume from Kafka, dispatch through the decorator chain to the provider's SDK, and update status. Provider webhooks asynchronously close the loop with delivered/bounced events.
>
> At-least-once is honest: producer-supplied `requestId` dedups in our store; `notificationId` makes worker reprocessing safe; the wire to the provider is at-least-once and that's the truth. Exactly-once delivery is a marketing claim — we don't pretend.
>
> The system extends naturally: new channel = new `ChannelSender` family + queue lanes; new provider = new `ChannelSender` impl + register with router; new retry/routing policy = one strategy class. Nothing in the orchestrator changes."

### One-page cheat-sheet

| Topic | Answer |
|---|---|
| Public contract | `NotificationService.notify(req)` returns `NotificationReceipt`; `notifyBulk(req)`; `status(id)` |
| Composition (◆) | `User` ◆ `Preferences` ◆ `QuietHours`; `Template` ◆ body variants; decorators ◆ wrapped sender |
| Aggregation (◇) | `DefaultNotificationService` ◇ resolver/renderer/queues/store; `Worker` ◇ router/policy |
| Realization (◁) | `ChannelSender`, `ProviderRouter`, `RetryPolicy` strategies (many impls) |
| Fan-out model | One `NotifyRequest` → N `Notification`s (one per resolved channel), each independently tracked |
| Three Strategies stacked | `PreferenceResolver` → `ProviderRouter` → `RetryPolicy` |
| Decorator chain | `Metrics(Retrying(CircuitBreaker(RateLimited(real provider))))` |
| Channel selection | User prefs + opt-out + quiet hours + CRITICAL bypass + contact availability |
| Provider routing | RoundRobin / WeightedCost / Failover / **HealthAware** (default for prod) |
| Retry policy | NoRetry / Fixed / Exponential / **JitteredExponential** (default), only on retryable failures |
| Delivery guarantee | **At-least-once + end-to-end idempotency**. Exactly-once is a lie. |
| Idempotency layers | (1) Producer→service via `requestId` in store; (2) service→provider via vendor's idempotency header; (3) provider→recipient is best-effort |
| Bulkhead | Separate queue + worker pool per `(Channel, Priority)` lane — bulk can't starve CRITICAL |
| Provider rate limits | Distributed token bucket via Redis (per-provider) |
| Circuit breaker | Per-process, per-provider; pairs with `HealthAwareRouter` for failover |
| Status FSM | ACCEPTED → QUEUED → SENT → DELIVERED / FAILED / BOUNCED |
| Webhook handling | Verify signature → map status → update by `providerMessageId` → publish event |
| Scheduling | Future-dated + quiet-hour-deferred → time-bucketed Redis sorted set; sweeper enqueues |
| Bulk fan-out | `BulkExpander` reads segment in pages, throttled enqueue to bulk lane |
| DLQ | After max retries → `DeadLetterStore`; admin replay endpoint |
| Multi-region | Per-region stack; geo-aware provider routing; per-region idempotency |
| Capacity | 1B/day = 12k avg / 100k peak QPS; 1 KB/row = 1 TB/day; tiered retention |
| Patterns | Strategy, Adapter, Decorator, Chain of Responsibility, Producer-Consumer, Observer, Template Method, State, Repository, Circuit Breaker, Bulkhead, Builder, Factory |

— *End of guide.* Use this as your single source while preparing.
