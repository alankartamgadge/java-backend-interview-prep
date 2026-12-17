# Interview Preparation Gameplan

**Target:** Java Backend SDE-2 / Senior Engineer (P3), 5+ YOE — Arrise-style coding rounds plus the payments / security evaluation in `Notes/Interview/Interview_Evaluation_Topics.txt`.

**Default length:** 6 weeks, ~3 h on weekdays, ~5 h on weekends. A 2-week crash version is at the end.

---

## 1. What this repo already gives you

| Track | Where | What's there |
|---|---|---|
| DSA practice | `DSA/<Pattern>/` | 11 patterns, 101 problems, each with `notes/` + runnable Java |
| DSA revision | `Notes/DSA_CheatSheets/` | 7 deep cheat sheets (start with `DSA_Master_Cheat_Sheet.md`) |
| Concurrency | `MultithreadingConcurrency/` | 10 notes (`notes/01`–`10`) + ~25 demos in `Multithreading/` |
| Design patterns | `DesignPatterns/` | 13 patterns, all payment / wallet themed |
| SOLID | `SolidPrinciples/` | 5 principles in code + `solid_principles_easy_reference.md` |
| Streams / FP | `StreamsAndFunctionalInterfaces/` | 4 stream practice files + Function / Predicate / Consumer / Supplier |
| Resilience | `ResiliencePatterns/` | LRU cache, retry, circuit breaker, idempotency, rate limiter (2 variants) |
| System design (layers) | `Notes/SystemDesign/00`–`11` | Full platform blueprint: gateway, auth, DB, comms, security, observability, testing, CI/CD |
| System design (interview) | `Notes/SystemDesign/Interview_Problems/` | Approach framework, CAP, SQL vs NoSQL, caching, queues, URL shortener, rate limiter, chat, feed, payment / wallet |
| Interview theory | `Notes/Interview/Java_Backend_Interview_Question_Bank.md` | 30 sections, incl. follow-up chains (§23–25), depth rule (§27), priority tiers (§28) |
| Target maps | `Notes/Interview/Arrise_SDE2_Prep.md`, `Interview_Evaluation_Topics.txt` | 120-topic Arrise map, known Arrise coding questions, evaluation areas |

## 2. Gaps vs. the target interviews

Fill these as part of the weekly plan (each one is scheduled below).

| # | Gap | Why it matters |
|---|---|---|
| G1 | Arrise coding questions with no solution yet: Sort 0/1/2, Reverse Linked List in K Groups, Max Vowels in Substring of Length K, Generate All Subsequences, Subsets, Next Greater Element II (circular), Recursive Directory Deletion | Marked Very High / High in `Arrise_SDE2_Prep.md` |
| G2 | No `Backtracking` or `Greedy` folder in `DSA/` (Recursion was removed in `STRUCTURE.md`) | Arrise lists backtracking as Very High |
| G3 | Spring Boot has no notes or code, only Question Bank §5 | Tier 1 in the Question Bank, first area in the evaluation list |
| G4 | JVM / GC only in Question Bank §10 | Tier 2, plus heap dump vs thread dump debugging |
| G5 | Payments domain (authorize → capture → settle → refund / chargeback, tokenization, PCI-DSS, digital wallets) barely covered | A whole evaluation area and a "strong hire" signal |
| G6 | Security & crypto (symmetric vs asymmetric, hashing, TLS / mTLS, JWT vs JWE, key rotation, HSM) only lightly in `07_Security_Multitenancy.md` | A whole evaluation area |
| G7 | LLD exercises not written: Token Service, Cache Manager, Payment Routing Engine | Named design exercises in the evaluation list |
| G8 | No hands-on SQL (window functions, Nth highest salary, duplicates, top-N per group) | SQL proficiency is evaluated directly |
| G9 | No behavioural / project deep-dive stories | Question Bank §18, "project connection" in the depth rule |
| G10 | Iterative pre/in/post-order traversals and general binary-tree LCA missing (only `LowestCommonAncestorBST`) | "Binary tree traversal" and "LCA" are High on the Arrise list |

**Stale reference:** `Java_Concurrency_Roadmap.md` mentions `Demo*.java` files that don't exist. Use this mapping instead:

