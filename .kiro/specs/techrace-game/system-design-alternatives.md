# TechRace system design: the current design, the alternatives, and when to use each

> **The one book used here:** *Designing Data-Intensive Applications* (DDIA) by Martin Kleppmann, O'Reilly, 1st edition, 2017. It is one of the most widely read and highly rated books on system design.
> Quotes come from the 1st edition and are marked with their chapter. A newer edition may word things differently or number chapters differently.
> The findings (F1–F12) are explained in `design.md` §7.

---

## 1. Start with the load, not the technology

DDIA's first chapter warns against looking for one perfect architecture:

> "The architecture of systems that operate at large scale is usually highly specific to the application—there is no such thing as a generic, one-size-fits-all scalable architecture (informally known as *magic scaling sauce*)." (Ch. 1)

So the first step is to describe TechRace's load. DDIA calls these numbers *load parameters*.

| Load parameter | 2023 (observed) | 10× | Reusable platform |
|----------------|-----------------|-----|-------------------|
| Teams | about 150 | about 1,500 | thousands, across many events |
| Phones listening live | about 300 | about 3,000 | about 10,000 or more |
| Game writes (advances, hints, cards) | about 3,000 in a day; under 1 per second on average, with short bursts | about 10 per second | grows with events running together |
| Live pushes per write (leaderboard) | about 300 | about 3,000 | per event |
| Burst at start | about 150 clue fetches within a second | about 1,500 | many starts at once |
| Who changes rules | the same student team | the same team | organisers without coding |

These figures are rough estimates from the code and the event's size.

**The key insight.** Writes are few. The cost is **fan-out**: every write is pushed to every phone watching the leaderboard, so traffic grows roughly with *teams × phones*. That is fine at 300 phones and expensive at 3,000.

DDIA's Twitter example in Ch. 1 makes the same trade-off: do the work when data is written, or when it is read. TechRace does all of it on read, with every phone sorting every team itself.

---

## 2. A critique of the current design

### What it does well

- **Fast to build and live in real time.** RTDB listeners give push updates with no socket code, which is right for a student team with a fixed event date.
- **Physical proof of presence.** The Bluetooth beacon heard by a volunteer is a clever answer to GPS spoofing.
- **`base_url` in the database** works as a lightweight form of service discovery.
- **Two random routes** spread the crowd at each location.

### Where it is fragile

DDIA defines reliability as:

> "The system should continue to work correctly (performing the correct function at the desired level of performance) even in the face of adversity (hardware or software faults, and even human error)." (Ch. 1)

Measured against that, the current design has three weak spots.

**1. Too many writers, and the clients are trusted (F1, F2, F3).**
The server, the validation app and the player app all write team state, and the server stores balances that the app computed. This is a trust problem more than a scaling one. Whoever holds the client can rewrite the score.

**2. Read-modify-write without transactions (F6, F7).**
DDIA names this exact pattern:

> "The lost update problem can occur if an application reads some value from the database, modifies it, and writes back the modified value (a read-modify-write cycle)." (Ch. 7)

A hint bought on the phone while a volunteer advances the team is exactly that cycle on `balance`. DDIA also reminds us why transactions exist:

> "Transactions are not a law of nature; they were created with a purpose, namely to simplify the programming model for applications accessing a database." (Ch. 7)

Firebase offers transactions (`transaction()` and multi-path updates). The code does not use them yet.

**3. Time and timers live on the wrong machines (F8, F9).**
Freeze expiry runs in a `setTimeout` inside one Node process, so a restart forgets it. Points and cooldowns are calculated from phone clocks. Ch. 8 ("The Trouble with Distributed Systems") explains that clocks on different machines drift, and can even jump backwards when they resync, so they are unsafe for ordering or fairness decisions. The usual fix is to store an **expiry timestamp written by one trusted clock**, then compare against it when reading. Nothing has to be scheduled.

**Verdict.** For a one-day event of 150 teams, the *shape* of the design (Firebase hub, live listeners, a small API) was a sensible choice. The problems come from *who is allowed to write* and *how writes are made*, not from the overall shape. That shapes the recommendation below.

---

## 3. Four alternative designs

### Design B: one server writer on Firebase (the smallest step)

**Idea.** Keep Firebase and the Flutter apps. Make the backend the **only writer**. Phones read through security rules and send *intents* ("freeze team 42"), not results ("my balance is now 75").

- Every balance change runs in an RTDB `transaction()`.
- Effects that touch two teams (Freeze, Reverse Freeze) use one multi-path update.
- Effects store `*_until` server timestamps instead of flags plus timers.
- The validation app calls `POST /validation/advance` instead of writing RTDB.
- The server keeps a small public `leaderboard/` node up to date. This is work done at write time, in place of every phone sorting every team.

**DDIA link.** "Only one team can freeze this target right now" is a uniqueness rule. It needs the guarantee Ch. 9 calls *linearizability*:

> "the basic idea is to make a system appear as if there were only one copy of the data, and all operations on it are atomic." (Ch. 9)

A single writer applying compare-and-set transactions on one database gives exactly that for each team node.

