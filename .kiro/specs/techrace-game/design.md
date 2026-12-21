# Design: TechRace game (as built)

> Reverse-engineered from `techrace_app/` and `techrace_backend/`. Requirement IDs (R1–R8) refer to `requirements.md`. Finding IDs (F1–F12) are listed in §7.
> Alternative designs and their trade-offs are in `system-design-alternatives.md`.

## 1. Overview

TechRace is a **shared-database design**: Firebase is the hub.

- The **Express backend** handles login and the rules that cost points: hints and power cards.
- **Live state** sits in Firebase Realtime Database (RTDB). All phones listen to it, so changes reach them in seconds.
- **Three kinds of writer** change that state: the backend, the volunteers' validation app, and, in one case, the player app.
- **Proximity is proven physically.** The player's phone broadcasts a Bluetooth beacon near the location, and a volunteer's phone picks it up.

## 2. Architecture

```mermaid
flowchart LR
    subgraph Phones
        P[Player app<br/>Flutter]
        V[Validation app<br/>Flutter, volunteers]
    end
    subgraph Server["Express server :5000"]
        R[routes] --> C[controllers<br/>rules, costs, timers] --> M[models]
    end
    subgraph Firebase
        RT[(Realtime DB<br/>team state, start time,<br/>base_url, last_clue)]
        FS[(Firestore<br/>team logins, clues,<br/>volunteers)]
    end

    P -- "REST + JWT<br/>login, hints, power cards, clue text" --> R
    P -- "listen: own team, all teams, start time<br/>read: base_url" --> RT
    P -. "write: state=Banned (mock GPS)" .-> RT
    V -- "write: advance clue, points,<br/>register team" --> RT
    P -. "Bluetooth beacon within 100 m" .-> V
    M -- "Admin SDK" --> RT
    M -- "web client SDK" --> FS
```

## 3. Components

### 3.1 Player app

| Part | Role | Main files |
|------|------|-----------|
| Start-up | Asks for permissions (location, Bluetooth, notifications), checks automatic time on Android, initialises Firebase, reads `base_url`, and picks the first screen from the stored team ID | `main.dart`, `client/` |
| Login | Calls `/login` with GPS position, stores the token, caches clue 1, reads player names and `last_clue` from RTDB | `controllers/LoginController.dart` |
| State router | Listens to `teams/<tid>/state` and swaps screens | `controllers/StateController.dart`, `model/StateModel.dart` |
| Countdown | Listens to `start_datetime` | `controllers/WaitingController.dart`, `model/WaitingModel.dart` |
| Game | Listens for changes in the team's own node: clue, balance, hints, effects. Calls REST for actions | `controllers/HomeController.dart`, `model/HomeModel.dart` |
| Meter and beacon | GPS stream, mock-GPS check, distance to clue, starts and stops the beacon | `utils/locmeter.dart`, `client/location.dart` |
| Leaderboard | Listens to the whole teams node and sorts it on the phone | `utils/leaderboard.dart` |

### 3.2 Backend

| Endpoint | Auth | Purpose |
|----------|------|---------|
| `POST /login` | none | Team login (R1) |
| `POST /users/logout` | team | Logout and save location (R1.8) |
| `POST /users/new_user` | **none** | Create a team in Firestore and RTDB |
| `POST /game/get_clue_from_cid` | team | Current clue without hints (R3.2) |
| `POST /game/get_hint` | team | Buy the next hint (R5) |
| `POST /game/powerups/:pid` | team | Power cards 1–5 (R6) |
| `POST /game/get_next_clue` | team | Sets the clue number and balance from the request body (legacy) |
| `POST /game/update_balance` | team | Sets the balance from the request body (legacy) |
| `POST /game/change_state` | team | Sets **any** team's state from the body |
| `POST /game/add_clue` | **none** | Writes a clue to Firestore |
| `POST /volunteers/login` | none | Volunteer login |
| `POST /volunteers/change_state`, `set_everyone_playing`, `update_start_datetime`, `reset_future_undos` | team token accepted | Organiser actions (R2) |
| `POST /volunteers/register_team` | none | Broken and unused; the desk writes to RTDB directly |

## 4. Data model

### 4.1 Realtime Database

```
/
├── base_url            string   backend address, read by the app
├── start_datetime      string   ISO time of the race start
├── last_clue           int      16
└── dummy_teams/<tid>            one node per team (147 in the export)
    ├── p1, p2                       player names
    ├── state                        WaitingForReg | WaitingForGameStart | Playing | Banned
    ├── current_clue_no, cid         e.g. 7 and "72"
    ├── balance                      int
    ├── prev_clue_solved_timestamp   string
    ├── hint_1, hint_2, hint_1_type, hint_2_type   "-999" when locked
    ├── is_freezed, freezed_on, freezed_by
    ├── is_meter_off, meter_off_on
    ├── is_invisible, invisible_on
    ├── no_guessed_used              skips used (max 1)
    ├── logout_loc_lat, logout_loc_lng
    └── *_coupon (optional)          free-card counters
```

### 4.2 Firestore

