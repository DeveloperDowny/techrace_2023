# Requirements: TechRace game (player app and backend)

> **How this was written:** reverse-engineered from the code. Each requirement describes what the system does today.
> Where the code does not fully enforce a rule, the requirement carries a **⚠ Gap** note. Gaps link to findings in `design.md` §7.

## Roles

- **Team:** two players sharing one logged-in phone.
- **Volunteer:** desk or location staff using the validation app.
- **Organiser:** sets up teams, clues and the start time.
- **System:** the Express backend together with Firebase.

---

## R1. Team login and session

**User story:** As a team, I want to log in with my team ID and password, so that I can join the race on my phone.

1. WHEN a team submits a team ID that does not exist THEN the system SHALL reply "Team with the given Team ID not found."
2. WHEN a team submits a wrong password THEN the system SHALL reply "Incorrect Password".
3. IF the team is already marked as logged in THEN the system SHALL refuse the login and ask the team to log out on the other device.
4. IF the team's state is `Banned` THEN the system SHALL refuse the login with a disqualification message.
5. IF the team has a saved logout location AND its state is not `WaitingForReg` THEN the system SHALL refuse a login made more than 250 m from that location (status `"2"`).
6. WHEN login succeeds THEN the system SHALL mark the team as logged in, return a signed token, the player names, the start time and the current clue number.
7. WHEN login succeeds THEN the app SHALL fetch and cache the current clue before leaving the login screen.
8. WHEN a team logs out THEN the system SHALL mark it as logged out AND save the phone's location, if one was sent.

> ⚠ Gap (F5): passwords are stored and compared in plain text, and tokens last 1,111 hours.
> ⚠ Gap (F7): steps 3 and 6 are a separate read and write, so two phones logging in together can both succeed.

## R2. Game state and start

**User story:** As an organiser, I want every team to start at the same moment, so that the race is fair.

1. The system SHALL hold each team in exactly one state: `WaitingForReg`, `WaitingForGameStart`, `Playing` or `Banned`.
2. WHEN a desk volunteer registers a team THEN the team SHALL move from `WaitingForReg` to `WaitingForGameStart`.
3. WHEN an organiser sets a new start time THEN the system SHALL store it AND schedule all teams in `WaitingForGameStart` to move to `Playing` at that time.
4. WHEN the start time changes THEN every waiting app SHALL update its countdown without a restart.
5. WHEN a team's state changes THEN the app SHALL switch to the matching screen (waiting or game) without user action.
6. WHEN a team's state becomes `Banned` THEN the app SHALL log the team out.

> ⚠ Gap (F8): the start is scheduled with an in-memory timer. A server restart before the start time loses it, and an organiser must start the game by hand.
> ⚠ Gap (F3): state-change endpoints accept any valid team token, not only volunteer tokens.

## R3. Clues and routes

**User story:** As a team, I want to see my current clue, so that I can work out where to go.

1. The system SHALL give each team a clue ID made of the clue number and a route number (1 or 2), chosen at random each time the team advances.
2. WHEN the app asks for the current clue THEN the system SHALL return the clue text, its type, and the location's coordinates. It SHALL NOT return the hints.
3. The race SHALL have a fixed last clue number, stored in RTDB as `last_clue` (16 in 2023).

## R4. Proximity and clue validation

**User story:** As a team, I want my arrival at a location to be confirmed, so that I can move to the next clue.

1. WHILE the team is `Playing`, the app SHALL track its distance to the current location.
2. WHEN the phone is within 100 m AND the team is not frozen THEN the app SHALL broadcast a Bluetooth beacon that identifies the team.
3. WHEN the phone moves beyond 100 m OR the team is frozen THEN the app SHALL stop broadcasting.
4. WHEN a location volunteer detects the beacon AND the team is on that location's clue AND at least 5 minutes have passed since its last solve THEN the system SHALL advance the team by one clue, pick a new route, reset both hints, and record the solve time.
5. WHEN a team advances THEN the system SHALL add 20 + max(0, 60 − minutes since the last solve) points.
6. WHEN a team advances THEN the app SHALL celebrate, load the new clue and drop a pin for the solved location.