| Roadmap name | Actual file in `MultithreadingConcurrency/Multithreading/` |
|---|---|
| `DemoSynchronizedCounter` | `ThreadSafeCounterDemo.java`, `AtomicCounterDemo.java` |
| `DemoExecutorService` | `../ExecutorServiceCompleteDemo.java`, `CustomThreadPoolDemo.java` |
| `DemoCompletableFuture` | `../CompletableFutureCompleteDemo.java`, `CompletableFutureDemo.java`, `ScatterGatherDemo.java` |
| `DemoDeadlock` | `DeadlockDemo.java`, `DeadlockPreventionDemo.java`, `TryLockExample.java` |
| `DemoProducerConsumer` | `ProducerConsumerDemo.java`, `WaitNotifyDemo.java` |
| `DemoVolatileVisibility` | none — write one (G-extra) |

## 3. Study rules

1. **Tier 1 before Tier 2; skip Tier 3** (Question Bank §28).
2. **Depth rule** for every theory topic (§27): what → how → why → edge case → comparison → code → concurrency / performance → real scenario → your project → tricky follow-up.
3. **DSA loop:** read `*_Common_Patterns.md` → solve `Problem_01…` → run the Java → **re-code from blank 2 days later**. A problem only counts as done when you can re-code it in under 20 minutes and state the complexity.
4. **Say it aloud.** Every note has a "say this aloud" script; speak it, don't just read it.
5. **Track it.** Tick the checkboxes in this file; log misses in a "mistakes" section at the bottom.

## 4. Daily template

**Weekdays (~3 h)**

| Block | Time | Content |
|---|---|---|
| A — DSA | 75 min | 2 new problems from the week's patterns + 1 re-code from 2 days ago |
| B — Theory | 60 min | The week's theory track (notes + Question Bank section) |
| C — Speak | 30–45 min | 5 random Question Bank questions aloud + 1 concurrency coding drill (rotate) |

**Weekends (~5 h)**

- Saturday: timed DSA mock (2 problems, 45 min) + gap-filling (write the missing files for that week).
- Sunday: one system design or LLD mock (45–60 min, record yourself) + weekly review: re-read cheat sheets, update the mistakes log.

---

## 5. Six-week plan

### Week 1 — Core Java, Collections, Streams | DSA: Arrays/Hashing, Two Pointers, Sliding Window

**DSA**
- [ ] `DSA/ArraysHashing/` (8 problems + Merge Intervals, Max Log Overlap, Max Peak Distance)
- [ ] `DSA/TwoPointers/` (10 problems)
- [ ] `DSA/SlidingWindow/` (12 problems)
- [ ] **G1:** add `TwoPointers/SortColors.java` (Dutch National Flag) and `SlidingWindow/MaxVowelsInSubstring.java`
- [ ] Revise `Notes/DSA_CheatSheets/Two_Pointers_and_Sliding_Window.md`, `HashMap_Stack_Monotonic_Stack.md` (hashing half)

**Theory**
- [ ] Question Bank §1 Core Java, §2 Collections, §3 Java 8–17+
- [ ] HashMap follow-up chain (§23, all 8 levels) — be able to whiteboard buckets, treeification, resize
- [ ] `StreamsAndFunctionalInterfaces/` — rewrite `StreamPractice*.java` exercises from blank (groupingBy, partitioningBy, flatMap, reduce, toMap with merge)
- [ ] `SolidPrinciples/solid_principles_easy_reference.md` + run each `*Main.java`
- [ ] Arrise map §1 items 1–8, 21, 23, 25 (memory model, HashMap, String pool, exceptions, Java 8–21, type erasure)

**End-of-week check:** 3Sum, Longest Substring Without Repeating, Sliding Window Maximum each under 20 min; explain HashMap end to end in 3 minutes.

### Week 2 — Concurrency (deep) | DSA: Binary Search, Stack, Linked List

**DSA**
- [ ] `DSA/BinarySearch/` (10) — focus: rotated array, answer-space search (Koko, Ship Packages)
- [ ] `DSA/Stack/` (8) — focus: monotonic stack
- [ ] `DSA/LinkedList/` (9)
- [ ] **G1:** add `Stack/NextGreaterElementII.java` (circular, iterate `2n` with `i % n`) and `LinkedList/ReverseKGroup.java`
- [ ] Revise `BinarySearch_LinkedList_Heap.md`, `Fast_and_Slow_Pointers.md`

