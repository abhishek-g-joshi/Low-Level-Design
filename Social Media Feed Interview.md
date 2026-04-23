# Social Media Feed — Complete LLD Interview Guide

> A single, end-to-end study guide for an Amazon-style LLD round. Covers requirement gathering, entities, services, design patterns, fan-out & rendering strategies, filter design, full Java skeleton, scaling, and an interview delivery playbook.

---

## Table of Contents

1. [How to Start: Requirement Gathering](#1-how-to-start-requirement-gathering)
2. [User Experience / Use Cases](#2-user-experience--use-cases)
3. [Core Entities](#3-core-entities)
4. [Service / Manager Classes](#4-service--manager-classes)
5. [Entity Relationships (ER)](#5-entity-relationships-er)
6. [Design Patterns Used](#6-design-patterns-used)
7. [Feed Rendering: Ordering Strategies](#7-feed-rendering-ordering-strategies)
8. [Fan-out: Push vs Pull vs Hybrid](#8-fan-out-push-vs-pull-vs-hybrid)
9. [Filter Layer: Chain of Responsibility + Specification](#9-filter-layer-chain-of-responsibility--specification)
10. [Lambdas vs Named Composite Classes](#10-lambdas-vs-named-composite-classes)
11. [Why User Doesn't Hold Followers](#11-why-user-doesnt-hold-followers)
12. [UML Class Diagrams](#12-uml-class-diagrams)
13. [Sequence Diagrams](#13-sequence-diagrams)
14. [Complete Java Skeleton](#14-complete-java-skeleton)
15. [Scalability](#15-scalability)
16. [Extensibility](#16-extensibility)
17. [Interview Delivery Playbook](#17-interview-delivery-playbook)
18. [Common Pitfalls to Avoid](#18-common-pitfalls-to-avoid)
19. [Closing Pitch & Cheat-Sheet](#19-closing-pitch--cheat-sheet)

---

## 1. How to Start: Requirement Gathering

Never jump into classes. Drive the conversation. Frame your questions in three buckets.

### A. Functional Questions
- "When you say *feed*, do you mean a **timeline** (posts from people you follow) or a **discovery feed** (recommended content like Instagram Explore)?"
- "What content types should the feed support? Text, image, video, polls, reshares, ads?"
- "Can users **like, comment, share, save**? Are nested comments required?"
- "Do we need **stories / ephemeral content** as well, or only permanent posts?"
- "Is there a notion of **followers/following** (asymmetric like Instagram/Twitter) or **friends** (symmetric like Facebook)?"
- "Do we need to support **muting, blocking, reporting**?"
- "Should the feed be **chronological** or **ranked** (ML-based)?"
- "Do we need **real-time updates** (new post appears live) or polling on refresh?"

### B. Non-Functional Questions
- "Read:Write ratio? (Feed is read-heavy, ~100:1)"
- "Expected DAU? Avg followers per user? Avg posts per day?"
- "Latency target for feed load? (typically < 200 ms)"
- "Do we need **offline support / caching**?"

### C. Scope Boundary
- "Should I focus on **feed generation + interactions**, or also include **post creation, media upload, notifications**?"
- "Are we designing the **service layer (LLD)** or **classes consumed by mobile/web (SDK-style)**?"

> **Pro tip:** State assumptions explicitly:
> *"I'll assume an Instagram-like asymmetric follow model, ranked feed, and focus on feed read + post creation + interactions. We'll skip media storage internals."*

---

## 2. User Experience / Use Cases

Walk through a day in a user's life:

1. User **opens app** → sees a feed of posts from people they follow, ranked.
2. User **scrolls** → infinite pagination loads more.
3. User **likes / comments / shares** a post → counters update, original author notified.
4. User **creates a post** (text + media) → fans-out to followers' feeds.
5. User **follows / unfollows** another user → future feed adjusts.
6. User **mutes** someone → posts hidden but follow remains.
7. User **reports** a post → moderation queue.

Each use case maps directly to a service method.

---

## 3. Core Entities

```java
class User {
    String userId;
    String name;
    String handle;
    Profile profile;
    UserStatus status;        // ACTIVE, SUSPENDED, DEACTIVATED
    Instant createdAt;
}

class Post {
    String postId;
    String authorId;          // FK → User.userId (the creator)
    PostType type;            // TEXT, IMAGE, VIDEO, RESHARE, POLL
    String contentText;
    List<Media> mediaList;
    String parentPostId;      // for reshare
    Visibility visibility;    // PUBLIC, FOLLOWERS_ONLY, PRIVATE
    PostState state;          // DRAFT, PUBLISHED, DELETED, ARCHIVED
    PostMetrics metrics;      // denormalized counters
    Instant createdAt;
}

class Media {
    String mediaId;
    MediaType type;           // IMAGE, VIDEO, GIF
    String url;
    String thumbnailUrl;
    int width, height;
    long sizeBytes;
}

class Comment {
    String commentId;
    String postId;
    String authorId;
    String parentCommentId;   // for nested replies
    String text;
    Instant createdAt;
}

class Like {
    String likeId;
    String postId;
    String userId;
    ReactionType reaction;    // LIKE, LOVE, HAHA, ...
    Instant createdAt;
}

class FollowEdge {
    String followerId;
    String followeeId;
    Instant createdAt;
    boolean muted;
}

class FeedEntry {
    String ownerUserId;       // whose feed it belongs to
    String postId;
    double rankScore;
    Instant insertedAt;
    FeedSource source;        // FOLLOW, RECOMMENDED, AD, TRENDING
}

class Notification {
    String notificationId;
    String recipientId;
    String actorId;
    NotificationType type;
    String entityId;
    boolean read;
    Instant createdAt;
}
```

### Visibility semantics — the gotcha

| Visibility | Meaning | Who Can See |
|---|---|---|
| `PUBLIC` | Anyone on the platform | Everyone |
| `FOLLOWERS_ONLY` | Only my followers | Followers + author themselves |
| `PRIVATE` | Only me ("Only Me" / drafts) | Author themselves only |

> `PRIVATE` ≠ "private account". A private account in Instagram is `FOLLOWERS_ONLY`. `PRIVATE` here means *only the author* sees it.

---

## 4. Service / Manager Classes

Separate by domain responsibility (Single Responsibility Principle).

```java
interface UserService {
    User createUser(CreateUserRequest req);
    User getUser(String userId);
    void updateProfile(String userId, Profile profile);
}

interface FollowService {
    void follow(String followerId, String followeeId);
    void unfollow(String followerId, String followeeId);
    void mute(String userId, String targetId);
    void block(String userId, String targetId);
    List<User> getFollowers(String userId, Pageable p);
    List<User> getFollowing(String userId, Pageable p);
    boolean isFollowing(String a, String b);
    long getFollowerCount(String userId);
    List<String> getCelebFollowees(String userId);
}

interface PostService {
    Post createPost(String userId, CreatePostRequest req);
    void deletePost(String userId, String postId);
    Post getPost(String postId);
    List<Post> getPostsByUser(String userId, Pageable p);
    Post reshare(String userId, String originalPostId);
}

interface InteractionService {
    void like(String userId, String postId, ReactionType r);
    void unlike(String userId, String postId);
    Comment addComment(String userId, String postId, String text, String parentId);
    void deleteComment(String userId, String commentId);
    void share(String userId, String postId);
}

interface FeedService {
    FeedPage getFeed(String userId, Pageable p);
    void onPostCreated(Post post);
    void rebuildFeed(String userId);
}

interface RankingService {
    double score(Post post, User viewer);
    List<Post> rank(List<Post> candidates, User viewer);
}

interface NotificationService {
    void notify(String userId, Notification n);
}

interface ModerationService {
    void report(String userId, String postId, ReportReason reason);
    boolean isAllowed(Post post, User viewer);
}
```

---

## 5. Entity Relationships (ER)

| Relationship | Cardinality | Notes |
|---|---|---|
| User → Post | 1 : N | A user authors many posts |
| Post → Media | 1 : N | A post can have multiple media |
| Post → Comment | 1 : N | Comments belong to a post |
| Comment → Comment | 1 : N (self) | Nested replies |
| User ↔ User (Follow) | M : N (directed) | Asymmetric edge via `FollowEdge` |
| User ↔ Post (Like) | M : N | Through `Like` join entity |
| User → FeedEntry | 1 : N | Pre-computed inbox |
| Post → Post (Reshare) | 1 : N (self) | `parentPostId` |

```
   ┌──────┐ 1     N ┌──────┐ 1   N  ┌─────────┐
   │ User │────────▶│ Post │───────▶│ Comment │
   └──────┘         └──────┘        └─────────┘
      │  M:N (Follow)  │  1:N
      │                ▼
      │            ┌───────┐
      │            │ Media │
      │            └───────┘
      │   M:N (Like / Reaction)
      └──────────────► Post
```

---

## 6. Design Patterns Used

| Pattern | Where | Why |
|---|---|---|
| **Strategy** | `FanOutStrategy` (Push/Pull/Hybrid) | Switch fan-out approach per author profile |
| **Strategy** | `FeedOrderingStrategy` (Chronological/Ranked) | Plug different ordering algos |
| **Decorator / Composite** | Ranking pipeline of `Scorer`s | Compose ranking signals cleanly |
| **Chain of Responsibility** | `FilterChain` of `FeedFilter`s | Sequence of mute/block/visibility checks |
| **Specification** | `Specification<Post>` w/ AND/OR/NOT | Composable boolean rules |
| **Adapter** | `SpecificationFilter` (Spec → FeedFilter) | Bridges specs into the chain |
| **Observer / Pub-Sub** | `EventBus` + `PostCreatedEvent` consumers | Decouples writes from side effects |
| **Repository (DAO)** | `PostRepository`, `FeedRepository`, etc. | Abstract storage |
| **Builder** | `Post.Builder`, `CreatePostRequest.Builder` | Many optional fields |
| **Factory** | `PostFactory` for post types | Encapsulate creation rules |
| **State** | `Post.state` transitions | Controlled lifecycle |
| **Facade** | `FeedFacade` over feed pipeline | Simple API for controllers |
| **Singleton** | Config, MetricsRegistry | Single shared instance |

---

## 7. Feed Rendering: Ordering Strategies

### Three approaches

| Strategy | Order | Used By | Pros | Cons |
|---|---|---|---|---|
| **Reverse Chronological (DESC)** | Newest first | Twitter (classic), WhatsApp Status | Simple, predictable | No personalization |
| **Chronological (ASC)** | Oldest first | Chat threads, comments | Natural reading | Buries fresh content |
| **Ranked / Personalized** | By score | Instagram, Facebook, TikTok | Higher engagement | Complex, opaque |

### Strategy pattern implementation

```java
interface FeedOrderingStrategy {
    List<Post> order(List<Post> candidates, User viewer);
}

class ReverseChronologicalStrategy implements FeedOrderingStrategy { ... }
class RankedStrategy implements FeedOrderingStrategy { ... }
```

`FeedService` holds a `FeedOrderingStrategy` reference — swap implementations without touching feed logic. A/B test by injecting a different strategy per cohort.

### Ranking score formula (high level)

```
score(post, viewer) = w1 * recency
                    + w2 * affinity(viewer, author)
                    + w3 * engagement(post)
                    + w4 * content_match
                    - w5 * already_seen_penalty
                    - w6 * negative_signal
```

Implement as a **scoring pipeline** (Decorator/Composite). New signals plug in without modifying existing ones — Open/Closed Principle.

### Pagination (don't forget)

- **Never use `OFFSET`** — breaks under inserts and is O(N).
- Use **cursor-based** pagination: cursor = `(timestamp, postId)` for chronological, `(score, postId)` for ranked.
- For ranked feeds, cache the **ordered candidate list per session** (Redis with TTL ~10 min) so pages 2, 3, 4 don't re-rank.

```java
class FeedCursor {
    Instant lastSeenTime;
    Double  lastScore;
    String  lastPostId;
}
```

---

## 8. Fan-out: Push vs Pull vs Hybrid

### Comparison

| Aspect | **Push (on Write)** | **Pull (on Read)** | **Hybrid** |
|---|---|---|---|
| When work happens | On post creation | On feed open | Both, intelligently |
| Read latency | Very low (precomputed) | High (merge N timelines) | Low |
| Write cost | High (N follower writes) | Cheap (1 write) | Medium |
| Storage | High (denormalized inbox) | Low | Medium |
| Best for | Users with few followers | Heavy followers (celebs) | Real systems |

### Hybrid read path (the heart of feed read)

```java
List<Post> getFeed(String userId, FeedCursor cursor) {
    // 1. Pre-computed inbox (from push)
    List<Post> pushed = feedRepo.fetchInbox(userId, cursor);

    // 2. Pull from celebrities
    List<String> celebs = followService.getCelebFollowees(userId);
    List<Post> pulled = postRepo.recentPostsByAuthors(celebs, cursor);

    // 3. Merge, dedup
    List<Post> merged = mergeByTime(pushed, pulled);

    // 4. Filter (mute/block/visibility)
    merged = filterChain.apply(merged, ctx);

    // 5. Order (chronological or ranked)
    return orderingStrategy.order(merged, viewer);
}
```

### Storage backing

- **Push inbox** → Redis sorted set per user
  `ZADD feed:{userId} {timestamp} {postId}` → O(log N) insert, O(log N + K) read.
- **Author timeline (for pull)** → Redis sorted set per author
  `ZADD timeline:{authorId} {timestamp} {postId}`
- **Source of truth** → posts in sharded SQL/NoSQL by `postId`.

### Decision heuristic

| Author profile | Strategy | Why |
|---|---|---|
| < 10K followers | Push | Cheap fan-out, fast reads |
| 10K–100K | Push, async via Kafka, batched | Avoid spikes |
| > 100K (celeb) | Pull | Avoid write storm |
| Inactive followers | Skip push | Don't waste writes |
| User follows many celebs | Cap pulls; rely on ranker | Bound read latency |

### Async pipeline

```
PostService.createPost()
        │
        ▼
  publish("post.created") ──▶ Kafka
                                 │
              ┌──────────────────┼──────────────────┐
              ▼                  ▼                  ▼
      FanOutConsumer    NotificationConsumer   SearchIndexer
       (Strategy)
```

User gets a 200 OK immediately; consumers do heavy lifting. Decouples write latency from fan-out cost; gives natural retry/back-pressure via the queue.

---

## 9. Filter Layer: Chain of Responsibility + Specification

### Goal — add N filters without N interfaces

Avoid:
- One interface per filter (interface explosion).
- A giant `if-else` block in `FeedService` (violates OCP).

### Pattern 1 — Chain of Responsibility

ONE filter interface, N implementations.

```java
public interface FeedFilter {
    boolean keep(Post post, FeedContext ctx);
    default int    priority() { return 100; }   // lower = runs first
    default String name()     { return getClass().getSimpleName(); }
}

public class FeedContext {
    private final User viewer;
    private final Set<String> blockedAuthors;
    private final Set<String> mutedAuthors;
    private final Set<String> followingIds;
    private final Locale locale;
    private final Map<String, Object> experimentFlags;
    private final Instant requestTime;
    // add more fields anytime — NO interface change required (OCP escape hatch)
}

public class FilterChain {
    private final List<FeedFilter> filters;
    private final MetricsRegistry metrics;

    public FilterChain(List<FeedFilter> filters, MetricsRegistry metrics) {
        this.filters = filters.stream()
            .sorted(Comparator.comparingInt(FeedFilter::priority))
            .toList();
        this.metrics = metrics;
    }

    public List<Post> apply(List<Post> posts, FeedContext ctx) {
        return posts.stream().filter(p -> {
            for (FeedFilter f : filters) {
                if (!f.keep(p, ctx)) {
                    metrics.increment("filter.dropped." + f.name());
                    return false;   // short-circuit
                }
            }
            return true;
        }).toList();
    }
}
```

Adding a new filter = **one new class** implementing `FeedFilter`. Zero changes elsewhere.

### Pattern 2 — Specification (composable boolean logic)

When rules need to combine with AND/OR/NOT.

```java
public interface Specification<T> {
    boolean isSatisfiedBy(T candidate, FeedContext ctx);

    default Specification<T> and(Specification<T> other) {
        return new AndSpec<>(this, other);
    }
    default Specification<T> or(Specification<T> other) {
        return new OrSpec<>(this, other);
    }
    default Specification<T> negate() {
        return new NotSpec<>(this);
    }
}
```

#### Three categories of specs

| Role | Examples | What it does |
|---|---|---|
| **Atomic / Leaf** | `NotBlockedSpec`, `NotMutedSpec`, `NotNSFWSpec`, `SafeModeOffSpec` | Performs ONE concrete check |
| **Composite / Combinator** | `AndSpec`, `OrSpec`, `NotSpec` | Combines other specs with boolean operators |
| **Convenience methods** | `.and()`, `.or()`, `.negate()` on interface | Sugar that constructs the composite classes |

```java
// Leaf
public class NotBlockedSpec implements Specification<Post> {
    public boolean isSatisfiedBy(Post p, FeedContext ctx) {
        return !ctx.blockedAuthors().contains(p.getAuthorId());
    }
}

// Composite
public record AndSpec<T>(Specification<T> left, Specification<T> right)
        implements Specification<T> {
    public boolean isSatisfiedBy(T c, FeedContext ctx) {
        return left.isSatisfiedBy(c, ctx) && right.isSatisfiedBy(c, ctx);
    }
}
```

### Adapter — bring Spec into the Chain

```java
public class SpecificationFilter implements FeedFilter {
    private final String name;
    private final int priority;
    private final Specification<Post> spec;

    public SpecificationFilter(String name, int priority, Specification<Post> spec) {
        this.name = name;
        this.priority = priority;
        this.spec = spec;
    }
    public boolean keep(Post p, FeedContext ctx) { return spec.isSatisfiedBy(p, ctx); }
    public int    priority() { return priority; }
    public String name()     { return name; }
}
```

### Wiring

```java
Specification<Post> contentRules = new NotBlockedSpec()
    .and(new NotMutedSpec())
    .and(new NotNSFWSpec().or(new SafeModeOffSpec()))
    .and(new SameLanguageSpec());

FilterChain chain = new FilterChain(List.of(
    new DeletedPostFilter(),                            // priority 10
    new BlockFilter(),                                  // priority 20
    new MuteFilter(),                                   // priority 30
    new SpecificationFilter("content", 50, contentRules)
), metricsRegistry);

List<Post> filtered = chain.apply(candidates, ctx);
```

### Auto-discovery (Spring DI bonus)

```java
@Component public class NSFWFilter implements FeedFilter { ... }

@Component
public class FilterChain {
    public FilterChain(List<FeedFilter> filters) {  // Spring injects ALL beans
        this.filters = filters.stream()
            .sorted(Comparator.comparingInt(FeedFilter::priority))
            .toList();
    }
}
```

Drop a new `@Component` implementing `FeedFilter` → it joins the chain automatically. Zero wiring.

---

## 10. Lambdas vs Named Composite Classes

For the Spec interface combinators, you have two implementation styles:

### Option A — Named composite classes (records)
```java
default Specification<T> and(Specification<T> other) {
    return new AndSpec<>(this, other);
}
```

### Option B — Lambdas (inline)
```java
default Specification<T> and(Specification<T> other) {
    return (c, ctx) -> this.isSatisfiedBy(c, ctx) && other.isSatisfiedBy(c, ctx);
}
```

### Trade-offs

| Aspect | Named Classes | Lambdas |
|---|---|---|
| Lines of code | ~12 extra | 0 |
| Stack traces | `AndSpec.isSatisfiedBy(...)` ✅ | `Specification$$Lambda$42` ❌ |
| Debuggable in IDE | Set breakpoint inside class | Hard, synthetic names |
| Mockable in tests | `mock(AndSpec.class)` | Cannot mock a lambda |
| Introspectable | `instanceof AndSpec`, get `left/right` | Opaque |
| Serializable | Possible | No |
| Logging per node | Easy (name the class) | Hard |
| Performance | Identical | Identical |

### Recommendation

Use **records as composite classes**. Cost is tiny (4 lines each), benefits are large:
- Readable stack traces in production.
- Introspectable tree (e.g., compile to SQL `WHERE` clause — exactly how Spring Data JPA Specifications work).
- Free `equals/hashCode/toString` from `record`.
- Description method enables logging the **active rule tree**:
  ```
  ((NotBlockedSpec AND NotMutedSpec) AND (NotNSFWSpec OR SafeModeOffSpec))
  ```

Lambdas are fine for quick prototypes. Records win for production.

---

## 11. Why User Doesn't Hold Followers

A common confusion: *"Why isn't `User.followers` a list inside `User`?"*

### Bad design

```java
class User {
    String userId;
    List<User> followers;   // could be 100M entries!
    List<User> following;
}
```

Problems:
1. **Memory blow-up** — celebs have 100M followers.
2. **DB explosion** — every User read loads the graph.
3. **Unbounded relationship** — many-to-many should never live inside one side.
4. **Concurrency** — every follow/unfollow mutates the User document.

### Correct design — separate `FollowEdge` join entity

```java
class FollowEdge {
    String followerId;   // who follows
    String followeeId;   // who is followed
    Instant createdAt;
    boolean muted;
}
```

Each row is one directed edge. Alice follows Bob ⇒ one row. Bob follows Alice ⇒ another row.

### Where the linkage lives

```java
interface FollowRepository {
    void save(FollowEdge edge);
    List<String> getFollowers(String userId, Pageable p);
    List<String> getFollowing(String userId, Pageable p);
    long countFollowers(String userId);
    boolean isMuted(String followerId, String followeeId);
    boolean isBlocked(String userId, String targetId);
}
```

Storage:
```
followers:{userId}  → Set<followerId>     // who follows me
following:{userId}  → Set<followeeId>     // who I follow
```

Both sides indexed → O(1) lookups in either direction.

### Interview soundbite

> "The follow relationship is unbounded and many-to-many. Embedding it inside `User` would explode for celebrities and tightly couple the User aggregate to the social graph. I model it as a separate `FollowEdge` entity accessed through `FollowRepository`, with indexes on `followerId` and `followeeId`. This is the same reason Twitter, Instagram, and Facebook all store the social graph in dedicated services — it's its own bounded context."

---

## 12. UML Class Diagrams

### 12a. Core entities

```mermaid
classDiagram
    class User {
        -String userId
        -String name
        -String handle
        -Profile profile
        -UserStatus status
        -Instant createdAt
        +getUserId() String
        +isActive() boolean
        +updateProfile(Profile) void
    }

    class Post {
        -String postId
        -String authorId
        -PostType type
        -String contentText
        -List~Media~ mediaList
        -String parentPostId
        -Visibility visibility
        -PostState state
        -PostMetrics metrics
        -Instant createdAt
        +getPostId() String
        +markDeleted() void
        +isVisibleTo(User, boolean) boolean
    }

    class Comment {
        -String commentId
        -String postId
        -String authorId
        -String parentCommentId
        -String text
        -Instant createdAt
        +isReply() boolean
    }

    class Like {
        -String likeId
        -String postId
        -String userId
        -ReactionType reaction
    }

    class FollowEdge {
        -String followerId
        -String followeeId
        -boolean muted
        +mute() void
    }

    class FeedEntry {
        -String ownerUserId
        -String postId
        -double rankScore
        -Instant insertedAt
        -FeedSource source
    }

    User "1" --> "0..*" Post : authors
    Post "1" --> "0..*" Comment : receives
    Post "1" --> "0..*" Like : receives
    User "1" --> "0..*" Like : gives
    User "1" --> "0..*" FollowEdge : following
    User "1" --> "0..*" FeedEntry : owns
    FeedEntry "0..*" --> "1" Post : refersTo
    Post "0..*" --> "0..1" Post : reshareOf
```

### 12b. Service & strategy layer

```mermaid
classDiagram
    class FeedService {
        <<interface>>
        +getFeed(userId, cursor) FeedPage
        +onPostCreated(Post) void
    }

    class FanOutStrategy {
        <<interface>>
        +fanOut(Post) void
    }
    class PushFanOutStrategy
    class PullFanOutStrategy
    class HybridFanOutStrategy

    class FeedOrderingStrategy {
        <<interface>>
        +order(List~Post~, User) List~Post~
    }
    class ReverseChronologicalStrategy
    class RankedStrategy

    class RankingService {
        -List~Scorer~ scorers
        +score(Post, User) double
        +rank(List~Post~, User) List~Post~
    }
    class Scorer {
        <<interface>>
        +score(Post, User) double
        +weight() double
    }
    class RecencyScorer
    class AffinityScorer
    class EngagementScorer

    FeedService --> FanOutStrategy
    FeedService --> FeedOrderingStrategy
    FanOutStrategy <|.. PushFanOutStrategy
    FanOutStrategy <|.. PullFanOutStrategy
    FanOutStrategy <|.. HybridFanOutStrategy
    HybridFanOutStrategy --> PushFanOutStrategy
    FeedOrderingStrategy <|.. ReverseChronologicalStrategy
    FeedOrderingStrategy <|.. RankedStrategy
    RankedStrategy --> RankingService
    RankingService --> Scorer
    Scorer <|.. RecencyScorer
    Scorer <|.. AffinityScorer
    Scorer <|.. EngagementScorer
```

### 12c. Filter layer (CoR + Specification)

```mermaid
classDiagram
    class FeedService {
        -FilterChain filterChain
    }

    class FeedContext {
        -User viewer
        -Set~String~ blockedAuthors
        -Set~String~ mutedAuthors
        -Set~String~ followingIds
        -Locale locale
        -Map experimentFlags
        -Instant requestTime
    }

    class FilterChain {
        -List~FeedFilter~ filters
        -MetricsRegistry metrics
        +add(FeedFilter) FilterChain
        +apply(List~Post~, FeedContext) List~Post~
    }

    class FeedFilter {
        <<interface>>
        +keep(Post, FeedContext) boolean
        +priority() int
        +name() String
    }

    class Specification~T~ {
        <<interface>>
        +isSatisfiedBy(T, FeedContext) boolean
        +and(Specification) Specification
        +or(Specification) Specification
        +negate() Specification
    }

    class SpecificationFilter {
        -Specification~Post~ spec
        +keep(Post, FeedContext) boolean
    }

    class BlockFilter
    class MuteFilter
    class VisibilityFilter
    class NSFWFilter
    class LanguageFilter

    class NotBlockedSpec
    class NotMutedSpec
    class NotNSFWSpec
    class SafeModeOffSpec
    class AndSpec
    class OrSpec
    class NotSpec

    FeedService --> FilterChain
    FeedService --> FeedContext
    FilterChain --> FeedFilter
    FilterChain ..> FeedContext

    FeedFilter <|.. BlockFilter
    FeedFilter <|.. MuteFilter
    FeedFilter <|.. VisibilityFilter
    FeedFilter <|.. NSFWFilter
    FeedFilter <|.. LanguageFilter
    FeedFilter <|.. SpecificationFilter
    SpecificationFilter --> Specification

    Specification <|.. NotBlockedSpec
    Specification <|.. NotMutedSpec
    Specification <|.. NotNSFWSpec
    Specification <|.. SafeModeOffSpec
    Specification <|.. AndSpec
    Specification <|.. OrSpec
    Specification <|.. NotSpec
    AndSpec --> Specification : 2
    OrSpec --> Specification : 2
    NotSpec --> Specification : 1
```

---

## 13. Sequence Diagrams

### 13a. Post creation + fan-out

```mermaid
sequenceDiagram
    actor U as User
    participant API as PostController
    participant PS as PostService
    participant PR as PostRepository
    participant EB as EventBus (Kafka)
    participant FS as FanOutConsumer
    participant Strat as HybridFanOutStrategy
    participant FR as FeedRepository
    participant NS as NotificationService

    U->>API: POST /posts (text, media)
    API->>PS: createPost(userId, request)
    PS->>PR: save(post)
    PR-->>PS: persistedPost
    PS->>EB: publish(PostCreatedEvent)
    PS-->>API: 201 Created
    API-->>U: postId

    EB->>FS: consume(PostCreatedEvent)
    FS->>Strat: fanOut(post)
    Strat->>Strat: check followerCount vs threshold
    alt author is normal user
        Strat->>FR: insertIntoInbox(followerId, postId)  [batched]
    else author is celebrity
        Strat-->>FS: skip push (pull at read time)
    end
    EB->>NS: consume(PostCreatedEvent)
    NS->>NS: notify mentioned users
```

### 13b. Feed read (hybrid + ranked)

```mermaid
sequenceDiagram
    actor U as User
    participant API as FeedController
    participant FS as FeedService
    participant FR as FeedRepository
    participant FollowSvc as FollowService
    participant PR as PostRepository
    participant FC as FilterChain
    participant Order as RankedStrategy
    participant Rank as RankingService

    U->>API: GET /feed?cursor=xyz
    API->>FS: getFeed(userId, cursor)

    FS->>FR: fetchInbox(userId, cursor)
    FR-->>FS: pushedPosts

    FS->>FollowSvc: getCelebFollowees(userId)
    FollowSvc-->>FS: celebIds
    FS->>PR: recentPostsByAuthors(celebIds, cursor)
    PR-->>FS: pulledPosts

    FS->>FS: merge(pushed, pulled)
    FS->>FC: apply(merged, ctx)
    FC-->>FS: filteredPosts

    FS->>Order: order(filteredPosts, viewer)
    Order->>Rank: rank(posts, viewer)
    Rank-->>Order: scoredPosts
    Order-->>FS: orderedPosts

    FS-->>API: FeedPage(posts, nextCursor)
    API-->>U: 200 OK + feed
```

---

## 14. Complete Java Skeleton

Package layout:
```
com.feed
 ├── domain          // entities, enums, value objects
 ├── repository      // data access interfaces
 ├── service         // business services
 ├── strategy        // fan-out + ordering strategies
 ├── ranking         // scorers + ranking pipeline
 ├── filter          // chain of responsibility filters
 ├── spec            // specifications
 └── event           // pub-sub events
```

### 14a. Enums & value objects

```java
package com.feed.domain;

public enum PostType { TEXT, IMAGE, VIDEO, RESHARE, POLL }
public enum MediaType { IMAGE, VIDEO, GIF }
public enum Visibility { PUBLIC, FOLLOWERS_ONLY, PRIVATE }
public enum PostState { DRAFT, PUBLISHED, DELETED, ARCHIVED }
public enum ReactionType { LIKE, LOVE, HAHA, WOW, SAD, ANGRY }
public enum FeedSource { FOLLOW, RECOMMENDED, AD, TRENDING }
public enum NotificationType { LIKE, COMMENT, FOLLOW, MENTION, RESHARE }
public enum UserStatus { ACTIVE, SUSPENDED, DEACTIVATED }
public enum ReportReason { SPAM, ABUSE, NUDITY, MISINFORMATION, OTHER }

public record FeedCursor(Instant lastSeenTime, Double lastScore, String lastPostId) {
    public static FeedCursor first() { return new FeedCursor(Instant.now(), null, null); }
}

public record Pageable(int pageSize, FeedCursor cursor) {}

public record FeedPage(List<Post> posts, FeedCursor nextCursor) {}
```

### 14b. Entities

```java
package com.feed.domain;

public class User {
    private final String userId;
    private String name, handle, email;
    private Profile profile;
    private UserStatus status = UserStatus.ACTIVE;
    private final Instant createdAt = Instant.now();

    public User(String userId, String name, String handle, String email, Profile profile) {
        this.userId = userId; this.name = name; this.handle = handle;
        this.email = email; this.profile = profile;
    }
    public String getUserId() { return userId; }
    public Profile getProfile() { return profile; }
    public boolean isActive() { return status == UserStatus.ACTIVE; }
    public void updateProfile(Profile p) { this.profile = p; }
}

public class Post {
    private final String postId, authorId;
    private final PostType type;
    private final String contentText;
    private final List<Media> mediaList;
    private final String parentPostId;
    private final Visibility visibility;
    private PostState state = PostState.PUBLISHED;
    private final PostMetrics metrics = new PostMetrics();
    private final Instant createdAt = Instant.now();

    private Post(Builder b) {
        this.postId = b.postId; this.authorId = b.authorId;
        this.type = b.type; this.contentText = b.contentText;
        this.mediaList = b.mediaList != null ? b.mediaList : new ArrayList<>();
        this.parentPostId = b.parentPostId;
        this.visibility = b.visibility != null ? b.visibility : Visibility.PUBLIC;
    }

    public String getPostId() { return postId; }
    public String getAuthorId() { return authorId; }
    public Visibility getVisibility() { return visibility; }
    public PostState getState() { return state; }
    public Instant getCreatedAt() { return createdAt; }
    public PostMetrics getMetrics() { return metrics; }

    public void markDeleted() { this.state = PostState.DELETED; }

    public boolean isVisibleTo(User viewer, boolean viewerFollowsAuthor) {
        if (state == PostState.DELETED) return false;
        if (viewer.getUserId().equals(authorId)) return true;  // author always sees own
        return switch (visibility) {
            case PUBLIC          -> true;
            case FOLLOWERS_ONLY  -> viewerFollowsAuthor;
            case PRIVATE         -> false;
        };
    }

    public static Builder builder() { return new Builder(); }

    public static class Builder {
        private String postId, authorId;
        private PostType type;
        private String contentText;
        private List<Media> mediaList;
        private String parentPostId;
        private Visibility visibility;
        public Builder postId(String v) { this.postId = v; return this; }
        public Builder authorId(String v) { this.authorId = v; return this; }
        public Builder type(PostType v) { this.type = v; return this; }
        public Builder contentText(String v) { this.contentText = v; return this; }
        public Builder mediaList(List<Media> v) { this.mediaList = v; return this; }
        public Builder parentPostId(String v) { this.parentPostId = v; return this; }
        public Builder visibility(Visibility v) { this.visibility = v; return this; }
        public Post build() { return new Post(this); }
    }
}

public class FollowEdge {
    private final String followerId, followeeId;
    private final Instant createdAt = Instant.now();
    private boolean muted;
    public FollowEdge(String followerId, String followeeId) {
        this.followerId = followerId; this.followeeId = followeeId;
    }
    public void mute() { this.muted = true; }
    public boolean isMuted() { return muted; }
    public String getFollowerId() { return followerId; }
    public String getFolloweeId() { return followeeId; }
}

// Comment, Like, Media, Notification, FeedEntry follow same plain-class pattern
```

### 14c. Repositories

```java
package com.feed.repository;

public interface UserRepository {
    User save(User user);
    Optional<User> findById(String userId);
    Optional<User> findByHandle(String handle);
}

public interface PostRepository {
    Post save(Post post);
    Optional<Post> findById(String postId);
    List<Post> findByAuthor(String authorId, Pageable p);
    List<Post> recentPostsByAuthors(List<String> authorIds, FeedCursor cursor, int limit);
    void deleteById(String postId);
}

public interface FeedRepository {
    void insertIntoInbox(String userId, String postId, double score);
    List<FeedEntry> fetchInbox(String userId, FeedCursor cursor, int limit);
    void deleteFromInbox(String userId, String postId);
    void clearInbox(String userId);
}

public interface FollowRepository {
    void save(FollowEdge edge);
    void delete(String followerId, String followeeId);
    List<String> getFollowers(String userId, Pageable p);
    List<String> getFollowing(String userId, Pageable p);
    long countFollowers(String userId);
    boolean isMuted(String followerId, String followeeId);
    boolean isBlocked(String userId, String targetId);
}
```

### 14d. Strategy: Fan-out

```java
package com.feed.strategy;

public interface FanOutStrategy { void fanOut(Post post); }

public class PushFanOutStrategy implements FanOutStrategy {
    private final FeedRepository feedRepo;
    private final FollowService followService;
    private static final int BATCH_SIZE = 500;

    public PushFanOutStrategy(FeedRepository feedRepo, FollowService followService) {
        this.feedRepo = feedRepo; this.followService = followService;
    }

    @Override
    public void fanOut(Post post) {
        List<String> followers = followService.getActiveFollowers(post.getAuthorId());
        double baseScore = post.getCreatedAt().toEpochMilli();
        for (int i = 0; i < followers.size(); i += BATCH_SIZE) {
            int end = Math.min(i + BATCH_SIZE, followers.size());
            for (String f : followers.subList(i, end)) {
                feedRepo.insertIntoInbox(f, post.getPostId(), baseScore);
            }
        }
    }
}

public class PullFanOutStrategy implements FanOutStrategy {
    public void fanOut(Post post) { /* no-op; read path pulls */ }
}

public class HybridFanOutStrategy implements FanOutStrategy {
    private final int celebThreshold;
    private final PushFanOutStrategy pushStrategy;
    private final FollowService followService;

    public HybridFanOutStrategy(int celebThreshold, PushFanOutStrategy push, FollowService f) {
        this.celebThreshold = celebThreshold; this.pushStrategy = push; this.followService = f;
    }

    @Override
    public void fanOut(Post post) {
        if (followService.getFollowerCount(post.getAuthorId()) < celebThreshold) {
            pushStrategy.fanOut(post);
        }
    }
}
```

### 14e. Strategy: Ordering + Ranking

```java
package com.feed.strategy;

public interface FeedOrderingStrategy {
    List<Post> order(List<Post> candidates, User viewer);
}

public class ReverseChronologicalStrategy implements FeedOrderingStrategy {
    public List<Post> order(List<Post> posts, User viewer) {
        return posts.stream()
            .sorted(Comparator.comparing(Post::getCreatedAt).reversed())
            .toList();
    }
}

public class RankedStrategy implements FeedOrderingStrategy {
    private final RankingService ranker;
    public RankedStrategy(RankingService ranker) { this.ranker = ranker; }
    public List<Post> order(List<Post> posts, User viewer) { return ranker.rank(posts, viewer); }
}
```

```java
package com.feed.ranking;

public interface Scorer {
    double score(Post post, User viewer);
    double weight();
}

public class RecencyScorer implements Scorer {
    private final double weight;
    public RecencyScorer(double weight) { this.weight = weight; }
    public double score(Post p, User v) {
        long ageHours = (System.currentTimeMillis() - p.getCreatedAt().toEpochMilli()) / 3_600_000L;
        return 1.0 / (1.0 + ageHours);
    }
    public double weight() { return weight; }
}

public class EngagementScorer implements Scorer {
    private final double weight;
    public EngagementScorer(double weight) { this.weight = weight; }
    public double score(Post p, User v) {
        var m = p.getMetrics();
        return Math.log1p(m.getLikeCount() + 2*m.getCommentCount() + 3*m.getShareCount());
    }
    public double weight() { return weight; }
}

public class RankingService {
    private final List<Scorer> scorers;
    public RankingService(List<Scorer> scorers) { this.scorers = scorers; }

    public double score(Post post, User viewer) {
        return scorers.stream()
            .mapToDouble(s -> s.weight() * s.score(post, viewer))
            .sum();
    }
    public List<Post> rank(List<Post> posts, User viewer) {
        return posts.stream()
            .sorted(Comparator.comparingDouble((Post p) -> score(p, viewer)).reversed())
            .toList();
    }
}
```

### 14f. Filter chain & specifications

```java
package com.feed.filter;

public interface FeedFilter {
    boolean keep(Post post, FeedContext ctx);
    default int    priority() { return 100; }
    default String name()     { return getClass().getSimpleName(); }
}

public class FilterChain {
    private final List<FeedFilter> filters;
    private final MetricsRegistry metrics;

    public FilterChain(List<FeedFilter> filters, MetricsRegistry metrics) {
        this.filters = filters.stream()
            .sorted(Comparator.comparingInt(FeedFilter::priority))
            .toList();
        this.metrics = metrics;
    }

    public List<Post> apply(List<Post> posts, FeedContext ctx) {
        return posts.stream().filter(p -> {
            for (FeedFilter f : filters) {
                if (!f.keep(p, ctx)) {
                    metrics.increment("filter.dropped." + f.name());
                    return false;
                }
            }
            return true;
        }).toList();
    }
}

public class BlockFilter implements FeedFilter {
    public boolean keep(Post p, FeedContext ctx) {
        return !ctx.blockedAuthors().contains(p.getAuthorId());
    }
    public int priority() { return 20; }
}

public class MuteFilter implements FeedFilter {
    public boolean keep(Post p, FeedContext ctx) {
        return !ctx.mutedAuthors().contains(p.getAuthorId());
    }
    public int priority() { return 30; }
}

public class DeletedPostFilter implements FeedFilter {
    public boolean keep(Post p, FeedContext ctx) { return p.getState() != PostState.DELETED; }
    public int priority() { return 10; }
}

public class VisibilityFilter implements FeedFilter {
    public boolean keep(Post p, FeedContext ctx) {
        boolean follows = ctx.followingIds().contains(p.getAuthorId());
        return p.isVisibleTo(ctx.viewer(), follows);
    }
    public int priority() { return 40; }
}

public class SpecificationFilter implements FeedFilter {
    private final String name; private final int priority;
    private final Specification<Post> spec;
    public SpecificationFilter(String name, int priority, Specification<Post> spec) {
        this.name = name; this.priority = priority; this.spec = spec;
    }
    public boolean keep(Post p, FeedContext ctx) { return spec.isSatisfiedBy(p, ctx); }
    public int priority() { return priority; }
    public String name() { return name; }
}
```

```java
package com.feed.spec;

public interface Specification<T> {
    boolean isSatisfiedBy(T candidate, FeedContext ctx);
    default Specification<T> and(Specification<T> other) { return new AndSpec<>(this, other); }
    default Specification<T> or(Specification<T> other)  { return new OrSpec<>(this, other);  }
    default Specification<T> negate()                    { return new NotSpec<>(this);        }
    default String description() { return getClass().getSimpleName(); }
}

public record AndSpec<T>(Specification<T> left, Specification<T> right)
        implements Specification<T> {
    public boolean isSatisfiedBy(T c, FeedContext ctx) {
        return left.isSatisfiedBy(c, ctx) && right.isSatisfiedBy(c, ctx);
    }
    public String description() { return "(" + left.description() + " AND " + right.description() + ")"; }
}

public record OrSpec<T>(Specification<T> left, Specification<T> right)
        implements Specification<T> {
    public boolean isSatisfiedBy(T c, FeedContext ctx) {
        return left.isSatisfiedBy(c, ctx) || right.isSatisfiedBy(c, ctx);
    }
    public String description() { return "(" + left.description() + " OR " + right.description() + ")"; }
}

public record NotSpec<T>(Specification<T> inner) implements Specification<T> {
    public boolean isSatisfiedBy(T c, FeedContext ctx) { return !inner.isSatisfiedBy(c, ctx); }
    public String description() { return "NOT(" + inner.description() + ")"; }
}

// Atomic / leaf specs
public class NotBlockedSpec implements Specification<Post> {
    public boolean isSatisfiedBy(Post p, FeedContext ctx) {
        return !ctx.blockedAuthors().contains(p.getAuthorId());
    }
}
public class NotMutedSpec implements Specification<Post> {
    public boolean isSatisfiedBy(Post p, FeedContext ctx) {
        return !ctx.mutedAuthors().contains(p.getAuthorId());
    }
}
public class NotNSFWSpec implements Specification<Post> {
    public boolean isSatisfiedBy(Post p, FeedContext ctx) { return !p.isNSFW(); }
}
public class SafeModeOffSpec implements Specification<Post> {
    public boolean isSatisfiedBy(Post p, FeedContext ctx) {
        return ctx.viewer().hasSafeModeOff();
    }
}
```

### 14g. FeedServiceImpl — the heart

```java
package com.feed.service.impl;

public class FeedServiceImpl implements FeedService {
    private static final int DEFAULT_PAGE_SIZE = 20;
    private static final int CELEB_PULL_LIMIT = 50;

    private final FeedRepository feedRepo;
    private final PostRepository postRepo;
    private final FollowService followService;
    private final UserService userService;
    private final FanOutStrategy fanOutStrategy;
    private final FeedOrderingStrategy orderingStrategy;
    private final FilterChain filterChain;

    public FeedServiceImpl(FeedRepository feedRepo, PostRepository postRepo,
                           FollowService followService, UserService userService,
                           FanOutStrategy fanOutStrategy,
                           FeedOrderingStrategy orderingStrategy,
                           FilterChain filterChain) {
        this.feedRepo = feedRepo;
        this.postRepo = postRepo;
        this.followService = followService;
        this.userService = userService;
        this.fanOutStrategy = fanOutStrategy;
        this.orderingStrategy = orderingStrategy;
        this.filterChain = filterChain;
    }

    @Override
    public FeedPage getFeed(String userId, Pageable pageable) {
        int pageSize = pageable != null ? pageable.pageSize() : DEFAULT_PAGE_SIZE;
        FeedCursor cursor = pageable != null ? pageable.cursor() : FeedCursor.first();

        // Build context once per request
        User viewer = userService.getUser(userId);
        FeedContext ctx = FeedContext.builder()
            .viewer(viewer)
            .blockedAuthors(followService.getBlockedSet(userId))
            .mutedAuthors(followService.getMutedSet(userId))
            .followingIds(new HashSet<>(followService.getFollowingIds(userId)))
            .build();

        // 1. Pulled from inbox (push results)
        List<FeedEntry> inbox = feedRepo.fetchInbox(userId, cursor, pageSize * 2);
        List<Post> pushed = inbox.stream()
            .map(e -> postRepo.findById(e.getPostId()))
            .flatMap(Optional::stream)
            .toList();

        // 2. Pull from celebrities
        List<String> celebs = followService.getCelebFollowees(userId);
        List<Post> pulled = celebs.isEmpty()
            ? List.of()
            : postRepo.recentPostsByAuthors(celebs, cursor, CELEB_PULL_LIMIT);

        // 3. Merge + dedup
        List<Post> merged = Stream.concat(pushed.stream(), pulled.stream())
            .collect(Collectors.toMap(Post::getPostId, p -> p, (a, b) -> a))
            .values().stream().toList();

        // 4. Filter (Chain of Responsibility + Spec)
        List<Post> filtered = filterChain.apply(merged, ctx);

        // 5. Order (Strategy)
        List<Post> ordered = orderingStrategy.order(filtered, viewer);

        // 6. Page slice + next cursor
        List<Post> page = ordered.stream().limit(pageSize).toList();
        FeedCursor nextCursor = page.isEmpty() ? null
            : new FeedCursor(page.get(page.size()-1).getCreatedAt(), null,
                             page.get(page.size()-1).getPostId());
        return new FeedPage(page, nextCursor);
    }

    @Override
    public void onPostCreated(Post post) { fanOutStrategy.fanOut(post); }

    @Override
    public void rebuildFeed(String userId) { feedRepo.clearInbox(userId); /* re-hydrate */ }
}
```

### 14h. Composition root (wiring it all together)

```java
public class FeedAppBootstrap {

    public static FeedService wire(UserRepository userRepo, PostRepository postRepo,
                                   FeedRepository feedRepo, FollowRepository followRepo,
                                   EventBus eventBus, FollowService followService,
                                   UserService userService, MetricsRegistry metrics) {

        // Ranking pipeline
        RankingService ranker = new RankingService(List.of(
            new RecencyScorer(0.4),
            new EngagementScorer(0.3),
            new AffinityScorer(0.3, (v, a) -> 0.5)
        ));

        // Spec rule for content
        Specification<Post> contentRules = new NotBlockedSpec()
            .and(new NotMutedSpec())
            .and(new NotNSFWSpec().or(new SafeModeOffSpec()));

        // Filter chain
        FilterChain filters = new FilterChain(List.of(
            new DeletedPostFilter(),
            new BlockFilter(),
            new MuteFilter(),
            new VisibilityFilter(),
            new SpecificationFilter("contentRules", 50, contentRules)
        ), metrics);

        // Strategies
        PushFanOutStrategy push = new PushFanOutStrategy(feedRepo, followService);
        FanOutStrategy fanOut = new HybridFanOutStrategy(100_000, push, followService);
        FeedOrderingStrategy ordering = new RankedStrategy(ranker);

        FeedService feedService = new FeedServiceImpl(
            feedRepo, postRepo, followService, userService, fanOut, ordering, filters);

        // Subscribe to events
        eventBus.subscribe(PostCreatedEvent.class,
            evt -> feedService.onPostCreated(evt.getPost()));

        return feedService;
    }
}
```

---

## 15. Scalability

Walk through scaling layer by layer.

1. **Stateless services** behind a load balancer → scale horizontally.
2. **Database choice**:
   - Users / Posts → sharded SQL (Postgres) by `userId` / `postId`.
   - Feed inbox → Redis sorted set per user — O(log N) inserts, O(log N + K) reads.
   - Graph (follow) → dedicated graph store or sharded KV.
3. **Caching**:
   - Hot post cache (Redis/Memcached) for viral posts.
   - User profile cache (TTL).
4. **Async pipeline**: post creation → Kafka → consumers do fan-out, notifications, indexing, analytics.
5. **Rate limiting** on writes (token bucket per user).
6. **CDN** for media; only URLs travel through APIs.
7. **Read replicas** for heavy read paths.
8. **Pagination** via cursor (`postId + timestamp`), never `OFFSET`.
9. **Backpressure** on fan-out for celebrity posts (batch + throttle).
10. **Observability**: metrics per stage (fan-out lag, feed p99 latency, cache hit rate, per-filter drop rate).

---

## 16. Extensibility

Show future-proof thinking.

- **New post type** (e.g., Poll, Live) → add subclass + register in `PostFactory`. No change to FeedService.
- **New ranking signal** (e.g., dwell-time) → add a `Scorer` to ranking pipeline.
- **New filter** → drop into `FilterChain` (one new class, zero edits elsewhere).
- **New business rule combination** → compose `Specification`s with `.and / .or / .negate`.
- **New storage backend** → new `Repository` implementation; DI swaps it.
- **New notification channel** (push/email/SMS) → new strategy under `NotificationService`.
- **A/B testing** → `RankingStrategy` selected via `ExperimentService.getVariant(userId)`.
- **Multi-tenant / region**: shard key includes `regionId`; FeedService injected with `RegionContext`.
- **Plug-in moderation models** → `ModerationService` accepts a list of `ContentClassifier`s (Strategy + Composite).

---

## 17. Interview Delivery Playbook

### 17a. Minute-by-minute plan (45 min round)

| Time | Phase | What You Do | What You Say |
|---|---|---|---|
| **0–5 min** | Clarify | Ask 4–5 sharp questions | *"Before I design, let me clarify scope…"* |
| **5–8 min** | Assumptions | State what you'll build | *"I'll assume Instagram-like model: asymmetric follows, ranked feed, posts with text/media."* |
| **8–15 min** | Entities | Draw the entity classes | *"The core entities are User, Post, Comment, Like, Follow, FeedEntry…"* |
| **15–22 min** | Services | Layer in the service interfaces | *"The service layer — separated by responsibility…"* |
| **22–32 min** | Deep dive: Feed | Walk through fan-out + ordering | *"The two interesting decisions are fan-out and ordering. Let me explain each."* |
| **32–38 min** | Patterns + scale | Justify each pattern | *"I used Strategy here because…, Decorator for ranking…"* |
| **38–43 min** | Edge cases | Handle their follow-ups | Be ready for celebrity post, deleted post, dedup, pagination |
| **43–45 min** | Closing | Summarize | *"To wrap up: design is layered, every variable axis is a Strategy…"* |

### 17b. Three-region whiteboard strategy

```
┌──────────────────┬──────────────────┬──────────────────┐
│  1. ENTITIES     │  2. SERVICES     │  3. DATA FLOW    │
│  User            │  PostService     │  Post Create →   │
│  Post            │  FeedService     │  Kafka →         │
│  Comment         │  FollowService   │  FanOut → Inbox  │
│  Follow          │  ...             │                  │
│                  │                  │  Feed Read ←     │
│                  │                  │  Inbox + Pull    │
│                  │                  │  → Filter →      │
│                  │                  │  Order → Page    │
└──────────────────┴──────────────────┴──────────────────┘
```

Build them **left to right**. Don't jump ahead. Most common LLD mistake = starting with code before the model exists.

### 17c. The Five Phrases That Win Bar Raisers

1. **"Let me state my assumptions explicitly so we're aligned."**
2. **"I'd separate this concern because it's likely to evolve independently."**
3. **"This is a tradeoff between read latency and write amplification — I'd choose X for these reasons."**
4. **"I'd extend this with the Strategy pattern so we can A/B test new variants without changing the consumer."**
5. **"For scale, I'd start synchronous and add async via a queue once the fan-out cost crosses a threshold."**

### 17d. What to say when stuck

- **Don't fake it:** *"I haven't worked with that specifically — let me reason from first principles."*
- **Reduce to a known problem:** *"This is essentially a producer-consumer with a fan-out, similar to…"*
- **Offer a tradeoff:** *"There are two ways: A is simpler but B scales better. I'd start with A and migrate when we hit X RPS."*

---

## 18. Common Pitfalls to Avoid

| Pitfall | Why it Hurts | Fix |
|---|---|---|
| Diving into code on minute 2 | Miss requirements | Spend 5 min clarifying |
| Designing for 1B users from minute 1 | Over-engineer | Start simple, then scale |
| Listing patterns without justifying | Sounds rehearsed | Always say "I used X *because*…" |
| Ignoring deletion / edge cases | Looks junior | Mention tombstones, mute, blocked, deleted post |
| Putting everything in one service | No separation | Split by domain |
| Forgetting pagination | Can't scale reads | Cursor-based, never OFFSET |
| Ignoring async / events | Tight coupling | Mention Kafka/event bus |
| No interviewer engagement | Looks like monologue | Pause every 3–4 min: *"Does this make sense?"* |
| Embedding `List<User> followers` in `User` | Doesn't scale, wrong modelling | Use separate `FollowEdge` entity |

### Common follow-up questions to be ready for

1. How do you handle a celebrity with 100M followers posting?
2. How do you ensure feed freshness vs ranking quality?
3. How do you de-duplicate reshares of the same post?
4. How do you prevent showing the same post twice across pagination?
5. How would you A/B test a new ranking algorithm?
6. How would you implement *unread* indicator on the feed?
7. How would you handle eventual consistency between like counter and actual likes?
8. What if a post is deleted after fan-out? (tombstone + filter on read)

---

## 19. Closing Pitch & Cheat-Sheet

### Closing pitch (memorize this shape)

> "To summarize: I modeled the domain around User, Post, Follow, and FeedEntry. The service layer is split by responsibility, and every axis of variation — fan-out, ordering, filtering, ranking signals — is behind a Strategy or composable interface. For fan-out I'd use a hybrid push-pull, push for normal users via async Kafka consumers, pull for celebrities. For ordering I'd default to a ranked strategy with a decorator-based scoring pipeline, and expose a chronological toggle for users. For scale, Redis sorted sets back the inbox and timelines, the source of truth lives in a sharded relational store, and reads are cursor-paginated. The design follows the Open/Closed Principle so new post types, ranking signals, or filters can be added without modifying existing code. If we have time, happy to deep-dive into ranking, the celeb fan-out edge case, or how I'd evolve this with an ML ranker."

### Index card (everything on a single card)

```
ENTITIES:    User, Post, Comment, Like, Follow, FeedEntry, Media, Notification
SERVICES:    User, Post, Follow, Feed, Interaction, Notification, Moderation, Ranking
PATTERNS:    Strategy (fan-out, ordering), Decorator (scoring),
             Chain of Responsibility (filters), Specification (rules),
             Observer (events), Repository (data),
             Builder (Post), Factory (PostType), State (PostState), Adapter (SpecFilter)
FAN-OUT:     Push < 100K followers, Pull for celebs, Hybrid in production
ORDERING:    Chronological (default toggle), Ranked (default home feed)
RANKING:     score = w1*recency + w2*affinity + w3*engagement - w4*seen
SCALE:       Redis sorted sets, Kafka async, cursor pagination, sharded DB
EDGE CASES:  Deleted posts (tombstone), inactive followers (skip push),
             dedupe at merge, mute vs block, visibility check (PUBLIC/FOLLOWERS_ONLY/PRIVATE)
```

### Quick recall — interviewer might ask

| Question | One-Line Answer |
|---|---|
| Default ordering? | Reverse-chronological if simple; ranked if engagement matters |
| How to swap algorithms? | `FeedOrderingStrategy` interface (Strategy pattern) |
| How to add new ranking signal? | New `Scorer` in scoring pipeline |
| How to add new filter without new interface? | Implement `FeedFilter` (CoR), use `FeedContext` for new fields |
| Pagination? | Cursor-based on `(score/timestamp, postId)`; cache ranked list per session |
| Push or pull? | Hybrid — push for normals, pull for celebs |
| Threshold? | Tunable, ~100K followers; configurable |
| Async? | Yes — Kafka topic `post.created`, consumers handle fan-out |
| Inactive users? | Skip push to save writes |
| Storage? | Redis sorted sets per user (inbox) and per author (timeline) |
| What if a post is deleted? | Tombstone + filter on read |
| Why no `User.followers` field? | Unbounded M:N; use separate `FollowEdge` entity |
| `PRIVATE` visibility means? | Only the author (NOT followers-only — that's `FOLLOWERS_ONLY`) |

---

## Final note

Every section above maps to a deliberate engineering decision you can defend. The point of an LLD round isn't to recite a perfect design — it's to **show you reason cleanly under uncertainty, separate concerns intelligently, and design for change**. Use this guide as a scaffold, but in the room: clarify first, model the domain, separate by responsibility, choose patterns *with justification*, and close with a confident summary.
