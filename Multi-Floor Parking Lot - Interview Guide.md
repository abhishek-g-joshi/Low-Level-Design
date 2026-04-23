# Multi-Floor Parking Lot — Complete LLD Interview Guide

> A single, end-to-end study guide for an Amazon-style LLD round. Covers requirement gathering, entities, services, allocation strategies, design patterns, full Java skeleton, scaling, and an interview delivery playbook.

---

## Table of Contents

1. [How to Start: Requirement Gathering](#1-how-to-start-requirement-gathering)
2. [User Experience / Use Cases](#2-user-experience--use-cases)
3. [Core Entities](#3-core-entities)
4. [Service / Manager Classes](#4-service--manager-classes)
5. [Entity Relationships (ER)](#5-entity-relationships-er)
6. [Design Patterns Used](#6-design-patterns-used)
7. [Spot Allocation Strategies](#7-spot-allocation-strategies)
8. [Pricing Strategies](#8-pricing-strategies)
9. [Concurrency: The Hard Part](#9-concurrency-the-hard-part)
10. [Ticket & Payment Flow](#10-ticket--payment-flow)
11. [UML Class Diagram](#11-uml-class-diagram)
12. [Sequence Diagrams](#12-sequence-diagrams)
13. [Complete Java Skeleton](#13-complete-java-skeleton)
14. [Scalability](#14-scalability)
15. [Extensibility](#15-extensibility)
16. [Interview Delivery Playbook](#16-interview-delivery-playbook)
17. [Common Pitfalls to Avoid](#17-common-pitfalls-to-avoid)
18. [Closing Pitch & Cheat-Sheet](#18-closing-pitch--cheat-sheet)

---

## 1. How to Start: Requirement Gathering

Never jump into classes. Drive the conversation. Frame your questions in three buckets.

### A. Functional Questions
- "How many **floors** and roughly how many **spots** per floor?"
- "What **vehicle types**? Bike, Car, SUV, Truck, EV?"
- "What **spot types** correspond? Compact, Regular, Large, EV-charging, Handicapped?"
- "Multiple **entry/exit gates**? Same gate or asymmetric?"
- "Is there **reservation** (book in advance) or only **walk-in**?"
- "Pricing — **flat hourly**, **slab-based**, **dynamic** (peak/off-peak), monthly passes?"
- "Payment modes — **cash, card, UPI, wallet**, post-paid for monthly?"
- "Lost ticket policy?"
- "Display boards showing free spots per floor?"
- "Operator console — admin actions like marking a spot **out-of-service**?"

### B. Non-Functional Questions
- "Throughput? (e.g., 50 entries/min peak across 6 gates)"
- "Latency for entry barrier to lift? (< 1 s)"
- "Availability — **must work offline at the gate** if central server is down?"
- "Consistency — never double-allocate a spot."
- "Data retention — tickets, audit logs?"

### C. Scope Boundary
- "Should I focus on **allocation + ticket lifecycle + payment**, or also **reservations, monthly passes, ANPR/license-plate cameras**?"
- "Are we designing the **service layer** or **embedded device firmware** at the gate?"

> **Pro tip:** State assumptions explicitly:
> *"I'll assume a single physical lot with multiple floors, walk-in only, slab-based pricing, multiple gates, supports Bike/Car/SUV/EV, payment at exit by card or UPI. Skip reservation and ANPR for now."*

---

## 2. User Experience / Use Cases

Walk through a vehicle's journey:

1. Vehicle approaches **entry gate**.
2. Operator/system reads vehicle type → requests a spot.
3. System **allocates** the nearest free spot of compatible type → **prints ticket** with spot id, time-in.
4. **Barrier lifts**. Vehicle drives to spot.
5. Vehicle parks. (Optional sensor confirms occupancy.)
6. On exit → ticket scanned at **exit gate**.
7. System computes **fee** = pricing.calculate(timeIn, timeOut, vehicleType).
8. Customer pays → barrier lifts → spot **freed**.
9. Display boards on each floor update **free counts**.
10. Admin marks a spot **OUT_OF_SERVICE** → it's removed from allocation pool.

Each use case maps directly to a service method.

---

## 3. Core Entities

```java
class ParkingLot {
    String lotId;
    String name;
    Address address;
    List<Floor> floors;
    List<EntryGate> entryGates;
    List<ExitGate> exitGates;
    LotStatus status;             // OPEN, CLOSED, FULL
}

class Floor {
    String floorId;
    int floorNumber;
    List<ParkingSpot> spots;
    DisplayBoard displayBoard;    // shows live counts per spot type
}

abstract class ParkingSpot {
    String spotId;
    String floorId;
    SpotType type;                // COMPACT, REGULAR, LARGE, EV, HANDICAPPED
    SpotStatus status;            // FREE, OCCUPIED, RESERVED, OUT_OF_SERVICE
    String currentVehicleId;      // null when FREE
    boolean canFit(VehicleType v);
}

class CompactSpot extends ParkingSpot { ... }    // bikes, small cars
class RegularSpot extends ParkingSpot { ... }    // cars, SUV
class LargeSpot   extends ParkingSpot { ... }    // trucks
class EVSpot      extends ParkingSpot { ... }    // EV charger attached
class HandicappedSpot extends ParkingSpot { ... }

abstract class Vehicle {
    String vehicleId;             // license plate
    VehicleType type;             // BIKE, CAR, SUV, TRUCK, EV
}

class Ticket {
    String ticketId;
    String vehicleId;
    String spotId;
    String entryGateId;
    Instant entryTime;
    Instant exitTime;             // null until exit
    TicketStatus status;          // ACTIVE, PAID, LOST, CANCELLED
    Money amount;                 // computed at exit
    String paymentId;
}

abstract class Gate {
    String gateId;
    String floorId;               // entry gates may be on ground only; exit can be anywhere
    Barrier barrier;
}
class EntryGate extends Gate { TicketPrinter printer; }
class ExitGate  extends Gate { TicketScanner scanner; PaymentTerminal terminal; }

class DisplayBoard {
    String floorId;
    Map<SpotType, Integer> freeBySpotType;
    void refresh();               // pulled from SpotRepository
}

class Payment {
    String paymentId;
    String ticketId;
    Money amount;
    PaymentMethod method;         // CASH, CARD, UPI
    PaymentStatus status;         // SUCCESS, FAILED, PENDING
    Instant paidAt;
}

class Operator {                  // for admin console
    String operatorId;
    String name;
    Set<Permission> permissions;
}

enum SpotStatus { FREE, OCCUPIED, RESERVED, OUT_OF_SERVICE }
enum TicketStatus { ACTIVE, PAID, LOST, CANCELLED }
enum VehicleType { BIKE, CAR, SUV, TRUCK, EV }
enum SpotType    { COMPACT, REGULAR, LARGE, EV, HANDICAPPED }
```

> **Why `ParkingSpot` is abstract:** lets each subtype encode its own `canFit(vehicleType)` rule (a Bike fits a Compact but a Truck doesn't). Polymorphism beats giant `if-else` ladders.

---

## 4. Service / Manager Classes

| Class | Responsibility |
|---|---|
| `ParkingLotService` | Top-level orchestrator: entry, exit. |
| `SpotAllocator` (interface) | Pick a free spot per chosen strategy. |
| `NearestSpotAllocator`, `LeastUsedFloorAllocator`, `EvPriorityAllocator` | Concrete strategies. |
| `SpotRepository` | Stores spots; supports atomic reserve. |
| `TicketService` | Issue, fetch, close tickets. |
| `PricingStrategy` (interface) | Compute fee given duration + vehicle. |
| `FlatHourlyPricing`, `SlabPricing`, `DynamicPricing` | Concrete strategies. |
| `PaymentService` | Charge; integrates with terminal/UPI. |
| `GateController` | Encapsulates barrier, printer, scanner. |
| `DisplayBoardService` | Aggregates live counts; pushes to boards. |
| `EventBus` | `SpotOccupied`, `SpotFreed`, `TicketIssued` consumed by display, analytics, admin. |
| `AdminService` | Mark OUT_OF_SERVICE, change pricing, view reports. |
| `ReservationService` *(optional)* | Pre-book; holds spots until grace period. |
| `AuditService` | Append-only log of every state change. |

> **SRP:** each service does one thing. Allocation algorithm is decoupled from ticket lifecycle, which is decoupled from pricing.

---

## 5. Entity Relationships (ER)

```
ParkingLot (1) ──< (N) Floor (1) ──< (N) ParkingSpot
ParkingLot (1) ──< (N) EntryGate
ParkingLot (1) ──< (N) ExitGate
Floor      (1) ──── (1) DisplayBoard

ParkingSpot (1) ──< (0..N) Ticket  (history)
Vehicle     (1) ──< (0..N) Ticket
Ticket      (1) ──── (0..1) Payment

ParkingSpot is ISA: Compact | Regular | Large | EV | Handicapped
Vehicle     is ISA: Bike    | Car     | SUV   | Truck | EV
```

Key points:
- A spot can hold many tickets **over time** but only one **active** ticket at a time (enforced by `status=OCCUPIED` + `currentVehicleId`).
- `DisplayBoard` is a **read model** — derived from spot statuses, never the source of truth.

---

## 6. Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | `SpotAllocator`, `PricingStrategy` | Swap allocation/pricing rules without touching core. |
| **Factory** | `VehicleFactory`, `SpotFactory` (parse from input) | Centralize construction. |
| **Singleton** | `ParkingLot` (one physical lot per process), `EventBus` | Single shared resource. |
| **Observer / Event Bus** | Spot status change → `DisplayBoardService`, `AnalyticsService`, `AuditService` subscribe | Decouple side-effects. |
| **State** | `Ticket` & `ParkingSpot` status transitions | Prevent illegal moves (FREE → PAID). |
| **Template Method** | `AbstractGateController.handleEvent()` skeleton; entry/exit fill in | Reuse barrier/audit code. |
| **Chain of Responsibility** | Entry pipeline: `BlacklistFilter` → `CapacityFilter` → `Allocator` | Easy to add (e.g., loyalty program). |
| **Decorator** | `LoggingSpotAllocator`, `MetricsSpotAllocator` wrapping the real one | Cross-cutting concerns. |
| **Builder** | `Ticket`, `Vehicle` with many optional fields | Immutable + readable. |
| **Command** | `OpenBarrierCommand`, `PrintTicketCommand` | Queue, retry, audit. |
| **Repository** | `SpotRepository`, `TicketRepository` | Hide persistence; allow swap (in-mem ↔ DB). |

---

## 7. Spot Allocation Strategies

```java
interface SpotAllocator {
    Optional<ParkingSpot> allocate(Vehicle v, EntryGate gate);
}
```

### A. NearestSpotAllocator
- Maintains a `PriorityQueue<ParkingSpot>` per `(floor, spotType)` ordered by **distance from gate**.
- O(log n) reserve, O(log n) free.
- Best customer experience.

### B. LeastUsedFloorAllocator
- Picks the floor with the most free spots → spreads load.
- Useful in malls so cars don't dog-pile floor 1.

### C. EvPriorityAllocator
- For EVs, try EV spots first; fall back to Regular if all charging spots are taken.

### D. ReservedAwareAllocator
- Skips RESERVED spots unless the incoming vehicle owns the reservation token.

> **Why Strategy pattern:** lot owners want different policies in different lots (or different times of day). Selectable at boot via config.

```java
class NearestSpotAllocator implements SpotAllocator {
    private final Map<Key, PriorityQueue<ParkingSpot>> queues;   // Key = (floor, spotType)

    public synchronized Optional<ParkingSpot> allocate(Vehicle v, EntryGate g) {
        for (SpotType t : compatibleTypes(v.getType())) {
            for (Floor f : floorsOrderedFrom(g)) {
                var q = queues.get(new Key(f.id(), t));
                while (q != null && !q.isEmpty()) {
                    ParkingSpot s = q.poll();
                    if (s.tryReserve(v.getId())) return Optional.of(s);
                }
            }
        }
        return Optional.empty();
    }
}
```

`tryReserve` = atomic CAS from `FREE` → `OCCUPIED`. The PQ may briefly hold stale FREE entries — we re-check on poll.

---

## 8. Pricing Strategies

```java
interface PricingStrategy {
    Money calculate(Ticket ticket);
}
```

### A. FlatHourlyPricing
- `rate × ceil(durationHours)`. Different rate per vehicle type.

### B. SlabPricing (the realistic one)
- 0–1h: ₹40, 1–3h: ₹30/h additional, 3–24h: ₹20/h additional, daily cap ₹400.

### C. DynamicPricing
- Multiplier table by hour-of-day + day-of-week.
- Surge during peak (e.g., 1.5× on Fri 6–10 PM).

### D. SubscriptionPricing
- Monthly pass: free until N hours/day; overflow billed at flat rate.

```java
class SlabPricing implements PricingStrategy {
    private final List<Slab> slabs;          // [(0,1,40), (1,3,30), (3,24,20)]
    private final Money dailyCap;

    public Money calculate(Ticket t) {
        long minutes = Duration.between(t.getEntryTime(), t.getExitTime()).toMinutes();
        BigDecimal total = BigDecimal.ZERO;
        long remaining = minutes;
        for (Slab s : slabs) {
            long applicable = Math.min(remaining, (s.endHour() - s.startHour()) * 60L);
            total = total.add(BigDecimal.valueOf(applicable).divide(BD_60).multiply(s.rate()));
            remaining -= applicable;
            if (remaining <= 0) break;
        }
        Money fee = new Money(total, INR);
        return fee.gt(dailyCap) ? dailyCap : fee;
    }
}
```

---

## 9. Concurrency: The Hard Part

Two cars arrive at two different gates **at the same instant**. Both want the last compact spot. We must allocate it to exactly one.

### Options (worst → best)

1. **Synchronized method on `ParkingLot`** — works, but serializes all gates. Throughput ≈ 1 op at a time. ❌
2. **Per-floor or per-type lock stripes** — better, parallelizes across types. ⚠️
3. **Atomic CAS on the spot itself** — best.

```java
class ParkingSpot {
    private final AtomicReference<SpotStatus> status = new AtomicReference<>(SpotStatus.FREE);
    private volatile String currentVehicleId;

    public boolean tryReserve(String vehicleId) {
        if (!status.compareAndSet(SpotStatus.FREE, SpotStatus.OCCUPIED)) return false;
        this.currentVehicleId = vehicleId;
        return true;
    }
    public void free() {
        currentVehicleId = null;
        status.set(SpotStatus.FREE);
    }
}
```

The **allocator** picks a candidate from a concurrent priority structure and calls `tryReserve`. If it fails, it pops the next candidate. No global lock; multiple gates run in parallel.

### Distributed case (multi-node service)
- Use **Redis** with `SET spot:{id} OCCUPIED NX EX 10` for the reservation, then persist to DB.
- Or **DB row-level lock**: `UPDATE spots SET status='OCCUPIED' WHERE id=? AND status='FREE'`. If `rowsAffected==0`, retry.
- For very high throughput: shard by `floor_id`; each shard has its own primary.

### Display board freshness
- Subscribe to `SpotEvent`s via the bus and update an **in-memory counter** per `(floor, type)`. The board reads from this counter, not from the DB. Eventually consistent (sub-second lag is fine).

---

## 10. Ticket & Payment Flow

### Ticket state machine

```
ACTIVE ──pay──▶ PAID
   │
   └──lost──▶ LOST ──pay(penalty)──▶ PAID
   │
   └──cancel──▶ CANCELLED  (admin only)
```

### Entry
```
1. GateController.onVehicleArrived(vehicle)
2. ParkingLotService.enter(vehicle, gate)
   a. ParkingSpot s = allocator.allocate(vehicle, gate);
   b. if absent → display "FULL", return.
   c. ticket = ticketService.issue(vehicle, s, gate);
   d. printer.print(ticket); barrier.open();
3. Publish SpotOccupied + TicketIssued.
```

### Exit
```
1. GateController.onTicketScanned(ticketId, gate)
2. ParkingLotService.exit(ticketId, gate)
   a. ticket.exitTime = now();
   b. fee = pricing.calculate(ticket);
   c. payment = paymentService.charge(ticket, fee, method);
   d. if payment.SUCCESS:
        spot.free(); ticket.status = PAID;
        barrier.open();
        publish SpotFreed + TicketClosed;
      else: prompt retry / cash fallback.
```

### Lost ticket
- Operator looks up by license plate (we cache `vehicleId → activeTicketId`).
- Charge **maximum slab** as penalty; mark ticket `LOST → PAID`.

---

## 11. UML Class Diagram

```
                +-----------------+
                |   ParkingLot    |1
                +-----------------+
                | floors          |
                | entry/exit gates|
                +--------+--------+
                         |1
                         |N
                +-----------------+
                |     Floor       |1
                +-----------------+
                | spots           |
                | displayBoard    |
                +--------+--------+
                         |1
                         |N
                +-----------------+         <<abstract>>
                |  ParkingSpot    |◀──────  CompactSpot, RegularSpot,
                +-----------------+          LargeSpot, EVSpot, HandicappedSpot
                | status (CAS)    |
                | canFit(v)       |
                +-----------------+

  +----------------+   +-----------------+   +------------------+
  |  Vehicle       |   |   Ticket        |   |   Payment        |
  +----------------+   +-----------------+   +------------------+
  | id, type       |   | spotId          |   | ticketId         |
  +----------------+   | entry/exitTime  |   | amount, method   |
                       | status (FSM)    |   | status           |
                       +-----------------+   +------------------+

  <<interface>>SpotAllocator           <<interface>>PricingStrategy
       ▲                                       ▲
       |                                       |
  NearestSpotAllocator                  FlatHourly | Slab | Dynamic
  LeastUsedFloorAllocator
  EvPriorityAllocator

       ParkingLotService  ──uses──▶  SpotAllocator, PricingStrategy,
                                     TicketService, PaymentService,
                                     EventBus
```

---

## 12. Sequence Diagrams

### A. Vehicle Entry

```
Driver     EntryGate            ParkingLotService    SpotAllocator    SpotRepo    TicketService    Bus
  │            │                       │                   │              │             │           │
  ├ arrive ──▶ │                       │                   │              │             │           │
  │            ├ enter(vehicle) ─────▶ │                   │              │             │           │
  │            │                       ├ allocate(v, g) ─▶ │              │             │           │
  │            │                       │                   ├ poll PQ ───▶ │             │           │
  │            │                       │                   │ tryReserve()│             │           │
  │            │                       │ ◀── spot ─────────┤              │             │           │
  │            │                       ├ issue(v, spot) ──────────────────────▶         │           │
  │            │ ◀── ticket ───────────┤                   │              │             │           │
  │            ├ print(ticket)         │                   │              │             │           │
  │            ├ open barrier          │                   │              │             │           │
  │            │                       ├ publish(SpotOccupied, TicketIssued) ─────────────────────▶ │
  │ ◀── ticket │                       │                   │              │             │           │
```

### B. Vehicle Exit + Payment

```
Driver   ExitGate     ParkingLotService    PricingStrategy    PaymentService    SpotRepo    Bus
  │         │                │                   │                  │              │         │
  ├ scan ─▶ │                │                   │                  │              │         │
  │         ├ exit(ticketId)▶│                   │                  │              │         │
  │         │                ├ load ticket       │                  │              │         │
  │         │                ├ calculate(t) ───▶ │                  │              │         │
  │         │ ◀── fee ───────┤                   │                  │              │         │
  │         │                ├ charge(t, fee) ──────────────────▶   │              │         │
  │         │                │ ◀── SUCCESS ──────────────────────── │              │         │
  │         │                ├ spot.free() ────────────────────────────────────▶   │         │
  │         │                ├ ticket.status=PAID                   │              │         │
  │         ├ open barrier   │                   │                  │              │         │
  │         │                ├ publish(SpotFreed, TicketClosed) ─────────────────────────────▶│
```

---

## 13. Complete Java Skeleton

```java
// ---------- enums ----------
enum SpotStatus { FREE, OCCUPIED, RESERVED, OUT_OF_SERVICE }
enum TicketStatus { ACTIVE, PAID, LOST, CANCELLED }
enum VehicleType { BIKE, CAR, SUV, TRUCK, EV }
enum SpotType    { COMPACT, REGULAR, LARGE, EV, HANDICAPPED }

// ---------- value objects ----------
public final class Money {
    private final BigDecimal amount;
    private final Currency currency;
    public Money(BigDecimal a, Currency c) {
        if (a.signum() < 0) throw new IllegalArgumentException();
        this.amount = a.setScale(c.getDefaultFractionDigits(), RoundingMode.HALF_UP);
        this.currency = c;
    }
    public Money add(Money o) { return new Money(amount.add(o.amount), currency); }
    public boolean gt(Money o){ return amount.compareTo(o.amount) > 0; }
}

// ---------- spot hierarchy ----------
public abstract class ParkingSpot {
    protected final String id;
    protected final String floorId;
    protected final SpotType type;
    protected final AtomicReference<SpotStatus> status = new AtomicReference<>(SpotStatus.FREE);
    protected volatile String currentVehicleId;

    protected ParkingSpot(String id, String floorId, SpotType t) {
        this.id = id; this.floorId = floorId; this.type = t;
    }
    public abstract boolean canFit(VehicleType v);

    public boolean tryReserve(String vehicleId) {
        if (!status.compareAndSet(SpotStatus.FREE, SpotStatus.OCCUPIED)) return false;
        this.currentVehicleId = vehicleId;
        return true;
    }
    public void free() {
        currentVehicleId = null;
        status.set(SpotStatus.FREE);
    }
    public void markOutOfService() {
        if (status.get() == SpotStatus.OCCUPIED)
            throw new IllegalStateException("can't mark occupied spot OOS");
        status.set(SpotStatus.OUT_OF_SERVICE);
    }
    // getters omitted
}

class CompactSpot extends ParkingSpot {
    public CompactSpot(String id, String f) { super(id, f, SpotType.COMPACT); }
    public boolean canFit(VehicleType v) { return v == VehicleType.BIKE || v == VehicleType.CAR; }
}
class RegularSpot extends ParkingSpot {
    public RegularSpot(String id, String f) { super(id, f, SpotType.REGULAR); }
    public boolean canFit(VehicleType v) { return v != VehicleType.TRUCK; }
}
class LargeSpot extends ParkingSpot {
    public LargeSpot(String id, String f) { super(id, f, SpotType.LARGE); }
    public boolean canFit(VehicleType v) { return true; }
}
class EVSpot extends ParkingSpot {
    public EVSpot(String id, String f) { super(id, f, SpotType.EV); }
    public boolean canFit(VehicleType v) { return v == VehicleType.EV || v == VehicleType.CAR; }
}

// ---------- vehicle ----------
public class Vehicle {
    private final String id;            // license plate
    private final VehicleType type;
    public Vehicle(String id, VehicleType t) { this.id = id; this.type = t; }
    public String getId() { return id; }
    public VehicleType getType() { return type; }
}

// ---------- ticket ----------
public class Ticket {
    private final String id;
    private final String vehicleId;
    private final String spotId;
    private final String entryGateId;
    private final Instant entryTime;
    private Instant exitTime;
    private TicketStatus status = TicketStatus.ACTIVE;
    private Money amount;
    private String paymentId;
    // builder + transitionTo(status) with allowed table
}

// ---------- allocator (strategy) ----------
public interface SpotAllocator {
    Optional<ParkingSpot> allocate(Vehicle v, EntryGate gate);
    void release(ParkingSpot s);                 // re-add to free pool
}

public class NearestSpotAllocator implements SpotAllocator {

    // Key = (floorId, spotType); each PQ holds FREE spots ordered by distance from default gate.
    private final Map<Key, PriorityBlockingQueue<ParkingSpot>> queues = new ConcurrentHashMap<>();
    private final FloorOrderProvider floors;     // floors ordered from a given gate

    @Override
    public Optional<ParkingSpot> allocate(Vehicle v, EntryGate gate) {
        for (SpotType t : compatibleTypes(v.getType())) {
            for (Floor f : floors.orderedFrom(gate)) {
                var q = queues.get(new Key(f.id(), t));
                if (q == null) continue;
                while (true) {
                    ParkingSpot s = q.poll();
                    if (s == null) break;
                    if (s.tryReserve(v.getId())) return Optional.of(s);
                    // else: stale entry, drop it
                }
            }
        }
        return Optional.empty();
    }

    @Override
    public void release(ParkingSpot s) {
        s.free();
        queues.get(new Key(s.getFloorId(), s.getType())).offer(s);
    }

    private List<SpotType> compatibleTypes(VehicleType v) {
        return switch (v) {
            case BIKE  -> List.of(SpotType.COMPACT, SpotType.REGULAR);
            case CAR   -> List.of(SpotType.COMPACT, SpotType.REGULAR, SpotType.LARGE);
            case SUV   -> List.of(SpotType.REGULAR, SpotType.LARGE);
            case TRUCK -> List.of(SpotType.LARGE);
            case EV    -> List.of(SpotType.EV, SpotType.REGULAR);
        };
    }
}

// ---------- pricing (strategy) ----------
public interface PricingStrategy { Money calculate(Ticket t); }

public class SlabPricing implements PricingStrategy { /* see Section 8 */ }

// ---------- core service ----------
public class ParkingLotService {

    private final SpotAllocator allocator;
    private final TicketService tickets;
    private final PricingStrategy pricing;
    private final PaymentService payments;
    private final EventBus bus;

    public Ticket enter(Vehicle v, EntryGate gate) {
        ParkingSpot spot = allocator.allocate(v, gate)
            .orElseThrow(() -> new LotFullException(v.getType()));
        Ticket t = tickets.issue(v, spot, gate);
        gate.printer().print(t);
        gate.barrier().open();
        bus.publish(new SpotOccupied(spot, t));
        return t;
    }

    public Receipt exit(String ticketId, ExitGate gate, PaymentMethod method) {
        Ticket t = tickets.findActive(ticketId);
        t.setExitTime(Instant.now());
        Money fee = pricing.calculate(t);
        Payment p = payments.charge(t, fee, method);
        if (p.getStatus() != PaymentStatus.SUCCESS) {
            throw new PaymentFailedException(p);
        }
        ParkingSpot s = spotsRepo.findById(t.getSpotId());
        allocator.release(s);
        tickets.markPaid(t, fee, p.getId());
        gate.barrier().open();
        bus.publish(new SpotFreed(s, t));
        return new Receipt(t, fee, p);
    }

    public void markOutOfService(String spotId, Operator op) {
        op.requirePermission(Permission.MANAGE_SPOTS);
        ParkingSpot s = spotsRepo.findById(spotId);
        s.markOutOfService();
        bus.publish(new SpotOutOfService(s));
    }
}

// ---------- subscribers ----------
public class DisplayBoardService {
    @Subscribe public void on(SpotOccupied e) { decrement(e.spot()); }
    @Subscribe public void on(SpotFreed e)    { increment(e.spot()); }
    @Subscribe public void on(SpotOutOfService e) { decrementCapacity(e.spot()); }
}
```

> In the interview, write the **interfaces** first, then a single fully-coded `enter()` to demonstrate concurrency-safe allocation. Don't try to type all of it.

---

## 14. Scalability

A single physical lot is small (~5k spots). The interesting scale is **a chain of lots** (1000+ lots, each ~1k spots).

| Layer | Bottleneck | Scale strategy |
|---|---|---|
| Allocation | Hot spots in popular lots | One service instance per lot OR shard by `lotId`. Local CAS keeps it fast. |
| Spot status | Cross-instance reads | Redis per lot mirrors statuses; multi-gate nodes coordinate via Redis `SETNX`. |
| Tickets | Many small writes | Postgres per lot, partitioned by month for archival. |
| Display boards | Push updates | WebSocket / MQTT per board; subscribed to `SpotEvent` topic. |
| Offline at gate | Network down | Each gate runs a local agent with cached spot snapshot; reconciles on reconnect (CRDT-like merge — last writer wins is fine; double-allocation rare and resolvable by operator). |
| Reservations | Spike-y | Redis sorted set per lot; expire on grace timeout. |
| Reporting | Heavy scans | Stream events to data warehouse (BigQuery); never scan the OLTP DB. |

Capacity math (handy in interviews):
- 1 lot, 5,000 spots, peak 60 entries/min → 1 op/sec → trivial.
- Allocation latency p99 < 50 ms when CAS-based + in-memory PQ.

---

## 15. Extensibility

- **New spot type (motorcycle-only)** → new subclass + entry in `compatibleTypes`. No core change.
- **New vehicle type (rickshaw)** → enum + factory mapping.
- **New allocation policy (revenue-max)** → implement `SpotAllocator`.
- **New pricing scheme** → implement `PricingStrategy`.
- **New payment method (NFC pass)** → new `PaymentMethod` + adapter.
- **License-plate auto-entry (ANPR)** → new `EntryGate` subclass that auto-creates `Vehicle` from camera.
- **Multi-lot chain** → wrap with `LotRouter` that picks the lot from user's location.

---

## 16. Interview Delivery Playbook

1. **Clarify** — 3-4 minutes of functional + non-functional questions (Section 1).
2. **State assumptions** explicitly. Write them on the board.
3. **List use cases** (Section 2).
4. **Draw entities & relationships** (Sections 3 & 5).
5. **Call out polymorphism on `ParkingSpot.canFit`** — interviewers love it; replaces `if/else`.
6. **Talk concurrency early** (Section 9). This is *the* discriminator for parking-lot questions.
7. **Pull out Strategy** for allocation + pricing — shows pattern fluency.
8. **Code one method end-to-end** — `enter()` is the showcase: allocator + CAS + ticket + barrier + event.
9. **Mention display board as a derived read model**, not a source of truth.
10. **Close with scaling (chain of lots) & extensibility** — 2 minutes each.

Time budget for 60-min round: 5 / 5 / 25 / 15 / 10.

---

## 17. Common Pitfalls to Avoid

- One `synchronized` method around allocation → kills throughput. Use **per-spot CAS**.
- Using `boolean isOccupied` instead of an enum/state — can't represent OUT_OF_SERVICE or RESERVED.
- Forgetting that **PriorityQueue may hold stale entries** after CAS races — re-check on poll.
- A god-class `ParkingLot` doing allocation + pricing + payment + display.
- Hard-coding pricing or allocation in `if/else` instead of Strategy.
- Treating display board as authoritative — desync nightmare. Make it a subscriber.
- No vehicle-type ↔ spot-type compatibility matrix → SUVs fitting Compact spots in your model.
- No state machine on `Ticket` — easy to charge a CANCELLED ticket.
- Ignoring **lost ticket** flow — interviewers love asking it.
- `double` for money. Use `BigDecimal`.

---

## 18. Closing Pitch & Cheat-Sheet

> "I designed a multi-floor parking lot around three invariants: **a spot is allocated to exactly one vehicle at a time**, **allocation and pricing are pluggable strategies**, and **display boards are derived state**, never the source of truth.
>
> The core is `ParkingLotService` that orchestrates `SpotAllocator` and `PricingStrategy`. Concurrency is solved with an `AtomicReference<SpotStatus>` on each `ParkingSpot` and lock-free priority queues per `(floor, spotType)`. Each `ParkingSpot` subclass owns its `canFit(vehicleType)` rule, so adding new vehicle/spot types never touches the allocator.
>
> State changes (`SpotOccupied`, `SpotFreed`, `TicketIssued`) flow through an event bus consumed by display boards, analytics, and the audit log — side-effects are decoupled from the hot path.
>
> The system extends naturally to a chain of lots by sharding services per `lotId`, and each gate can run an offline cache that reconciles on reconnect."

### One-page cheat-sheet

| Topic | Answer |
|---|---|
| Spot–vehicle fit | `ParkingSpot.canFit(VehicleType)` polymorphism |
| Allocation algorithm | Strategy: Nearest / LeastUsedFloor / EvPriority |
| Concurrency | `AtomicReference<SpotStatus>` CAS, per-key PQ, no global lock |
| Distributed | Redis `SETNX` or DB conditional `UPDATE` |
| Pricing | Strategy: FlatHourly / Slab / Dynamic, with daily cap |
| Money | `BigDecimal` + `Currency` + HALF_UP |
| Ticket states | ACTIVE → PAID, ACTIVE → LOST → PAID, ACTIVE → CANCELLED |
| Display board | Read model, subscribes to `SpotEvent` bus |
| Lost ticket | Lookup by license, charge max-slab penalty |
| Offline gate | Local snapshot, reconcile on reconnect |
| Admin | OUT_OF_SERVICE marking, RBAC permissions |
| Patterns | Strategy, State, Observer, Template Method, Decorator, Repository, Builder, Command |

— *End of guide.* Use this as your single source while preparing.
