### Table Design Rules: Primary Key vs. Composite Unique

**1. Composite Primary Key** `primaryKey({ columns: [table.A, table.B] })`

* **What it is:** The combination of two foreign key columns acts as the main identifier. No `id` column is used.
* **When to use:** Pure **junction/linking tables** (e.g., `gameGenres`, `gamePlatforms`, `userWishlist`).
* **Why:**
* The record has no independent life—it only exists to connect two tables.
* No other table will ever create a foreign key pointing to a junction row.
* Prevents duplicate links automatically and saves database storage space.



---

**2. Surrogate ID + Composite Unique** `id: uuid()` + `unique().on(table.A, table.B)`

* **What it is:** The table has a standard single-column `id` (primary key), plus a rule enforcing that two specific columns can't repeat together.
* **When to use:** **Domain entities** or **data tables** that hold extra metadata or state (e.g., `gameSources`, `reviews`).
* **Why:**
* **Surrogate `id`:** Gives child tables a clean, single UUID to reference as a foreign key (e.g., `price_history` pointing to `source_id`).
* **Composite `unique()`:** Acts as a safety guard to stop duplicate records from being inserted by bug or duplicate API calls (e.g., stopping the same Steam store ID from being linked to a game twice).



---

### Key Takeaway for Notes

> * **Composite `primaryKey**` = Used for **relationships** (pure join tables with zero child tables).
> * **Surrogate `id` + Composite `unique()**` = Used for **entities** (tables that have their own data, endpoints, or child tables referencing them).
> 
<!-- ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ENDS HERE~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~ -->


#BROWSER COOKIES

A cookie (also known as a web cookie or browser cookie) is a small piece of data a server sends to a user's web browser. The browser may store cookies, create new cookies, modify existing ones, and send them back to the same server with later requests.

Cookies are mainly used for three purposes:-
Session management: User sign-in status, shopping cart contents, game scores, or any other user session-related details that the server needs to remember.
Personalization: User preferences such as display language and UI theme.
Tracking: Recording and analyzing user behavior.

### Global Error Handling (`next(error)`)
* Passing caught exceptions to `next(error)` delegates error processing to a centralized Express error-handling middleware (`app.use((err, req, res, next) => ...)`).
* Eliminates boilerplate HTTP status handling across individual controller methods, standardizing response signatures for validation (`ZodError`), authorization, and database failures.

Without next(error): Every controller has to check if error is a Zod error, a DB error, or an auth error, and manually set .status(400), .status(401), or .status(500).

With next(error): Your controller code stays completely clean—just next(error). The centralized middleware handles status code mapping and formatting in one single place for your entire API.

#Query Short-Circuiting

![alt text](image.png)

---

## Crucial Interview Questions & Answers (Project-Specific)

### Q1: Why denormalize `averageRating`, `ratingsCount`, and `reviewsCount` on the `games` table instead of calculating them dynamically via `COUNT()` and `AVG()`?

* **The Problem with Dynamic Calculation:**
  In endpoints like `getTopGames` or paginated catalog browsing, computing ratings on the fly requires:
  ```sql
  SELECT games.*, AVG(r.rating) AS avg_rating, COUNT(r.game_id) AS total_ratings
  FROM games
  LEFT JOIN user_game_ratings r ON games.id = r.game_id
  WHERE games.status = 'released'
  GROUP BY games.id
  ORDER BY avg_rating DESC, total_ratings DESC
  LIMIT 20;
  ```
  This forces PostgreSQL to perform heavy hash joins and aggregate scans across hundreds of thousands of rating records on **every single request**, causing severe CPU and disk I/O bottlenecks.

* **Why Denormalization Wins in GameBoxd (Read-Heavy Architecture):**
  GameBoxd is heavily read-dominant (~95%+ reads vs. writes). Games are browsed thousands of times for every single rating submitted. Denormalizing `averageRating`, `ratingsCount`, and `reviewsCount` directly onto the `games` table enables:
  1. Instant $O(\log N)$ indexed lookups and sorting without touching child tables (`orderBy: [desc(games.averageRating), desc(games.ratingsCount)]`).
  2. Sub-millisecond response times for top-rated, latest, and paginated game feeds.

* **How Consistency is Managed:**
  The write cost is shifted away from the read path:
  - On rating creation/update/deletion, the counters are updated atomically in the database (or deferred via background job/queue like BullMQ/Redis).
  - This guarantees blazing-fast catalog reads while keeping writes isolated and predictable.

---

### Q2: Why use composite indexes like `(game_id, created_at)` on `reviews` instead of two separate single-column indexes?


* **The Query Pattern in GameBoxd:**
  Reviews for a game are almost always fetched paginated and ordered by time:
  ```sql
  SELECT * FROM reviews 
  WHERE game_id = $1 
  ORDER BY created_at DESC 
  LIMIT 20 OFFSET 0;
  ```

