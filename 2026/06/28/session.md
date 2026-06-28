# Mock Interview — Senior Backend Developer (Spring)
**Date:** 2026-06-28

---

## Q1: Spring Stereotype Annotations

**Question:** Can you explain the difference between `@Component`, `@Service`, `@Repository`, and `@Controller` in Spring? When would you choose one over the other?

**Answer:**
- `@Component` — Base stereotype, just registers a bean
- `@Service` — Same as `@Component` technically, marker for business logic
- `@Repository` — Adds exception translation, converts persistence exceptions to Spring's `DataAccessException`
- `@Controller` — Enables web request mapping with `@RequestMapping`

**Feedback (8/10):**
- Nailed `@Repository`'s exception translation — most candidates miss this
- Missing: all four are `@Component` with `@AliasFor` under the hood
- `@RestController` = `@Controller` + `@ResponseBody` — worth distinguishing since REST APIs use it almost exclusively
- `@Repository` exception translation requires `PersistenceExceptionTranslationPostProcessor` (Spring Boot auto-configures it; bare Spring doesn't)

---

## Q2: Concurrent HashMap Access

**Question:** You have a `HashMap` accessed by multiple threads. One thread writes, others read. What can go wrong, and what are your options to fix it?

**Answer:**

*What can go wrong:*
- Visibility — reads see stale data
- Corruption — resizing during concurrent access causes infinite loops or corrupted state
- `ConcurrentModificationException` — iterating while writing

*Fixes:*
- `ConcurrentHashMap`

**Feedback (6/10):**
- Problem diagnosis is strong — the infinite loop / Java 7 resize bug is senior-level detail
- Fix side was too thin:
  - **How `ConcurrentHashMap` fixes it:** Java 7 used segment-level locking; Java 8+ uses CAS + per-node `synchronized`
  - **`Collections.synchronizedMap()`** — coarse single lock; safer for compound operations but everything serializes
  - **`ReadWriteLock`** — best for read-heavy, rare-write scenarios
  - **`ConcurrentHashMap` iterator** — weakly consistent, won't throw `ConcurrentModificationException` but may not reflect mid-iteration updates

---

## Q3: `@Transactional` Under the Hood

**Question:** Explain how Spring's `@Transactional` works under the hood. What are the conditions where it silently does nothing?

**Answer:**

*How it works:*
- Spring creates a proxy around the bean
- Proxy uses `TransactionInterceptor` to begin/commit/rollback
- Rolls back on unchecked exceptions (`RuntimeException`) by default

*When it silently does nothing:*
- Self-invocation (internal method call) — proxy bypassed
- Private or final method — proxy can't override
- Checked exception — no rollback unless `rollbackFor` set
- Exception caught and swallowed — Spring never sees it

**Feedback (8.5/10):**
- Excellent — all four silent-failure cases correct, including "exception swallowed"
- Missing:
  - **Proxy types:** JDK dynamic proxy (interface required) vs CGLIB (subclass, no interface needed). Spring Boot defaults to CGLIB since 5.2+
  - **Self-invocation fix:** inject self (`@Autowired`), use `AopContext.currentProxy()`, or restructure into separate bean; AspectJ weaving bypasses proxy entirely
  - **Propagation modes:** `REQUIRED` (default), `REQUIRES_NEW` (suspends outer), `NESTED` (savepoint)
  - **Class-level `@Transactional`** applies to all public methods; method-level overrides it

---

## Q4: Bulk CSV Import Endpoint

**Question:** You're designing a REST API endpoint that imports 100,000 records from a CSV file. Walk me through how you'd implement it in Spring Boot — from the HTTP layer to the database write.

**Answer:**
- **Endpoint** — `POST /import` with `MultipartFile`, return `202 Accepted` + Job ID
- **Parse** — stream CSV row-by-row (don't load all into memory)
- **Process** — batch insert every 500–1000 rows via `saveAll()` or `batchUpdate()`
- **Transaction** — commit per batch, flush + clear `EntityManager` to avoid memory issues
- **Error** — skip bad rows, collect errors, return summary
- **Async** — use `@Async` to free HTTP thread
- **Idempotency** — unique constraint + `ON CONFLICT` for retry safety

**Feedback (9/10):**
- System-design thinking is solid; flush+clear on EntityManager and per-batch commits are above-average
- Small gaps:
  - **`saveAll()` trap:** Hibernate batching requires `hibernate.jdbc.batch_size` AND a non-`IDENTITY` ID strategy; `IDENTITY` disables batching silently. `JdbcTemplate.batchUpdate()` avoids this and is often 5–10x faster
  - **`@Async` caveat:** Jobs lost on restart; message queue (Kafka, RabbitMQ) or persistent job table is more robust
  - **Spring Batch:** Built for exactly this — chunk processing, skip/retry policies, restartable jobs. Know the tradeoff (heavier but restart-from-checkpoint is free)
  - **Job status tracking:** Where does status live? Database job table, Redis, or Spring Batch `JobRepository`

---

## Q5: N+1 Query Problem

**Question:** What is the N+1 query problem? How do you detect and fix it in a Spring Data JPA application?

**Answer:**

*What it is:*
- 1 query for parent + N queries for children (lazy loading in a loop)
- Example: `authors.findAll()` then `getBooks()` for each author → 1 + N queries

*Detection:*
- `spring.jpa.show-sql=true`
- Look for repeated `SELECT` statements with different IDs

*Fixes:*
- `JOIN FETCH` — `@Query("SELECT a FROM Author a JOIN FETCH a.books")`
- `@EntityGraph` — `@EntityGraph(attributePaths = "books")`
- `@BatchSize` — `@BatchSize(size=10)` reduces to N/10 queries

**Feedback (8/10):**
- Three fix strategies are correct; `@BatchSize` explanation (reduces to N/10) shows real understanding
- Missing:
  - **Better detection:** `p6spy`, `datasource-proxy` for staging/production; `hibernate.generate_statistics=true` for query counts
  - **JOIN FETCH + pagination trap:** Adding `Pageable` to a `JOIN FETCH` query causes Hibernate to fetch everything in memory and paginate in Java (warns `HHH90003004`). Fix: separate count query or two-phase fetch
  - **`MultipleBagFetchException`:** Can't `JOIN FETCH` two `List` collections simultaneously. Fix: use `Set`, or split into separate queries
  - **DTO projections:** `SELECT new AuthorDTO(...)` skips entity loading entirely — no N+1 possible
  - **Root cause:** `FetchType.LAZY` (default for collections) is the trigger

---

## Summary

| # | Topic | Score |
|---|-------|-------|
| 1 | Spring stereotype annotations | 8/10 |
| 2 | Concurrent HashMap | 6/10 |
| 3 | `@Transactional` internals | 8.5/10 |
| 4 | Bulk CSV import design | 9/10 |
| 5 | N+1 query problem | 8/10 |

**Overall: 7.9/10**

**Strengths:**
- Strong on practical gotchas (`@Repository` exception translation, HashMap infinite loop, EntityManager flush+clear, `@BatchSize` mechanics)
- Good system-design thinking (async, idempotency, per-batch commits)
- Concise, structured answers

**Areas to review before the real interview:**
- JPA batching traps (`IDENTITY` strategy, `MultipleBagFetchException`, JOIN FETCH + pagination)
- Transaction propagation modes (`REQUIRED`, `REQUIRES_NEW`, `NESTED`)
- `@Async` limitations vs message queues for long-running jobs
- Spring Batch for bulk processing (know when to reach for it)
- Production-grade detection tools (`p6spy`, `datasource-proxy`)
