# Java Backend Interview Prep

Personal study repo for Java backend interviews at SDE-2 / senior level (about 5+ years of experience). It pairs runnable Java with notes, so each topic can be practised, then explained out loud.

The study plan is in [GAMEPLAN.md](GAMEPLAN.md). Start there.

## What is inside

| Folder | What it is |
|---|---|
| `DSA/` | 11 coding patterns and 101 problems. Each pattern has notes plus Java you can run. Order is in `DSA/DSA_Interview_Pattern_Roadmap.md`. |
| `Notes/DSA_CheatSheets/` | Longer explanations of the same patterns, for revision after you have coded them. |
| `Notes/Interview/` | Question bank, an SDE-2 topic map, and the evaluation checklist the plan is built around. |
| `Notes/SystemDesign/` | Platform layers (`00`–`11`) and interview designs (URL shortener, rate limiter, chat, feed, payment/wallet). |
| `MultithreadingConcurrency/` | Concurrency notes (`notes/01`–`10`) and demos: locks, pools, `CompletableFuture`, deadlock, producer–consumer. |
| `DesignPatterns/` | Thirteen patterns, written as payment and wallet examples. |
| `SolidPrinciples/` | The five SOLID principles, each with a small runnable example. |
| `StreamsAndFunctionalInterfaces/` | Stream drills and `Function`, `Predicate`, `Consumer`, `Supplier`. |
| `ResiliencePatterns/` | LRU cache, retry, idempotency, rate limiter, circuit breaker. |

## How to study

1. Open [GAMEPLAN.md](GAMEPLAN.md) and follow the current week.
2. For a coding pattern, read `DSA/<Pattern>/notes/*_Common_Patterns.md`, solve the problems in order, run the Java, then re-code it without looking.
3. Use `Notes/` when you need the “why”: cheat sheets, the question bank, and system design.
4. Say the answer aloud before you check the notes.

Layout details are in [STRUCTURE.md](STRUCTURE.md).
