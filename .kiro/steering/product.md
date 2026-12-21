# Product: TechRace 2023

> Reverse-engineered from the code in this repository. Scope: the player app (`techrace_app/`) and the backend (`techrace_backend/`). The validation app and the automation scripts are described only where the player flow depends on them.

## What it is

TechRace is a one-day, city-wide treasure hunt held in Mumbai on 29 January 2023. About 300 players in roughly 150 teams of two raced to solve 16 clues. Each clue points to a real place. The first team to reach the last location wins.

## Who uses it

| User | Tool | What they do |
|------|------|--------------|
| Team (2 players, one phone logged in) | Player app (Flutter) | Log in, read clues, walk to places, buy hints, use power cards, watch the leaderboard |
| Registration-desk volunteer | Validation app | Moves a team from "waiting for registration" to "waiting for game start" |
| Location volunteer | Validation app | Stands at a clue location, detects the team's phone by Bluetooth beacon, and moves the team to the next clue |
| Organiser | Backend endpoints and the Firebase console | Adds teams and clues, sets the start time, bans cheaters |

## Core game loop

1. A team logs in and waits on a countdown screen.
2. At the start time, every registered team switches to **Playing**.
3. The app shows the current clue and a **meter**, a "hot or cold" distance gauge to the hidden location.
4. Within 100 m of the location, the phone starts broadcasting a Bluetooth beacon.
5. The volunteer's app picks up the beacon and advances the team. The team earns points: a base of 20 plus a bonus for speed.
6. This repeats until clue 16.

## Economy

Points (shown as "TEC" in the app) are the in-game currency. Teams start with 40 points.

- **Earning:** 20 points per solved clue, plus a bonus of 60 minus the minutes taken (never below 0).
- **Spending:** hints and power cards.

| Item | Cost | Effect |
|------|------|--------|
| Hint 1 | 50 points within 5 minutes of the last solve, otherwise 40 | Reveals the first hint |
| Hint 2 | 80 points within 10 minutes of the last solve, otherwise 60 | Reveals the second hint |
| Skip a Location | 200 | Type the place's name. If it's right, skip to the next clue. Once per race, and not after clue 11 |
| Freeze | 125 | The target team can't use power cards and stops broadcasting its beacon for 10 minutes. The target then can't be frozen again for 15 minutes |
| Meter Off | 100 | Hides the target team's distance meter for 15 minutes |
| Invisibility | 130 | Hides your team on the leaderboard and protects it from power cards for 10 minutes |
| Reverse Freeze | 175 | Within 60 seconds of being frozen, unfreeze yourself and freeze the team that froze you |

Teams may also hold coupons (`*_coupon` fields) that make some power cards free.

## Ranking rule

Teams are ranked by:

1. Clue number, highest first.
2. Time of the last solve, earliest first.
3. Points, highest first.

Invisible teams are hidden from other players.

## Fair-play rules

- A team can be logged in on only one device at a time.
- To log in again, the phone must be within 250 m of where the team last logged out.
- More than 3 mock-location detections bans the team.
- On Android, automatic date and time must be switched on.
- Banned teams are logged out and can't log back in.

## Success measures (as observed)

- The event ran on the day with about 150 teams and no reported outage.
- The leaderboard and power-card effects reached phones in real time.