**Theory** — follow `MultithreadingConcurrency/notes/01` → `10`, running the mapped demo after each note
- [ ] 01–02 threads, Runnable / Callable
- [ ] 03 synchronized & locks → `ReentrantLockDemo`, `TryLockExample`, `SharedResourceDemo`
- [ ] 04 volatile / happens-before → write a small volatile visibility demo
- [ ] 05 ConcurrentHashMap → `ThreadSafeCache`
- [ ] 06 ExecutorService → `ExecutorServiceCompleteDemo`, `CustomThreadPoolDemo` (pool sizing, rejection policies)
- [ ] 07 CompletableFuture → `CompletableFutureCompleteDemo`, `ScatterGatherDemo` (timeouts, `exceptionally`, custom executor)
- [ ] 08 deadlock → `DeadlockDemo`, `DeadlockPreventionDemo`
- [ ] 09 producer–consumer → `ProducerConsumerDemo`, `WaitNotifyDemo`
- [ ] Synchronizers: `CountDownLatchDemo`, `CyclicBarrierDemo`, `SemaphoreDemo`, `LatchTimeoutDemo`
- [ ] Question Bank §4, §16, §24 (CompletableFuture chain), §25 (concurrency chain); notes `10_Interview_Questions_Bank.md`
- [ ] Arrise map §2 (items 26–50): virtual threads, StampedLock, ForkJoin work stealing, ThreadLocal leaks

**Coding drills (must write from blank, ~15 min each):** odd/even with 2 threads (`OddEvenDemo`), print 1..N with K threads, deadlock + fix, producer–consumer with `BlockingQueue` and with `wait/notify`, thread-safe counter 3 ways, simple rate limiter, thread-safe LRU cache.

**End-of-week check:** pass every item in the "Self-check before interviews" list in `Java_Concurrency_Roadmap.md`.

### Week 3 — Spring Boot, REST, SQL & Databases | DSA: Trees, Heap, Backtracking

**DSA**
- [ ] `DSA/Trees/` (10)
- [ ] **G10:** add iterative pre/in/post-order traversals and `LowestCommonAncestorBinaryTree.java`
- [ ] `DSA/Heap/` (8 + `Pattern_Master_Heap_Top_K_Patterns.md`)
- [ ] **G2 / G1:** create `DSA/Backtracking/` with Subsets, Generate All Subsequences, Permutations, Combination Sum, Word Search, N-Queens (in that order)
- [ ] Revise `Trees_Recursion_Backtracking.md`

**Theory**
- [ ] **G3 Spring:** Question Bank §5 end to end. Must-explain list: DI & bean lifecycle / scopes, auto-configuration (`spring.factories` / `AutoConfiguration.imports`, `@Conditional*`), AOP proxies (JDK vs CGLIB), `@Transactional` (self-invocation, public-only, propagation REQUIRED vs REQUIRES_NEW, isolation, rollback rules), `@TransactionalEventListener`, validation + `@ControllerAdvice`, profiles, Actuator
- [ ] Write 1-page notes for Spring in `Notes/Interview/Spring_Boot_Notes.md` using the depth rule
- [ ] Question Bank §6 REST / gRPC / API design; `Notes/SystemDesign/04_Backend_API_Architecture.md`
- [ ] Question Bank §9 SQL; `Notes/SystemDesign/05_Database_Persistence.md` (indexes, isolation, locking, N+1, Liquibase / Flyway, expand / contract migrations)
- [ ] **G8:** write and run 10 SQL queries: 2nd / Nth highest salary, duplicates, top-N per group (`ROW_NUMBER`), running total, `LAG/LEAD`, employees earning more than manager, anti-join, `GROUP BY ... HAVING`, gaps in sequence, pivot

**End-of-week check:** explain why `@Transactional` on a private / self-invoked method doesn't work; fix an N+1 two ways; read an `EXPLAIN` plan.

### Week 4 — Microservices, Kafka, Caching, Resilience | DSA: Graphs, Intervals / Greedy

**DSA**
- [ ] `DSA/Graphs/` (10) — BFS / DFS on grids, topological sort, Dijkstra, union-find
- [ ] **G1:** add Recursive Directory Deletion (DFS with `java.io.File` / `Files.walk` in reverse order)
- [ ] Greedy set: Jump Game, Gas Station, Non-overlapping Intervals, Meeting Rooms II
- [ ] Revise `Graphs_DP_Intervals_LRU.md` (graphs + intervals sections)

**Theory**
- [ ] Question Bank §7 Microservices, §8 Kafka, §17 senior scenarios, §21 advanced distributed topics
- [ ] `Notes/SystemDesign/02_API_Gateway.md`, `06_Service_Communication.md`, `08_Observability_Reliability.md`
- [ ] `Interview_Problems/01`–`05` (building blocks, CAP, SQL vs NoSQL, caching, message queues)
- [ ] Kafka must-explain: partitions & ordering by key, consumer groups & rebalancing, ISR / `acks=all`, at-least-once vs exactly-once (idempotent producer + transactions), retry topics + DLQ, outbox pattern
- [ ] Redis must-explain: cache-aside, TTL + jitter, invalidation, stampede protection, distributed lock pitfalls (Redlock, fencing tokens)
- [ ] `ResiliencePatterns/` — re-implement each from blank in order: LRU → Retry (exponential backoff + jitter) → Idempotency → Token bucket + sliding window rate limiter → Circuit breaker (CLOSED / OPEN / HALF_OPEN)
- [ ] Saga (choreography vs orchestration), bulkhead, timeouts

