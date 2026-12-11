# Java Developer Preparation Sheet


## 1. Core Java & OOP (Deep Fundamentals)

**Q1. Why is Java "pass by value" even when we pass objects — doesn't that mean references are passed by reference?**
Java is *always* pass-by-value. What gets copied when you pass an object is the reference variable itself (essentially a pointer value), not the object it points to. So inside a method you can mutate the object's internal state (`obj.setName("x")`), and the caller sees it — because both the copy and original point to the same heap object. But if you reassign the parameter (`obj = new Foo()`), that only changes the local copy of the reference; the caller's variable still points to the old object. This distinction trips up mid-level engineers constantly — bring it up proactively, it signals depth.

**Q2. Explain the difference between `==` and `.equals()`, and why overriding `equals()` without `hashCode()` is dangerous.**
`==` compares references (identity) for objects, and primitive values for primitives. `.equals()` is a logical/content comparison you can override. The contract: if two objects are `.equals()`, they *must* return the same `hashCode()`. If you only override `equals()`, a `HashMap`/`HashSet` will look for the object in the wrong bucket (since bucket = hash based) and never find a logically equal object — silent bugs, not crashes. Also mention: `hashCode()` must remain consistent for the lifetime of the object unless information used in `equals()` changes — this is why using mutable fields in `hashCode()` for objects stored in hash-based collections is a classic bug source.

**Q3. What's the difference between abstract classes and interfaces post-Java 8 (default/static methods)?**
Pre-8, interfaces were pure contracts (100% abstract), abstract classes could hold state + partial implementation. Post-8, interfaces can have `default` and `static` methods, narrowing the practical gap — but the real distinctions remain: abstract classes can have constructors, instance fields, and non-public members; a class can extend only one abstract class but implement multiple interfaces. Use interfaces to define capability/contract (`Comparable`, `Runnable`); use abstract classes when you want to share actual state or template-method style code across a closely related family of classes.

**Q4. Explain `String` immutability — why is it immutable, and what is the String Pool?**
Strings are immutable for three concrete reasons: (1) security — strings are used for class names, file paths, network connections, so if mutable, a reference passed to one method could be altered elsewhere; (2) thread-safety — immutable objects are inherently safe to share across threads without synchronization; (3) the String Constant Pool — since strings are heavily reused, the JVM interns literal strings in a pool to save memory; this is only safe *because* they can't change underneath you. `new String("x")` bypasses the pool and creates a new heap object; `.intern()` forces it back into the pool.

**Q5. What are the important Java 8+ features you actually use, and why do they matter for senior-level code?**
- **Streams API**: declarative data processing, but the senior-level nuance is knowing when *not* to use them (deeply nested/complex logic becomes unreadable; use plain loops for readability sometimes) and understanding they're often not faster for small collections due to overhead.
- **Optional**: to make "this might not have a value" explicit in the type system and kill `NullPointerException` misuse — but the anti-pattern is using `Optional` for fields/parameters instead of only return types.
- **Lambdas & functional interfaces**: reduce boilerplate for behavior-passing, foundational for Streams.
- **var (Java 10)**: local type inference for readability, not a replacement for typed clarity in APIs.
- **Records (Java 14+/16)**: immutable data carriers eliminating boilerplate getters/equals/hashCode — mention if the company's on a modern JDK.
- **Virtual Threads (Java 21, Project Loom)**: this is now a *very* common senior-level question — see Concurrency section.

**Q6. What is the difference between checked and unchecked exceptions, and what's your team's actual exception strategy?**
Checked exceptions (`IOException`, `SQLException`) are checked at compile time — you must handle or declare them; they represent recoverable conditions the caller should anticipate. Unchecked (`RuntimeException` and subclasses) represent programming errors (`NullPointerException`, `IllegalArgumentException`) that generally shouldn't be caught defensively everywhere. Senior-level opinion to have ready: many teams (and Spring itself) lean towards unchecked exceptions even for "expected" failures, because checked exceptions pollute method signatures and force either swallowing or wrapping — mention you design a small hierarchy of unchecked domain exceptions with a global exception handler (`@ControllerAdvice` in Spring) rather than checked exceptions bubbling through layers.

---

## 2. Collections Framework

**Q7. How does `HashMap` work internally? (Very common — expect deep follow-ups)**
Backed by an array of buckets (`Node<K,V>[] table`). `hashCode()` of the key is passed through a supplemental hash-spreading function (to reduce collisions from poor hash implementations), then masked against `table.length - 1` to get the bucket index. Each bucket is a linked list of entries; since Java 8, if a bucket's chain exceeds 8 entries (`TREEIFY_THRESHOLD`) *and* the table has ≥64 buckets, it's converted to a red-black tree for O(log n) worst-case lookup instead of O(n). Default load factor is 0.75 — when `size > capacity * loadFactor`, the table resizes (doubles) and rehashes everything, which is O(n) and why pre-sizing a `HashMap` when you know approximate size matters for hot paths.

**Q8. `ConcurrentHashMap` vs `Collections.synchronizedMap` vs `Hashtable` — when do you use which?**
- `Hashtable`: legacy, synchronizes every method on the whole object — effectively serializes all access, rarely used today.
- `synchronizedMap`: wraps a map with synchronized methods on a single lock — same bottleneck, but you can wrap any `Map` implementation; still need external synchronization for compound operations (check-then-act) and manual synchronization when iterating.
- `ConcurrentHashMap`: since Java 8, uses CAS (compare-and-swap) operations and synchronizes at the bucket/node level (not the whole map), giving much higher throughput under contention. It doesn't allow null keys/values (deliberately — to avoid ambiguity between "no mapping" and "mapped to null" in concurrent reads). Also provides atomic compound operations like `computeIfAbsent`, `merge` — always prefer these over manual get-check-put in concurrent code.

