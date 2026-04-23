# Payment Gateway — Complete LLD Interview Guide

> A single, end-to-end study guide for an Amazon-style LLD round. Covers requirement gathering, entities, services, design patterns, idempotency, retries, refunds, webhooks, full Java skeleton, scaling, and an interview delivery playbook.

---

## Table of Contents

1. [How to Start: Requirement Gathering](#1-how-to-start-requirement-gathering)
2. [User Experience / Use Cases](#2-user-experience--use-cases)
3. [Core Entities](#3-core-entities)
4. [Service / Manager Classes](#4-service--manager-classes)
5. [Entity Relationships (ER)](#5-entity-relationships-er)
6. [Design Patterns Used](#6-design-patterns-used)
7. [Payment Lifecycle (State Machine)](#7-payment-lifecycle-state-machine)
8. [Idempotency, Retries & Concurrency](#8-idempotency-retries--concurrency)
9. [Refunds, Disputes & Settlement](#9-refunds-disputes--settlement)
10. [Webhooks / Callbacks](#10-webhooks--callbacks)
11. [Security: PCI, Tokenization, Encryption](#11-security-pci-tokenization-encryption)
12. [Routing & Multi-PSP Strategy](#12-routing--multi-psp-strategy)
13. [UML Class Diagram](#13-uml-class-diagram)
14. [Sequence Diagrams](#14-sequence-diagrams)
15. [Complete Java Skeleton](#15-complete-java-skeleton)
16. [Scalability](#16-scalability)
17. [Extensibility](#17-extensibility)
18. [Interview Delivery Playbook](#18-interview-delivery-playbook)
19. [Common Pitfalls to Avoid](#19-common-pitfalls-to-avoid)
20. [Closing Pitch & Cheat-Sheet](#20-closing-pitch--cheat-sheet)

---

## 1. How to Start: Requirement Gathering

Never jump into classes. Drive the conversation. Frame your questions in three buckets.

### A. Functional Questions
- "Are we building the **PG itself** (like Stripe / Razorpay) or an **aggregator** that talks to external PSPs (like a merchant integration layer)?"
- "Which **payment instruments**? Credit/Debit cards, UPI, Net-banking, Wallets, BNPL, EMI?"
- "Which **flows**? One-time charge, **authorize + capture**, **recurring / mandates**, **refunds**, **partial refunds**, **chargebacks**?"
- "Do we support **multi-currency**? FX conversion?"
- "Do we need a **checkout page (hosted)** or just **server-to-server APIs**?"
- "Do we need **3DS / OTP** flows? **SCA** (Strong Customer Authentication) for EU?"
- "Do we own **settlement to merchant bank** or stop at authorization?"

### B. Non-Functional Questions
- "Throughput? (e.g., 5k TPS peak, 50k TPS during sales)"
- "Latency budget? (p99 < 800 ms for auth, < 2 s end-to-end)"
- "Availability target? (99.99% — payments cannot drop)"
- "Consistency? — Money MUST be **strongly consistent**; eventual consistency is unacceptable for ledger."
- "Data retention? (audit logs 7+ years for compliance.)"
- "Compliance: PCI-DSS Level 1, GDPR, RBI tokenization mandates?"

### C. Scope Boundary
- "Should I focus on **transaction lifecycle + idempotency + PSP routing**, or also include **fraud, ledger, reporting**?"
- "Are we designing the **service layer** or **merchant-facing SDK**?"

> **Pro tip:** State assumptions explicitly:
> *"I'll assume an aggregator-style PG, server-to-server APIs, cards + UPI, authorize+capture flow, with 3DS, refunds, and webhooks. Skip merchant onboarding & dashboard."*

---

## 2. User Experience / Use Cases

Walk through a day in the system:

1. **Merchant** calls `createOrder(amount, currency, metadata)` → gets `orderId`.
2. **Customer** is redirected to checkout / merchant collects card.
3. **Merchant** calls `initiatePayment(orderId, paymentMethod, idempotencyKey)`.
4. PG **routes** to the right PSP, performs **3DS** if needed.
5. PG returns `paymentId` + status (`PENDING`, `AUTHORIZED`, `FAILED`).
6. PG **fires webhook** to merchant when terminal state reached.
7. Merchant calls `capture(paymentId, amount)` (if auth+capture flow).
8. Customer requests refund → merchant calls `refund(paymentId, amount)`.
9. Bank raises **chargeback** → PG creates dispute, debits merchant.
10. Nightly **settlement** transfers money to merchant bank account.

Each use case maps directly to a service method.

---

## 3. Core Entities

```java
class Merchant {
    String merchantId;
    String name;
    String apiKeyHash;            // never store raw key
    String webhookUrl;
    MerchantStatus status;        // ACTIVE, SUSPENDED, KYC_PENDING
    BankAccount settlementAccount;
    Instant createdAt;
}

class Order {
    String orderId;
    String merchantId;            // FK
    Money amount;                 // value + currency
    String receipt;               // merchant's reference
    Map<String,String> metadata;
    OrderStatus status;           // CREATED, ATTEMPTED, PAID, EXPIRED
    Instant createdAt;
    Instant expiresAt;
}

class Payment {
    String paymentId;
    String orderId;               // FK
    String merchantId;            // FK (denormalized for fast lookup)
    Money amount;
    PaymentMethod method;         // CARD, UPI, NETBANKING, WALLET
    PaymentInstrument instrument; // tokenized details
    String pspId;                 // which PSP processed it
    String pspReferenceId;        // PSP's transaction id
    PaymentStatus status;         // see state machine
    String idempotencyKey;
    String failureCode;
    String failureMessage;
    Instant createdAt;
    Instant updatedAt;
}

abstract class PaymentInstrument {
    String instrumentId;
    InstrumentType type;
}

class CardInstrument extends PaymentInstrument {
    String tokenizedPan;          // never store raw PAN
    String last4;
    String network;               // VISA, MASTER, RUPAY, AMEX
    String issuerBank;
    YearMonth expiry;
}

class UpiInstrument extends PaymentInstrument {
    String vpa;                   // user@bank
}

class Refund {
    String refundId;
    String paymentId;             // FK
    Money amount;                 // partial or full
    RefundStatus status;          // INITIATED, PROCESSED, FAILED
    String pspReferenceId;
    String reason;
    String idempotencyKey;
    Instant createdAt;
}

class Dispute {
    String disputeId;
    String paymentId;
    DisputeType type;             // CHARGEBACK, FRAUD, RETRIEVAL
    DisputeStatus status;         // OPEN, UNDER_REVIEW, WON, LOST
    Money amount;
    Instant raisedAt;
    Instant respondBy;
}

class LedgerEntry {              // double-entry book-keeping
    String entryId;
    String txnGroupId;            // groups debits & credits of one event
    String accountId;             // merchant / PG / fee / tax account
    Money amount;
    EntryType type;               // DEBIT, CREDIT
    String referenceId;           // paymentId / refundId
    Instant postedAt;
}

class WebhookEvent {
    String eventId;
    String merchantId;
    EventType type;               // payment.captured, refund.processed, ...
    String payloadJson;
    DeliveryStatus status;        // PENDING, DELIVERED, FAILED
    int attempts;
    Instant nextRetryAt;
}

enum PaymentStatus {
    CREATED, AUTHORIZING, AUTHORIZED, CAPTURING,
    CAPTURED, FAILED, REFUNDED, PARTIALLY_REFUNDED, DISPUTED
}
```

> **Why `Money` is its own class:** never use `double` for currency. Use `BigDecimal` + ISO currency code. Avoids floating-point bugs; encapsulates rounding rules.

---

## 4. Service / Manager Classes

| Class | Responsibility |
|---|---|
| `OrderService` | Create / fetch / expire orders. |
| `PaymentService` | Initiate, authorize, capture, void payments. |
| `RefundService` | Create & track refunds. |
| `DisputeService` | Manage chargebacks. |
| `IdempotencyService` | Dedupe requests by `idempotencyKey`. |
| `PspRouter` | Pick the right PSP per rules (cost, success rate, BIN). |
| `PspGateway` (interface) | Abstraction over external PSPs (Stripe, Razorpay, …). |
| `PspGatewayFactory` | Returns concrete PSP client by `pspId`. |
| `TokenVault` | Tokenize / detokenize PAN, store in HSM. |
| `LedgerService` | Post double-entry rows for every money movement. |
| `WebhookService` | Persist & dispatch events to merchants with retries. |
| `NotificationService` | Email / SMS to customer (optional). |
| `FraudService` | Pre-auth checks; can hold/decline. |
| `SettlementService` | Nightly batch — payouts to merchant banks. |
| `AuditService` | Immutable audit log for compliance. |

> **Why services not God-class:** SRP. Each concern is independently testable, deployable, and scales horizontally.

---

## 5. Entity Relationships (ER)

```
Merchant (1) ──< (N) Order (1) ──< (N) Payment (1) ──< (N) Refund
                                          │
                                          └──< (N) Dispute
                                          │
                                          └──< (N) LedgerEntry
                                          │
                                          └──< (N) WebhookEvent

Payment (N) ──> (1) PaymentInstrument
PaymentInstrument is ISA: CardInstrument | UpiInstrument | WalletInstrument
```

Key points:
- One `Order` can have multiple `Payment` attempts (retries after failure).
- A `Payment` can have multiple `Refund`s (partial refunds).
- Every state change writes one `WebhookEvent` and one or more `LedgerEntry` rows.

---

## 6. Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | `PspGateway` implementations (StripeGateway, RazorpayGateway) | Plug new PSPs without touching core. |
| **Factory** | `PspGatewayFactory` | Encapsulate construction & wiring of PSP clients. |
| **Chain of Responsibility** | Pre-auth pipeline (validation → fraud → 3DS → routing) | Each handler can short-circuit; easy to insert/remove. |
| **State Machine** | `Payment.status` transitions | Prevent illegal moves (e.g., REFUNDED → CAPTURED). |
| **Command** | `CapturePaymentCommand`, `RefundCommand` | Queue, retry, audit each operation. |
| **Observer / Event Bus** | Status change → emit `PaymentEvent` → ledger + webhook + analytics subscribe | Decouples side-effects. |
| **Decorator** | `RetryablePspGateway`, `LoggingPspGateway`, `CircuitBreakerPspGateway` wrap `PspGateway` | Cross-cutting concerns without altering core. |
| **Singleton** | `TokenVaultClient`, `MetricsRegistry` | Single shared resource. |
| **Builder** | `PaymentRequest`, `RefundRequest` | Many optional fields; immutable. |
| **Template Method** | `AbstractPspGateway.charge()` defines skeleton; subclasses fill `buildAuthRequest`, `parseResponse` | Reuse common flow. |
| **Adapter** | Each PSP returns different JSON; adapters normalize to internal model | Hide third-party messiness. |
| **Idempotency Key (pattern)** | `IdempotencyService` keyed by `(merchantId, key)` | Safe retries — no double charge. |

---

## 7. Payment Lifecycle (State Machine)

```
                  ┌──────────┐
                  │ CREATED  │
                  └────┬─────┘
                       │ initiate
                       ▼
                  ┌──────────────┐
                  │ AUTHORIZING  │
                  └────┬────┬────┘
                  ok   │    │ fail
                       ▼    ▼
                ┌──────────┐ ┌────────┐
                │AUTHORIZED│ │ FAILED │
                └────┬─────┘ └────────┘
              capture│
                     ▼
                ┌──────────┐
                │CAPTURING │
                └────┬─────┘
              ok    │
                    ▼
                ┌──────────┐
                │CAPTURED  │──── refund ──▶ PARTIALLY_REFUNDED ──▶ REFUNDED
                └────┬─────┘
                     │ dispute raised
                     ▼
                ┌──────────┐
                │DISPUTED  │
                └──────────┘
```

Enforce in code:

```java
enum PaymentStatus {
    CREATED, AUTHORIZING, AUTHORIZED, CAPTURING, CAPTURED,
    FAILED, PARTIALLY_REFUNDED, REFUNDED, DISPUTED;

    private static final Map<PaymentStatus, Set<PaymentStatus>> ALLOWED = Map.of(
        CREATED,     Set.of(AUTHORIZING, FAILED),
        AUTHORIZING, Set.of(AUTHORIZED, FAILED),
        AUTHORIZED,  Set.of(CAPTURING, FAILED),
        CAPTURING,   Set.of(CAPTURED, FAILED),
        CAPTURED,    Set.of(PARTIALLY_REFUNDED, REFUNDED, DISPUTED),
        PARTIALLY_REFUNDED, Set.of(REFUNDED, DISPUTED)
    );

    public boolean canTransitionTo(PaymentStatus next) {
        return ALLOWED.getOrDefault(this, Set.of()).contains(next);
    }
}
```

> **Why an explicit state machine?** Money never moves because of a forgotten `if`. The transition table is your contract.

---

## 8. Idempotency, Retries & Concurrency

### Idempotency key
- Merchant sends `Idempotency-Key` header on every mutating call.
- We persist `(merchantId, key) → (firstResponseHash, paymentId, status)` for 24 h.
- Same key + same payload → return cached response.
- Same key + different payload → `409 CONFLICT`.

```java
class IdempotencyService {
    Optional<CachedResponse> lookup(String merchantId, String key, String requestHash);
    void save(String merchantId, String key, String requestHash, CachedResponse resp);
}
```

### Retries
- Network call to PSP wrapped in **exponential backoff + jitter** (e.g., 100ms, 200ms, 400ms…).
- Retry only on **transient** errors (timeouts, 5xx, connection reset). Never on `INSUFFICIENT_FUNDS`.
- Use **circuit breaker** (Resilience4j) per PSP — if failure rate > threshold, stop calling for 30 s.

### Concurrency
- Two threads firing `capture` on same payment → use **optimistic locking** (`@Version`) on `Payment` row.
- Or **row-level pessimistic lock** (`SELECT … FOR UPDATE`) inside short transaction.
- Idempotency check happens **before** acquiring the lock.

### Reconciliation (the safety net)
- Every PSP exposes a `getStatus(pspReferenceId)` API.
- A **reconciler job** runs every minute over `Payment` rows stuck in `AUTHORIZING`/`CAPTURING` for > 60 s.
- Pulls truth from PSP, transitions status, fires the missed webhook.

> Even with perfect code, networks lie. Reconciliation closes the loop.

---

## 9. Refunds, Disputes & Settlement

### Refunds
- Allowed only after `CAPTURED`.
- Sum of refunds ≤ captured amount (DB constraint or service check inside a TX).
- Each refund → ledger entries: `Debit Merchant Payable`, `Credit Customer Refund Pending`.

### Disputes / Chargebacks
- Bank pushes a chargeback notification (file or webhook).
- We open `Dispute`, **debit merchant payable** immediately (banks reverse the money).
- Merchant has N days to submit evidence → status moves to `WON` or `LOST`.

### Settlement
- T+1 or T+2 batch:
  1. Aggregate `CAPTURED` payments per merchant since last settlement.
  2. Subtract refunds, fees, taxes.
  3. Create payout via banking partner (NEFT/RTGS/ACH).
  4. Post ledger entries: debit `Merchant Payable`, credit `Bank Out`.
- Settlement is itself **idempotent** keyed by `(merchantId, settlementDate)`.

---

## 10. Webhooks / Callbacks

- Every state change publishes an event to an internal queue (`Kafka` topic `payment-events`).
- `WebhookDispatcher` consumes, looks up merchant URL, **POSTs JSON signed with HMAC-SHA256**.
- Merchant verifies signature using shared secret.
- Retry policy: 1m, 5m, 15m, 1h, 6h, 24h (8 attempts). Move to DLQ on final failure.
- Provide `GET /events/{id}` and a dashboard so merchants can replay.

```java
class WebhookEvent {
    String id;
    String type;          // "payment.captured"
    long createdAt;
    JsonNode data;
}

// signature:
String signature = HMAC_SHA256(secret, body);   // sent in X-Signature header
```

> **Why HMAC and not just HTTPS?** TLS proves transport security; HMAC proves the *sender*. Merchants must validate.

---

## 11. Security: PCI, Tokenization, Encryption

| Concern | Mitigation |
|---|---|
| Storing PAN | **Don't.** Tokenize at the edge via HSM-backed `TokenVault`. Store only `token + last4 + bin`. |
| API keys | Store SHA-256 hashes, never raw. Rotate; support multiple active keys. |
| Data at rest | AES-256, KMS-managed keys, separate keys per tenant. |
| Data in transit | TLS 1.2+; mTLS to PSPs. |
| Logs | **Mask** PAN, CVV, OTP. Reject log lines containing card-like patterns (regex tripwire). |
| 3DS | Pass through; carry `liabilityShift` flag in response. |
| RBAC | Operator console actions (refund, void) require role + 4-eye principle for amounts > X. |
| Audit | Immutable, append-only audit log; hash-chained for tamper evidence. |

PCI-DSS scope reduction: keep cardholder data inside a small, isolated sub-network; rest of the system handles only tokens.

---

## 12. Routing & Multi-PSP Strategy

A real PG fronts multiple PSPs. The router picks one per request.

```java
interface RoutingRule {
    boolean matches(PaymentRequest req);
    String  pspId();
}

class PspRouter {
    List<RoutingRule> rules;          // ordered
    SuccessRateTracker tracker;       // moving window per PSP
    CostTable costs;

    public String pick(PaymentRequest req) {
        // 1. hard rules: BIN/issuer constraints, currency support
        for (RoutingRule r : rules) if (r.matches(req)) return r.pspId();
        // 2. dynamic: best success rate among eligible, ties broken by cost
        return tracker.bestEligible(req).orElseThrow();
    }
}
```

Failover: if primary PSP returns transient error, route the same request to next eligible PSP — **with the same idempotency key but a new internal `pspReferenceId`**.

---

## 13. UML Class Diagram

```
+----------------+        +----------------+        +----------------+
|  Merchant      |1     N |   Order        |1     N |   Payment      |
+----------------+--------+----------------+--------+----------------+
| merchantId     |        | orderId        |        | paymentId      |
| webhookUrl     |        | merchantId     |        | orderId        |
| settlementAcc  |        | amount         |        | amount         |
+----------------+        | status         |        | status (FSM)   |
                          +----------------+        | pspId, pspRef  |
                                                    | idempotencyKey |
                                                    +-------+--------+
                                                            |1
                                                            |
                                                            |N
                                              +-------------+--------------+
                                              |                            |
                                       +-------------+              +-------------+
                                       |   Refund    |              |  Dispute    |
                                       +-------------+              +-------------+

                  +-------------------+
                  |  PspGateway       |<<interface>>
                  +-------------------+
                  | authorize()       |
                  | capture()         |
                  | refund()          |
                  | getStatus()       |
                  +---------+---------+
                            ▲
            ┌───────────────┼───────────────┐
            |               |               |
   StripeGateway     RazorpayGateway   AdyenGateway

   (each wrapped by RetryDecorator → CircuitBreakerDecorator → LoggingDecorator)
```

---

## 14. Sequence Diagrams

### A. Authorize + Capture (cards, 3DS)

```
Merchant → API: POST /payments  (orderId, card, idemKey)
API → IdempotencyService: lookup
IdempotencyService → API: miss
API → FraudService: evaluate
FraudService → API: ALLOW
API → PspRouter: pick(req)         ─▶ "stripe"
API → StripeGateway: authorize(req)
StripeGateway → Stripe: POST /charges
Stripe → StripeGateway: requires_3ds + redirectUrl
API → Merchant: 200 {status:"AUTHORIZING", redirectUrl}
... customer completes 3DS, Stripe webhook → /psp/callback ...
API → PaymentService: onPspCallback(authResult)
PaymentService → Payment: transition AUTHORIZING → AUTHORIZED
PaymentService → EventBus: PaymentAuthorized
EventBus → LedgerService: post entries
EventBus → WebhookService: enqueue payment.authorized
... later ...
Merchant → API: POST /payments/{id}/capture
API → StripeGateway: capture(pspRef, amount)
... CAPTURED → events fire → settlement picks up next batch ...
```

### B. Refund

```
Merchant → API: POST /payments/{id}/refunds (amount, idemKey)
API → IdempotencyService: lookup → miss
API → PaymentService: validate (status=CAPTURED, amount<=available)
PaymentService → RefundService: create(refund, status=INITIATED)
RefundService → PspGateway: refund(pspRef, amount)
PspGateway → API: ok(pspRefundId)
RefundService → Refund: status=PROCESSED
RefundService → LedgerService: post reversal entries
RefundService → WebhookService: enqueue refund.processed
API → Merchant: 200 {refundId, status:"PROCESSED"}
```

---

## 15. Complete Java Skeleton

```java
// ---------- value objects ----------
public final class Money {
    private final BigDecimal amount;
    private final Currency currency;
    public Money(BigDecimal a, Currency c) {
        if (a.signum() < 0) throw new IllegalArgumentException("negative");
        this.amount = a.setScale(c.getDefaultFractionDigits(), RoundingMode.HALF_UP);
        this.currency = c;
    }
    public Money add(Money o)    { check(o); return new Money(amount.add(o.amount), currency); }
    public Money minus(Money o)  { check(o); return new Money(amount.subtract(o.amount), currency); }
    public boolean gte(Money o)  { check(o); return amount.compareTo(o.amount) >= 0; }
    private void check(Money o)  { if (!currency.equals(o.currency)) throw new IllegalArgumentException("currency mismatch"); }
}

// ---------- entities (abridged) ----------
public class Payment {
    private final String paymentId;
    private final String orderId;
    private Money amount;
    private PaymentStatus status;
    private String pspId;
    private String pspReferenceId;
    private long version;             // optimistic lock

    public synchronized void transitionTo(PaymentStatus next) {
        if (!status.canTransitionTo(next))
            throw new IllegalStateTransitionException(status, next);
        this.status = next;
    }
    // getters omitted
}

// ---------- PSP abstraction ----------
public interface PspGateway {
    AuthResponse authorize(AuthRequest req);
    CaptureResponse capture(String pspRef, Money amount);
    RefundResponse refund(String pspRef, Money amount, String idemKey);
    PaymentStatus  getStatus(String pspRef);
    String id();
}

public abstract class AbstractPspGateway implements PspGateway {
    @Override
    public final AuthResponse authorize(AuthRequest req) {
        var external = buildAuthRequest(req);
        var raw = http(external);
        return parseAuth(raw);
    }
    protected abstract Object buildAuthRequest(AuthRequest req);
    protected abstract AuthResponse parseAuth(String raw);
    protected abstract String http(Object req);   // shared HTTP w/ retry+CB
}

public class StripeGateway extends AbstractPspGateway { /* ... */ public String id(){return "stripe";} }
public class RazorpayGateway extends AbstractPspGateway { /* ... */ public String id(){return "razorpay";} }

// ---------- decorators ----------
public class RetryablePspGateway implements PspGateway {
    private final PspGateway delegate;
    private final RetryPolicy policy;
    public AuthResponse authorize(AuthRequest r) { return policy.execute(() -> delegate.authorize(r)); }
    /* ... */
}
public class CircuitBreakerPspGateway implements PspGateway { /* wraps with CB */ }

// ---------- factory ----------
public class PspGatewayFactory {
    private final Map<String, PspGateway> registry;   // injected, already decorated
    public PspGateway get(String id) {
        var g = registry.get(id);
        if (g == null) throw new UnknownPspException(id);
        return g;
    }
}

// ---------- core service ----------
public class PaymentService {

    private final OrderRepo orders;
    private final PaymentRepo payments;
    private final IdempotencyService idem;
    private final PspRouter router;
    private final PspGatewayFactory psps;
    private final EventBus events;
    private final FraudService fraud;
    private final TokenVault vault;

    @Transactional
    public PaymentResponse initiate(InitiateRequest req, String idemKey) {

        // 1. idempotency
        var cached = idem.lookup(req.merchantId(), idemKey, req.hash());
        if (cached.isPresent()) return cached.get().asResponse();

        // 2. validate order
        Order order = orders.findById(req.orderId())
            .orElseThrow(() -> new NotFoundException("order"));
        if (order.getStatus() != OrderStatus.CREATED)
            throw new IllegalOrderStateException();

        // 3. fraud
        if (fraud.evaluate(req) == FraudDecision.DECLINE)
            return failed(req, "FRAUD_DECLINED");

        // 4. tokenize
        PaymentInstrument inst = vault.tokenize(req.rawInstrument());

        // 5. persist payment in CREATED
        Payment p = new Payment(req, inst);
        payments.save(p);

        // 6. route + call PSP
        String pspId = router.pick(req);
        PspGateway psp = psps.get(pspId);
        p.setPspId(pspId);
        p.transitionTo(PaymentStatus.AUTHORIZING);
        payments.save(p);

        AuthResponse resp;
        try {
            resp = psp.authorize(toAuthReq(p, inst));
        } catch (TransientPspException e) {
            // do NOT mark FAILED — let reconciler decide
            throw new GatewayTimeoutException(e);
        }

        // 7. terminal-ish state
        p.setPspReferenceId(resp.pspRef());
        if (resp.requires3ds()) {
            payments.save(p);
            return PaymentResponse.pending3ds(p, resp.redirectUrl());
        }
        p.transitionTo(resp.success() ? PaymentStatus.AUTHORIZED : PaymentStatus.FAILED);
        payments.save(p);

        // 8. side-effects via event bus
        events.publish(new PaymentStatusChanged(p));

        // 9. cache idempotent response
        var pr = PaymentResponse.of(p);
        idem.save(req.merchantId(), idemKey, req.hash(), pr.cacheable());
        return pr;
    }

    @Transactional
    public PaymentResponse capture(String paymentId, Money amount) {
        Payment p = payments.findByIdForUpdate(paymentId);   // SELECT ... FOR UPDATE
        if (p.getStatus() != PaymentStatus.AUTHORIZED) throw new IllegalStateException();
        p.transitionTo(PaymentStatus.CAPTURING);
        payments.save(p);

        var resp = psps.get(p.getPspId()).capture(p.getPspReferenceId(), amount);
        p.transitionTo(resp.success() ? PaymentStatus.CAPTURED : PaymentStatus.FAILED);
        payments.save(p);
        events.publish(new PaymentStatusChanged(p));
        return PaymentResponse.of(p);
    }
}

// ---------- event subscribers ----------
public class LedgerSubscriber {
    @Subscribe
    public void on(PaymentStatusChanged e) {
        if (e.payment().getStatus() == PaymentStatus.CAPTURED) ledger.postCapture(e.payment());
    }
}

public class WebhookSubscriber {
    @Subscribe public void on(PaymentStatusChanged e) {
        webhookService.enqueue(WebhookEvent.from(e));
    }
}
```

> The skeleton compiles in your head. In the interview, **draw it on the whiteboard with empty method bodies first, then fill 1-2 critical methods (initiate + capture).**

---

## 16. Scalability

| Layer | Bottleneck | Scale strategy |
|---|---|---|
| API | CPU on TLS / parsing | Stateless pods behind L7 LB; autoscale on RPS. |
| Payment DB | Hot writes | Shard by `merchantId`. Use Postgres / Aurora multi-AZ. Read replicas for queries. |
| Idempotency store | Read-heavy, TTL 24h | Redis cluster, primary+replica per shard. |
| PSP calls | Latency 200-1500ms | Async non-blocking HTTP (Netty); per-PSP connection pool; circuit breaker. |
| Events | Bursty | Kafka topics partitioned by `merchantId`. |
| Webhook delivery | Slow merchants | Dedicated dispatcher pool per merchant; per-merchant rate limit; back-pressure via DLQ. |
| Ledger | Append-only, heavy writes | Write to Kafka, materialize into columnar store (BigQuery/Redshift) for reports. |
| Reconciliation | Cross-PSP scans | Run sharded by `pspId` on a cron. |
| Hot merchant (sale event) | Single shard saturated | Pre-shard or use **virtual buckets**; rate-limit per merchant. |

Capacity math (handy in interviews):
- 5,000 TPS × 200 bytes/payment row = 1 MB/s write → easy for a sharded RDBMS.
- p99 800ms ÷ 200ms PSP latency leaves 600ms for our code → well within budget.

---

## 17. Extensibility

- **New PSP** → implement `PspGateway`, register in factory, add a `RoutingRule`. Zero core change.
- **New payment method (BNPL)** → new `PaymentInstrument` subclass + handler chain.
- **New currency** → add to `Currency` registry; FX service plugs in for cross-currency.
- **New compliance regime** → add validator to the chain (`SCAValidator`, `RBITokenizationValidator`).
- **New fraud signal** → new `FraudRule` plugged into `FraudService` (Strategy).
- **New event type** → publish on bus; subscribers opt in.

---

## 18. Interview Delivery Playbook

1. **Clarify** — 3-4 minutes of functional + non-functional questions (Section 1).
2. **State assumptions** explicitly. Write them on the board.
3. **List use cases** (Section 2). This anchors discussion.
4. **Draw entities & relationships** (Sections 3 & 5). Don't over-engineer.
5. **Call out the state machine early** — interviewers love it for payments.
6. **Talk idempotency** before the interviewer asks. It signals seniority.
7. **Show pluggability** — Strategy + Factory for PSPs, decorators for retry/CB.
8. **Mention reconciliation & webhooks** — many candidates forget; you won't.
9. **Code one method end-to-end** — `initiate()` is the showcase.
10. **Close with scaling & extensibility** — 2 minutes each.

Time budget for a 60-min round: 8 / 7 / 25 / 10 / 10.

---

## 19. Common Pitfalls to Avoid

- Using `double`/`float` for money. **BigDecimal + Currency, always.**
- Storing raw PAN/CVV. PCI scope explosion.
- Marking payment FAILED on a network timeout — could double-charge. Leave in `AUTHORIZING`, let reconciler decide.
- No idempotency → duplicate charges on client retry.
- One mega `PaymentService` doing routing + ledger + webhooks. Split.
- Synchronous webhook delivery in the request thread. Always async.
- Forgetting **partial refunds** sum constraint — DB or service must enforce.
- Treating ledger as a side note. It is the **source of financial truth** — double-entry from day 1.
- No circuit breaker → one slow PSP takes down the whole gateway.
- Logging request bodies with card data. Mask at the logger.

---

## 20. Closing Pitch & Cheat-Sheet

> "I designed a multi-PSP payment gateway built around three invariants: **money is BigDecimal**, **every mutation is idempotent**, and **every state change is auditable via double-entry ledger + webhook**.
>
> The core is `PaymentService` driven by an explicit state machine. PSPs sit behind a `PspGateway` strategy with retry, circuit-breaker, and logging decorators, picked at runtime by `PspRouter`. Side-effects (ledger, webhooks, analytics) subscribe to a `PaymentEvent` bus, so adding a new consumer is zero-touch.
>
> Reliability comes from idempotency keys, exponential-backoff retries on transient errors, optimistic locking on the payment row, and a reconciliation job that reconciles in-flight payments against the PSP every minute. PCI scope is minimized by tokenizing at the edge through an HSM-backed vault.
>
> The system scales horizontally — stateless API pods, sharded Postgres on `merchantId`, Redis for idempotency, Kafka for events. New PSPs, payment methods, fraud rules, and currencies plug in without touching the core."

### One-page cheat-sheet

| Topic | Answer |
|---|---|
| Money type | `BigDecimal` + ISO `Currency`, scale = currency fraction digits, `HALF_UP` |
| Idempotency | `(merchantId, key)` → cached response, 24 h TTL, 409 on payload mismatch |
| State machine | Enum + `Map<from, Set<to>>`, `transitionTo()` throws on illegal |
| Retry | Exponential backoff + jitter, only on transient errors |
| Circuit breaker | Per-PSP, Resilience4j, half-open trial |
| Concurrency | `SELECT … FOR UPDATE` or `@Version` optimistic |
| Refunds | `sum(refunds) ≤ captured`, ledger reversal entries |
| Webhooks | Async, HMAC-signed, retry schedule 1m→24h, DLQ |
| PCI | Tokenize at edge, store token + last4 + bin only |
| Reconciliation | Cron over stuck rows, pulls truth from PSP |
| Ledger | Double-entry, append-only, hash-chained for audit |
| Routing | Hard rules → success-rate → cost; failover with same idem key |

— *End of guide.* Use this as your single source while preparing.
