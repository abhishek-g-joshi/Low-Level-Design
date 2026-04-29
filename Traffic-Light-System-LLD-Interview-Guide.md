# Adaptive Traffic Light System — Complete LLD Interview Guide

> A single, end-to-end study guide for an Amazon-style LLD round. Designs a Traffic Light System that **dynamically adjusts wait times based on real-time traffic data** (vehicle counts, queue length, emergency vehicles, pedestrian requests). Covers requirement gathering, entities, services, signal-timing strategies, design patterns, full Java skeleton, scaling, and an interview delivery playbook.

---

## Table of Contents

1. [How to Start: Requirement Gathering](#1-how-to-start-requirement-gathering)
2. [User Experience / Use Cases](#2-user-experience--use-cases)
3. [Core Entities](#3-core-entities)
4. [Service / Manager Classes](#4-service--manager-classes)
5. [Class Design & Entity Relationships](#5-class-design--entity-relationships)
6. [Design Patterns Used](#6-design-patterns-used)
7. [Signal Timing Strategies (the heart of "adaptive")](#7-signal-timing-strategies-the-heart-of-adaptive)
8. [Phase, Cycle & Conflict Model](#8-phase-cycle--conflict-model)
9. [Concurrency & Real-Time Safety: The Hard Part](#9-concurrency--real-time-safety-the-hard-part)
10. [Sensor Pipeline & Event Flow](#10-sensor-pipeline--event-flow)
11. [UML Class Diagram](#11-uml-class-diagram)
12. [Sequence Diagrams](#12-sequence-diagrams)
13. [Complete Java Skeleton](#13-complete-java-skeleton)
14. [Scalability (single junction → city grid)](#14-scalability-single-junction--city-grid)
15. [Extensibility](#15-extensibility)
16. [Interview Delivery Playbook](#16-interview-delivery-playbook)
17. [Common Pitfalls to Avoid](#17-common-pitfalls-to-avoid)
18. [Closing Pitch & Cheat-Sheet](#18-closing-pitch--cheat-sheet)

---

## 1. How to Start: Requirement Gathering

Don't draw classes yet. Drive the conversation in three buckets.

### A. Functional Questions
- "Single **junction** or a **corridor / city grid**?"
- "How many **approaches** (legs) per junction — 3-way T, 4-way cross, roundabout?"
- "How many **lanes per approach** and which **movements** (left, straight, right, U-turn)?"
- "**Pedestrian** crossings on each leg? Push buttons? Audible signals for accessibility?"
- "**Emergency vehicle preemption** (ambulance / fire) — required?"
- "**Bus / tram priority** lanes?"
- "**Sensor sources** — inductive loops, cameras (CV vehicle counts), radar, IoT counters, V2X?"
- "Mode of operation — **fixed-time fallback**, **actuated**, **fully adaptive**, **manual override** by traffic police?"
- "**Coordination** with neighboring junctions (green wave)?"
- "Who **observes / monitors**? A central traffic control room?"

### B. Non-Functional Questions
- "Hard real-time? Signal transition latency budget — **< 100 ms** from decision to lamp change."
- "**Safety**: never show conflicting greens. Ever. (Higher-priority than throughput.)"
- "**Availability**: must keep working if central is down → fallback to fixed-time on the local controller."
- "Sensor failure tolerance — degrade gracefully if a camera dies."
- "Throughput of decisions: ~1 phase decision per second per junction is plenty."
- "Auditability: every phase change must be logged for post-incident review."

### C. Scope Boundary
- "Should I focus on **one junction's controller + adaptive timing**, or also the **city-level coordinator / green-wave** layer?"
- "Are we writing the **embedded controller** at the cabinet, or the **cloud service** that pushes plans, or both?"

> **Pro tip — state assumptions explicitly:**
> *"I'll design a 4-way junction with vehicle and pedestrian sensors, support actuated + fully-adaptive modes, hard fallback to fixed-time on sensor loss, emergency-vehicle preemption, and a clean extension point for a city-level coordinator. Safety (no conflicting greens) is invariant #1."*

---

## 2. User Experience / Use Cases

Walk through who interacts with the system:

1. **Driver** approaches the junction → sensors count vehicles in the queue.
2. **Pedestrian** presses the WALK button → request is registered for the next compatible phase.
3. **Adaptive controller** receives sensor updates each second, recomputes the **next phase** and its **green duration** within `[minGreen, maxGreen]`.
4. **Emergency vehicle** is detected (siren / GPS / V2X) → preemption: current phase is safely terminated (yellow → all-red), the EV's approach gets green.
5. **Traffic operator** in control room can issue manual overrides ("force NS green for 60s") and the controller honors it within safety limits.
6. **Central coordinator** pushes a coordination **offset** so that adjacent junctions form a **green wave**.
7. **Sensor** dies → controller marks the input as **stale**, falls back to fixed-time plan and emits an alert.
8. **Auditor** queries the event log: every phase change, override, preemption, fault.

Each use case maps directly to a service method.

---

## 3. Core Entities

```java
class Junction {
    String junctionId;
    GeoLocation location;
    List<Approach> approaches;        // N, S, E, W (or arbitrary)
    List<PedestrianCrossing> crossings;
    SignalController controller;      // owns the FSM
    OperatingMode mode;               // FIXED, ACTUATED, ADAPTIVE, MANUAL, EMERGENCY
}

class Approach {
    String approachId;
    Direction from;                   // NORTH, SOUTH, EAST, WEST
    List<Lane> lanes;
    List<TrafficLight> lights;        // typically 1 head per movement
    List<VehicleSensor> sensors;      // loop / camera / radar
}

class Lane {
    String laneId;
    Set<Movement> allowedMovements;   // {STRAIGHT, LEFT}, {RIGHT}, etc.
}

abstract class TrafficLight {
    String lightId;
    LightAspect aspect;               // RED, YELLOW, GREEN, FLASHING_YELLOW, OFF
    Set<Movement> servesMovements;    // which turns this head governs
    void show(LightAspect a);         // hardware call
}

class VehicleLight extends TrafficLight { /* round red/yellow/green */ }
class PedestrianLight extends TrafficLight { /* WALK / DONT_WALK / countdown */ }
class ArrowLight extends TrafficLight { /* protected left/right arrow */ }

class PedestrianCrossing {
    String crossingId;
    String approachId;                // crosses this leg
    PedestrianLight light;
    PushButton button;
    boolean requestPending;
}

abstract class Sensor {
    String sensorId;
    Instant lastReadingAt;
    SensorHealth health;              // OK, DEGRADED, FAILED
    Duration staleAfter;              // e.g., 3s
    boolean isStale(Instant now);
}

class VehicleSensor extends Sensor {
    String approachId;
    int currentQueueLength;           // updated by sensor pipeline
    double currentFlowRate;           // veh/min
}

class EmergencyVehicleSensor extends Sensor {
    String approachId;
    boolean evDetected;
    EmergencyType type;               // AMBULANCE, FIRE, POLICE
}

class Phase {
    String phaseId;                   // e.g., "NS_THRU"
    Set<Movement> movements;          // movements allowed simultaneously
    Set<String> pedCrossingIds;       // peds released in this phase
    Duration minGreen;                // safety lower bound (e.g., 7s)
    Duration maxGreen;                // upper bound (e.g., 60s)
    Duration yellow;                  // typically 3-5s
    Duration allRed;                  // clearance, 1-2s
}

class SignalPlan {
    String planId;
    List<Phase> phases;               // canonical cyclic order for FIXED mode
    Duration cycleLength;             // sum for FIXED; reference for ADAPTIVE
    int offsetSeconds;                // for coordination (green wave)
}

enum LightAspect { RED, YELLOW, GREEN, FLASHING_YELLOW, OFF }
enum Movement { STRAIGHT, LEFT, RIGHT, U_TURN, PED }
enum Direction { NORTH, SOUTH, EAST, WEST }
enum OperatingMode { FIXED, ACTUATED, ADAPTIVE, MANUAL, EMERGENCY }
enum SensorHealth { OK, DEGRADED, FAILED }
enum EmergencyType { AMBULANCE, FIRE, POLICE, NONE }
```

> **Why `TrafficLight` is abstract:** vehicle, pedestrian, and arrow heads have **different aspect sets** (peds don't show yellow, arrows don't show all-red the same way) and different rendering. Polymorphism keeps the controller free of `if(light is pedestrian)` ladders.

> **Why `Phase` is a first-class entity, not just an enum:** a phase encodes a **set of compatible movements** plus its safety timing parameters (minGreen, maxGreen, yellow, allRed). Treating it as data lets us swap plans, add phases, and validate non-conflict at boot.

---

## 4. Service / Manager Classes

| Class | Responsibility |
|---|---|
| `SignalController` | The FSM that drives one junction's lamps. Owns the current phase + transitions. |
| `PhaseScheduler` (interface) | Decides *which phase next* and *for how long* given current sensor state. |
| `FixedTimePlanScheduler`, `ActuatedScheduler`, `AdaptiveScheduler`, `WebsterAdaptiveScheduler` | Concrete strategies. |
| `ConflictMatrix` | Static rule: which movements conflict. Validates every phase + transition. |
| `SensorAggregator` | Pulls / receives readings, marks stale, exposes `TrafficState`. |
| `TrafficState` | Snapshot per tick: queue length & flow per approach, ped requests, EV alerts. |
| `EmergencyPreemptionService` | Listens for EV alerts, preempts the controller. |
| `PedestrianRequestService` | Tracks WALK requests; ensures they're honored within max wait. |
| `ManualOverrideService` | Operator commands; validated against safety. |
| `CoordinationService` | Receives offset/cycle from city coordinator → green-wave alignment. |
| `EventBus` | `PhaseStarted`, `PhaseEnded`, `Preempted`, `OverrideApplied`, `SensorFailed`, etc. |
| `AuditService` | Append-only log of every transition + reason. |
| `FaultManager` | Sensor health, lamp burn-out detection → degrade mode. |
| `JunctionService` | Top-level façade per junction; wires controller + scheduler + sensors. |
| `CityCoordinator` *(separate process)* | Computes corridor plans, pushes offsets to junctions. |

> **SRP:** the controller does the FSM and lamp transitions. The scheduler computes timing. The conflict matrix validates safety. Adaptive math lives in *one* place — the scheduler — not sprinkled across the controller.

---

## 5. Class Design & Entity Relationships

> Interviewers grade you heavily on **how classes are wired together**, not just which classes you list. Be explicit about the relationship type (composition / aggregation / inheritance / association / realization) and *why* each was chosen.

### 5.1 Class Design Principles (SOLID applied here)

| Principle | Where it shows up in this design |
|---|---|
| **S — Single Responsibility** | `SignalController` only drives the FSM. `PhaseScheduler` only decides the next phase + duration. `ConflictMatrix` only validates safety. `SensorAggregator` only normalises sensor I/O. |
| **O — Open/Closed** | New scheduling algorithm, new sensor type, new emergency rule, new operating mode = **add a class**, do not modify existing ones. |
| **L — Liskov Substitution** | Any `TrafficLight` subclass can replace the base anywhere; the controller calls `show(aspect)` polymorphically. Any `PhaseScheduler` impl is a drop-in for the controller. |
| **I — Interface Segregation** | `PhaseScheduler`, `Sensor`, `EventSubscriber`, `PhaseRepository` are small focused contracts. The controller does not depend on adaptive-math internals. |
| **D — Dependency Inversion** | `SignalController` depends on the `PhaseScheduler` *interface* and the `ConflictMatrix` *interface*, not concrete adaptive math. Wired via DI at boot, swappable per junction or per time-of-day. |

**Composition over inheritance — the rule I follow:**
1. If two classes "differ only in algorithm" → use **Strategy** (composition), not subclassing. → `PhaseScheduler`, `CoordinationStrategy`.
2. Inheritance is for **specialization of state + behavior**, not just behavior. → `TrafficLight`, `Sensor`.
3. Prefer **interfaces over abstract classes** at the boundaries between layers (scheduler, sensor, repository, event bus) — keeps the system testable and the hierarchy shallow.
4. Composition lets two junctions share a `PhaseScheduler` instance with config; inheritance would force a parallel class hierarchy per junction shape.

### 5.2 UML Notation Legend

| Symbol | Relationship | Meaning | Lifecycle |
|---|---|---|---|
| `◆──` (filled diamond) | **Composition** | Strong "owns-a". Part cannot exist without the whole. | Whole creates and destroys part. |
| `◇──` (hollow diamond) | **Aggregation** | Weak "has-a". Part can exist independently. | Part outlives the whole. |
| `──▶` (solid arrow) | **Association** | "Uses" or "knows about" (often by id/reference). | Independent. |
| `──△` (hollow triangle, solid line) | **Inheritance (is-a)** | Subclass extends concrete/abstract base. | N/A |
| `──◁` (hollow triangle, dashed line) | **Realization (implements)** | Class implements an interface. | N/A |
| `─ ─ ─▶` (dashed arrow) | **Dependency** | Transient use (parameter, local variable). | Short-lived. |

### 5.3 Relationship Map for the Traffic Light System

| Owner | Relationship | Member | Why this choice |
|---|---|---|---|
| `Junction` | ◆ Composition | `Approach[]` | An approach has no meaning outside its junction; tear down the junction, the approaches go with it. |
| `Junction` | ◆ Composition | `PedestrianCrossing[]` | Crossings are physical fixtures of the junction. |
| `Junction` | ◆ Composition | `SignalController` | One controller per junction, owned by the junction (one cabinet, one brain). |
| `Approach` | ◆ Composition | `Lane[]`, `TrafficLight[]` | Lanes and lamp heads are physically part of the approach. |
| `Approach` | ◇ Aggregation | `VehicleSensor[]` | Sensors can be replaced/serviced without rebuilding the approach. |
| `PedestrianCrossing` | ◆ Composition | `PedestrianLight`, `PushButton` | Hardware bolted to the crossing. |
| `SignalController` | ◇ Aggregation | `PhaseScheduler` *(interface)* | Strategy injected at boot; scheduler outlives any single phase decision; swappable per mode/time-of-day. |
| `SignalController` | ◇ Aggregation | `ConflictMatrix` *(interface)* | Validation rule injected; same matrix can be reused across junctions of the same shape. |
| `SignalController` | ◇ Aggregation | `SensorAggregator`, `EventBus`, `AuditService`, `FaultManager` | Collaborators wired by the DI container, not owned. |
| `PhaseScheduler` | ──▶ Association | `TrafficState` (read-only snapshot) | Scheduler reads state; never mutates lamps. |
| `Phase` | ──▶ Association | `Movement[]`, `PedestrianCrossing` (by id) | A phase *describes* a set of allowed movements; movements are domain primitives, not owned. |
| `SignalPlan` | ◇ Aggregation | `Phase[]` | Phases live in a catalog and can appear in multiple plans. |
| `TrafficLight` | △ Inheritance | `VehicleLight`, `PedestrianLight`, `ArrowLight` | True is-a; each subtype owns its valid `aspect` set + rendering. |
| `Sensor` | △ Inheritance | `VehicleSensor`, `EmergencyVehicleSensor`, `PedestrianButtonSensor` | True is-a; each subtype produces a different `Reading` payload. |
| `PhaseScheduler` *(interface)* | ◁ Realization | `FixedTimePlanScheduler`, `ActuatedScheduler`, `AdaptiveScheduler`, `WebsterScheduler` | Strategy pattern — interchangeable implementations of one contract. |
| `CoordinationStrategy` *(interface)* | ◁ Realization | `NoCoordination`, `OffsetBasedGreenWave`, `MaxBandCoordination` | Same — coordination policy swapped at boot. |

### 5.4 Visual ER (with relationship symbols)

```
Junction ◆──── Approach ◆──── Lane
   ◆               ◆────── TrafficLight ──△── VehicleLight | PedestrianLight | ArrowLight
   ◆               ◇────── VehicleSensor ──△── Sensor ──△── EmergencyVehicleSensor
   ◆────── PedestrianCrossing ──◆── PedestrianLight, PushButton
   ◆────── SignalController ◇── PhaseScheduler ──◁── FixedTime | Actuated | Adaptive | Webster
                              ◇── ConflictMatrix
                              ◇── SensorAggregator, EventBus, AuditService, FaultManager

SignalPlan ◇── Phase ──▶ Movement[]
SignalController ──▶ SignalPlan (current)
PhaseScheduler ──▶ TrafficState (read-only)

CityCoordinator ◇── CoordinationStrategy ──◁── NoCoordination | OffsetBasedGreenWave | MaxBand
CityCoordinator ──▶ Junction[] (by id)
```

### 5.5 The "why composition here, why inheritance there" call-out

> *"Why is `PhaseScheduler` an interface injected into `SignalController` instead of `SignalController` extending an `AbstractAdaptiveController`?"*

Because the **scheduling policy varies along multiple axes** (fixed vs actuated vs Webster's formula vs ML-driven) and may need to **change at runtime / per junction / per time-of-day** (e.g., adaptive during the day, fixed at 3 AM to keep predictable). Subclassing would explode into `AdaptiveSignalController`, `FixedSignalController`, `WebsterSignalController`, … and would prevent combining policies (e.g., a `MetricsScheduler` decorating any real scheduler). Composition keeps the controller stable and the policies pluggable — that's the **Open/Closed Principle** in practice. It also lets the `EmergencyPreemptionService` *temporarily replace* the active scheduler with a `PreemptionScheduler` and restore the original after the EV passes — which would be near-impossible if scheduling were a base class.

> *"Why is `TrafficLight` inheritance instead of a `LightKind` enum field?"*

Because each subtype has a **different valid-aspect set** and a **different rendering** that is part of its identity. Pedestrian heads cannot show YELLOW; arrow heads have separate FLASHING semantics; we want the compiler to enforce that every new light type implements `show()` correctly. An enum + switch would centralise the matrix in one place — every new light type forces edits to the switch (violates OCP) and validation becomes a giant `if/else` ladder. Polymorphism distributes the rule to where it belongs.

> *"Why is `Phase` data, not a class hierarchy?"*

Because phases don't differ behaviorally — they differ only in **which movements they enable** and their **timing bounds**. That's pure data. Subclassing per phase would multiply classes for zero benefit and would prevent loading new plans from config at runtime.

### 5.6 Lifecycle invariants (a direct consequence of composition choices)

- Destroying a `Junction` cascades destruction of its `Approach`es, `PedestrianCrossing`s, and the `SignalController`.
- Destroying an `Approach` cascades to its `Lane`s and `TrafficLight`s but **not** to its `VehicleSensor`s (aggregation — a sensor can be moved to a new approach).
- A `SignalPlan` is **not** destroyed when a phase definition is updated — plans are versioned, append-only history is preserved for audit.
- A `Phase` is referenced by id from many plans; mutating a phase requires creating a new revision, not editing in place.
- The `PhaseScheduler` outlives any single phase decision; swapping the scheduler at runtime (mode change) does **not** destroy in-flight phase state — the controller hands the new scheduler the current `TrafficState` and `PhaseHistory`.

### 5.7 Cardinality summary

```
Junction (1) ◆──< (N) Approach (1) ◆──< (N) Lane
Junction (1) ◆──< (N) PedestrianCrossing
Junction (1) ◆──── (1) SignalController
Approach (1) ◆──< (N) TrafficLight
Approach (1) ◇──< (N) VehicleSensor
Approach (1) ◇──< (0..1) EmergencyVehicleSensor

SignalController (1) ──▶ (1) SignalPlan      (currently active)
SignalPlan       (1) ◇──< (N) Phase
Phase            (1) ──< (1..N) Movement     (movements compatible in this phase)
Phase            (1) ──< (0..N) PedestrianCrossing  (peds released in this phase)

SignalController (1) ──< (0..N) PhaseChange  (history; only one ACTIVE phase at a time)
```

Key invariants:
- **At most one ACTIVE phase** per junction at any instant (enforced by the controller's FSM).
- **Conflicting movements never share a phase** (enforced by `ConflictMatrix.validate(phase)` at plan-load time *and* at every transition).
- `TrafficState` is a **read model** — derived from sensor readings, never the source of truth for lamp state.
- `SignalPlan` and `Phase` definitions are **immutable revisions**; updates create new versions.

---

## 6. Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | `PhaseScheduler`, `CoordinationStrategy` | Swap timing/coordination algorithm without touching the controller. |
| **State** | `SignalController` FSM (GREEN → YELLOW → ALL_RED → next GREEN) | Prevent illegal transitions (no GREEN → GREEN, no skipping yellow). |
| **Observer / Event Bus** | Phase changes, sensor failures, preemptions → `AuditService`, `CoordinationService`, `Dashboard`, `Analytics` subscribe | Decouple side-effects from the safety-critical FSM. |
| **Template Method** | `AbstractScheduler.decide()` skeleton with `chooseNextPhase()` and `chooseDuration()` hooks | Reuse safety bounds-clamping logic. |
| **Chain of Responsibility** | Phase decision pipeline: `EmergencyOverride` → `ManualOverride` → `PedestrianStarvationGuard` → `AdaptiveCore` | Each handler can short-circuit; easy to insert new rules. |
| **Decorator** | `LoggingScheduler`, `MetricsScheduler`, `SafetyClampingScheduler` wrapping the real scheduler | Cross-cutting concerns. |
| **Command** | `SetAspectCommand`, `PreemptCommand`, `OverrideCommand` | Queueable, retryable, auditable. |
| **Adapter** | `LoopSensorAdapter`, `CameraSensorAdapter`, `V2XSensorAdapter` → unified `Sensor` interface | Hardware diversity hidden from controller. |
| **Mediator** | `CityCoordinator` mediates between junctions for green-wave | Junctions don't know about each other. |
| **Repository** | `PlanRepository`, `EventRepository` | Hide persistence; allow swap (in-mem ↔ DB). |
| **Singleton** | `EventBus`, `ConflictMatrix` per junction shape | Single shared resource (injected via DI for testability). |
| **Factory** | `SchedulerFactory` (mode → scheduler), `LightFactory` (config → hardware adapter) | Centralize construction. |

### 6.1 Pattern ↔ Relationship ↔ SOLID (the "why" interviewers want)

| Pattern | Relationship it creates | SOLID principle it enforces |
|---|---|---|
| Strategy (`PhaseScheduler`, `CoordinationStrategy`) | Aggregation + Realization | **OCP** (add a new strategy without touching the controller), **DIP** (controller depends on the interface) |
| State (`SignalController` FSM) | Composition (state object inside the controller) | **SRP** (each state owns its valid transitions), prevents illegal moves like GREEN→GREEN |
| Observer / Event Bus | Aggregation (subscribers) + Realization (`Subscriber` interface) | **OCP** (new subscriber, no producer change), decouples side-effects |
| Template Method (`AbstractScheduler`) | Inheritance | DRY for safety-bounds clamping; subclasses fill the variant step (`chooseNextPhase`, `chooseDuration`) |
| Decorator (`SafetyClampingScheduler`, `MetricsScheduler`) | Composition + Realization (same interface) | **OCP** (cross-cutting concerns added without modifying the wrapped scheduler) |
| Chain of Responsibility (decision pipeline) | Composition (each handler holds the next) | **OCP** (insert a new rule without touching others), **SRP** (one handler, one rule) |
| Adapter (`LoopSensorAdapter`, `CameraSensorAdapter`) | Composition + Realization | Hides hardware diversity behind one `Sensor` interface — controller depends on the interface, not the device |
| Mediator (`CityCoordinator`) | Aggregation (knows about junctions) | Junctions are decoupled from each other — only the mediator knows the corridor topology |
| Repository (`PlanRepository`) | Aggregation + Realization | **DIP** (service depends on repo interface, not on JDBC/JPA) |
| Command (`SetAspectCommand`) | Composition | Queueable / retryable / auditable lamp ops; trivial to replay for debugging |
| Factory (`SchedulerFactory`) | Dependency | Hides constructor complexity; centralises mode → scheduler mapping |
| Singleton (`EventBus`) | — | Single shared resource per junction; inject through DI to keep it testable |

---

## 7. Signal Timing Strategies (the heart of "adaptive")

```java
interface PhaseScheduler {
    /** Decide the *next* phase to run and how long its green should last. */
    Decision decide(TrafficState state, PhaseHistory history);

    record Decision(Phase nextPhase, Duration green) {}
}
```

The controller calls `decide()` once whenever the current green is about to end (i.e., it consults the scheduler at each green-extension tick and at phase boundaries). Concrete strategies:

### A. FixedTimePlanScheduler (the safety net)
- Returns the next phase from a hard-coded `SignalPlan` cycle.
- Duration = configured per phase. Ignores sensors entirely.
- **Always available as fallback** when sensors fail or central is down.

### B. ActuatedScheduler
- Same cyclic phase order, but **extends** the current green if vehicles are still arriving (gap < threshold), up to `maxGreen`.
- Truncates green early to `minGreen` if the approach queue empties.
- Honours pedestrian button presses by ensuring the ped-compatible phase runs at least once per cycle.

### C. AdaptiveScheduler (fully demand-responsive)
- At each decision point, evaluates **every legal next phase** (those compatible with the current via the conflict matrix and not violating starvation guards) and scores each by *expected throughput / weighted queue clearance*.
- Picks `argmax(score)` and computes green duration as
  `green = clamp(queueLength / saturationFlow * cushion, minGreen, maxGreen)`.

### D. WebsterAdaptiveScheduler (the classic formula)
- Computes optimal cycle length using **Webster's formula**:
  `C_opt = (1.5 * L + 5) / (1 - Y)` where `L` = total lost time (yellow + all-red per cycle) and `Y` = sum of critical flow ratios per phase.
- Allocates green to each phase proportional to its critical flow ratio, clamped to `[minGreen, maxGreen]`.
- Recomputes every N cycles using a rolling 5-minute flow window.

### E. PreemptionScheduler (temporary, by `EmergencyPreemptionService`)
- Forces the EV's approach to GREEN as soon as safe (after current YELLOW + ALL_RED).
- Holds GREEN until EV clears (or a max safety timeout).
- Restores the previous scheduler when done; the displaced scheduler resumes.

```java
public class AdaptiveScheduler implements PhaseScheduler {
    private final ConflictMatrix conflicts;
    private final List<Phase> catalog;
    private final SafetyBounds bounds;             // minGreen, maxGreen, maxWaitPerApproach

    @Override
    public Decision decide(TrafficState state, PhaseHistory history) {
        Phase current = history.currentPhase();
        List<Phase> candidates = catalog.stream()
            .filter(p -> !p.equals(current))
            .filter(p -> !history.exceedsMaxWait(p, bounds))   // starvation guard
            .toList();

        Phase best = candidates.stream()
            .max(Comparator.comparingDouble(p -> score(p, state, history)))
            .orElse(catalog.get(0));                           // fallback

        Duration green = computeGreen(best, state);
        return new Decision(best, clamp(green, bounds.minGreen(best), bounds.maxGreen(best)));
    }

    private double score(Phase p, TrafficState s, PhaseHistory h) {
        double queueWeight   = p.movements().stream()
            .mapToDouble(m -> s.queueLengthFor(m)).sum();
        double waitPenalty   = h.timeSinceLastServed(p).toSeconds() * STARVATION_WEIGHT;
        double pedBonus      = p.pedCrossingIds().stream()
            .anyMatch(s::hasPedRequest) ? PED_BONUS : 0.0;
        return queueWeight + waitPenalty + pedBonus;
    }

    private Duration computeGreen(Phase p, TrafficState s) {
        double criticalQueue = p.movements().stream()
            .mapToDouble(s::queueLengthFor).max().orElse(0);
        double seconds = (criticalQueue / SATURATION_FLOW_VPS) * CUSHION;
        return Duration.ofSeconds(Math.round(seconds));
    }
}
```

> **The `clamp` + `starvation guard` are non-negotiable.** Without them, a busy approach can starve a low-volume one for minutes — that's how interviewers trap you. Always state these invariants up front.

---

## 8. Phase, Cycle & Conflict Model

### 8.1 Movements & Conflicts

A 4-way junction has these movements per approach: `STRAIGHT`, `LEFT`, `RIGHT`. Plus one `PED` movement per crossing. Two movements **conflict** if they intersect each other's paths:

```
NS_STRAIGHT  conflicts with  EW_STRAIGHT, EW_LEFT, EW_RIGHT, NS_PED, ...
NS_LEFT      conflicts with  SN_STRAIGHT (oncoming), EW_*
NS_RIGHT     (in right-hand drive) usually conflicts only with NS_PED on the far crossing
```

The **`ConflictMatrix`** is a static `boolean[movement][movement]` derived from the junction geometry at boot. **Every `Phase` is validated against it once**, and **every transition** also re-checks the *union of clearance movements* — preventing partial-overlap bugs.

### 8.2 Canonical Phases for a 4-way

```
P1: NS_STRAIGHT + NS_RIGHT + EW_PED          (NS gets through+right; peds cross EW)
P2: NS_LEFT_PROTECTED                         (left arrows for both NS approaches)
P3: EW_STRAIGHT + EW_RIGHT + NS_PED
P4: EW_LEFT_PROTECTED
```

`SignalPlan` defines a **canonical cyclic order** for FIXED mode. ADAPTIVE mode picks freely from the same catalog, subject to starvation guards.

### 8.3 The FSM (per-junction)

```
              extend / re-decide
              ┌──────────────┐
              │              │
              ▼              │
   IDLE ──▶ GREEN ─────▶ YELLOW ──▶ ALL_RED ──▶ GREEN(next)
                │                              ▲
                │  preempt(EV)                 │
                ▼                              │
            YELLOW ──▶ ALL_RED ──▶ EV_GREEN ───┘
                                  (held until EV clears)
```

Every transition writes a `PhaseChange` event (with reason: `EXTENDED`, `TIMER`, `PREEMPT`, `OVERRIDE`, `STARVATION`).

### 8.4 The single safety invariant

> **No two conflicting movements may show GREEN simultaneously.**

Enforced at three layers:
1. **Plan load** — every `Phase` is validated against the `ConflictMatrix`.
2. **Transition** — between phases, all conflicting greens go `YELLOW → ALL_RED` *before* the new green appears (`yellow + allRed` clearance interval is mandatory).
3. **Hardware watchdog** — an independent monitor on the cabinet flashes all-red and raises an alarm if it ever observes conflicting greens (defense-in-depth; not in the software model but mention it).

---

## 9. Concurrency & Real-Time Safety: The Hard Part

Multiple things happen concurrently in a junction:
- **Sensor pipeline** writes flow/queue updates every ~100 ms.
- **Controller tick** evaluates timer + scheduler every 100 ms.
- **Operator override** can arrive any time.
- **EV preemption** can arrive any time.
- **Coordinator** can push a new offset/plan any time.

### 9.1 The single-writer rule

The **`SignalController` is the only writer** to lamp aspects. All inputs (sensors, overrides, preemption, coordination) are funneled into a **bounded `BlockingQueue<ControllerEvent>`** that the controller drains on its own thread. Read paths (dashboard, audit) consume the event bus, never read controller state directly.

```java
class SignalController implements Runnable {
    private final BlockingQueue<ControllerEvent> inbox = new ArrayBlockingQueue<>(1024);
    private volatile ControllerState state = new IdleState();   // immutable snapshots
    private volatile SignalPlan plan;
    private final PhaseScheduler scheduler;       // current strategy, swappable
    private final ConflictMatrix conflicts;
    private final EventBus bus;

    public void post(ControllerEvent e) { inbox.offer(e); }     // any thread

    public void run() {
        while (!Thread.interrupted()) {
            ControllerEvent e = inbox.poll(100, TimeUnit.MILLISECONDS);
            tick(e);                                            // single-threaded body
        }
    }

    private void tick(ControllerEvent e) {
        if (e instanceof Preempt p)        { applyPreempt(p);       return; }
        if (e instanceof OperatorOverride o){ applyOverride(o);     return; }
        if (e instanceof PlanUpdate u)     { hotSwapPlan(u);        return; }
        if (state.greenExpired(now())) {
            var dec = scheduler.decide(snapshotState(), history);
            transitionTo(dec.nextPhase(), dec.green());
        }
    }
}
```

Why this is safe:
- All decisions happen on **one thread** → no locks around the FSM.
- `state` is replaced atomically by an **immutable snapshot** → readers never see a half-mutated FSM.
- `scheduler` is a `volatile` reference → swapping schedulers at runtime is visible to the next tick.
- Inbox is **bounded** → backpressure prevents unbounded memory if a sensor goes haywire.

### 9.2 Hot-swapping the scheduler (mode change)

```java
private void hotSwapScheduler(PhaseScheduler next, String reason) {
    bus.publish(new SchedulerSwapped(this.scheduler, next, reason));
    this.scheduler = next;   // volatile write; next tick picks it up
    // do NOT abort the current green — let it finish naturally for safety.
}
```

### 9.3 Preemption (the trickiest path)

Preemption must not skip the **clearance interval** (yellow + all-red) — otherwise you create a green-on-green for ~1 second.

```java
private void applyPreempt(Preempt p) {
    if (state.isInPreemption()) { state.extendPreemption(p); return; }
    transitionTo(intermediateClearancePhase(), Duration.ZERO);     // YELLOW → ALL_RED
    schedulerStack.push(scheduler);                                // save current
    scheduler = new PreemptionScheduler(p.approach());             // hold EV green
    bus.publish(new PreemptionStarted(p));
}
```

When EV clears, the previous scheduler is popped back. The displaced scheduler sees the new `TrafficState` and adapts naturally.

### 9.4 Distributed case (city grid)

- Each junction runs its own controller process on the cabinet (single-thread inbox above) → **no distributed lock needed for safety** because no two processes drive the same lamps.
- The `CityCoordinator` is a separate cloud service that periodically pushes `PlanUpdate(offset, cycleLength)` to each junction. Coordinator failure doesn't stop junctions — they keep running their last plan.
- Sensor data is published from the junction to the coordinator over MQTT (best-effort). The coordinator builds an aggregate model and pushes back recommended plans. **This loop is eventually consistent — the safety FSM never depends on it.**

### 9.5 Sensor staleness

```java
class VehicleSensor extends Sensor {
    public boolean isStale(Instant now) {
        return Duration.between(lastReadingAt, now).compareTo(staleAfter) > 0;
    }
}
```

The `SensorAggregator` exposes only fresh readings. If too many sensors are stale on an approach, the controller switches mode to `FIXED` and emits `DegradedMode` — the failure is visible, the lamps keep working.

---

## 10. Sensor Pipeline & Event Flow

```
┌─ Inductive Loop (cabinet wire) ─┐
├─ Camera (CV vehicle counter)   ─┤    LoopSensorAdapter
├─ Radar                         ─┤    CameraSensorAdapter ──▶ SensorAggregator ──▶ TrafficState
├─ V2X Receiver                  ─┤    V2XAdapter
├─ Pedestrian Push Button        ─┤    ButtonAdapter           (snapshot per tick)
└─ EV Siren / GPS                ─┘    EVAdapter ────────────▶ EmergencyPreemptionService

SignalController.tick(t):
   state    = aggregator.snapshot()
   decision = scheduler.decide(state, history)
   if decision.changesPhase():
       run YELLOW (current.yellow)
       run ALL_RED (current.allRed)
       set next phase GREEN for decision.green()
   bus.publish(PhaseStarted/Ended/Extended)
```

Subscribers to the bus:
- `AuditService` — append-only log of every transition + reason.
- `Dashboard` — live status to control room (WebSocket).
- `CoordinationService` — relays `PhaseStarted` upstream to coordinator for green-wave alignment.
- `Analytics` — aggregates throughput/wait stats for offline tuning.
- `FaultManager` — listens for `SensorFailed`, `LampFailed` to trigger degrade.

---

## 11. UML Class Diagram

```
                  +------------------+
                  |    Junction      |1
                  +------------------+
                  | approaches       |
                  | crossings        |
                  | controller       |
                  +---------+--------+
                            |1
                            |N
                  +------------------+        <<abstract>>
                  |    Approach      |1     +-----------------+
                  +------------------+      |   TrafficLight  |◀── VehicleLight, PedestrianLight,
                  | lanes            |      +-----------------+   ArrowLight
                  | lights           |      | aspect          |
                  | sensors          |      | show(aspect)    |
                  +---------+--------+      +-----------------+
                            |1                       ▲
                            |N                       |
                  +------------------+        +-----------------+
                  |    VehicleSensor |        | PedestrianLight |
                  +------------------+        +-----------------+

  +------------------+   +------------------+   +-------------------+
  |   SignalPlan     |◇──|      Phase       |   | ConflictMatrix    |
  +------------------+   +------------------+   +-------------------+
  | phases           |   | movements        |   | conflicts(m1,m2)  |
  | cycleLength      |   | minGreen/max     |   | validate(phase)   |
  | offset           |   | yellow/allRed    |   +-------------------+
  +------------------+   +------------------+

   <<interface>> PhaseScheduler          <<interface>> CoordinationStrategy
        ▲                                       ▲
        |                                       |
   FixedTimePlan, Actuated,              NoCoordination,
   Adaptive, Webster,                    OffsetBasedGreenWave,
   Preemption                            MaxBand

   SignalController ──uses──▶ PhaseScheduler, ConflictMatrix,
                              SensorAggregator, EventBus,
                              AuditService, FaultManager

   CityCoordinator ──uses──▶ CoordinationStrategy
                  ──▶ Junction[] (by id, push PlanUpdate)
```

---

## 12. Sequence Diagrams

### A. Adaptive phase decision (steady state)

```
Sensors    SensorAggregator    SignalController     PhaseScheduler     ConflictMatrix     EventBus
  │              │                    │                  │                  │                │
  ├ readings ──▶ │                    │                  │                  │                │
  │              │ (snapshot tick) ──▶│                  │                  │                │
  │              │                    │ greenExpired? ── yes                │                │
  │              │                    ├ decide(state) ──▶│                  │                │
  │              │                    │                  ├ score & pick ──  │                │
  │              │                    │ ◀── (phase, dur) │                  │                │
  │              │                    ├ validate(phase) ─────────────────▶  │                │
  │              │                    │ ◀── ok ──────────────────────────── │                │
  │              │                    ├ run YELLOW + ALL_RED                 │                │
  │              │                    ├ set new phase GREEN                  │                │
  │              │                    ├ publish(PhaseStarted) ────────────────────────────▶  │
```

### B. Emergency Vehicle Preemption

```
EV Sensor   EmergencyPreemptionSvc   SignalController     EventBus
   │                │                       │                │
   ├ EV detected ──▶│                       │                │
   │                ├ post(Preempt) ──────▶ │                │
   │                │                       ├ run YELLOW     │
   │                │                       ├ run ALL_RED    │
   │                │                       ├ swap scheduler → PreemptionScheduler
   │                │                       ├ set EV approach GREEN
   │                │                       ├ publish(PreemptionStarted) ─────────▶
   │ EV cleared ──▶ │                       │                │
   │                ├ post(PreemptEnd) ───▶ │                │
   │                │                       ├ pop scheduler (restore previous)
   │                │                       ├ resume normal cycle
   │                │                       ├ publish(PreemptionEnded) ──────────▶
```

### C. Operator Manual Override

```
Operator    Dashboard       ManualOverrideSvc    SignalController    ConflictMatrix
   │           │                  │                     │                   │
   ├ "Force NS GREEN 60s" ─▶ │                          │                   │
   │           ├ post(Override) ──▶                     │                   │
   │           │                  ├ validate(phase) ──────────────────────▶ │
   │           │                  │ ◀── ok ────────────────────────────────  │
   │           │                  ├ post(OperatorOverride) ─▶ │            │
   │           │                  │                     ├ clamp duration to safety bounds
   │           │                  │                     ├ run YELLOW + ALL_RED
   │           │                  │                     ├ set NS GREEN for clamped duration
   │           │                  │                     ├ publish(OverrideApplied)
```

---

## 13. Complete Java Skeleton

```java
// ---------- enums ----------
enum LightAspect    { RED, YELLOW, GREEN, FLASHING_YELLOW, OFF }
enum Movement       { STRAIGHT, LEFT, RIGHT, U_TURN, PED }
enum Direction      { NORTH, SOUTH, EAST, WEST }
enum OperatingMode  { FIXED, ACTUATED, ADAPTIVE, MANUAL, EMERGENCY }
enum SensorHealth   { OK, DEGRADED, FAILED }
enum EmergencyType  { AMBULANCE, FIRE, POLICE, NONE }

// ---------- value objects ----------
public record TrafficState(
    Map<Movement, Integer> queueByMovement,
    Map<Movement, Double>  flowByMovement,
    Set<String>            pendingPedRequests,
    Instant                snapshotAt
) {
    public int queueLengthFor(Movement m) { return queueByMovement.getOrDefault(m, 0); }
    public boolean hasPedRequest(String crossingId) { return pendingPedRequests.contains(crossingId); }
}

public record SafetyBounds(Duration minGreen, Duration maxGreen, Duration maxWaitPerPhase) {}

// ---------- traffic light hierarchy ----------
public abstract class TrafficLight {
    protected final String id;
    protected volatile LightAspect aspect = LightAspect.RED;
    protected final Set<Movement> servesMovements;

    protected TrafficLight(String id, Set<Movement> serves) {
        this.id = id; this.servesMovements = Set.copyOf(serves);
    }
    public abstract void show(LightAspect a);                  // hardware call
    public final LightAspect aspect() { return aspect; }
    public Set<Movement> serves()      { return servesMovements; }
}

public class VehicleLight extends TrafficLight {
    public VehicleLight(String id, Set<Movement> serves) { super(id, serves); }
    public void show(LightAspect a) {
        if (a == LightAspect.FLASHING_YELLOW || isValidVehicleAspect(a)) {
            this.aspect = a; HardwareIO.setLamp(id, a);
        } else throw new IllegalAspectException(a);
    }
    private boolean isValidVehicleAspect(LightAspect a) {
        return a == LightAspect.RED || a == LightAspect.YELLOW
            || a == LightAspect.GREEN || a == LightAspect.OFF;
    }
}

public class PedestrianLight extends TrafficLight {
    public PedestrianLight(String id) { super(id, Set.of(Movement.PED)); }
    public void show(LightAspect a) {
        if (a == LightAspect.YELLOW) throw new IllegalAspectException(a); // peds: WALK/DONT_WALK only
        this.aspect = a; HardwareIO.setLamp(id, a);
    }
}

// ---------- phase + plan ----------
public record Phase(
    String phaseId,
    Set<Movement> movements,
    Set<String>   pedCrossingIds,
    Duration      minGreen,
    Duration      maxGreen,
    Duration      yellow,
    Duration      allRed
) {}

public record SignalPlan(
    String     planId,
    List<Phase> phases,
    Duration   cycleLength,
    int        offsetSeconds
) {}

// ---------- conflict matrix ----------
public final class ConflictMatrix {
    private final boolean[][] matrix;          // indexed by movement ordinal
    public boolean conflict(Movement a, Movement b) { return matrix[a.ordinal()][b.ordinal()]; }
    public void validate(Phase p) {
        var ms = List.copyOf(p.movements());
        for (int i = 0; i < ms.size(); i++)
            for (int j = i + 1; j < ms.size(); j++)
                if (conflict(ms.get(i), ms.get(j)))
                    throw new InvalidPhaseException(p.phaseId(), ms.get(i), ms.get(j));
    }
}

// ---------- scheduler (strategy) ----------
public interface PhaseScheduler {
    Decision decide(TrafficState state, PhaseHistory history);
    record Decision(Phase nextPhase, Duration green) {}
}

public class FixedTimePlanScheduler implements PhaseScheduler {
    private final SignalPlan plan;
    private int idx = 0;
    public Decision decide(TrafficState s, PhaseHistory h) {
        Phase next = plan.phases().get(idx);
        idx = (idx + 1) % plan.phases().size();
        return new Decision(next, next.minGreen().plus(next.maxGreen()).dividedBy(2));
    }
}

public class AdaptiveScheduler implements PhaseScheduler { /* see Section 7 */ }

// ---------- the controller (FSM + single-writer thread) ----------
public class SignalController implements Runnable {

    private final String junctionId;
    private final BlockingQueue<ControllerEvent> inbox = new ArrayBlockingQueue<>(1024);
    private final ConflictMatrix conflicts;
    private final EventBus bus;
    private final AuditService audit;
    private final SensorAggregator sensors;
    private final Map<String, TrafficLight> lightsById;

    private volatile PhaseScheduler scheduler;
    private final Deque<PhaseScheduler> schedulerStack = new ArrayDeque<>();   // for preemption
    private SignalPlan plan;
    private Phase currentPhase;
    private Instant currentGreenEndsAt;
    private final PhaseHistory history = new PhaseHistory();

    public void post(ControllerEvent e) { inbox.offer(e); }

    public void run() {
        try {
            while (!Thread.interrupted()) {
                ControllerEvent e = inbox.poll(100, TimeUnit.MILLISECONDS);
                tick(e);
            }
        } catch (InterruptedException ie) { Thread.currentThread().interrupt(); }
    }

    private void tick(ControllerEvent e) {
        if (e instanceof Preempt p)             { applyPreempt(p);          return; }
        if (e instanceof PreemptEnd)            { endPreempt();             return; }
        if (e instanceof OperatorOverride o)    { applyOverride(o);         return; }
        if (e instanceof PlanUpdate u)          { hotSwapPlan(u);           return; }
        if (e instanceof SchedulerSwap s)       { hotSwapScheduler(s);      return; }

        if (currentGreenEndsAt == null || Instant.now().isAfter(currentGreenEndsAt)) {
            var state    = sensors.snapshot();
            var decision = scheduler.decide(state, history);
            conflicts.validate(decision.nextPhase());
            transitionTo(decision.nextPhase(), decision.green(), TransitionReason.TIMER);
        }
    }

    private void transitionTo(Phase next, Duration green, TransitionReason reason) {
        if (currentPhase != null && !currentPhase.equals(next)) {
            applyAspectsForPhase(currentPhase, LightAspect.YELLOW);
            sleep(currentPhase.yellow());
            applyAspectsForPhase(currentPhase, LightAspect.RED);   // ALL_RED
            sleep(currentPhase.allRed());
        }
        applyAspectsForPhase(next, LightAspect.GREEN);
        currentPhase = next;
        currentGreenEndsAt = Instant.now().plus(green);
        history.recordStarted(next, green, reason);
        bus.publish(new PhaseStarted(junctionId, next, green, reason));
        audit.log(next, green, reason);
    }

    private void applyAspectsForPhase(Phase p, LightAspect aspect) {
        for (TrafficLight light : lightsById.values()) {
            boolean serves = !Collections.disjoint(light.serves(), p.movements());
            if (serves)         light.show(aspect);
            else if (aspect == LightAspect.GREEN || aspect == LightAspect.YELLOW)
                                light.show(LightAspect.RED);
        }
    }

    private void applyPreempt(Preempt p) {
        bus.publish(new PreemptionStarted(junctionId, p));
        if (currentPhase != null) {
            applyAspectsForPhase(currentPhase, LightAspect.YELLOW);
            sleep(currentPhase.yellow());
            applyAspectsForPhase(currentPhase, LightAspect.RED);
            sleep(currentPhase.allRed());
        }
        schedulerStack.push(scheduler);
        scheduler = new PreemptionScheduler(p.approachId());
        currentGreenEndsAt = Instant.now();    // forces re-decide immediately
    }

    private void endPreempt() {
        if (!schedulerStack.isEmpty()) {
            scheduler = schedulerStack.pop();
            currentGreenEndsAt = Instant.now();
            bus.publish(new PreemptionEnded(junctionId));
        }
    }

    private void applyOverride(OperatorOverride o) {
        Phase p = plan.phases().stream()
            .filter(ph -> ph.phaseId().equals(o.phaseId()))
            .findFirst().orElseThrow();
        Duration safe = clamp(o.duration(), p.minGreen(), p.maxGreen());
        conflicts.validate(p);
        transitionTo(p, safe, TransitionReason.OVERRIDE);
    }

    private void hotSwapScheduler(SchedulerSwap s) {
        bus.publish(new SchedulerSwapped(this.scheduler, s.next(), s.reason()));
        this.scheduler = s.next();
    }

    private void hotSwapPlan(PlanUpdate u) {
        u.plan().phases().forEach(conflicts::validate);     // validate before accepting
        this.plan = u.plan();
        bus.publish(new PlanUpdated(junctionId, u.plan()));
    }

    private static Duration clamp(Duration d, Duration min, Duration max) {
        if (d.compareTo(min) < 0) return min;
        if (d.compareTo(max) > 0) return max;
        return d;
    }

    private static void sleep(Duration d) {
        try { Thread.sleep(d.toMillis()); } catch (InterruptedException ie) { Thread.currentThread().interrupt(); }
    }
}

// ---------- subscribers ----------
public class DashboardService {
    @Subscribe public void on(PhaseStarted e)        { pushToWebSocket(e); }
    @Subscribe public void on(PreemptionStarted e)   { highlightEV(e); }
    @Subscribe public void on(SensorFailed e)        { showFault(e); }
}

public class CoordinationService {
    @Subscribe public void on(PhaseStarted e)        { uplink(e); }    // tell coordinator
}
```

> In the interview, write the **interfaces** first (`PhaseScheduler`, `TrafficLight`, `Sensor`), then `transitionTo()` and `applyAspectsForPhase()` end-to-end to demonstrate the safety invariant. Don't try to type all of it.

---

## 14. Scalability (single junction → city grid)

A single junction is small (~20 lights, sub-Hz decisions). The scale is **a city of junctions** (10k+ junctions, each with their own controller cabinet).

| Layer | Bottleneck | Scale strategy |
|---|---|---|
| Per-junction control | None (1 decision/sec) | One controller process per junction on the cabinet. Single thread, single writer. |
| Sensor ingest | Camera feeds are heavy | Local CV inference at the cabinet → only counts/queue uplinked. |
| Coordination | Coordinator latency | Each junction caches the last plan. Coordinator pushes updates every ~30s; junction never blocks on it. |
| Cross-junction state | Many junctions × many readings | Per-corridor coordinator (sharded by geography). City-level only sees aggregates. |
| Event log | High write rate from city | Stream `PhaseChange`s to Kafka → tiered storage (hot in OLTP, cold in S3 + Athena). |
| Operator dashboard | Live view of 10k junctions | WebSocket fan-out via pub/sub; UI subscribes only to its viewport. |
| Cabinet ↔ cloud | Network down | Cabinet keeps running on last plan + actuated mode; auto-reconnect; backfill events on reconnect. |
| Coordinator failure | Whole city stuck? | **No** — junctions degrade to local actuated/fixed; coordinator failure is degraded mode, not outage. |

Capacity math (handy in interviews):
- 1 junction: ~10 phase changes/min, p99 decision latency < 10 ms (in-memory FSM).
- 10k junctions × 10 events/min = ~1.7k events/sec city-wide → trivial for Kafka.
- Coordinator computes corridor plans on a 30s window — minutes-old data is fine for green-wave (peds and cars don't change *that* fast).

---

## 15. Extensibility

Every "future change" maps cleanly to one of the relationships/patterns from Section 5–6. **No change touches `SignalController`** unless the FSM itself changes — that's OCP working.

| Future change | Where you add code | Where you do **not** touch | Pattern / SOLID lever |
|---|---|---|---|
| New scheduling algorithm (ML-driven, RL agent) | New class implementing `PhaseScheduler`, wire in DI | Controller, conflict matrix, sensors | **Strategy** + **DIP** |
| New sensor hardware (LiDAR, V2X) | New `Sensor` subclass + `Adapter` to common interface | Controller, scheduler | **Adapter** + **OCP** |
| New light type (countdown timer head, smart matrix sign) | Subclass `TrafficLight` + `show()` | Controller, scheduler | **Inheritance** + **LSP** |
| New emergency type (military convoy) | Add `EmergencyType` enum + rule in `EmergencyPreemptionService` chain | FSM, scheduler internals | **Chain of Responsibility** + **OCP** |
| Bus / tram priority | New handler in the decision pipeline before `AdaptiveCore` | Existing handlers | **Chain of Responsibility** |
| Cross-cutting metrics on phase decisions | `MetricsScheduler` decorating the real one | Real scheduler | **Decorator** + **OCP** |
| New coordination algorithm (MaxBand, RHODES) | New `CoordinationStrategy` impl | Junction controllers | **Strategy** + **DIP** |
| New persistence (Postgres → time-series DB) | New `EventRepository` impl | Services | **Repository** + **DIP** |
| New consumer of phase events (ML training, citizen alert app) | New `@Subscribe` class on the bus | Producers | **Observer** + **OCP** |
| Multi-junction green wave | Add `CityCoordinator` with `OffsetBasedGreenWave`; junctions accept `PlanUpdate` | Junction FSM | **Mediator** + composition at the boundary |
| Manual operator override from a new channel (mobile app) | New API gateway → `ManualOverrideService`; same `OperatorOverride` event into the inbox | Controller | **Command** + single-writer inbox |
| Cabinet-level safety watchdog | New independent process reading lamp telemetry; no software change | Controller, scheduler | Defense-in-depth, separate concern |

**The litmus test in the interview:** when asked *"how would you add X?"*, your answer should be **"add one new class implementing `Y`"** — never *"modify ABC, then DEF, then GHI."* If your answer requires editing 3+ existing files, you have an OCP smell — go back and re-extract a strategy/observer/repository.

---

## 16. Interview Delivery Playbook

1. **Clarify** — 3-4 minutes of functional + non-functional questions (Section 1). Specifically pin down: junction shape, sensor types, EV preemption, and *what "adaptive" means here*.
2. **State assumptions** explicitly. Write them on the board. The single most important one: **safety invariant** — no two conflicting greens, ever.
3. **List use cases** (Section 2). Always include EV preemption, sensor failure, and operator override — interviewers love these edge cases.
4. **Draw entities & relationships** (Sections 3 & 5). Be explicit: "this is **composition** because the approach can't exist without the junction; this is **aggregation** because the scheduler is injected and outlives any single phase decision; this is **inheritance** because each light type owns its valid-aspect set."
5. **Call out polymorphism on `TrafficLight.show(aspect)`** — interviewers love it; replaces `if/else` per light kind.
6. **Justify composition over inheritance for `PhaseScheduler`** — that's the senior-engineer signal. Mode change = swap scheduler reference, no class hierarchy. (Section 5.5.)
7. **Talk safety + concurrency early** (Sections 8-9). The single-writer / single-thread inbox model is *the* discriminator here. State that no distributed lock is needed because no two processes drive the same lamps.
8. **Pull out Strategy** for scheduler + coordination — shows pattern fluency.
9. **Pull out State + Conflict Matrix** — shows you understand safety, not just throughput.
10. **Code one path end-to-end** — `transitionTo()` + `applyAspectsForPhase()` is the showcase: yellow → all-red → green, with the conflict matrix validating beforehand.
11. **Mention the dashboard / coordinator as derived consumers**, not sources of truth.
12. **Close with scaling (city grid) & extensibility** — 2 minutes each, and frame each extension as "add one class implementing X" (Section 15) to demonstrate OCP.

Time budget for 60-min round: 5 / 5 / 25 / 15 / 10.

---

## 17. Common Pitfalls to Avoid

- **Skipping the clearance interval (yellow + all-red)** during preemption or override. This is a *safety bug*, not a perf bug. Always go through `YELLOW → ALL_RED → GREEN`.
- **Letting the scheduler set lamps directly.** The scheduler must only *decide*; only the controller mutates lamps (single-writer rule).
- **One `synchronized` method around the FSM** — works but kills clarity. Use a single-thread inbox; locks are unnecessary if there's only one writer.
- **Treating `TrafficLight` aspect as `boolean isGreen`** — can't represent yellow/all-red/flashing/off, and you'll have race conditions on the transition.
- **Forgetting the starvation guard** — pure throughput-maximising adaptive will starve low-volume approaches. State `maxWaitPerPhase` up front.
- **A god-class `Junction` doing scheduling + lamp control + sensor parsing + coordination.** Decompose by SRP.
- **Hard-coding scheduling math in `if/else`** instead of the Strategy pattern.
- **Treating the coordinator as authoritative** — the cabinet must run safely without it. Coordinator is an *advisor*.
- **No `ConflictMatrix`** — relying on careful plan authoring is fragile. Validate at load *and* at every transition.
- **No mode-change semantics** — switching from FIXED to ADAPTIVE mid-cycle without finishing the current green. Always finish the current green naturally.
- **Ignoring sensor staleness** — adaptive math on stale data is worse than fixed-time. Mark stale, degrade to fixed.
- **No EV-preemption stack** — if two EVs trigger preempt back-to-back, you'll lose the original scheduler. Use `Deque<PhaseScheduler>`.
- **`double` for durations.** Use `java.time.Duration`.

---

## 18. Closing Pitch & Cheat-Sheet

> "I designed an adaptive Traffic Light System around three invariants: **no two conflicting movements ever show GREEN at the same time**, **scheduling is a pluggable strategy** (fixed, actuated, adaptive, Webster, preemption), and **the dashboard / city coordinator are derived consumers**, never sources of truth.
>
> The core is `SignalController`, a single-writer FSM running on its own thread that drains a bounded inbox of events (sensor snapshots, overrides, preemptions, plan updates). It delegates *what to do next* to a `PhaseScheduler` interface — adaptive math is one implementation, fixed-time is another, and emergency preemption hot-swaps a third onto a stack and pops it back when the EV clears. Safety is enforced by a `ConflictMatrix` validated at plan-load *and* at every transition, plus a mandatory `YELLOW → ALL_RED` clearance interval that no override can skip.
>
> Sensors (loops, cameras, radar, V2X, ped buttons, EV detectors) are normalised through Adapter classes into one `Sensor` interface and aggregated into a per-tick `TrafficState` snapshot. Each `TrafficLight` subclass owns its own `show(aspect)` rule, so adding new light types never touches the controller.
>
> The system extends to a city grid by adding a `CityCoordinator` mediator that pushes offsets / cycle plans for green-wave coordination — junctions cache their last plan and degrade to local actuated/fixed mode if the coordinator is unreachable. Safety is a per-cabinet property that does not depend on any network."

### One-page cheat-sheet

| Topic | Answer |
|---|---|
| Safety invariant | No conflicting greens, ever. Enforced at plan load + every transition + hardware watchdog. |
| Light–aspect rules | `TrafficLight.show(aspect)` polymorphism (vehicle/ped/arrow each enforce valid aspects) |
| Composition (◆) | Junction → Approach → Lane/TrafficLight, Crossing → PedLight/Button — physical containment |
| Aggregation (◇) | Controller → Scheduler/ConflictMatrix/Bus, Approach → Sensor (replaceable) |
| Inheritance (△) | `TrafficLight`, `Sensor` subtypes (true is-a + specialised state/aspect rules) |
| Realization (◁) | `PhaseScheduler` and `CoordinationStrategy` impls (Strategy pattern) |
| Composition over inheritance | Scheduler is an injected interface, not a base class — enables runtime mode swap + preemption stack |
| Scheduling algorithms | Strategy: FixedTime / Actuated / Adaptive / Webster / Preemption |
| Adaptive math | `green = clamp(queue / saturationFlow * cushion, minGreen, maxGreen)` + starvation guard |
| Concurrency | Single-writer FSM thread + bounded `BlockingQueue` inbox; volatile scheduler ref for hot-swap |
| Preemption | Stack-based scheduler swap; mandatory YELLOW + ALL_RED clearance before EV green |
| Distributed | No distributed lock needed — one cabinet drives one junction's lamps |
| Coordination | Mediator `CityCoordinator` pushes `PlanUpdate(offset, cycle)`; junctions cache & degrade gracefully |
| Conflict safety | `ConflictMatrix.validate(phase)` at plan-load and every transition |
| Phase FSM | GREEN → YELLOW → ALL_RED → GREEN(next); reasons logged: TIMER / EXTENDED / OVERRIDE / PREEMPT / STARVATION |
| Sensor failure | Mark stale, degrade to FIXED, emit `DegradedMode` event |
| Operator override | `OperatorOverride` event into inbox; clamped to safety bounds; validated by ConflictMatrix |
| Audit | Append-only `PhaseChange` log per junction; streamed city-wide via Kafka |
| Patterns | Strategy, State, Observer, Template Method, Decorator, Chain of Responsibility, Adapter, Mediator, Repository, Command, Factory |

— *End of guide.* Use this as your single source while preparing.