**Q9. `ArrayList` vs `LinkedList` — and why do interviewers say "just use ArrayList by default"?**
`ArrayList` is backed by a dynamic array — O(1) random access, O(n) worst-case insert/delete (due to shifting), amortized O(1) append. `LinkedList` is a doubly-linked list — O(1) insert/delete *if you already have the node reference/iterator*, but O(n) to get to that point via index, and significantly worse cache locality (array elements are contiguous in memory; linked list nodes are scattered, causing more cache misses). In practice, `ArrayList` outperforms `LinkedList` in almost all real workloads, even ones that "sound like" they need insert/delete in the middle, because array copying is cheap (System.arraycopy is a highly optimized intrinsic) and cache locality dominates. Bring this nuance up — it shows you understand hardware-level performance, not just Big-O.

**Q10. What's the difference between `Comparable` and `Comparator`?**
`Comparable` (`compareTo`) defines a class's single "natural ordering," implemented by the class itself. `Comparator` (`compare`) is an external, pluggable strategy for ordering — you can define multiple comparators for the same class (by name, by date, by priority) without touching the class itself, and can chain them with `Comparator.comparing(...).thenComparing(...)`.

**Q11. `fail-fast` vs `fail-safe` iterators?**
Fail-fast iterators (`ArrayList`, `HashMap`) throw `ConcurrentModificationException` if the collection is structurally modified while iterating (detected via a `modCount` check) — this is a best-effort detection mechanism, not a guarantee. Fail-safe iterators (`CopyOnWriteArrayList`, `ConcurrentHashMap`) iterate over a snapshot or use weakly-consistent traversal, so they don't throw, but you might not see the most recent modifications during that iteration.

---

## 3. Multithreading & Concurrency (Heavy weight at senior level)

**Q12. Explain the Java Memory Model (JMM) and the `volatile` keyword.**
The JMM defines when writes by one thread become visible to reads by another. Modern CPUs and compilers reorder instructions and cache values in registers/CPU caches for performance — without synchronization, another thread might never see your update, or see it out of order. `volatile` gives you: (1) **visibility** — every read of a volatile variable goes to main memory, every write flushes to main memory immediately; (2) **ordering** — it establishes a happens-before relationship, preventing instruction reordering around it. What `volatile` does *not* give you: atomicity of compound operations (`count++` is read-modify-write, three separate operations — still a race condition even if `count` is volatile). For that you need `synchronized`, `AtomicInteger`, or higher-level concurrency utilities.

**Q13. `synchronized` vs `ReentrantLock` — when would you actually choose one over the other?**
`synchronized` is simpler, JVM-managed, and since Java 6 has been heavily optimized (biased locking historically, now mostly lightweight/adaptive locking) — for most cases it's fast enough and less error-prone (can't forget to release it; released automatically on exception). `ReentrantLock` gives you: `tryLock()` with timeout (avoid deadlock by giving up instead of blocking forever), interruptible lock acquisition, fairness policies (FIFO ordering of waiting threads), and multiple `Condition` objects per lock (vs one implicit condition with `wait/notify`). Senior answer: default to `synchronized` for simplicity; reach for `ReentrantLock` when you specifically need tryLock/fairness/interruptibility.

**Q14. Explain the `Executor` framework and how you'd choose a thread pool type in production.**
`Executors.newFixedThreadPool` — fixed pool size, unbounded queue — the classic production gotcha: if tasks pile up faster than they complete, the queue grows unbounded and you OOM instead of getting backpressure. `newCachedThreadPool` — unbounded threads, dangerous under load spikes (thread-per-task, can exhaust resources). `newSingleThreadExecutor` — serializes tasks. At senior level, the "correct" production answer is: build your own `ThreadPoolExecutor` explicitly with a **bounded** `LinkedBlockingQueue` or `ArrayBlockingQueue` and a sane `RejectedExecutionHandler` (e.g., `CallerRunsPolicy` for backpressure), rather than relying on the `Executors` factory defaults — this is literally flagged by static analysis tools (SonarQube/ErrorProne) in most product companies because of the unbounded-queue OOM risk.

**Q15. What are Java 21 Virtual Threads (Project Loom), and why do they matter?**
Traditional platform threads map 1:1 to OS threads — expensive to create (~1MB stack each) and context-switch, so we've historically capped pools at a few hundred threads and relied on async/reactive programming (CompletableFuture, reactive streams, Netty-style event loops) to scale I/O-bound workloads without OS thread exhaustion. Virtual threads are lightweight threads managed by the JVM, multiplexed onto a small number of platform "carrier" threads — you can spin up *millions* of them. When a virtual thread blocks on I/O, the JVM unmounts it from the carrier thread (doesn't block an OS thread), letting another virtual thread run. This means you can write simple blocking-style code (easier to read/debug than reactive chains) and still get massive concurrency for I/O-bound workloads — a big deal for high-throughput web services. Caveat to mention: virtual threads don't help CPU-bound work, and `synchronized` blocks historically pinned virtual threads to their carrier (largely fixed in later JDK updates) — showing awareness of this nuance is a strong signal.

