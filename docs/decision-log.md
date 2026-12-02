# TrainApp — Decision Log

> **Status:** living document · **Last updated:** 28 November 2026
>
> **This file is the master copy of TrainApp's decisions** until a working solution with Notion is found. The Notion pages (Project Blueprint, Phase 1 decision log, Phase 2 page) stopped receiving updates in early October because of the workspace's block limit. Everything that was in Notion is included here, plus every decision made since.
>
> Every entry records **what** was decided, **why**, **what was rejected**, and **what we gave up**. Entries open with a plain-language summary; technical details for development follow.

## Contents

- [Part A — Product and stack (before Phase 1)](#part-a--product-and-stack-before-phase-1)
- [Part B — Phase 1: Architecture (ARCH-01 to ARCH-10)](#part-b--phase-1-architecture-arch-01-to-arch-10)
- [Part C — Phase 2: Backend (P2-01 to P2-35)](#part-c--phase-2-backend-p2-01-to-p2-35)
- [Part D — Open questions, required follow-ups and notes for later](#part-d--open-questions-required-follow-ups-and-notes-for-later)
- [Glossary](#glossary)

### Phase 2 decisions at a glance

| ID | Area | Decision |
| --- | --- | --- |
| P2-01 | Scope | `failure` set type is part of the MVP |
| P2-02 | Scope | No per-entity CRUD endpoints: data reaches the server only through sync |
| P2-03 | Scope | The server seeds the built-in exercise catalog from the same source file as the app |
| P2-04 | Repo | npm workspaces monorepo (`apps/mobile`, `apps/server`, `packages/shared`) |
| P2-05 | Repo | `@trainapp/shared` consumed as TypeScript source, no build step |
| P2-06 | Data | Stored values are stable lowercase identifiers; display text is separate |
| P2-07 | Repo | One root `.gitignore`; all `.env` files ignored except `.env.example` |
| P2-08 | Infra | Docker Engine from Docker's own apt repository |
| P2-09 | Infra | Postgres 18 via Docker Compose, pinned major version, bound to `127.0.0.1` |
| P2-10 | Config | Configuration through environment variables, loaded with Node's `--env-file-if-exists` |
| P2-11 | Config | Fail fast at startup |
| P2-12 | Database | `pg` (node-postgres) as the Postgres driver |
| P2-13 | Database | Migrations via `drizzle-kit generate` + `migrate`, never `push` |
| P2-14 | Auth | Auth tables: `users` + `auth_identities` |
| P2-15 | Auth | Password hashing with `argon2` (node-argon2) |
| P2-16 | Validation | Zod schemas in `packages/shared` as the single source of truth |
| P2-17 | Auth | Password rules: 8–128 characters, never altered |
| P2-18 | Auth | Sign-up returns `409` for a taken email, permanently |
| P2-19 | Auth | Login failures are identical in status, message and timing |
| P2-20 | Auth | Rate limiting: one layer per route |
| P2-21 | Auth | JWT access tokens (15 min) + rotating refresh tokens (90 days) |
| P2-22 | Auth | Refresh tokens stored as SHA-256 hashes, in families |
| P2-23 | Auth | Strict refresh-token reuse detection |
| P2-24 | Auth | `@fastify/jwt`, HS256, validated `JWT_SECRET` |
| P2-25 | Auth | Sign-up returns tokens; account and first refresh token saved atomically |
| P2-26 | Auth | Logout revokes the device's token family; always `204` |
| P2-27 | Auth | Protected routes use one `authenticate` guard |
| P2-28 | Apple | Apple identity tokens verified with `jose` |
| P2-29 | Apple | Sign in with Apple uses a nonce |
| P2-30 | Apple | Accepted Apple audiences are configuration (`APPLE_AUDIENCES`) |
| P2-31 | Apple | Apple sign-in finds or creates the user; never matches by email |
| P2-32 | Account | Account deletion is a hard delete |
| P2-33 | Account | Account deletion requires re-authentication |
| P2-34 | Account | Apple token revocation deferred to Phase 7 |
| P2-35 | Process | Git workflow: branch per task, PR, merge commits |

---

# Part A — Product and stack (before Phase 1)

Format: **decision → why this over the alternatives → known caveats.** These were made before any setup.

### Weight tracking comes before food tracking (post-MVP roadmap)

- **Roadmap:** MVP (workout logging) → weight tracking → food tracking → insights/analytics.
- **Why:** weight logging is far lower-friction to build and use (one number, once a day) than food tracking (search, portions, database matching), making it a faster, lower-risk follow-up to the MVP.
- **Caveat:** if there's a specific product reason food tracking is more valuable sooner (e.g. it's the most requested feature), that's worth weighing against the complexity trade-off.

### Node.js + TypeScript backend (over Python + FastAPI)

- **Why:** shared types between backend and mobile app (both TypeScript). A single toolchain reduces context-switching as the codebase grows.
- **Caveat:** Python's ecosystem (NumPy/Pandas) is stronger for numeric and analytical work. A future recommendation engine or trend modelling is a reasonable candidate for a separate Python service.

### React Native (Expo) for the iPhone app (over native Swift, over a PWA)

- **Why:** JavaScript-based, so no new language. Fully developable and testable from a Linux VM via Expo Go, with no local Xcode. EAS Build handles iOS signing in the cloud.
- **Caveats:** native Swift gives tighter platform integration for hardware-intensive features (deep HealthKit, complex animations), which isn't a current concern. A PWA avoids App Store review entirely but loses native device features.

### Offline-first data model (over a backend-dependent design)

- **Why:** the primary use context (mid-workout, in a gym) means poor connectivity is likely. Logging a set must never depend on a live connection succeeding at that moment.
- **Caveats:** meaningfully more upfront complexity: sync logic, conflict resolution, and what the UI shows while unsynced. Not a default best practice for every app; the right call here specifically because of the gym use case.

---

# Part B — Phase 1: Architecture (ARCH-01 to ARCH-10)

**How to read the diagrams — the colours mean the same thing everywhere:** blue = happens on your iPhone (works with no signal) · green = happens on the server (only when there's signal) · yellow = the plan (reusable routines) · purple = history (what you actually did) · red = a rule or decision point.

## At a glance

| # | Area | What we decided |
| --- | --- | --- |
| ARCH-01 | Routines & workouts | Routines are reusable plans. Starting one copies it into a workout record, so history never changes. |
| ARCH-02 | Ground rules for data | Every record gets a unique ID made on the phone, is never truly deleted, and stores exactly what was entered. |
| ARCH-03 | Previous weight, set types, rest timer | Shows last time's weight per set, supports warm-up, drop and failure sets, and has a rest timer that works with the phone locked. |
| ARCH-04 | Modules & tab bar | Training, bodyweight, food and goals are separate modules in a customizable tab bar. |
| ARCH-05 | Syncing | The phone and server swap changes in two steps, pull then push, and retries are always safe. |
| ARCH-06 | Conflicts | Different changes are all kept. If the same thing was changed twice, the latest change wins. |
| ARCH-07 | Server database | Postgres |
| ARCH-08 | Phone database | expo-sqlite + Drizzle, with our own sync code |
| ARCH-09 | Sign-in | Email + password, and Sign in with Apple |
| ARCH-10 | Custom exercises | Exercises you create are saved to your library under "User-created exercises". |

## The big picture

TrainApp is **offline-first**. Everything you do in the app is saved on your phone instantly, and copied to the server later when there's signal. Logging a set never waits for the internet.

```mermaid
flowchart LR
 you(["You, mid-workout"])

 subgraph phone ["ON YOUR IPHONE - works with no signal"]
 app["TrainApp screens"]
 localdb[("Phone database")]
 end

 subgraph server ["ON THE SERVER - used when there's signal"]
 api["TrainApp server"]
 serverdb[("Master copy of your data")]
 end

 you --> app
 app ---|"saves instantly"| localdb
 localdb -.->|"sync when online"| api
 api ---|"stores"| serverdb

 classDef phoneNode fill:#DBEAFE,stroke:#1E40AF,color:#1E3A8A
 classDef serverNode fill:#DCFCE7,stroke:#166534,color:#14532D
 classDef person fill:#F3F4F6,stroke:#374151,color:#111827
 class app,localdb phoneNode
 class api,serverdb serverNode
 class you person
 style phone fill:#EFF6FF,stroke:#1E40AF
 style server fill:#F0FDF4,stroke:#166534
```

## ARCH-01 · Routines and workouts

**In short:** A *routine* is a reusable plan, like "Push Day A". A *workout* is a record of what you actually did. When you start a workout from a routine, the plan is **copied** into the workout. Changing a routine later never changes your history.

```mermaid
flowchart LR
 subgraph plan ["THE PLAN - reusable"]
 r["Routine<br/>e.g. Push Day A"]
 re["Exercises in the routine<br/>e.g. Bench press, rest 2 min"]
 rs["Planned sets<br/>e.g. 3 sets of 8 at 80 kg"]
 r --> re --> rs
 end

 subgraph hist ["WHAT YOU DID - history"]
 w["Workout<br/>e.g. Tuesday 18:04"]
 we["Exercises performed<br/>e.g. Bench press"]
 s["Sets logged<br/>e.g. 8 reps at 82.5 kg"]
 w --> we --> s
 end

 lib[("Exercise library<br/>built-in + your own")]

 r ==>|"copied when you<br/>start the workout"| w
 lib -.-> re
 lib -.-> we

 classDef planNode fill:#FEF3C7,stroke:#92400E,color:#78350F
 classDef histNode fill:#EDE9FE,stroke:#5B21B6,color:#4C1D95
 classDef libNode fill:#F3F4F6,stroke:#374151,color:#111827
 class r,re,rs planNode
 class w,we,s histNode
 class lib libNode
 style plan fill:#FFFBEB,stroke:#D97706
 style hist fill:#F5F3FF,stroke:#7C3AED
```

**Changing a routine during a workout.** If you do something different from the plan, TrainApp asks at the end what to do with the routine. Your workout history is saved exactly as you did it, whatever you choose.

```mermaid
flowchart TD
 a["You finish the workout"] --> b{"Did you change anything<br/>compared to the routine?"}
 b -->|"No"| h["Workout saved to history"]
 b -->|"Yes"| c{"What should happen<br/>to the routine?"}
 c -->|"Update routine"| u["Routine updated<br/>for next time"]
 c -->|"Save as new routine"| n["New routine created,<br/>original untouched"]
 c -->|"Keep original"| k["Routine unchanged"]
 u --> h
 n --> h
 k --> h

 classDef decision fill:#FEE2E2,stroke:#991B1B,color:#7F1D1D
 classDef planNode fill:#FEF3C7,stroke:#92400E,color:#78350F
 classDef histNode fill:#EDE9FE,stroke:#5B21B6,color:#4C1D95
 class b,c decision
 class u,n,k planNode
 class a,h histNode
```

**Why:**

- History must show what you actually lifted. Copying guarantees that.
- Plans and records live in separate places, so editing a routine on one device can never collide with logging a workout on another.

**What we gave up:** Some information is stored twice, once in the routine and once in the workout. At this scale that costs nothing noticeable.

**Alternative considered:** Workouts that *point at* the routine instead of copying it. That avoids storing things twice, but editing a routine would silently rewrite past workouts. Rejected.

**Reference:** Hevy uses the same split and the same "update routine or keep original" prompt.

#### Technical detail

- Plan side: `Routine` → `RoutineExercise` (position, default rest) → `RoutineSet` (set type, target reps, target weight).
- History side: `WorkoutSession` (optional `routine_id`) → `SessionExercise` (position, rest, notes) → `Set`.
- Both sides reference `ExerciseDefinition`. `SessionExercise` allows ordering, per-exercise notes, and the same exercise twice in one session.

## ARCH-02 · Ground rules for all data

**In short:** A handful of rules every piece of data follows, so that offline use and syncing stay safe.

| Rule | In plain words | Why |
| --- | --- | --- |
| **IDs are made on the phone** | Every record gets a unique ID the moment it's created, with no internet needed. | The server can't hand out IDs when you're offline, and two phones will never pick the same ID. |
| **Nothing is truly deleted** | Deleting marks a record as "deleted" instead of erasing it. | A deletion has to reach your other devices. An erased record leaves nothing to send. |
| **Every record knows its owner** | Each record is tagged with the user it belongs to. | The server can fetch "all of this user's changes" in one simple step. |
| **Weight is stored as entered** | 45 lb is saved as "45, lb", not converted to kg. | Converting back and forth creates rounding errors, e.g. 45 lb becomes 44.99 lb. |
| **Time is stored consistently** | Exact moments use universal time plus your time zone. Day-based entries (future weigh-ins, meals) store the calendar date. | Workouts, food and bodyweight can later be lined up correctly by day, even when travelling. |
| **Totals are calculated, not saved** | Progress, personal records and "previous weight" are worked out from your logged sets whenever they're needed. | There's nothing extra to keep in sync, and settings like "don't count warm-ups" can recalculate all of history. |

**What we gave up:** "Deleted" records slowly pile up; a cleanup job can be added later. Calculated totals may need caching once the analytics phase arrives.

**Exception (Phase 2, P2-32):** account deletion is a hard delete. The "nothing is truly deleted" rule exists for sync; when a whole account is deleted, nothing remains to sync to.

#### Technical detail

- IDs are UUIDv7, which sorts by time.
- Deletes are soft deletes: a `deleted_at` column, with tombstone rows synced like any other row.
- `user_id` is set on every synced table, including child rows.

## ARCH-03 · Previous weight, set types and rest timer

### Previous weight

**In short:** When you add an exercise, TrainApp shows what you lifted **the last time you did that exercise**, in any routine, set by set.

```mermaid
flowchart TD
 a["You add Bench press<br/>to today's workout"] --> b{"Have you done<br/>bench press before?"}
 b -->|"Yes"| c["Find the most recent workout<br/>with bench press, in any routine"]
 c --> d["Show last time's weight<br/>next to each set"]
 d --> e["Warm-ups are compared with warm-ups,<br/>working sets with working sets"]
 b -->|"No"| f["Show the routine's<br/>planned weights instead"]

 classDef decision fill:#FEE2E2,stroke:#991B1B,color:#7F1D1D
 classDef phoneNode fill:#DBEAFE,stroke:#1E40AF,color:#1E3A8A
 class b decision
 class a,c,d,e,f phoneNode
```

Because this only reads data already on your phone, it works with no signal at all.

### Set types

| Type | Label | What it means |
| --- | --- | --- |
| Warm-up | **W** | A lighter set to prepare. Can be excluded from stats later. |
| Working | — | A normal set. This is the default. |
| Drop set | **D** | Continue straight after the previous set with less weight, with no rest in between. |
| Failure | to be decided (Phase 3) | A set taken until you can't complete another rep. Added to the MVP in Phase 2 (P2-01). |

More types can be added later without changing how data is stored.

### Rest timer

**In short:** Each exercise has a default rest time, taken from the routine and adjustable during the workout. The timer keeps working, and the phone buzzes, even when the screen is locked.

```mermaid
flowchart LR
 a["Set completed"] --> b{"Is the next set<br/>a drop set?"}
 b -->|"Yes"| c["No rest -<br/>go straight on"]
 b -->|"No"| d["Timer notes the finish time:<br/>'rest ends at 18:32:15'"]
 d --> e["Phone buzzes at 18:32:15,<br/>even if it's locked"]

 classDef decision fill:#FEE2E2,stroke:#991B1B,color:#7F1D1D
 classDef phoneNode fill:#DBEAFE,stroke:#1E40AF,color:#1E3A8A
 class b decision
 class a,c,d,e phoneNode
```

**Why it works this way:** iPhones pause apps when the screen locks, so a normal countdown would freeze. Saving the *finish time* and scheduling a notification for it keeps the timer accurate.

**What we gave up:** The actual rest you took isn't stored separately. It can be calculated later from the times your sets were completed.

#### Technical detail

- "Previous" values come from a local query over `Set` rows joined through `SessionExercise` on `exercise_definition_id`, ordered by session date.
- Sets are matched by position within the same set type.
- `set_type` is a text column with the values `warmup`, `working`, `drop` and `failure`, defined once as `SET_TYPES` in `@trainapp/shared`.
- The running timer is local UI state, not synced data. It is implemented as a stored end time plus a notification scheduled with `expo-notifications`.
- Possible future setting: "previous from the same routine only". Hevy offers both options.

## ARCH-04 · Modules and the tab bar

**In short:** TrainApp is built as separate **modules**: Training now, with Bodyweight, Food and Goals later. Each module is a tab in the bottom bar, and you choose which ones you see and in what order. This modularity is TrainApp's main difference from single-purpose apps like Hevy.

**What the tab bar will look like once all modules exist:**

| Training | Me (bodyweight) | Food | Goals | Settings |
| --- | --- | --- | --- | --- |
| **MVP** | later | later | later | always shown |

**How modules relate.** Each module keeps its own data. A module may *look at* another module's data, but never change it.

```mermaid
flowchart LR
 t["Training<br/>MVP"]
 b["Bodyweight<br/>later"]
 f["Food<br/>later"]
 g["Goals<br/>later"]

 t -.->|"looks up latest<br/>bodyweight"| b
 g -.->|"checks progress"| t
 g -.->|"checks progress"| b
 g -.->|"checks progress"| f

 classDef mvp fill:#DBEAFE,stroke:#1E40AF,color:#1E3A8A,stroke-width:2px
 classDef later fill:#F3F4F6,stroke:#6B7280,color:#374151,stroke-dasharray:5 5
 class t mvp
 class b,f,g later
```

**Rules:**

- Turning a module off **hides** it. Your data is kept, and it still syncs in the background, so turning the module back on is instant.
- Settings is always visible, because it's where modules are switched on and off.
- Your module choices are saved to your account, so all your devices show the same tabs.

**Why:** Modules can be added one at a time without any risk to the ones that already work.

**MVP scope:** The module structure is built from the start. The MVP ships with Training and Settings only, and the on/off switches are added once a second module exists.

**What we gave up:** Tab bars get crowded beyond about five tabs. Past that, we'll need a "More" tab or pinned favourites.

#### Technical detail

- Each module exports a descriptor (id, title, icon, route). The tab bar is built from the enabled descriptors, in the user's order (Expo Router tabs).
- Enabled modules and their order are a synced user-settings record.
- Module dependencies are read-only and point one way.

## ARCH-05 · Syncing between phone and server

**In short:** When there's signal, the phone and server swap changes in two steps. First the phone **pulls**, asking what's new since last time. Then it **pushes**, sending what you logged offline. The server keeps a **bookmark** so it only ever sends what's new.

```mermaid
sequenceDiagram
 autonumber
 participant P as Phone
 participant S as Server
 Note over P: Signal is back
 P->>S: PULL - what's new since bookmark 1841?
 S-->>P: Here are the changes, new bookmark is 1907
 Note over P: Saves changes and remembers bookmark 1907
 P->>S: PUSH - here's what I logged offline
 S-->>P: Saved
 Note over P: Marks those records as synced
```

**Safe retries — built for bad gym signal.** Sometimes the server saves your data, but its reply is lost when the signal drops. The phone then sends the same data again. Because every record has its own unique ID, the server recognises the repeat and updates the record instead of creating a duplicate.

```mermaid
sequenceDiagram
 participant P as Phone
 participant S as Server
 P->>S: PUSH - Set 3, 8 reps at 80 kg (ID 7f3a)
 Note over S: Saved
 S--xP: Reply lost - signal dropped
 Note over P: No reply received, so try again
 P->>S: PUSH - same set again (ID 7f3a)
 Note over S: Already have ID 7f3a - update it, no duplicate
 S-->>P: Saved
```

**When syncing happens:** when you open the app, when signal returns, and when you finish a workout. It always runs in the background and never makes you wait.

**Why:**

- The bookmark comes from the server, not the phone, because phone clocks can be wrong.
- Safe retries matter most in exactly the place TrainApp is used: a gym with poor signal.
- Sync works through a list of data tables, so new modules plug in without rewriting the sync.

**What we gave up:** One user's pushes are handled one at a time on the server. That's irrelevant at this scale.

#### Technical detail

```json
POST /sync/pull
{ "cursor": 1841, "schemaVersion": 1 }
→ { "cursor": 1907, "hasMore": false,
    "changes": { "exercise_definitions": [ … ], "workout_sessions": [ … ],
                 "session_exercises": [ … ], "sets": [ … ] } }

POST /sync/push
{ "lastPulledCursor": 1907, "schemaVersion": 1, "changes": { /* same shape */ } }
→ 200 OK | 409 if the server changed since the cursor (pull, then retry)
```

- Every push write is an **upsert** keyed on the client UUID. This is what makes pushes idempotent.
- The server serializes writes per user by locking the user row in each push transaction, which prevents cursor gaps from out-of-order commits.
- Deletions travel as rows with `deleted_at` set.
- The synced-table list is ordered by dependency (exercise definitions → sessions → session exercises → sets). One push is applied in a single transaction.
- The phone sends `schemaVersion` and ignores tables it doesn't know, so older app versions keep working as modules are added.

## ARCH-06 · When two devices disagree (conflicts)

**In short:** Conflicts are rare, since it's one person, usually on one phone. When they do happen:

```mermaid
flowchart TD
 a["Two devices changed things<br/>while both were offline"] --> b{"What kind of change?"}
 b -->|"Different things<br/>e.g. phone added set 4,<br/>iPad added set 5"| c["Both kept -<br/>nothing is lost"]
 b -->|"Same thing<br/>e.g. set 3's weight changed<br/>on both devices"| d["The change that reaches<br/>the server last wins"]
 b -->|"One device deleted<br/>the workout"| e["The deletion wins -<br/>sets added elsewhere are removed too"]
 b -->|"One device deleted<br/>a custom exercise"| x["Exercise is archived -<br/>history is always kept<br/>(see ARCH-10)"]

 classDef decision fill:#FEE2E2,stroke:#991B1B,color:#7F1D1D
 classDef good fill:#DCFCE7,stroke:#166534,color:#14532D
 classDef rule fill:#F3F4F6,stroke:#374151,color:#111827
 class b decision
 class c,x good
 class a,d,e rule
```

**Why:**

- Because every set is its own record, most "conflicts" are really two separate changes, and both are simply kept.
- "Last to reach the server wins" avoids trusting phone clocks.
- "Deletion wins" is predictable, and the case it sacrifices (logging a set into a workout you deleted on another device) is almost impossible in practice.

**What we gave up:** If two devices edit *different fields* of the same set, one edit can overwrite the other. Sets have very few fields, so this is acceptable. It can be upgraded to field-by-field merging later.

**Alternatives considered:**

- Field-by-field merging. More precise, but more complex.
- Asking the user to resolve conflicts. Overkill for this app.

#### Technical detail

- Row-level last-write-wins by server arrival order.
- Deletes cascade to children, except for `ExerciseDefinition`, which is archived instead (ARCH-10).

## ARCH-07 & ARCH-08 · Databases on the server and on the phone

**In short:** The server uses **Postgres**. The phone uses **SQLite** through **expo-sqlite**. A tool called **Drizzle** lets us describe and query data the same way on both, so there's one way of working to learn instead of two.

```mermaid
flowchart LR
 d["Drizzle<br/>one way to describe<br/>and query data"]
 p["Phone database<br/>SQLite via expo-sqlite"]
 s["Server database<br/>Postgres"]
 sync["Our own sync code<br/>based on a proven design"]

 d --> p
 d --> s
 p --- sync
 sync --- s

 classDef tool fill:#FEF3C7,stroke:#92400E,color:#78350F
 classDef phoneNode fill:#DBEAFE,stroke:#1E40AF,color:#1E3A8A
 classDef serverNode fill:#DCFCE7,stroke:#166534,color:#14532D
 classDef syncNode fill:#F3F4F6,stroke:#374151,color:#111827
 class d tool
 class p phoneNode
 class s serverNode
 class sync syncNode
```

### ARCH-07 · Server: Postgres

**Why:**

- It runs reliably on normal hosting. A SQLite database on a server needs a special always-attached disk.
- It handles the locking that safe syncing relies on.
- Moving from SQLite to Postgres later is likely; the reverse is never needed.
- It's the most widely used and transferable server database skill.

**Alternative considered:** SQLite on the server. Simpler, and fine for one user, but with a lower ceiling. Rejected.

**What we gave up:** Running a database server adds setup work and a small hosting cost.

### ARCH-08 · Phone: expo-sqlite + Drizzle

**Why:**

- The "previous weight" lookup now, and cross-module insights later, need a real query language (SQL).
- Drizzle works on both phone and server.
- expo-sqlite is Expo's own package, so it always stays compatible.
- We have to build the server half of sync anyway. Building the phone half too means understanding the whole loop, which is a core learning goal of this project.

**Alternative considered:** WatermelonDB, which includes ready-made sync and automatic screen updates. Rejected because of:

- setup problems with recent Expo versions,
- a separate way of writing queries,
- less visibility into how its sync works.

**What we gave up:** Getting sync right is our responsibility. We reduce that risk by copying WatermelonDB's proven design and testing the tough cases: dropped connections, retries, and edits on two devices.

#### Technical detail

- Postgres runs in Docker on the development VM (P2-09). Migrations are used from day one, for both databases (P2-13).
- The phone-side sync consists of: a sync status on each synced row, an ordered list of synced tables, pull and push routines, and the conflict rule from ARCH-06.
- Drizzle's live queries provide automatic screen updates when data changes.

## ARCH-09 · Signing in

**In short:** You can sign in with **email and password** or with **Sign in with Apple**. You sign in once on first launch. After that, TrainApp works fully offline, and signing in is only needed for syncing.

```mermaid
flowchart LR
 a["First launch"] --> b{"How do you<br/>sign in?"}
 b -->|"Email + password"| c["TrainApp checks<br/>your password"]
 b -->|"Sign in with Apple"| d["Apple confirms<br/>who you are"]
 c --> e["Server gives the phone a key,<br/>kept safely in the iPhone Keychain"]
 d --> e
 e --> f["Log workouts with or without signal -<br/>the key is only used to sync"]

 classDef decision fill:#FEE2E2,stroke:#991B1B,color:#7F1D1D
 classDef phoneNode fill:#DBEAFE,stroke:#1E40AF,color:#1E3A8A
 classDef serverNode fill:#DCFCE7,stroke:#166534,color:#14532D
 class b decision
 class a,f phoneNode
 class c,d,e serverNode
```

**One account, several ways in.** Your account is separate from how you sign in to it, so a second sign-in method can be connected to the same account later. Accounts are never merged automatically just because the email addresses match.

**Rules:**

- An expired key never stops you from logging. Syncing simply waits until the key can be renewed.
- If you ever need to sign in again, your data on the phone is kept. Workouts that haven't synced yet are never deleted. *(Exception: account deletion, P2-32.)*
- Build order: email + password first, then Sign in with Apple.

**Why:**

- Apple's rule that apps must offer Sign in with Apple (App Store Guideline 4.8) only applies to apps offering other companies' logins, such as Google. Email + password is TrainApp's own system, so Sign in with Apple is offered for convenience, not because it's required.
- The server issues its own key, so syncing never depends on Apple's servers being reachable.
- Apple lets users hide their real email address, so matching emails aren't reliable. Merging accounts by email is also a known security risk.

**What we gave up — email + password adds work on the server:**

- storing passwords securely,
- verification and password-reset emails (which need an email-sending service),
- limiting repeated login attempts,
- giving the same response whether an account exists or not.

**Things to remember for Sign in with Apple:**

- Apple only shares your name and email the very first time you sign in, so they must be saved then.
- Apps that let users create accounts must also let them delete their account in the app (built in Phase 2, P2-32 to P2-34).

#### Technical detail

- One `User` has many `AuthIdentity` rows, each with a provider, a provider ID and an email (P2-14).
- Tokens: a short-lived access token plus a long-lived, rotating refresh token, stored in `expo-secure-store` (P2-21 to P2-23).
- Passwords are hashed with argon2id (P2-15).
- Sign in with Apple: the app gets an identity token through `expo-apple-authentication`. The server verifies it against Apple's public keys and checks that its audience is the app's bundle ID (P2-28 to P2-31).

## ARCH-10 · Exercises you create yourself

**In short:** If an exercise isn't in the library, you can create it. It's saved to your library under **"User-created exercises"** and works immediately, even offline.

```mermaid
flowchart TD
 a["You type an exercise name,<br/>e.g. 'bench press'"] --> b{"Is something similar<br/>already in the library?"}
 b -->|"Yes"| c["Suggestion: 'Did you mean<br/>Barbell Bench Press?'"]
 c -->|"Use it"| d["Existing exercise<br/>added to your workout"]
 c -->|"No, create mine"| e
 b -->|"No"| e["Saved under<br/>'User-created exercises'"]
 e --> f["Usable right away,<br/>even without signal"]
 f --> g["Copied to your other devices<br/>next time you sync"]

 classDef decision fill:#FEE2E2,stroke:#991B1B,color:#7F1D1D
 classDef phoneNode fill:#DBEAFE,stroke:#1E40AF,color:#1E3A8A
 classDef serverNode fill:#DCFCE7,stroke:#166534,color:#14532D
 class b,c decision
 class a,d,e,f phoneNode
 class g serverNode
```

**What a custom exercise stores:** a name, the equipment used, an optional main muscle group, and how it's measured (MVP: weight and reps).

**Rules:**

- **Deleting a custom exercise archives it.** It disappears from the library and from new routines, but your history with it is kept forever.
- **Renaming updates history too**, because workouts point to the exercise rather than copying its name.
- Built-in exercises ship with the app and are the same for everyone.

**Why:**

- Every lifter needs exercises the built-in library doesn't have.
- The "did you mean" check stops your history being split between near-identical names.
- Archiving instead of deleting protects the core principle that history shows what you actually did.

**What we gave up:**

- If you create the same exercise on two devices while both are offline, you'll get two separate entries.
- A future app update could add a built-in exercise you already created yourself.
- A "merge exercises" feature can fix both later.

**Changes ARCH-06:** Deleting normally removes connected records too. Exercises are the exception: they are archived, and their sets are never removed.

#### Technical detail

- Built-in and custom exercises share one `ExerciseDefinition` table with `source` = `builtin` or `custom`.
- Built-in rows have fixed UUIDs, no `user_id`, and are not synced. Custom rows are owned by the user and synced.
- Name matching ignores case and extra spaces.
- `measurement_type` is reserved for future timed and bodyweight exercises.

---

# Part C — Phase 2: Backend (P2-01 to P2-35)

Format for each entry: **Decision** · **Why** · **Rejected alternatives** · **Trade-offs and caveats** · *Revisit if* (where relevant).

## Scope

### P2-01 · `failure` set type is part of the MVP

- **Decision:** `failure` joins `warmup`, `working` and `drop` as an MVP set type, defined in `SET_TYPES` in `@trainapp/shared` (recorded in ARCH-03).
- **Why:** a common way lifters log sets, wanted from the start rather than added later.
- **Trade-offs:** two behaviours are still undecided (see Part D): whether failure sets match working sets for "previous" values, and whether they count as working sets in stats.

### P2-02 · No per-entity CRUD endpoints

- **Decision:** the original task "Implement core CRUD endpoints" was removed. Workout data reaches the server only through sync (pull and push). The only non-sync endpoints are auth and account deletion.
- **Why:** in an offline-first app the phone never calls per-entity endpoints: it writes to local SQLite. Per-entity CRUD would create a second path into the same data, needing its own cursor and conflict handling.

### P2-03 · The server seeds the built-in exercise catalog

- **Decision:** the server seeds the built-in exercises with fixed UUIDs, from the same source file the app uses.
- **Why:** built-in exercises ship with the app and aren't synced (ARCH-10), but the server receives sets referencing them and would otherwise reject those rows.

## Repository and process

### P2-04 · npm workspaces monorepo

- **Decision:** one repository with npm workspaces: `apps/mobile` (`@trainapp/mobile`), `apps/server` (`@trainapp/server`) and `packages/shared` (`@trainapp/shared`). One root lockfile. Install only from the root (`npx expo install` in `apps/mobile` is the exception).
- **Why:** the phone and server must agree exactly on the data they exchange (ARCH-05). A shared package gives one source of truth for that contract.
- **Rejected:** separate repositories with a published shared package (versioning and publishing overhead); copying types between apps (silent drift).
- **Trade-offs:** workspace concepts to learn (hoisting, nesting, `-w`); Metro's monorepo support had to be verified (it worked without configuration).

### P2-05 · `@trainapp/shared` consumed as TypeScript source

- **Decision:** shared has no build step; its `exports`, `main` and `types` point at `src/index.ts`. Its `tsconfig.json` mirrors the server's module settings (the strictest consumer).
- **Why:** every consumer already compiles TypeScript (Metro, `tsx`, Vitest), so there's no compile step to remember and no stale output.
- **Caveat:** a compiled production server can't import `.ts` files. *Revisit at hosting:* add a build step to shared, or run the server through `tsx`.

### P2-07 · One root `.gitignore`

- **Decision:** ignore rules live in the root `.gitignore`. All `.env` files are ignored except `.env.example`. Paths for Expo's native folders are written from the repo root. `apps/mobile/.gitignore` is kept because Expo CLI regenerates it; no rules are added there.
- **Why:** duplicated rules drift apart, and a moved `.gitignore` silently changes meaning (anchored paths).
- **Rejected:** Expo's convention of committing a plain `.env` for public settings. The server's `.env` holds real secrets, so all `.env` files are ignored.

### P2-35 · Git workflow: branch per task, pull request, merge commits

- **Decision:** one feature branch per task, never committing directly to `main`. Each finished, tested unit of work is merged via a pull request using a **merge commit**, and the branch is deleted afterwards. Files are staged by name and `git diff` is reviewed before each commit; file moves are committed on their own.
- **Why:** `main` always works; short branches are easy to review; merge commits keep every commit, including move-only commits, so git's rename detection keeps file history.
- **Rejected:** squash merging (mixes moves with edits, so rename history can be lost).

## Infrastructure and configuration

### P2-08 · Docker Engine from Docker's own apt repository

- **Decision:** Docker Engine + Compose plugin installed from Docker's apt repository. The development user is in the `docker` group.
- **Rejected:** Docker Desktop (a VM inside the VM); the snap (sandboxing problems); Ubuntu's `docker.io` (lags behind).
- **Trade-off:** `docker` group membership is effectively root access. Accepted on a personal development VM only.

### P2-09 · Postgres 18 via Docker Compose

- **Decision:** Postgres runs locally from `compose.yaml` with the image pinned to `postgres:18` (major version only), data in a named volume at `/var/lib/postgresql`, port bound to `127.0.0.1`, a `pg_isready` healthcheck, and `restart: unless-stopped`.
- **Why:** the version is recorded in the repo; the database is isolated, resettable in seconds, and matches production images. Pinning the major version avoids surprise data-format upgrades.
- **Rejected:** a direct system install (version not recorded, harder to reset); the `latest` tag.
- **Security:** binding to `127.0.0.1` keeps the database unreachable from the home network.

### P2-10 · Configuration through environment variables

- **Decision:** the server reads settings from environment variables, validated in `env.ts`: `DATABASE_URL`, `JWT_SECRET` (P2-24) and `APPLE_AUDIENCES` (P2-30). `POSTGRES_*` are only used to create the local container. Locally, `.env` is loaded with Node's built-in `--env-file-if-exists` (and `process.loadEnvFile` in `drizzle.config.ts`).
- **Why:** settings that differ per environment, and secrets, stay out of code. In production the hosting platform sets the variables, and there is no `.env` file.
- **Rejected:** the `dotenv` package (an unnecessary dependency on modern Node).
- **Rules:** never commit `.env`, never paste it anywhere, never log secrets.

### P2-11 · Fail fast at startup

- **Decision:** `env.ts` throws on missing or invalid settings with a message that says how to fix it. The server runs `select 1` before it starts listening. Startup logs show the database host and name, never the URL.
- **Why:** a misconfigured server should refuse to start, loudly and clearly, instead of failing later in a confusing way.

## Database

### P2-12 · `pg` (node-postgres) as the Postgres driver

- **Decision:** `pg` with a connection pool, wrapped by Drizzle (`db/client.ts`).
- **Why:** the most widely used, best documented, and the default in Drizzle's docs.
- **Rejected:** postgres.js (more modern API, but prepared statements by default and less help available).

### P2-13 · Migrations via `drizzle-kit generate` + `migrate`

- **Decision:** schema changes go through generated migration files (`npm run db:generate -w @trainapp/server -- --name=…`, then `npm run db:migrate -w @trainapp/server`). Migrations and their `meta/` snapshots are committed. A committed migration is never edited; corrections go in a new migration. Generated SQL is read before it's applied, and renames are confirmed as **rename**, not create.
- **Why:** files give history, review in pull requests, and a safe path for production.
- **Rejected:** `drizzle-kit push` (changes the database directly, with no record of what changed).

### P2-06 · Stored values are stable lowercase identifiers

- **Decision:** values stored in the database and sent in sync payloads (e.g. set types, auth providers) are lowercase machine identifiers. Display text (labels, translations) is a separate mapping in the app.
- **Why:** changing a stored value requires a data migration on both databases; display text can change freely.

## Auth: data model and passwords

### P2-14 · Auth tables: `users` + `auth_identities`

- **Decision:**
  - `users`: `id` (UUIDv7 via Postgres 18's `uuidv7()`), optional `name`, `created_at`.
  - `auth_identities`: `id`, `user_id` (required, foreign key with `ON DELETE CASCADE`, indexed), `provider`, `provider_id`, optional `email`, optional `password_hash`, `created_at`. Unique on (`provider`, `provider_id`).
  - `provider` stored as **text**, not a Postgres enum.
  - The password hash lives in the identity row, not a separate table.
  - Email is **not** unique: accounts are never matched by email (ARCH-09).
  - Neither table is synced.
- **Why:** text keeps adding a provider a code-only change, consistent with set types (ARCH-03). One table keeps password login a single lookup. The unique rule makes "one external account, one TrainApp account" a database guarantee.
- **Rejected:** a Postgres enum or check constraint for `provider`; a separate `password_credentials` table.
- **Deferred:** email verification fields (added with an email provider). Refresh tokens got their own table (P2-22).

### P2-15 · Password hashing with `argon2` (node-argon2)

- **Decision:** argon2id via the `argon2` package, with its default settings.
- **Why:** reference implementation, largest community, simplest safe API (`hash` / `verify`).
- **Rejected:** `@node-rs/argon2` (a reimplementation with fewer users; the runner-up); Node's built-in `crypto.argon2` (experimental and low-level: salts, encoding and comparison would be hand-written).
- **Note:** each hash uses about 64 MB of memory briefly. Relevant for small hosting plans and for rate limiting.

### P2-16 · Zod schemas in `packages/shared`

- **Decision:** request validation uses Zod schemas defined in `@trainapp/shared`, connected to Fastify with `@fastify/type-provider-zod`. TypeScript types are derived with `z.infer`. Shared building blocks (`emailSchema`, `nameSchema`) keep a rule in one place. Sync payloads will follow the same pattern.
- **Why:** one definition of valid data, enforced identically by the app (forms) and the server (requests), with types that can't drift.
- **Rejected:** Fastify's built-in JSON Schema (types written separately); TypeBox (less suited to app-side form validation).
- **Caveat:** Zod 4 is required by the plugin; Expo's CLI keeps its own nested Zod 3.

### P2-17 · Password rules: 8–128 characters, never altered

- **Decision:** sign-up passwords are 8–128 characters with no composition rules (no forced digits or symbols), and are never trimmed or lowercased. Login only checks 1–128 characters, so stricter future rules never lock out existing accounts.
- **Why:** low sign-up friction; length matters more than composition; the 128 cap stops oversized inputs from making argon2 consume memory.
- **Trade-off:** below NIST's 15-character minimum for password-only sign-in. Mitigations: Sign in with Apple as the stronger option; the minimum can be raised later for new passwords; a breached-password check can be added.

### P2-18 · Sign-up returns `409` for a taken email, permanently

- **Decision:** signing up with a registered email answers `409 Conflict` ("An account with that email already exists").
- **Why:** standard for consumer apps; knowing someone has a workout-tracker account is low-sensitivity information.
- **Rejected:** the same response either way, with an email telling the existing user (needs an email provider).
- **Consequence:** ARCH-09's identical login errors no longer prevent account enumeration; they're kept so an attacker can't tell whether the email or the password was wrong.
- *Revisit if:* a module ever makes having an account sensitive in itself.

### P2-19 · Login failures are identical in status, message and timing

- **Decision:** every failed login returns `401` "Invalid email or password". When no account matches, the password is verified against a dummy hash, so every attempt takes the same time.
- **Why:** ARCH-09's uniform errors, extended to timing: a fast reply would otherwise reveal "no such email".
- **Verified:** wrong password and unknown email both took about 82 ms.

### P2-20 · Rate limiting: one layer per route

- **Decision** (`@fastify/rate-limit`, counters in memory):

  | Route | Limit |
  | --- | --- |
  | `POST /auth/login` | 10 attempts per 15 min **per email** (cleaned email from the body), exponential backoff, in `preHandler` |
  | `POST /auth/register` | 30 per minute **per IP**, in `onRequest` |
  | `POST /auth/apple` | 30 per minute **per IP** |
  | `POST /auth/delete-account` | 5 attempts per 15 min **per user** |

  Temporary limits only, never permanent lockouts. Over the limit: `429` with `Retry-After`.
- **Why one layer:** the plugin runs only one rate limit per request (verified in its source: a `rateLimitRan` marker), and heavier protection isn't proportionate for an early-stage workout tracker.
- **Rejected:** layered per-IP + per-email limits on login (originally chosen; `rate-limiter-flexible` kept in reserve for it); resetting the plugin's internal marker (relies on internals).
- **Accepted gaps:** no IP layer on login, so password spraying and login floods aren't specifically limited (argon2's cost per attempt still slows them). Below NIST's guidance of at most 100 consecutive failures per account.
- **Caveats:** counters reset on restart and are separate per server instance; configure Fastify's `trustProxy` when hosting behind a proxy.
- *Revisit before:* modules holding health-related data (bodyweight, food) launch, or if abuse is observed.

## Auth: tokens

### P2-21 · JWT access tokens + rotating refresh tokens

- **Decision:** short-lived **JWT access tokens** (15 minutes, verified without a database lookup) plus random **refresh tokens** stored in the database (90 days). Rotation renews the 90 days, so it effectively means "90 days without opening the app". The app keeps both in `expo-secure-store`.
- **Why:** the industry-standard mobile setup; a short access lifetime limits the damage from a leaked token.
- **Rejected:** random tokens for both, stored in the database (sound and simpler, with instant revocation; the alternative); a single long-lived session token (too exposed).
- **Trade-off:** an access token can't be revoked before it expires (up to 15 minutes). Routes that read the user check that the account still exists.
- **Offline:** an expired session only pauses sync, never logging (ARCH-09).

### P2-22 · Refresh-token storage

- **Decision:** table `refresh_tokens`: `id`, `user_id` (foreign key, cascade, indexed), `family_id` (indexed), `token_hash` (unique), `expires_at`, `used_at`, `revoked_at`, `created_at`. Tokens are 32 random bytes (base64url). Only their **SHA-256** hash is stored. Each sign-in starts a new family (chain); rotation marks the old row used and inserts the next token in the same family, inside a transaction with a row lock (`FOR UPDATE`).
- **Why SHA-256, not argon2:** refresh tokens are random, so there's nothing to guess, and an unsalted hash lets the server look tokens up by their hash. Passwords need slow, salted hashing; random tokens don't.
- **Why keep used rows:** reuse detection must recognise a replayed token.
- **Housekeeping (later):** a scheduled cleanup of expired rows.

### P2-23 · Strict refresh-token reuse detection

- **Decision:** presenting an already-used refresh token revokes its whole family; the response is a plain `401`, and the server logs a warning.
- **Trade-off:** if a refresh reply is lost on bad gym signal and the app retries with the old token, the user is signed out (no data lost).
- **Rejected for now:** a short grace period treating quick reuse as a retry.
- *Revisit if:* lost-reply sign-outs happen in practice.

### P2-24 · `@fastify/jwt`, HS256, validated `JWT_SECRET`

- **Decision:** TrainApp's own tokens are signed and verified with `@fastify/jwt` (`fast-jwt` engine), HS256, one server-side secret. `JWT_SECRET` must be at least 32 characters (generated with `openssl rand -hex 32`), checked at startup. Token payloads are typed via module augmentation (`auth/jwt-types.ts`).
- **Why:** the official Fastify plugin; one secret is right when the server both issues and checks its own tokens.
- **Rejected:** `jose` for own tokens (more manual); `jsonwebtoken` (older, CommonJS-first).
- **Rule:** never log or share the secret; it lets anyone forge tokens for any user. If it's ever exposed, generate a new one.

### P2-25 · Sign-up returns tokens, saved atomically

- **Decision:** sign-up responds with `{ accessToken, refreshToken }`, the same shape as login. The user, identity **and** first refresh token are inserted in **one transaction**; only signing the access token (pure computation) happens after the commit.
- **Why:** new users are signed in straight away. Creating the token after the commit could leave a half-created account: a failure would answer `500`, and a retry would answer `409`.
- **App follow-up (Phase 3):** if a sign-up retry answers `409` (for example after a lost reply), log in with the same credentials.

### P2-26 · Logout revokes the device's token family; always `204`

- **Decision:** `POST /auth/logout` with `{ refreshToken }` revokes that token's whole family and always answers `204 No Content`, whether or not the token existed. No access token is required: holding the refresh token is the authority over its family.
- **Why:** reveals nothing to the caller, and repeating it is harmless (idempotent), which matters for retries on bad signal.

### P2-27 · Protected routes use one `authenticate` guard

- **Decision:** routes requiring sign-in use `onRequest: authenticate`, which calls `request.jwtVerify()` (signature and expiry). Failures become `401` automatically. `GET /auth/me` is the first protected route; sync routes will use the same guard.
- **Rule:** because access tokens can't be cancelled early, any route that reads the user handles a deleted account ("Account no longer exists").

## Auth: Sign in with Apple

### P2-28 · Apple identity tokens verified with `jose`

- **Decision:** `verifyAppleIdentityToken` (`auth/apple.ts`) uses `jose`'s `createRemoteJWKSet` (Apple's public keys, cached and refreshed on rotation) and `jwtVerify` (signature, issuer, audience, expiry). The trusted keys are an injectable parameter (default: Apple's), so tests sign tokens with locally generated keys. Bad tokens return `null` (→ `401`); a key-server timeout is re-thrown (→ `500`).
- **Why:** `jose` is built for verifying tokens issued by someone else with rotating public keys. Two JWT libraries do two different jobs: `@fastify/jwt` for TrainApp's own tokens, `jose` for Apple's.
- **Rejected:** dedicated Apple packages (smaller, individually maintained); `@fastify/jwt` plus hand-written key fetching and rotation.

### P2-29 · Sign in with Apple uses a nonce

- **Decision:** the app generates a one-time random nonce, gives Apple its SHA-256 hash (embedded in the identity token), and sends the raw nonce to the server, which hashes and compares it.
- **Why:** a captured identity token can't be replayed without the matching nonce. Supported directly by `expo-apple-authentication`.

### P2-30 · Accepted Apple audiences are configuration

- **Decision:** `APPLE_AUDIENCES` is a comma-separated list, validated at startup. During development it's `host.exp.Exponent` (Expo Go's identifier); in production, only the app's real bundle identifier.
- **Why:** the audience check stops tokens issued to other apps from signing into TrainApp, and the right value differs per environment.
- **Rule:** production must **never** accept `host.exp.Exponent`; that would accept tokens issued to any Expo Go app.

### P2-31 · Apple sign-in finds or creates the user; never matches by email

- **Decision:** `POST /auth/apple` (`{ identityToken, nonce, name? }`) answers `200` with tokens for a returning user (identity found by `provider = 'apple'` and Apple's `sub`) or `201` for a new one (user, Apple identity without a password hash, and first refresh token in one transaction). The name is accepted because Apple shares it only on the first sign-in. If two simultaneous first sign-ins race, the loser catches the unique violation, looks the identity up again and signs in.
- **Why:** ARCH-09: accounts are never merged by email, so an Apple sign-in with the same email as a password account gets its own account. Linking accounts would be a separate, explicit feature.
- **Testing:** the verification logic has 7 unit tests; the real end-to-end test needs an iPhone (Phase 3).

## Account deletion

### P2-32 · Account deletion is a hard delete

- **Decision:** deleting an account deletes the `users` row; `ON DELETE CASCADE` removes identities, refresh tokens and (later) all workout data in the same statement. The deleting device also wipes its local data.
- **Why:** App Store requirement and GDPR's right to erasure; the user wants their data gone, not synced.
- **Exceptions this creates:** to ARCH-02 (soft deletes) and to ARCH-09 (never deleting unsynced local data). Other devices lose access within 15 minutes; their unsynced data can't be synced afterwards. The app's confirmation screen must say so.
- **Rejected:** soft-deleting the account with a recovery period (keeps personal data after an erasure request, and needs a purge job).
- **Rule for future tables:** every table owned by a user references `users` with `ON DELETE CASCADE`.

### P2-33 · Account deletion requires re-authentication

- **Decision:** `POST /auth/delete-account` requires a valid access token **plus** proof: `{ method: 'password', password }`, or `{ method: 'apple', identityToken, nonce, authorizationCode? }` where the fresh Apple sign-in must belong to **this** user's Apple identity. Any failed proof answers `401` "Could not confirm it's you"; success answers `204`. Rate limited per user (P2-20).
- **Why:** deletion is permanent; holding an unlocked phone or a leaked access token isn't enough.
- **Rejected:** an access token alone; a typed confirmation phrase alone (an app-side guard only; the app still shows a clear confirmation screen).

### P2-34 · Apple token revocation deferred to Phase 7

- **Decision:** Apple requires apps using Sign in with Apple to revoke the user's Apple tokens through Apple's REST API when an account is deleted. This needs a client secret signed with a key from the Apple Developer Program, so it's deferred to Phase 7. The deletion request already accepts `authorizationCode` for it.
- **Must be done before App Store submission**, or review will reject the app.

---

# Part D — Open questions, required follow-ups and notes for later

## Still to decide

- **Starting weights in a new workout:** pre-filled from last time's actual weights, or from the routine's plan? Recommended: last time's actuals, falling back to the plan.
- **Custom exercise limit:** unlimited for everyone, or a cap? (Hevy's free version limits custom exercises.)
- **Failure sets:** do they match working sets for "previous" values (or only other failure sets), and do they count as working sets in stats?

## Proposed, not yet decided

- **Least-privilege production database user:** in production, the server connects as a user that can only read and write its own tables, not the superuser the Docker image creates locally.

## Required before App Store submission

- Apple token revocation on account deletion (P2-34).
- Production `APPLE_AUDIENCES` contains only the real bundle identifier (P2-30).
- Check the current App Store guideline text on account deletion and Sign in with Apple.

## Notes for later

- **App (Phase 3):** handle `409` on a sign-up retry by logging in (P2-25); on account deletion, wipe local data and tokens (P2-32); refresh tokens on `401` from an expired access token; never hard-code the server address (the VM's IP changes after restarts); omit `name` from the sign-up request when the field is blank (empty strings are rejected).
- **Shared package:** relative imports inside it use `.js` extensions (NodeNext). The first time the app imports from shared again, confirm Metro resolves them.
- **Hosting:** decide how the server runs `@trainapp/shared`'s TypeScript (P2-05); configure `trustProxy` (P2-20); rate-limit counters are per instance; check memory for argon2 (about 64 MB per hash).
- **Housekeeping:** a scheduled cleanup of expired refresh tokens (P2-22); a cleanup job for soft-deleted rows (ARCH-02).
- **Security upgrades in reserve:** layered rate limiting with `rate-limiter-flexible`; a daily per-email failure cap toward NIST's 100-failure guidance; a breached-password check; a grace period for refresh-token reuse.
- **Deferred features:** password reset by email and email verification (need an email provider); hosting and deployment.

## The data design must leave room for

- supersets (exercises grouped together),
- rep ranges (e.g. 6–8 reps instead of exactly 8),
- timed exercises (e.g. plank for 60 seconds),
- goals that track progress across several modules,
- a "merge exercises" feature,
- linking several sign-in methods to one account.

---

# Glossary

| Term | Plain meaning |
| --- | --- |
| **Offline-first** | The app saves everything on the phone first and talks to the server later, when it can. |
| **Sync** | Copying changes between the phone and the server, in both directions. |
| **Pull / Push** | Pull: the phone asks the server for new changes. Push: the phone sends its own changes. |
| **Bookmark (cursor)** | A marker showing how far the phone has already synced, so only new changes are sent. |
| **Unique ID (UUID)** | A long random code that identifies one record. Two devices will never create the same one. UUIDv7 also sorts by creation time. |
| **Safe retry (idempotent)** | Sending the same thing twice has the same result as sending it once, so there are no duplicates. |
| **Conflict** | Two devices changed the same thing before syncing. |
| **Archive / soft delete** | Hiding a record instead of erasing it, so the change can reach other devices and history is kept. |
| **Hard delete** | Actually removing data. Used only for account deletion. |
| **Cascade** | When a row is deleted, rows that point at it are deleted too. |
| **Module** | A self-contained part of the app, such as Training or Food, shown as its own tab. |
| **Migration** | A planned, step-by-step change to how data is stored, saved as a numbered file. |
| **Postgres / SQLite** | Two database systems. Postgres runs on the server; SQLite runs on the phone. |
| **Drizzle** | A tool that lets us describe and query data the same way on both databases. |
| **Monorepo / workspace** | One repository holding several packages (app, server, shared) installed as one project. |
| **Hash** | A one-way fingerprint of a value. Passwords use slow, salted hashing (argon2); random tokens use a fast hash (SHA-256). |
| **Access token** | A short-lived (15-minute) signed token sent with each request to prove who you are. |
| **Refresh token** | A long-lived token used only to get new access tokens. Single-use, rotated each time. |
| **Token family** | All refresh tokens descended from one sign-in. Revoked together on logout or reuse. |
| **JWT** | JSON Web Token: a token that carries its own claims and a signature proving it wasn't changed. |
| **Nonce** | A one-time random value that ties an Apple identity token to one sign-in attempt. |
| **Rate limiting** | Capping how many requests can be made in a time window, to slow down guessing and floods. |
| **Re-authentication** | Proving who you are again (password or Apple) before a destructive action like deleting an account. |