**End-of-week check:** walk through "consumer crashed after DB write but before offset commit — what happens and how do you make it safe?"

### Week 5 — Payments, Security, JVM, LLD | DSA: Dynamic Programming, Trie / Union-Find

**DSA**
- [ ] `DSA/DynamicProgramming/` (10) — LCS and LIS are Arrise Very High
- [ ] `DSA/TrieUnionFind/` (6)
- [ ] Revise `Graphs_DP_Intervals_LRU.md` (DP section)

**Theory**
- [ ] **G5 Payments** — write `Notes/Interview/Payments_Domain_Notes.md` covering: authorization → capture → settlement → refund / chargeback; auth holds & partial capture; 3-D Secure; gateway vs processor vs acquirer vs issuer vs network; tokenization (network tokens vs vault tokens) and card provisioning for digital wallets; PCI-DSS scope reduction; idempotency keys; double-entry ledger; reconciliation
- [ ] `Interview_Problems/10_Design_a_Payment_or_Wallet_System.md`
- [ ] **G6 Security & crypto** — add to the same notes or a sibling file: AES (symmetric) vs RSA / ECC (asymmetric) and when to use each; hashing vs encryption vs HMAC; password hashing (bcrypt / Argon2); TLS handshake and mTLS; JWT (signed) vs JWE (encrypted); envelope encryption, key rotation, HSM / KMS
- [ ] `Notes/SystemDesign/03_Identity_Auth.md`, `07_Security_Multitenancy.md`
- [ ] **G4 JVM** — Question Bank §10 and §13: heap regions, G1 vs ZGC, GC logs, memory leaks (static collections, ThreadLocal, classloader), heap dump (`jmap`) vs thread dump (`jstack`), high CPU and OOM runbooks
- [ ] **G7 LLD** — design and code each in ~45 min, reusing `DesignPatterns/`:
  - [ ] Payment Routing Engine — Strategy (`strategy/`) + Chain of Responsibility (`chainofresponsibility/`) + Factory (`factory/`) + Adapter for gateways (`adapter/`)
  - [ ] Cache Manager — LRU + TTL, pluggable eviction strategy, thread-safe (`ResiliencePatterns/Caching/LRUCache.java` as the base)
  - [ ] Token Service — tokenize / detokenize, vault interface, key rotation, idempotent tokenization, audit via Observer (`observer/`)
- [ ] Revisit `DesignPatterns/` once: be able to say, for each pattern, the problem, the payment example in this repo, and one Spring usage (e.g. proxy → `@Transactional`, template → `JdbcTemplate`)

**End-of-week check:** explain the full card payment lifecycle in 2 minutes; explain how you'd rotate an encryption key without downtime.

### Week 6 — High-Level Design, Behavioural, Mocks

**System design**
- [ ] `Interview_Problems/00_How_to_Approach_System_Design.md` (re-read; this is your interview framework)
- [ ] Redo `Interview_Problems/06`–`10` aloud, timed (45 min each)
- [ ] Evaluation HLD exercises using the `00` template: Payment Processing Platform, Tokenization Platform, Event-Driven Architecture with Kafka, Multi-Tenant SaaS (use `Notes/SystemDesign/00_Platform_Blueprint.md` + `07_Security_Multitenancy.md`)
- [ ] Skim `09_Testing_Quality.md` + Question Bank §20 (JUnit 5, Mockito, Testcontainers, test pyramid) and `10_Deployment_CICD.md` + §11

**Behavioural (G9)** — write `Notes/Interview/My_Stories.md` with 6–8 STAR stories: hardest production bug / RCA, a concurrency or performance issue you fixed, a design decision with trade-offs, a disagreement, ownership beyond your scope, mentoring / code review, a failure and what changed. Prepare a 3-minute project walkthrough with an architecture diagram. Question Bank §18, §19.

**Mocks**
- [ ] 3 DSA mocks (2 problems / 45 min, explain while coding)
- [ ] 1 concurrency coding mock (odd/even + producer–consumer from blank)
- [ ] 1 LLD mock (Payment Routing Engine)
- [ ] 2 HLD mocks (payment platform + one classic)
- [ ] 1 Java / Spring rapid-fire round (30 random Question Bank questions)

**Final check:** Question Bank §29 checklist for every Tier 1 topic.

---