**Q16. `CompletableFuture` — explain chaining and why `thenApply` vs `thenApplyAsync` matters.**
`CompletableFuture` supports non-blocking composition of async operations. `thenApply(fn)` runs the continuation on whichever thread completed the previous stage (could be the calling thread if already complete, or the worker thread that finished the async task) — this can silently run your continuation on a thread you didn't intend (e.g., blocking a critical I/O thread pool with CPU work). `thenApplyAsync(fn)` (no executor arg) submits the continuation to the common `ForkJoinPool`; `thenApplyAsync(fn, executor)` lets you control exactly which pool runs it — in production code, always pass an explicit executor for anything non-trivial so you're not silently sharing the JVM's shared ForkJoinPool with unrelated parallel streams elsewhere in the app.

**Q17. How do you detect and avoid deadlocks?**
Classic deadlock: two threads acquire the same two locks in opposite order. Prevention strategies: (1) always acquire locks in a **consistent global order**; (2) use `tryLock(timeout)` instead of blocking indefinitely, and back off/retry on failure; (3) minimize the scope and number of locks held simultaneously; (4) avoid calling into unknown/external code while holding a lock. For detection in production: thread dumps (`jstack`) show `Found one Java-level deadlock` explicitly with the exact lock cycle; also mention you'd use APM tooling to catch elevated thread-blocked time before it becomes a full deadlock.

---

## 4. JVM Internals, Memory & GC (Signals real seniority)

**Q18. Walk through JVM memory areas.**
- **Heap**: object storage, divided into Young Gen (Eden + 2 Survivor spaces) and Old Gen. Shared across threads, GC target.
- **Metaspace** (replaced PermGen in Java 8): class metadata, now allocated from native memory instead of the heap, grows dynamically (with a configurable ceiling) — reduces `OutOfMemoryError: PermGen space` issues from before.
- **Stack**: per-thread, stores frames for method calls (local variables, partial results); `StackOverflowError` here.
- **PC Register & Native Method Stack**: per-thread bookkeeping.

**Q19. Explain Generational GC and why most objects "die young."**
The weak generational hypothesis: most objects become garbage very quickly (request-scoped objects, temporary calculations), and objects that survive a few collections tend to live a long time (caches, singletons, connection pools). So the heap is split: Young Gen is collected frequently and cheaply (Minor GC — most objects there die, so it's fast to reclaim), and objects that survive several minor GCs get **promoted** to Old Gen, which is collected less often but more expensively (Major/Full GC). This generational split is *why* GC in Java can be efficient despite the JVM not knowing object lifetimes ahead of time.

**Q20. Compare G1, ZGC, and Shenandoah — when would you pick each?**
- **G1 (default since Java 9)**: divides heap into regions, collects the regions with the most garbage first ("garbage-first"); good general-purpose balance of throughput and pause time; targets pause-time goals but isn't fully low-latency.
- **ZGC**: designed for very large heaps (multi-GB to TB) with sub-millisecond pause times regardless of heap size, using colored pointers and load barriers — pick this for latency-critical services with huge heaps (e.g., in-memory caches, large-state stream processors).
- **Shenandoah**: similar low-pause goals to ZGC via concurrent compaction, developed by Red Hat — comparable use case to ZGC, choice often comes down to JDK vendor/version availability.
Senior framing: "pick G1 unless you have measured, specific pause-time SLA violations that profiling shows are GC-caused — don't prematurely optimize for ZGC without data."

**Q21. What causes an `OutOfMemoryError` in production, and how do you debug it live without restarting the service?**
Causes: memory leaks (objects unintentionally retained — e.g., listeners never unregistered, `static` collections growing unbounded, unclosed resources, ThreadLocal not cleaned up in pooled threads), undersized heap for the actual working set, or a spike in load creating too many live objects at once. Debugging approach: take a heap dump (`jmap -dump` or automatic via `-XX:+HeapDumpOnOutOfMemoryError`), analyze with Eclipse MAT or similar — look at the dominator tree / "leak suspects" report, which shows what's retaining the most memory and via what reference chain. Also check GC logs (`-Xlog:gc*`) for a rising "used after Full GC" baseline over time — a sawtooth that resets fully is healthy; a staircase pattern that never comes back down is the leak signature.

---

## 5. Spring / Spring Boot (Assume this is the framework at 90% of product companies)

**Q22. Explain the Spring IoC container and Dependency Injection — why does it actually matter beyond "less boilerplate"?**
IoC inverts control of object creation/wiring from your code to the container — you declare *what* you need (`@Autowired`), not *how* to construct it. The real payoff at senior level: it decouples components so they can be tested in isolation (mock the dependency, inject it), swapped without touching consumer code (different implementation per environment/profile), and lets the framework manage cross-cutting lifecycle (proxies for `@Transactional`, `@Cacheable`, AOP) that would otherwise require manual wrapping everywhere.

**Q23. Constructor injection vs field injection — what's your team's standard and why?**
Field injection (`@Autowired` on a field) is concise but: makes the class impossible to instantiate without Spring (can't easily unit test without reflection tricks), hides required dependencies (no compiler-enforced completeness), and allows circular dependencies to silently "work" via proxy tricks that constructor injection would catch at startup. Constructor injection makes dependencies explicit, enables `final` fields (immutability), fails fast at context startup if a circular dependency exists, and works cleanly with plain JUnit tests (`new MyService(mockDep)`). Senior/product-company standard: constructor injection always, enforced by lint rules (e.g., forbidding field-level `@Autowired`).

**Q24. Explain the difference between `@Component`, `@Service`, `@Repository`, `@Controller` — are they functionally different?**
All are meta-annotated with `@Component`, so functionally, Spring treats them identically for bean scanning/registration. The differences are semantic and behavioral extras: `@Repository` triggers Spring's exception translation (wraps JDBC/JPA vendor exceptions into Spring's unchecked `DataAccessException` hierarchy), `@Controller` is recognized by Spring MVC for request mapping, `@Service` is purely semantic (no special behavior) but signals business-logic layer to other engineers and to tools like architecture-fitness-function checkers.

**Q25. Explain Spring Bean scopes and a real bug caused by scope mismatch.**
Default is `singleton` (one instance per container). `prototype` creates a new instance per injection/lookup. Web-aware scopes: `request`, `session`. Classic bug: injecting a `prototype`-scoped or `request`-scoped bean directly into a `singleton` bean — the singleton is created once at startup, so it captures *one* instance of the prototype/request bean forever, defeating the purpose (e.g., a request-scoped "current user context" bean injected into a singleton service ends up stuck with the first request's user for the app's lifetime). Fix: inject an `ObjectProvider<T>` / scoped proxy (`@Scope(proxyMode = ScopedProxyMode.TARGET_CLASS)`) so the singleton gets a fresh instance lazily on each actual call.

**Q26. How does `@Transactional` actually work under the hood, and what are the classic gotchas?**
Spring creates a proxy (JDK dynamic proxy for interfaces, CGLIB subclass proxy for concrete classes) around your bean. Calls to `@Transactional` methods go through the proxy, which starts a transaction, invokes the real method, then commits/rolls back based on outcome. Gotchas to always mention (these are asked constantly):
1. **Self-invocation doesn't trigger the proxy** — calling a `@Transactional` method from another method *within the same class* bypasses the proxy entirely (it's a direct `this.method()` call, not going through the Spring-managed proxy), so no transaction starts.
2. **Only unchecked exceptions trigger rollback by default** — a checked exception won't roll back unless you specify `rollbackFor = Exception.class`.
3. **Private/final methods can't be proxied** — CGLIB can't override them, so `@Transactional` silently does nothing.
4. Propagation types matter — `REQUIRED` (default, join existing or create new) vs `REQUIRES_NEW` (suspend existing, always start fresh — useful for audit-logging that must persist even if the outer transaction rolls back).