* **Single-Column Indexes vs. Composite B-Tree Index:**
  * **With separate single indexes (`game_id` index & `created_at` index):**
    The database engine can only pick one index effectively (or do a Bitmap Index Scan). It finds all reviews matching `game_id`, loads the records into working memory (`work_mem`), and performs an expensive in-memory sort (`Top-N Sort` node in `EXPLAIN ANALYZE`) on `created_at`. As reviews grow, this sort becomes a major memory and latency bottleneck.
  * **With composite index `(game_id, created_at)`:**
    In a B-Tree index with multiple columns, records are physically ordered first by `game_id`, and within each `game_id`, sorted by `created_at`. PostgreSQL jumps directly to the matching `game_id` branch and scans the index leaf nodes already in sorted chronological order. It satisfies **both the `WHERE` filter and the `ORDER BY` clause in a single operation**, completely avoiding an in-memory sort step.

### Zod Schema vs. Inferred Type (`z.infer`)

| Feature | `createPlatformSchema` (Zod Schema) | `CreatePlatformInput` (Inferred Type) |
| :--- | :--- | :--- |
| **Stage** | **Runtime** (When server is running) | **Compile-Time** (While writing code) |
| **Type** | JavaScript Object | Static TypeScript Type |
| **Purpose** | Validates incoming `req.body` payloads and blocks invalid HTTP requests | Provides VS Code autocompletion and catches code errors before running |
| **Usage** | `createPlatformSchema.parse(req.body)` | `const createPlatform = (data: CreatePlatformInput) => ...` |

> **Key Takeaway:** Use the **Zod Schema** to protect your server from invalid user inputs, and use the **Inferred Type** (`z.infer`) to maintain strict type safety across your controllers, services, and repositories without manually duplicating interfaces.

# Lesson: `.for("update")` in Drizzle ORM

## 1. What is `.for("update")`?

`.for("update")` is a Drizzle ORM method that generates PostgreSQL's `SELECT ... FOR UPDATE` statement.

It **locks selected database rows until the current transaction finishes**.

**Important:** Despite its name, `.for("update")` does not update any data. It only locks rows to coordinate concurrent database operations.

## 2. Why do we need it?

Imagine two users rate Elden Ring at the same time:

- User A gives 5 stars.
- User B gives 4 stars.

Both requests must save their ratings and recalculate the game's `averageRating` and `ratingsCount`.

If these operations run concurrently without proper coordination, one transaction might overwrite statistics calculated by another transaction.

We use `.for("update")` to make these transactions take turns when updating the same game's statistics.

## 3. Example from GameboxD

```ts
const [game] = await tx
  .select({
    id: games.id,
    slug: games.slug,
  })
  .from(games)
  .where(eq(games.id, gameId))
  .for("update");

if (!game) return null;
```

### Explanation

- `tx.select()` — Selects data using the current transaction.
- `id: games.id` — Retrieves the game's ID.
- `slug: games.slug` — Retrieves the game's slug.
- `.from(games)` — Reads from the `games` table.
- `.where(eq(games.id, gameId))` — Selects the requested game.
- `.for("update")` — Locks that game's row until the transaction commits or rolls back.

This query locks only the matching row in the `games` table, not the entire table or the individual rows in `user_game_ratings`.

## 4. How does the lock work?

Suppose User A and User B rate the same game simultaneously.

**Transaction A:**
1. Selects Elden Ring using `.for("update")`.
2. Acquires a lock on Elden Ring's row.
3. Inserts or updates User A's rating.
4. Recalculates the average rating.
5. Commits the transaction and releases the lock.

**Transaction B:**
1. Tries to select Elden Ring using `.for("update")`.
2. Waits because Transaction A holds a conflicting lock.
3. Acquires the lock after Transaction A commits.
4. Saves User B's rating.
5. Recalculates statistics using the latest committed changes.
6. Commits and releases the lock.

This helps ensure the game's final statistics reflect both ratings.

## 5. Why lock the `games` row instead of the `user_game_ratings` row?

Each user has their own rating row, but multiple users affect the same game's statistics.

For example:

| userId | gameId | rating |
|---|---|---|
| user-A | game-1 | 5.0 |
| user-B | game-1 | 4.0 |

Both ratings affect these fields in the `games` table:

```ts
averageRating
ratingsCount
```

We lock the game's row because it is the shared resource.

**Note:** This works when all operations that modify the same game's rating statistics follow the same locking convention.

## 6. `.for("update")` vs `.update()`

These are different operations.

### `.for("update")` — Locks a row

```ts
const [game] = await tx
  .select()
  .from(games)
  .where(eq(games.id, gameId))
  .for("update");
```

This does not change any data.

### `.update()` — Modifies a row

```ts
await tx
  .update(games)
  .set({ ratingsCount: 12 })
  .where(eq(games.id, gameId));
```

This actually changes the `ratingsCount` value.

