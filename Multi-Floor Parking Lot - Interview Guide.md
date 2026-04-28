# Multi-Floor Parking Lot — Complete LLD Interview Guide

> A single, end-to-end study guide for an Amazon-style LLD round. Covers requirement gathering, entities, services, allocation strategies, design patterns, full Java skeleton, scaling, and an interview delivery playbook.

---

## Table of Contents

1. [How to Start: Requirement Gathering](#1-how-to-start-requirement-gathering)
2. [User Experience / Use Cases](#2-user-experience--use-cases)
3. [Core Entities](#3-core-entities)
4. [Service / Manager Classes](#4-service--manager-classes)
5. [Class Design & Entity Relationships](#5-class-design--entity-relationships)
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

## 5. Class Design & Entity Relationships

<!-- Generated by AI - START -->
> Interviewers grade you heavily on **how classes are wired together**, not just which classes you list. Be explicit about the relationship type (composition / aggregation / inheritance / association / realization) and *why* each was chosen. This section is the single most important one to nail.

### 5.1 Class Design Principles (SOLID applied here)

| Principle | Where it shows up in this design |
|---|---|
| **S — Single Responsibility** | `SpotAllocator` only allocates. `PricingStrategy` only computes fees. `TicketService` only manages ticket lifecycle. `ParkingLotService` orchestrates but delegates everything. |
| **O — Open/Closed** | New spot type, vehicle type, allocation rule, pricing rule, or payment method = **add a class**, do not modify existing ones. (See Section 15 for the concrete extension matrix.) |
| **L — Liskov Substitution** | Any `ParkingSpot` subclass can replace the base wherever it's used; the allocator never type-checks subclasses, it calls `canFit(vehicleType)`. |
| **I — Interface Segregation** | `SpotAllocator`, `PricingStrategy`, `PaymentService`, `TicketRepository` are small, focused contracts — clients don't depend on methods they don't use. |
| **D — Dependency Inversion** | `ParkingLotService` depends on **interfaces** (`SpotAllocator`, `PricingStrategy`, `EventBus`), not concrete classes. Wired by a factory/DI container at boot. |

**Composition over inheritance — the rule I follow:**
1. If two classes "differ only in algorithm" → use **Strategy** (composition), not subclassing. → `SpotAllocator`, `PricingStrategy`.
2. Inheritance is for **specialization of state + behavior**, not just behavior. → `ParkingSpot`, `Vehicle`, `Gate`.
3. Prefer **interfaces over abstract classes** at the seams between layers (allocator, pricing, repository, payment) — keeps the system testable and the hierarchy shallow.
4. Composition lets two unrelated lots share a `SpotAllocator` instance with config; inheritance would force a parallel class hierarchy.

### 5.2 UML Notation Legend

| Symbol | Relationship | Meaning | Lifecycle |
|---|---|---|---|
| `◆──` (filled diamond) | **Composition** | Strong "owns-a". Part cannot exist without the whole. | Whole creates and destroys part. |
| `◇──` (hollow diamond) | **Aggregation** | Weak "has-a". Part can exist independently. | Part outlives the whole. |
| `──▶` (solid arrow) | **Association** | "Uses" or "knows about" (often by id/reference). | Independent. |
| `──△` (hollow triangle, solid line) | **Inheritance (is-a)** | Subclass extends concrete/abstract base. | N/A |
| `──◁` (hollow triangle, dashed line) | **Realization (implements)** | Class implements an interface. | N/A |
| `─ ─ ─▶` (dashed arrow) | **Dependency** | Transient use (parameter, local variable). | Short-lived. |

### 5.3 Relationship Map for the Parking Lot

| Owner | Relationship | Member | Why this choice |
|---|---|---|---|
| `ParkingLot` | ◆ Composition | `Floor[]` | A floor has no meaning outside its lot; tear down the lot, the floors go with it. |
| `ParkingLot` | ◆ Composition | `EntryGate[]`, `ExitGate[]` | Gates are physically part of the lot. |
| `Floor` | ◆ Composition | `ParkingSpot[]` | A spot is meaningless without its floor. |
| `Floor` | ◆ Composition | `DisplayBoard` | Board is a fixture of the floor. |
| `EntryGate` | ◆ Composition | `Barrier`, `TicketPrinter` | Hardware bolted to the gate. |
| `ExitGate` | ◆ Composition | `Barrier`, `TicketScanner`, `PaymentTerminal` | Same — physical fixtures. |
| `ParkingLotService` | ◇ Aggregation | `SpotAllocator` *(interface)* | Injected at boot; allocator outlives any single transaction; swappable per lot/config. |
| `ParkingLotService` | ◇ Aggregation | `PricingStrategy`, `PaymentService`, `EventBus`, `TicketService` | Collaborators wired by the DI container, not owned. |
| `Ticket` | ──▶ Association | `ParkingSpot` (by `spotId`) | Ticket *references* a spot but doesn't own it. Spot lives independently in the lot. |
| `Ticket` | ──▶ Association | `Vehicle` (by `vehicleId`) | Vehicle exists independently of any single ticket. |
| `Ticket` | ◇ Aggregation | `Payment` (0..1) | A ticket has at most one payment, but payments are auditable independently. |
| `ParkingSpot` | △ Inheritance | `CompactSpot`, `RegularSpot`, `LargeSpot`, `EVSpot`, `HandicappedSpot` | True is-a; each subtype owns its `canFit()` rule (polymorphism beats `if/else`). |
| `Vehicle` | △ Inheritance | `Bike`, `Car`, `SUV`, `Truck`, `EVCar` | True is-a; subclasses can carry type-specific state (e.g., battery for EV). |
| `Gate` | △ Inheritance | `EntryGate`, `ExitGate` | Different responsibilities, common barrier behavior. |
| `SpotAllocator` *(interface)* | ◁ Realization | `NearestSpotAllocator`, `LeastUsedFloorAllocator`, `EvPriorityAllocator` | Strategy pattern — interchangeable implementations of one contract. |
| `PricingStrategy` *(interface)* | ◁ Realization | `FlatHourlyPricing`, `SlabPricing`, `DynamicPricing`, `SubscriptionPricing` | Same — pricing rule swapped at boot or per lot. |

### 5.4 Visual ER (with relationship symbols)

```
ParkingLot ◆──── Floor ◆──── ParkingSpot ──△── Compact | Regular | Large | EV | Handicapped
    ◆                ◆────── DisplayBoard
    │
    ◆──── EntryGate ──△── Gate ──◆ Barrier, TicketPrinter
    ◆──── ExitGate  ──△── Gate ──◆ Barrier, Scanner, PaymentTerminal

Vehicle ──△── Bike | Car | SUV | Truck | EVCar

Ticket ──▶ Vehicle      (association, by id)
Ticket ──▶ ParkingSpot  (association, by id)
Ticket ◇── Payment      (aggregation, 0..1)

ParkingLotService ◇── SpotAllocator     ──◁── NearestSpotAllocator,
                                                LeastUsedFloorAllocator,
                                                EvPriorityAllocator
ParkingLotService ◇── PricingStrategy   ──◁── FlatHourly | Slab | Dynamic | Subscription
ParkingLotService ◇── TicketService, PaymentService, EventBus
```

### 5.5 The "why composition here, why inheritance there" call-out

> *"Why is `SpotAllocator` an interface injected into `ParkingLotService` instead of `ParkingLotService` extending an `AbstractAllocatingService`?"*

Because allocation policy varies along **multiple axes** (nearest vs least-used vs revenue-max vs reservation-aware) and may need to **change at runtime / per lot / per time-of-day**. Subclassing would explode into `NearestAllocatingLotService`, `LeastUsedAllocatingLotService`, … and would prevent combining policies (e.g., decorate any allocator with metrics). Composition keeps the orchestrator stable and the policies pluggable — that's the **Open/Closed Principle** in practice.

> *"Why is `ParkingSpot` inheritance instead of a `SpotKind` enum field?"*

Because each subtype has a **genuinely different `canFit` rule** that is part of its identity, and we want the compiler to enforce that every new spot type implements it. An enum + switch would centralise the matrix in one place — every new spot type forces edits to the switch (violates OCP) and `canFit` becomes a giant `if/else` ladder. Polymorphism distributes the rule to where it belongs.

### 5.6 Lifecycle invariants (a direct consequence of composition choices)

- Destroying a `Floor` cascades destruction of its `ParkingSpot`s and `DisplayBoard`.
- Destroying a `ParkingLot` cascades to floors, gates, boards.
- A `Ticket` is **not** destroyed when a `ParkingSpot` is removed — tickets are an immutable historical record (aggregation by id, not composition). This is why `Ticket` stores `spotId` (a string), not a hard reference to `ParkingSpot`.
- A `Vehicle` outlives any number of tickets; the lot doesn't own vehicles, it merely associates with them by id.

### 5.7 Cardinality summary

```
ParkingLot (1) ◆──< (N) Floor (1) ◆──< (N) ParkingSpot
ParkingLot (1) ◆──< (N) EntryGate
ParkingLot (1) ◆──< (N) ExitGate
Floor      (1) ◆──── (1) DisplayBoard

ParkingSpot (1) ──< (0..N) Ticket   (history; only one ACTIVE at a time)
Vehicle     (1) ──< (0..N) Ticket
Ticket      (1) ◇── (0..1) Payment
```

Key invariants:
- A spot can hold many tickets **over time** but only one **ACTIVE** ticket at a time (enforced by `status=OCCUPIED` + `currentVehicleId` + CAS).
- `DisplayBoard` is a **read model** — derived from spot statuses, never the source of truth.
<!-- Generated by AI - END -->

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

<!-- Generated by AI - START -->
### 6.1 Pattern ↔ Relationship ↔ SOLID (the "why" interviewers want)

| Pattern | Relationship it creates | SOLID principle it enforces |
|---|---|---|
| Strategy (`SpotAllocator`, `PricingStrategy`) | Aggregation + Realization | **OCP** (add a new strategy without touching the orchestrator), **DIP** (orchestrator depends on the interface) |
| State (`Ticket`, `ParkingSpot` status) | Composition (status object inside the entity) | **SRP** (each state owns its transitions), prevents illegal moves |
| Observer / Event Bus | Aggregation (subscribers) + Realization (`Subscriber` interface) | **OCP** (new subscriber, no producer change), decouples side-effects |
| Template Method (`AbstractGateController`) | Inheritance | DRY for the common skeleton; subclasses fill the variant step |
| Decorator (`LoggingSpotAllocator`, `MetricsSpotAllocator`) | Composition + Realization (same interface) | **OCP** (cross-cutting concerns added without modifying the wrapped class) |
| Chain of Responsibility (entry pipeline) | Composition (each filter holds the next) | **OCP** (insert a new filter without touching others), **SRP** (one filter, one rule) |
| Repository (`SpotRepository`, `TicketRepository`) | Aggregation + Realization | **DIP** (service depends on repo interface, not on JDBC/JPA) |
| Factory (`VehicleFactory`, `SpotFactory`) | Dependency | Hides constructor complexity; centralises creation rules |
| Builder (`Ticket`, `Vehicle`) | Composition (builder owns the partial object) | Immutability + readable construction with many optional fields |
| Singleton (`EventBus`) | — | Single shared resource; inject through DI to keep it testable |
<!-- Generated by AI - END -->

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

<!-- Generated by AI - START -->
Every "future change" maps cleanly to one of the relationships/patterns from Section 5–6. **No change touches `ParkingLotService`** unless the orchestration itself changes — that's OCP working.

| Future change | Where you add code | Where you do **not** touch | Pattern / SOLID lever |
|---|---|---|---|
| New spot type (motorcycle-only) | Subclass `ParkingSpot` + add row to `compatibleTypes` | `ParkingLotService`, allocator, pricing | **Inheritance** + **LSP** |
| New vehicle type (rickshaw) | Add enum + `Vehicle` subclass + factory mapping | Allocator, pricing, ticketing | **Factory** + **OCP** |
| New allocation policy (revenue-max, reservation-aware) | New class implementing `SpotAllocator`, wire in DI | Orchestrator, pricing, gates | **Strategy** + **DIP** |
| New pricing scheme (tiered loyalty) | New class implementing `PricingStrategy` | Allocator, ticketing | **Strategy** + **OCP** |
| New payment method (NFC pass, crypto) | New `PaymentMethod` + adapter implementing `PaymentService` | Orchestrator, ticketing | **Adapter** + **OCP** |
| Cross-cutting metrics on allocation | `MetricsSpotAllocator` decorating the real one | Real allocator | **Decorator** + **OCP** |
| New entry condition (blacklist, loyalty fast-lane) | Insert filter into the entry chain | Existing filters | **Chain of Responsibility** + **SRP** |
| Plate-camera auto-entry (ANPR) | New `EntryGate` subclass that auto-creates `Vehicle` from camera frame | `ParkingLotService.enter()` | **Inheritance** (specialisation of state) |
| New persistence (Postgres → Dynamo) | New `SpotRepository` / `TicketRepository` impl | Services | **Repository** + **DIP** |
| New consumer of spot events (analytics, ML pricing feedback) | New `@Subscribe` class on the bus | Producers | **Observer** + **OCP** |
| Multi-lot chain (1000+ lots) | Wrap with `LotRouter` that picks the lot from user location | Per-lot service unchanged | Composition at the boundary |
| Reservations | Plug `ReservedAwareAllocator` + `ReservationService`; reuse same ticket lifecycle | Ticket FSM, pricing | **Strategy** + **OCP** |

**The litmus test in the interview:** when asked *"how would you add X?"*, your answer should be **"add one new class implementing `Y`"** — never *"modify ABC, then DEF, then GHI."* If your answer requires editing 3+ existing files, you have an OCP smell — go back and re-extract a strategy/observer/repository.
<!-- Generated by AI - END -->

---

## 16. Interview Delivery Playbook

1. **Clarify** — 3-4 minutes of functional + non-functional questions (Section 1).
2. **State assumptions** explicitly. Write them on the board.
3. **List use cases** (Section 2).
4. **Draw entities & relationships** (Sections 3 & 5). Be explicit: "this is **composition** because the floor can't exist without the lot; this is **aggregation** because the allocator is injected and outlives any one transaction; this is **inheritance** because each spot type owns its own `canFit` rule."
5. **Call out polymorphism on `ParkingSpot.canFit`** — interviewers love it; replaces `if/else`.
6. **Justify composition over inheritance for `SpotAllocator` / `PricingStrategy`** — that's the senior-engineer signal. (Section 5.5.)
7. **Talk concurrency early** (Section 9). This is *the* discriminator for parking-lot questions.
8. **Pull out Strategy** for allocation + pricing — shows pattern fluency.
9. **Code one method end-to-end** — `enter()` is the showcase: allocator + CAS + ticket + barrier + event.
10. **Mention display board as a derived read model**, not a source of truth.
11. **Close with scaling (chain of lots) & extensibility** — 2 minutes each, and frame each extension as "add one class implementing X" (Section 15) to demonstrate OCP.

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
| Composition (◆) | Lot → Floor → Spot, Gate → Barrier/Printer/Scanner — physical containment |
| Aggregation (◇) | Service → Allocator/Pricing/Bus, Ticket → Payment — injected / referenced |
| Inheritance (△) | `ParkingSpot`, `Vehicle`, `Gate` subtypes (true is-a + canFit/specialised state) |
| Realization (◁) | `SpotAllocator` and `PricingStrategy` impls (Strategy pattern) |
| Composition over inheritance | Allocator/Pricing are injected interfaces, not base classes |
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