**Q27. Explain the Spring Boot auto-configuration mechanism.**
Spring Boot scans `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (older versions: `spring.factories`) for `@Configuration` classes annotated `@AutoConfiguration`, each guarded by conditional annotations (`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`) — so a `DataSourceAutoConfiguration` only activates if a JDBC driver is on the classpath *and* you haven't already defined your own `DataSource` bean. This "convention over configuration with escape hatches" is the core Spring Boot philosophy — always describe it that way to show you understand *why*, not just the annotation names.

**Q28. How do you handle global exception handling and consistent API error responses?**
`@ControllerAdvice` + `@ExceptionHandler` methods to centralize mapping of exceptions to HTTP status + a consistent error body shape (error code, message, timestamp, trace id) — avoids scattering try/catch across every controller. Mention `ProblemDetail` (Spring 6+, RFC 7807) as the modern standard for structured error responses if the role is on a recent Spring version.

---

## 6. Microservices, System Design & Architecture (Senior differentiator)

**Q29. How do you handle distributed transactions across microservices (no more 2PC)?**
Two main patterns: **Saga pattern** — break the transaction into a sequence of local transactions, each publishing an event that triggers the next step; if a step fails, execute compensating transactions to undo prior steps (choreography via events, or orchestration via a central saga coordinator). **Outbox pattern** — to solve the "dual write" problem (writing to your DB and publishing an event must be atomic), write the event to an `outbox` table in the *same local transaction* as the business data change, then a separate process (CDC via Debezium, or a polling publisher) reads the outbox and publishes to Kafka/etc. asynchronously — guarantees at-least-once delivery without distributed transactions.

**Q30. How do you design for idempotency in a payment/order API?**
Client generates and sends an `Idempotency-Key` (UUID) with the request. Server stores a mapping of idempotency-key → result (in a dedicated table or Redis with TTL) *within the same transaction* as the business operation. On retry with the same key, the server short-circuits and returns the stored prior result rather than re-executing the operation — critical for network-retry safety (client times out but the write actually succeeded server-side, then retries).

**Q31. Explain the CAP theorem and how you'd apply it choosing a datastore.**
In a network partition (P — which *will* happen in distributed systems), you must choose between Consistency (every read gets the latest write, but may be unavailable/blocked during the partition) or Availability (every request gets a response, possibly stale). In practice it's more nuanced (PACELC extends this: even without a partition, there's a Latency vs Consistency trade-off). Application: use CP stores (traditional RDBMS, etcd, ZooKeeper) for things like leader election, financial ledgers, inventory counts where staleness causes real business bugs; use AP stores (Cassandra, DynamoDB in default mode) for things like user activity feeds, session data, product catalogs where a slightly stale read is an acceptable trade-off for uptime/latency.

**Q32. How do you design rate limiting for a public API?**
Algorithms: **Token Bucket** (tokens refill at a fixed rate, request consumes a token, allows short bursts up to bucket size — most commonly used, e.g., AWS/Stripe style), **Sliding Window Log/Counter** (more accurate but memory-heavier), **Fixed Window** (simplest, but has a boundary burst problem — 2x the limit possible right at the window edge). Implementation: for a single instance, an in-memory bucket per client key works; for a distributed system across multiple instances, you need a shared store (Redis with `INCR` + `EXPIRE`, or Redis Lua scripts for atomicity) so limits are enforced globally, not per-instance.

**Q33. Circuit Breaker pattern — why, and what are the three states?**
When a downstream service is failing/slow, continuing to call it (and waiting for timeouts) wastes threads/resources and can cascade the failure upstream (thread pool exhaustion in the calling service too). Circuit breaker (Resilience4j is the modern standard, replacing Netflix Hystrix which is in maintenance mode) states: **Closed** (normal, calls pass through, failures counted), **Open** (failure threshold exceeded, calls fail fast immediately without hitting the downstream — protects both services), **Half-Open** (after a wait duration, allow a limited number of trial calls through to check if the downstream recovered, then transition back to Closed or Open based on the result).

**Q34. How would you design a system to handle 10,000 requests/second on an order-processing service?**
Structure the answer top-down: (1) **Stateless service layer** horizontally scaled behind a load balancer so you can add instances. (2) **Async processing for non-critical-path work** — accept the order fast, push heavy work (email, analytics, invoice generation) to a message queue (Kafka/SQS) instead of doing it synchronously in the request. (3) **Caching** read-heavy data (product catalog, pricing) with Redis, with clear invalidation strategy. (4) **Database**: read replicas for read-heavy queries, connection pooling (HikariCP) sized correctly, consider sharding if a single DB can't handle write volume. (5) **Idempotency** and **rate limiting** at the edge. (6) Observability: metrics (latency percentiles, not just averages — p99 matters more than mean), distributed tracing (OpenTelemetry) across service boundaries, alerting on SLO burn rate. Always state assumptions and trade-offs out loud — interviewers grade the reasoning process, not a "correct" diagram.

---

## 7. Database, JPA & Hibernate

**Q35. Explain the N+1 select problem and how you fix it.**
Fetching a list of parent entities, then lazily accessing a child collection on each one inside a loop triggers one query for the parent list + N additional queries (one per parent) for children — instead of one combined query. Fixes: `JOIN FETCH` in JPQL to eagerly fetch the association in a single query, `@EntityGraph` to declare fetch plans per use case without changing the default mapping, or batch fetching (`@BatchSize` / `hibernate.default_batch_fetch_size`) to fetch children in batches of N instead of one at a time. Always mention: enable Hibernate SQL logging (`show-sql` + a tool like p6spy) in development to actually *catch* N+1 problems before they hit production — this is often what separates "knows the term" from "has actually fixed this."

**Q36. Explain Hibernate's first-level vs second-level cache.**
First-level cache is the `Session`/`EntityManager`-scoped cache — always on, not configurable off, guarantees that within one transaction, repeated `find()` calls for the same entity return the same in-memory object without hitting the DB again. Second-level cache is `SessionFactory`-scoped (shared across sessions), opt-in (needs a provider like Ehcache/Caffeine configured), used for read-mostly reference data (lookup tables, config) — and the senior-level caveat: second-level cache invalidation across multiple app instances is genuinely hard (each instance's cache needs to be told about writes from other instances), so many teams deliberately avoid it in favor of an external cache (Redis) they control explicitly.

**Q37. Explain database indexing trade-offs — when would you *not* add an index?**
Indexes speed up reads (`WHERE`, `JOIN`, `ORDER BY` on indexed columns) via structures like B-trees that avoid full table scans, but every index slows down writes (`INSERT`/`UPDATE`/`DELETE` must also update every index on the table) and consumes additional storage. Don't over-index a write-heavy table blindly; don't index low-cardinality columns (a boolean flag) where the index barely narrows results vs a scan; watch for redundant/overlapping composite indexes. Always profile with `EXPLAIN ANALYZE` before and after — guessing is not the senior answer.

**Q38. Optimistic vs Pessimistic locking — when do you use each?**
Optimistic locking (`@Version` column) assumes conflicts are rare: read data, do work, on write check the version hasn't changed since read — if it has, throw `OptimisticLockException` and let the caller retry. Good for low-contention, high-read scenarios (most web app updates). Pessimistic locking (`SELECT ... FOR UPDATE`) actually locks the row at read time, blocking other transactions until you commit/rollback — necessary for genuinely high-contention scenarios where retries would be constant (e.g., decrementing a limited inventory count under heavy concurrent demand), at the cost of reduced throughput and deadlock risk.

---

## 8. Design Patterns & Clean Code (Expect "design X" live coding too)

**Q39. Which design patterns do you actually use day-to-day (not textbook ones)?**
Be ready with concrete recent examples, not just names:
- **Strategy**: swapping payment providers/algorithms behind a common interface, selected at runtime (often via Spring's multiple-bean-injection + a `Map<String, Strategy>` keyed by type).
- **Builder**: for objects with many optional constructor params — or just use Java `record`/Lombok `@Builder` now.
- **Factory / Abstract Factory**: creating different implementations based on config/environment without callers knowing concrete types.
- **Decorator**: Spring's own proxies (AOP, `@Transactional`) are a live example of this pattern in the framework you use daily — good answer to show you connect patterns to the framework's internals, not just GoF book examples.
- **Observer**: Spring's `ApplicationEventPublisher` / `@EventListener` for decoupled in-process pub-sub.
- **Circuit Breaker / Retry / Bulkhead**: from the resilience patterns above — increasingly, interviewers count these as "design patterns" too at senior microservices roles.

**Q40. SOLID principles — give a real violation you've fixed, not the definition.**
Have one real story ready, e.g.: "We had an `OrderProcessor` class whose `processOrder` method had a giant `if/else` chain branching on order type to decide tax calculation, shipping calculation, and notification logic all inline — violated Single Responsibility (one class doing three unrelated jobs) and Open/Closed (adding a new order type meant editing this method, risking regressions in existing branches). Refactored to a `Strategy` per concern injected via Spring, keyed by order type, so adding a new order type meant adding a new class, not touching existing ones." — This kind of before/after story is what actually gets rated highly; reciting the five letters is not.

---

## 9. Testing (Senior roles are graded on this heavily)

**Q41. Unit vs Integration vs Contract tests — what's your team's testing pyramid look like?**
Unit tests: isolate one class, mock all collaborators (JUnit 5 + Mockito), fast, majority of your test suite. Integration tests: verify a slice actually works together — e.g., `@SpringBootTest` with `Testcontainers` spinning up a real Postgres/Kafka in Docker instead of mocking the DB, catching real SQL/serialization issues mocks would hide. Contract tests (Pact or similar): verify a service's API still satisfies what its consumers expect, *without* needing to spin up the consumer — critical in microservices to avoid breaking other teams' services without knowing until production. Senior answer emphasizes the pyramid shape: many fast unit tests, fewer integration tests, still fewer end-to-end tests — and explicitly avoiding an "ice cream cone" anti-pattern (mostly slow E2E tests, few unit tests) that's common in less mature teams.

**Q42. How do you test a `@Transactional` method or something using `Clock.now()`?**
For transactional logic in Spring tests, `@SpringBootTest` + `@Transactional` on the test itself will auto-rollback after each test — good for state isolation, but be aware it can *mask* real transactional bugs (e.g., self-invocation issues) if you're not careful, since the test transaction can hide real proxy behavior. For time-dependent code, never call `Instant.now()`/`LocalDateTime.now()` directly in business logic — inject a `Clock` bean (`Clock.systemUTC()` in production config, `Clock.fixed(...)` in tests) so tests are deterministic instead of flaky based on real wall-clock time.

---

## 10. Senior-Level Behavioral / Leadership Questions (Product companies weight this heavily)

These use STAR (Situation, Task, Action, Result) — prepare 4-5 real stories that can flex to cover multiple questions below.

**Q43. "Tell me about a time you disagreed with a technical decision made by your team/manager."**
What they're scoring: do you push back with data/reasoning, and can you disagree-and-commit gracefully if overruled — not "were you right." Structure: describe the specific technical disagreement, how you raised it (data, prototype, risk analysis — not just opinion), what the outcome was, and how you behaved if the decision went against you.

**Q44. "Describe a production incident you handled — walk me through it."**
Score criteria: calm methodical debugging (not panic), clear communication during the incident (stakeholders, status updates), root cause analysis depth (not just "restarted the pod"), and concrete follow-up prevention (a specific code/process/monitoring change, not just "we'll be more careful"). Always end with the blameless postmortem angle if your org does them — shows engineering maturity.

**Q45. "How do you mentor junior engineers / handle code review disagreements?"**
Senior signal: describe *how* you give feedback (specific, tied to a principle/reason, not just "I don't like this"), how you pick your battles (not blocking a PR over pure style preference vs a real correctness/security issue), and a concrete example of growing someone's skill over time, not just fixing their code for them.

**Q46. "How do you approach a large legacy codebase with no tests, when asked to add a feature?"**
Strong answer: don't try to test/refactor the whole thing first (unrealistic, risky). Add characterization tests around the specific area you're touching (tests that document current behavior, even if it's not "ideal" behavior) to give yourself a safety net, then make the smallest possible change, then incrementally widen test coverage as you touch more of the code over time (boy scout rule) rather than a big-bang rewrite.

**Q47. "How do you decide between paying down technical debt vs shipping features?"**
Senior/staff-level answer avoids absolutism in both directions. Frame it as: technical debt is a legitimate trade-off decision, not automatically "bad" — sometimes shipping fast with acknowledged debt is the right call, as long as it's a *conscious* decision (documented, tracked, e.g., a ticket/backlog item with an owner), not silent accumulation. Tie debt paydown to concrete cost: is it slowing down feature velocity measurably, causing repeated incidents, or blocking a specific upcoming initiative — use that as the business case to prioritize it, rather than "clean code" as an abstract goal.

---

## 11. Rapid-Fire Round (Common warm-up / screening questions — know these cold)

| Question | One-line answer to anchor a fuller response |
|---|---|
| Why is `String[]` args in `main` an array not varargs historically? | Predates varargs (Java 5); kept for backward compatibility, though `String... args` compiles identically now. |
| Can you override a `static` method? | No — static methods are resolved at compile time (method hiding, not overriding); calling via a subclass reference still uses the declared type's static method. |
| What is the diamond problem, and how does Java 8 handle it for default methods? | Java requires the implementing class to explicitly override the method and resolve the conflict if two interfaces provide the same default method signature — compiler forces a decision rather than guessing. |
| Difference between `final`, `finally`, `finalize`? | `final` = immutability/no-override/no-reassignment; `finally` = guaranteed cleanup block; `finalize` = deprecated GC hook, don't use it — try-with-resources/`AutoCloseable` instead. |
| What's a memory leak in Java, if GC is automatic? | Objects still reachable via a live reference chain (static collections, listeners, caches) that you logically don't need anymore — GC can't collect what's still reachable. |
| Why prefer composition over inheritance? | Avoids fragile base class problems (subclass breaks when superclass internals change) and avoids deep, rigid class hierarchies; favors flexible runtime behavior swapping. |
| What does `transient` do? | Excludes a field from default Java serialization. |
| Why use `StringBuilder` over `String` concatenation in a loop? | `String` is immutable — each `+=` creates a new object; `StringBuilder` mutates an internal buffer, avoiding O(n²) garbage generation in loops. |

---

## 12. Tricky Code / "Predict the Output" Questions

These are the traps interviewers use to check if you actually understand the runtime, not just the syntax.

**Q48. What does this print?**
```java
Integer a = 127, b = 127;
Integer c = 128, d = 128;
System.out.println(a == b);
System.out.println(c == d);
```
**Answer: `true`, then `false`.** Java caches boxed `Integer` values from -128 to 127 (`Integer.valueOf` uses `IntegerCache`) — autoboxing within that range returns the same cached object, so `==` (reference comparison) happens to work. Outside that range, each autoboxing creates a new `Integer` object, so `==` compares different references and fails — a classic bug when someone "tested" `==` on small numbers and shipped it, then it broke in production on larger values. Always use `.equals()` (or `Objects.equals`) for boxed type comparison, never `==`.

**Q49. What happens here?**
```java
public class Test {
    public static void main(String[] args) {
        try {
            System.out.println("try");
            return;
        } finally {
            System.out.println("finally");
        }
    }
}
```
**Answer: prints "try" then "finally", then returns.** `finally` always executes even if `try` hits a `return` — the return value/control transfer is *paused* until `finally` completes. Follow-up trap: if `finally` *also* contains a `return` or throws, it silently swallows/overrides whatever the `try` block was doing (including swallowing an exception!) — this is a real anti-pattern to flag if you see it in review: never put a `return` inside `finally`.

**Q50. What's the output, and why is it a common NPE trap?**
```java
Boolean b = null;
boolean result = true ? b : false;
```
**Answer: throws `NullPointerException`.** The ternary operator's result type is inferred at compile time; because one branch is `boolean` (primitive) and the other is `Boolean` (wrapper), the compiler unifies the type to `boolean` and auto-*un*boxes the `Boolean` branch — even though at runtime that branch isn't even the one "selected" logically, Java still needs a consistent unboxing conversion path, and unboxing `null` throws NPE. This bites people who assume the ternary "short circuits" and only evaluates/converts the taken branch — it doesn't, for type-unification purposes.

**Q51. Static initialization order — what prints?**
```java
class A {
    static { System.out.println("A static"); }
    A() { System.out.println("A constructor"); }
}
class B extends A {
    static { System.out.println("B static"); }
    B() { System.out.println("B constructor"); }
}
public class Main {
    public static void main(String[] args) {
        new B();
    }
}
```
**Answer:** `A static`, `B static`, `A constructor`, `B constructor`. Static blocks run once, in parent-then-child order, at class-loading time (before any instance is created). Instance constructors also run parent-first (implicit `super()`), but *after* all static init is already done — this ordering question is a good proxy for whether someone actually understands class loading vs object construction as two separate phases.

**Q52. Why does this loop sometimes never terminate (in a multithreaded context) even though `stop` is clearly set to `true` elsewhere?**
```java
class Worker extends Thread {
    private boolean stop = false;
    public void run() {
        while (!stop) { /* work */ }
    }
    public void setStop() { stop = true; }
}
```
**Answer:** classic visibility bug — `stop` isn't `volatile`, so the JVM/JIT is free to cache its value in a CPU register for the running thread and never re-read main memory; the writing thread's update may never become visible to the worker thread, so the loop can spin forever (in practice, JIT optimization often literally hoists the read out of the loop). Fix: mark `stop` as `volatile` (sufficient here since it's a simple flag, not a compound operation) — this is the textbook example for *why* `volatile`'s visibility guarantee exists.

**Q53. What's tricky about this generics code?**
```java
List<String> strings = new ArrayList<>();
List<Object> objects = strings; // compile error?
```
**Answer:** this is a compile error — `List<String>` is *not* a subtype of `List<Object>` even though `String` is a subtype of `Object` (generics are invariant in Java, unlike arrays). This is intentional: if it were allowed, you could add an `Integer` into the `List<Object>` reference and silently corrupt the underlying `List<String>` at runtime. This is *why* wildcards (`? extends`, `? super`) exist — to allow controlled variance (PECS: Producer Extends, Consumer Super) without breaking type safety.

**Q54. Overload resolution trap — which method gets called?**
```java
void process(int x) { System.out.println("int"); }
void process(long x) { System.out.println("long"); }
void process(Integer x) { System.out.println("Integer"); }
void process(Object x) { System.out.println("Object"); }
process(5);
```
**Answer: "int"**. Java's overload resolution prefers the most specific match *without* any conversion first — an exact primitive match beats widening (`long`), which beats autoboxing (`Integer`), which beats reference widening (`Object`). This ordering (exact match → widening → autoboxing → varargs) is a frequent "what does this print" trap and worth stating explicitly if asked.

---

## 13. Scenario-Based / Real-World Problem Questions

These simulate on-the-job situations — interviewers are grading your debugging process and trade-off reasoning, not a single "correct" fact.

**Q55. "Our API's p99 latency suddenly jumped from 200ms to 4 seconds after last night's deploy — walk me through how you'd investigate, live, right now."**
Structure the answer as an actual triage sequence: (1) Check the deploy diff first — is it correlated in time with the spike (dashboards overlay deploy markers)? Roll back immediately if it's ambiguous and rollback is safe — mitigate first, diagnose after, in a live incident. (2) Check infra-level metrics: CPU, GC pause times (a bad GC config change or a memory leak causing more frequent Full GCs is a very common post-deploy latency cause), thread pool saturation, DB connection pool exhaustion. (3) Check downstream dependencies — did this deploy introduce a new synchronous call to a slow external service, or remove a cache? (4) Use distributed tracing (if available) to find which span in the request is actually slow — don't guess. (5) Once mitigated, do a proper root cause with a blameless writeup.

**Q56. "A customer reports the app becomes slower and slower over several days and needs a restart to recover — how do you find the leak without restarting the service?"**
Take a heap dump on the live process (`jmap -dump:live,format=b,file=heap.hprof <pid>` — the `live` flag forces a GC first so you only capture actually-reachable objects, cutting noise). Load it into Eclipse MAT, run the "Leak Suspects" report, which builds a dominator tree showing what's retaining the most memory and the exact reference chain keeping it alive. Cross-reference with GC logs over the multi-day window — a rising "used memory after Full GC" baseline (staircase, not sawtooth) confirms a real leak vs normal churn. Common root causes to check first: unbounded static caches/collections, listeners/callbacks registered but never removed, `ThreadLocal` values not cleared in a pooled-thread environment (each pooled thread lives forever, so ThreadLocal state silently accumulates across "unrelated" requests).

**Q57. "You need to add a NOT NULL column to a table with 500 million rows in production, with zero downtime. How?"**
Never do a single blocking `ALTER TABLE ... ADD COLUMN NOT NULL DEFAULT x` on a huge table in one shot — on many RDBMS engines this rewrites the entire table and locks it for the duration. Multi-step, expand-and-contract approach: (1) Add the column as **nullable** first (fast, metadata-only on most modern DB engines). (2) Backfill the column in small batches in the background (chunked updates with a delay between batches to avoid replication lag / lock contention), while the application is updated to *write* the new column value on every new/updated row going forward. (3) Once backfill is confirmed complete, add a `NOT NULL` constraint (or a `CHECK` constraint validated in a separate, non-blocking step if the engine supports it, e.g., Postgres's `NOT VALID` then `VALIDATE CONSTRAINT`). This "expand/contract" migration pattern is the standard senior-level answer for any zero-downtime schema change.

**Q58. "Two instances of your service both pick up the same scheduled job at the same time and process it twice — how do you prevent this?"**
This is a distributed locking problem. Options depending on infra already in place: (1) A distributed lock via Redis (`SET key value NX PX ttl` — atomic set-if-not-exists with expiry) so only one instance acquires the lock and runs the job; release/expire it after. (2) A DB-based lock (a `SELECT ... FOR UPDATE SKIP LOCKED` row, or a dedicated "job_locks" table with a unique constraint on job id) — the instance that successfully inserts/locks the row wins. (3) If using a scheduler library (Quartz with JDBC job store, ShedLock for Spring), use its built-in cluster-safe locking rather than hand-rolling — mention ShedLock by name if the role uses Spring, it's the standard tool for exactly this problem.

**Q59. "A background reconciliation job occasionally causes duplicate charges to customers — how do you make it safe?"**
This is an idempotency problem: ensure the charge operation is idempotent by design — before charging, check/insert an idempotency record (charge attempt ID tied to the business transaction, e.g., order ID + charge type) in the *same database transaction* as the actual charge-side-effect record, with a unique constraint preventing a second insert for the same key. If the job retries (crash mid-run, network timeout to payment gateway with an ambiguous response), it re-checks that record first and skips if already processed — rather than relying on "the job shouldn't run twice" as a promise, since in distributed systems it eventually will.

**Q60. "You inherit a service where a specific customer's requests intermittently return another customer's data — a live security bug. How do you debug and what's the likely root cause?"**
This pattern screams **shared mutable state across requests** — most classically, a `static` field, a singleton-scoped bean holding per-request data (see the earlier bean-scope-mismatch question), or a `ThreadLocal` that isn't cleared at the end of a request and gets reused by the thread pool for the *next* unrelated request that happens to land on the same pooled thread. Debug approach: check for any `static` or singleton-scoped fields that get written per-request; check `ThreadLocal` usage for a matching `.remove()` in a `finally`/request-completion hook; check any caching layer keyed incorrectly (e.g., caching by a resource ID but forgetting to include the tenant/customer ID in the cache key — a very common multi-tenant SaaS bug). Given it's a live security/data-leak issue, treat it with incident-level urgency: this is a "stop the bleeding first" scenario, not a leisurely code review.

**Q61. "Your team needs to roll out a breaking API change, but you have external clients you don't control who call it. How do you do this safely?"**
API versioning strategy: introduce the new behavior as a new version (URI versioning `/v2/...`, or a header-based version) rather than mutating the existing contract in place; keep the old version running with a clear, communicated deprecation timeline; ideally add usage-monitoring/telemetry on the old endpoint so you know when it's actually safe to sunset it (real usage data, not just "we announced it 3 months ago"). For internal-only breaking changes to a shared library/service, prefer additive changes (new optional field defaulting to backward-compatible behavior) over a breaking change when possible — the senior instinct interviewers want to see is defaulting to backward compatibility and staged rollout over "just ship the breaking change and tell people."

**Q62. "You're asked to add a feature but doing it 'properly' would take 3 weeks; your manager wants it in 3 days. How do you handle this conversation?"**
This is testing communication/negotiation skill, not just technical judgment. Strong answer: don't silently cut corners, and don't just refuse — make the trade-off explicit and visible. Propose the fast version with a clearly scoped list of what's being deferred (e.g., "no automated tests yet, hardcoded config instead of a proper admin UI, no handling for X edge case") as a tracked follow-up ticket with an owner and rough timeline, so it's a *conscious, visible* decision the manager/product owner signs off on — not silent technical debt that surprises the team later. If the fast version has a genuine risk (data integrity, security), say so plainly and let the business make an informed call rather than unilaterally deciding either way yourself.

---