## 7. Why use `tx.select()` instead of `db.select()`?

We are working inside a transaction:

```ts
await

// code reusable frontend api integration

Syntax	  ----------  Meaning
export	 ------------------ Other files can import the function
async	 ---------------- The function returns a promise
<T>	--------------------- Generic representing the response data type
path:    ----------------- string	API endpoint
options: ApiOptions = ------------ {}	Optional configuration with an empty object as default
Promise<ApiResponse<T>>	 ---------------------- Expected resolved response type

![alt text](image-1.png)

#include
When the frontend makes subsequent API requests, credentials: "include" allows the browser to include eligible cookies, including in cross-origin requests.

#no cache 

8. Understanding cache: "no-store"
cache: "no-store",


This tells the fetch implementation not to reuse or store the response through its normal HTTP cache.

Consider this situation:

You have three unread notifications. You open the notification page and mark all of them as read. Now you fetch the notifications again.

You want the updated unread count of zero, not a previously cached response containing three.

Is this the same as Redis caching? No.
Fetch caching	Redis caching
Client/framework-level behavior	Backend-level caching
Controlled by fetch options	Controlled by your backend code
Caches HTTP responses	Can cache database results and other data
cache: "no-store"	redis.set(), redis.get(), redis.del()

Even with cache: "no-store", your backend can still retrieve information from Redis.


![alt text](image-2.png)

![alt text](image-3.png)

// diff bw db.query vs db.select

> in db.query if the data is empty it will return undefined and in db.select it will give empty array

> in db.query.findfirst() it will return an OBJECT, and in db.query.findmany() will return an ARRAY

// onConflictDoNothing()

>If the same combination already exists and conflicts with its primary key, PostgreSQL skips the insertion instead of throwing a duplicate-key error.

// returning()

>.returning() returns an array containing the inserted rows, including database-generated values such as id and createdAt.

[createdReview] is array destructuring.

It extracts the first object from that array.

// ACID in database

ACID                       -             property	Meaning
Atomicity                       -             	All operations succeed together or are rolled back
Consistency	                       -             Transactions preserve required database constraints
Isolation	                       -             Concurrent transactions interact according to isolation guarantees
Durability	                       -             Committed changes survive failures within the database's durability guarantees

//RACE CONDITION

>Solution 1 — Atomic update:
await tx.update(games)
    .set({
        reviewCount: sql`${games.reviewCount} + 1`
    })
    .where(eq(games.id, gameId));
  
This avoids the separate read-modify-write sequence in JavaScript.

PostgreSQL coordinates concurrent updates to the same row. Under its usual Read Committed isolation level, both successful increments will be applied

>ROW LEVEL LOCKING

const [game] = await tx
    .select()
    .from(games)
    .where(eq(games.id, gameId))
    .for("update"); // this the worker // FOR UPDATE acquires a row-level lock within the transaction.
    ![alt text](image-4.png)

    The second request waits for the first transaction to release its lock.

For simple counter increments, an atomic update is generally sufficient. Row locking is useful when more complicated business logic depends on reading a consistent value before updating it.

Transactions alone don't automatically eliminate every race condition. Isolation levels, constraints, locks and atomic operations all play a role.

//REDIS 

RESP - this talks to the redis server converting our redis query to redis server for execution like drizzle does with postgresql

>lazy evaluation - it is when we dont contact the postgresql, and checks the redis chache and set it , and after expiration contact postgresql

>const remaining = await redis.ttl(key);

returns 120 means 120 seconds to expire
if -1 the key is without expiration
if  -2 then the key does not exist

// how do we decide ttl
A longer TTL generally improves cache hit rates but increases the potential duration of stale data. A shorter TTL reduces that duration but increases database traffic.


GameboxD resource                   -      	Illustrative TTL
Game descriptions                  -      		1–24 hours
Game genres	                 -      	24 hours
Trending games	                 -      	1–5 minutes
Game ratings	                 -      	1–5 minutes with invalidation
Search results	                 -      	30–120 seconds
Unread notifications                 -      		Avoid caching initially
Authorization permissions                 -      		Avoid or carefully manage caching

export async function getOrSetCache<T>(
    key: string,
    fetcher: () => Promise<T>,
    ttlSeconds = 300
): Promise<T> {

    // 1. Attempt to read Redis
    try {
        const cached = await redis.get(key);

        if (cached !== null) {
            return JSON.parse(cached) as T;
        }
    } catch (error) {
        console.error("Redis read failed:", error);
    }

    // 2. Fall back to PostgreSQL
    const freshData = await fetcher();

    // 3. Attempt to populate Redis
    if (freshData !== null && freshData !== undefined) {
        try {
            await redis.set(
                key,
                JSON.stringify(freshData),
                "EX",
                ttlSeconds
            );
        } catch (error) {
            console.error("Redis write failed:", error);
        }
    }

    // 4. Return data regardless of cache write failure
    return freshData;
}