| Collection | Key | Fields |
|-----------|-----|--------|
| `test` | team ID | `password`, `p1`, `p2`, `is_logged_in` |
| `dummy_clues` | `cid` | `clue`, `clue_type`, `lat`, `long`, `hint_1`, `hint_1_type`, `hint_2`, `hint_2_type`, `guess_options[]` |
| `dummy_admin_volunteers` | volunteer ID | `password` |

The collection names still carry their test-era prefixes (F12).

## 5. Key flows

### 5.1 Reaching a location

```mermaid
sequenceDiagram
    participant P as Player app
    participant V as Validation app
    participant DB as RTDB
    participant S as Server
    P->>P: GPS update, distance to clue ≤ 100 m, not frozen
    P-->>V: Bluetooth beacon (UUID derived from team ID)
    V->>DB: read team clue no., balance, last solve time
    V->>V: check right clue, at least 5 min since last solve
    V->>DB: update cid, clue no. +1, balance + points, solve time, reset hints
    DB-->>P: child changed: current_clue_no
    P->>P: confetti and notification
    P->>S: POST /game/get_clue_from_cid
    S-->>P: clue text and coordinates
```

### 5.2 Using a power card (Freeze)

1. The app sends `pid=2`, `opp_tid`, `current_balance` (from its own copy) and `ask_timestamp` (from the phone clock).
2. The server checks that neither team is in `lockMap`, then adds both.
3. The server checks that the target is not invisible.
4. The handler runs **without `await`**, and `finally` removes the lock straight away (F6).
5. The handler reads both teams and checks the cost against the balance the app sent, the target's frozen flag and the cooldown.
6. It writes the target's frozen flag and the attacker's balance as `current_balance − cost` (F1).
7. It calls `setTimeout(10 min)`, which will write `is_freezed: false` (F8).
8. The target's app receives the `is_freezed` and `freezed_on` changes, shows a banner and starts a 60-second Reverse Freeze countdown.

## 6. Cross-cutting design choices worth keeping

- **Discovery through `base_url` in RTDB.** The server moved during development (tunnel, droplet) with no app release needed.
- **Physical proof of presence.** A volunteer's phone has to hear the beacon, so faking GPS alone is not enough to advance.
- **Push, not poll.** RTDB listeners give live effects and a live leaderboard with no WebSocket code.
- **Random routes.** Splitting teams across two routes per clue spreads crowds at each location and makes copying harder.

## 7. Findings

These are ordered by impact on fairness and safety.

| ID | Finding | Where | Effect |
|----|---------|-------|--------|
| F1 | **The app decides balances.** Hints and power cards store a balance the app computed; `update_balance` and `get_next_clue` set balance and clue number straight from the request | `controllers/game.js` | A modified app can set any balance or clue |
| F2 | **Phones write game state directly to RTDB.** The validation app advances teams; the player app writes its own ban. The repo has no security rules file | `gamevalidate.dart`, `locmeter.dart` | The database must allow phone writes, so a player could edit their own node |
| F3 | **Organiser endpoints accept team tokens.** `volunteer_auth.js` is never used; `new_user` and `add_clue` have no auth | `routes/volunteers.js`, `routes/game.js`, `routes/users.js` | Any team can ban others or move the start time |
| F4 | **Token check can be skipped.** Tokens of 500 or more characters are decoded but not verified | `middleware/auth.js` | Combined with F3, organiser actions need no real login |
| F5 | **Credentials.** Plain-text passwords; tokens valid for 1,111 hours; `.env` committed | `controllers/login.js`, `.env` | Leaks are easy and long-lived |
| F6 | **Lost updates.** Balance is read, changed and written back by three writers with no transaction. `lockMap` is released before the work ends | `game.js`, validation app | Points can be lost or doubled under load |
| F7 | **Login race.** "Is logged in?" check and "set logged in" are separate steps | `login.js` | Two phones can log in at once |
| F8 | **Timers in memory.** Effect expiry and game start use `setTimeout`. The recovery endpoint has a reversed condition and uses `moment` without importing it | `game.js`, `volunteers_model.js` | A restart leaves teams frozen or invisible |
| F9 | **Clocks.** Rules use phone clocks (`ask_timestamp`, volunteer's solve time) in mixed formats without time zones | app, validation app, `game.js` | A wrong clock changes points and cooldowns |
| F10 | **Destination sent early.** Clue coordinates go to the phone so the meter can work | `get_clue_from_cid` | A modified app can show the answer |
| F11 | **Leaderboard over-reads.** Every phone listens to every field of every team | `leaderboard.dart` | Data use grows with teams² and exposes private fields |
| F12 | **Leftovers.** Test collection names in live paths, HTTP 200 for errors, broken `register_team`, heavy console logging | many | Harder to run and debug |

## 8. Testing (as built)

- Backend: two Jest tests (`tests/mtest.test.js`, `tests/volunteer.test.js`).
- App: one controller test (`test/LoginController_test.dart`).
- No tests cover the points or power-card rules, which matter most for fairness. `tasks.md` adds them first.