**Trade-offs.** Each action now needs one round trip to the server; an action the phone could do before now waits for the API, adding about 100–300 ms. The single Node process remains a single point of failure, which is acceptable for a supervised one-day event with a backup host behind `base_url`.

### Design C: serverless Firebase (rules and Cloud Functions, no Express)

**Idea.** Remove the Express server. Strict **security rules** guard reads and simple writes. **Callable Cloud Functions** handle anything with rules or money: hints, cards, advancing.

- A scheduled function, or a check against stored data, starts the game.
- Firebase Auth custom tokens replace the hand-made JWTs.

**Trade-offs.**

- Gains: no server to babysit on race day, scaling is automatic, and Firebase handles authentication.
- Losses: cold starts can add a pause of about a second to the first action after a quiet spell. Testing needs the emulator suite, and lock-in to the vendor deepens.
- Rules are a small, separate language, so business logic splits between rules and functions. DDIA's maintainability chapter applies here: "One of the best tools we have for removing accidental complexity is abstraction." (Ch. 1). Keep the rules thin and the rules of the game in one place.

### Design D: event log with derived views (event sourcing)

**Idea.** Every action is an **immutable event** appended to a log, for example `ClueSolved`, `HintBought` or `FreezeApplied`. A team's current state and the leaderboard are **derived views** built from that log. The log can live in Firestore, Postgres or Kafka, depending on scale.

**DDIA link.** Ch. 11 quotes Pat Helland:

> "The truth is the log. The database is a cache of a subset of the log." (Ch. 11)

For a competition this brings real benefits:

- **Disputes.** "Who froze us at 14:32?" has an exact answer.
- **Replay.** If a scoring rule had a bug, fix it and rebuild the leaderboard from the log.
- **Analytics.** After the event you can measure average solve time per clue and which power cards were used.

**Trade-offs.** Views catch up asynchronously, so a leaderboard can lag a moment behind. There are more moving parts: event schemas, the code that rebuilds views, and versioning. Rules still need a single writer (Design B) to *validate* an event before it is appended. Event sourcing records decisions; it does not make them.

### Design E: relational core with a real-time gateway (platform)

**Idea.** Build for many events and organisers who don't code.

- **PostgreSQL** is the system of record: events, teams, clues, routes and transactions. Atomic SQL such as `UPDATE … SET balance = balance - 125 WHERE balance >= 125` makes lost updates impossible.
- **Redis** holds hot state: sorted sets for leaderboards and key expiry for effects.
- **A WebSocket gateway** pushes updates.
- **Each event is its own tenant**, giving every event its own game, separated from the others.

**DDIA link.** Ch. 1 is blunt about rebuilding as you grow:

> "An architecture that is appropriate for one level of load is unlikely to cope with 10 times that load." (Ch. 1)

**Trade-offs.**

- Gains: the most control, clean relational data, standard tools, and no vendor lock-in.
- Losses: you now run several services (database, cache, gateway, API), need on-call cover and pay for hosting. It is too much for a single one-day event, and right when TechRace becomes a product.

---

## 4. Side-by-side comparison

| | A. Current | B. Single server writer | C. Serverless | D. Event log | E. Relational platform |
|---|---|---|---|---|---|
| Fairness and resistance to cheating | Low | High | High | High (with B) | High |
| Points always correct under concurrency | No | Yes (transactions) | Yes | Yes | Yes (SQL) |
| Survives a server restart mid-race | Partly | Yes (stored expiry) | Yes | Yes | Yes |
| Audit and dispute answers | Console logs | Some | Some | **Full history** | Good, with an audit table |
| Work on race day | Medium | Medium | **Low** | Medium | High |
| Effort to build from today | — | **Small** | Medium | Medium–large | Large |
| Running cost at 2023 size | Very low | Very low | Very low | Low | Medium |
| Comfortable scale | about 150 teams | about 1,500 teams | about 1,500 or more | any (log-based) | many events |
| Vendor lock-in | Firebase | Firebase | **Deep** Firebase | Depends on store | Low |

---

## 5. Which design fits which situation

- **Running TechRace again at about the same size with the same team:** choose **B**. It fixes every fairness finding with the least change, and `tasks.md` is written for it.
- **Running it without anyone watching a server on race day:** choose **C**. Accept cold starts and the need to learn security rules.
- **When disputes, prizes or sponsors need proof of what happened:** add **D** on top of B. Start with an `events/` collection that the server appends to; you don't need Kafka.
- **At 10× the size, or when the leaderboard is the bottleneck:** do B, plus a precomputed leaderboard, plus moving fan-out off "every phone watches every team". Consider paging, or pushing only the top N and your own neighbours.
- **When TechRace becomes a product for many colleges and events:** choose **E**, carrying over D's event log as the audit trail.

## 6. A closing note

DDIA reminds us where software's cost really sits:

> "the majority of the cost of software is not in its initial development, but in its ongoing maintenance" (Ch. 1)

The 2023 build did its job: the race happened. For the next TechRace, the best gain for the effort is **one trusted writer, atomic updates and stored expiry times** (Design B). Leave the larger architectures until the load parameters in §1 actually call for them.