> ⚠ Gap (F2): steps 4 and 5 are done by the validation app writing straight to RTDB, using the volunteer phone's clock.

## R5. Hints

**User story:** As a team that is stuck, I want to buy a hint, so that I can keep moving.

1. Each clue SHALL have at most two hints, revealed in order.
2. WHEN the team asks for hint 1 within 5 minutes of its last solve THEN it SHALL cost 50 points; after that it SHALL cost 40.
3. WHEN the team asks for hint 2 within 10 minutes of its last solve THEN it SHALL cost 80 points; after that it SHALL cost 60.
4. IF the resulting balance would be below 0 THEN the system SHALL refuse with "Insufficient points."
5. WHEN a hint is bought THEN the system SHALL write the hint text and type to the team node, and the app SHALL show it.

> ⚠ Gap (F1): the app works out the price and sends the new balance. The server stores that balance without checking it.

## R6. Power cards

**User story:** As a team, I want to use power cards, so that I can gain an edge or slow down rivals.

General rules:

1. IF the team is frozen THEN it SHALL NOT use any power card except Reverse Freeze.
2. IF the target team is invisible THEN the system SHALL refuse any card aimed at it, except Reverse Freeze.
3. IF the team cannot afford the card THEN the system SHALL refuse with "Insufficient points."
4. IF the team holds a coupon for the card THEN the card SHALL cost 0 AND use up one coupon.
5. The system SHALL NOT apply two cards involving the same team at the same moment.

Card rules:

6. **Skip a Location (200):** WHEN the typed guess, ignoring case and extra spaces, matches one of the clue's accepted names THEN the team SHALL advance as in R4.4–R4.5. Any guess, right or wrong, SHALL use up the team's only skip. The card SHALL NOT be usable after clue 11.
7. **Freeze (125):** the target SHALL be frozen for 10 minutes. IF the target was frozen less than 25 minutes ago (10 minutes frozen plus 15 minutes of cooldown) OR is frozen now THEN the system SHALL refuse.
8. **Reverse Freeze (175):** WHEN used within 60 seconds of being frozen THEN the system SHALL unfreeze the team AND freeze the team that froze it. That second freeze cannot itself be reversed.
9. **Meter Off (100):** the target's distance meter SHALL be off for 15 minutes. IF it is already off THEN the system SHALL refuse.
10. **Invisibility (130):** the team SHALL be hidden and protected for 10 minutes. IF it is already invisible THEN the system SHALL refuse.
11. WHEN an effect's time runs out THEN the system SHALL undo it automatically.
12. WHEN an effect starts or ends on a team THEN that team's app SHALL show a banner and a local notification.

> ⚠ Gap (F1): the card price is taken from a balance the app sends.
> ⚠ Gap (F6): rule 5 is not enforced, because the lock is released before the card finishes.
> ⚠ Gap (F8): rule 11 depends on in-memory timers.

## R7. Leaderboard

**User story:** As a team, I want to see where I stand, so that I can decide what to do next.

1. The app SHALL rank teams by clue number (highest first), then time of last solve (earliest first), then points (highest first).
2. WHEN any team's data changes THEN the leaderboard SHALL update live.
3. WHILE a team is invisible, other teams SHALL NOT see it on the leaderboard.

## R8. Fair play

1. WHEN the app detects a mock GPS location THEN it SHALL block play until the app restarts. After more than 3 detections the team SHALL be banned.
2. WHILE the app runs on Android, it SHALL require automatic date, time and time zone.
3. An organiser SHALL be able to ban a team, and the app SHALL log that team out (see R2.6).

> ⚠ Gap (F2): the ban in step 1 is written by the app itself, so the database must accept writes from player phones.

## Non-functional requirements (as observed)

- **Scale:** about 150 teams and 300 players for one day. The RTDB export holds 147 team nodes.
- **Latency:** power-card effects and the leaderboard update within seconds, through RTDB listeners.
- **Availability:** a single backend process. The app finds it through `base_url`, so it can be moved during the event.
- **Observability:** console logs only.
- **Security:** a JWT on most endpoints. See design §7 for the findings.

## Out of scope

- The internals of the validation app.
- Bulk clue upload and participant email scripts.
- Admin tooling beyond the backend endpoints.