## 6. Arrise coding tracker

| Problem | Pattern | Repo location | Status |
|---|---|---|---|
| Three Sum | Two Pointers | `DSA/TwoPointers/ThreeSum.java` | ✅ exists |
| Sort 0, 1, 2 | Dutch National Flag | — | ❌ add (Week 1) |
| Longest Common Subsequence | DP | `DSA/DynamicProgramming/LongestCommonSubsequence.java` | ✅ exists |
| Longest Substring Without Repeating | Sliding Window | `DSA/SlidingWindow/LongestSubstringWithoutRepeating.java` | ✅ exists |
| Max Vowels in Substring of Length K | Fixed Window | — | ❌ add (Week 1) |
| Minimum in Rotated Sorted Array | Binary Search | `DSA/BinarySearch/FindMinimumRotatedArray.java` | ✅ exists |
| Generate All Subsequences | Backtracking | — | ❌ add (Week 3) |
| Reverse Linked List in K Groups | Linked List | — | ❌ add (Week 2) |
| Sliding Window Maximum | Monotonic Deque | `DSA/SlidingWindow/SlidingWindowMaximum.java` | ✅ exists |
| Odd / Even with 2 threads | Concurrency | `MultithreadingConcurrency/Multithreading/OddEvenDemo.java` | ✅ exists |
| Deadlock implementation | Concurrency | `DeadlockDemo.java`, `DeadlockPreventionDemo.java` | ✅ exists |
| Synchronization on shared resource | Concurrency | `SharedResourceDemo.java` | ✅ exists |
| Circular array next greater | Monotonic Stack | `DSA/Stack/NextGreaterElement.java` is non-circular | ❌ add II (Week 2) |
| Recursive directory deletion | DFS | — | ❌ add (Week 4) |
| Subsets | Backtracking | — | ❌ add (Week 3) |
| Binary tree traversal | Trees | `LevelOrderTraversal.java` only | ⚠️ add iterative DFS (Week 3) |
| LCA | Trees | `LowestCommonAncestorBST.java` (BST only) | ⚠️ add binary tree LCA (Week 3) |
| Number of Islands | Graph | `DSA/Graphs/NumberOfIslands.java` | ✅ exists |
| Course Schedule | Topological Sort | `DSA/Graphs/CourseSchedule.java`, `CourseScheduleII.java` | ✅ exists |
| Top K Frequent | Heap | `DSA/Heap/TopKFrequent.java` | ✅ exists |
| Merge Intervals | Sorting | `DSA/ArraysHashing/MergeIntervals.java` | ✅ exists |

## 7. Two-week crash plan (if the interview is sooner)

Only Tier 1 + the Arrise list. ~5 h/day.

| Days | DSA | Theory |
|---|---|---|
| 1–2 | All ✅ Arrise problems above, re-coded from blank | Question Bank §1–§3, HashMap chain |
| 3–4 | Add the ❌ Arrise problems (Sort Colors, Reverse K Group, Max Vowels, Subsets, Subsequences, NGE II) | Concurrency notes 03, 04, 06, 07, 08 + all coding drills |
| 5–6 | Trees + Graphs Problem_01–05 | Spring (§5), `@Transactional`, REST (§6) |
| 7–8 | DP Problem_01–07 | SQL (§9) + 10 queries, indexes, isolation |
| 9–10 | Mixed timed mocks | Kafka, Redis, idempotency, Saga, resilience (§7, §8) |
| 11–12 | Mixed timed mocks | Payments lifecycle, crypto basics, payment system design, Payment Routing LLD |
| 13 | 1 full mock | STAR stories + project walkthrough |
| 14 | Light revision only | Re-read `DSA_Master_Cheat_Sheet.md`, `00_How_to_Approach_System_Design.md`, your mistakes log |

## 8. Weekly scorecard

Rate each 1–5 every Sunday; anything ≤ 2 gets extra time next week.

| Area | W1 | W2 | W3 | W4 | W5 | W6 |
|---|---|---|---|---|---|---|
| DSA speed (< 20 min medium) | | | | | | |
| Core Java / Collections | | | | | | |
| Concurrency (theory + coding) | | | | | | |
| Spring Boot / REST | | | | | | |
| SQL / DB | | | | | | |
| Kafka / Caching / Microservices | | | | | | |
| Payments / Security | | | | | | |
| JVM / Debugging | | | | | | |
| LLD | | | | | | |
| HLD | | | | | | |
| Behavioural / Project story | | | | | | |

## 9. Mistakes log

| Date | Topic / Problem | What went wrong | Fix / rule to remember |
|---|---|---|---|
| | | | |
