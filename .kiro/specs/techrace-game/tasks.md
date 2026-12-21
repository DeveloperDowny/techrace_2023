# Implementation plan: making TechRace server-authoritative

> This builds on `design.md` §7 (findings) and the recommended direction in `system-design-alternatives.md` (Design B).
> Order: protect the race first, then fix correctness, then tidy up. Each task is roughly 2–4 hours.

- [ ] 1. Lock down access
- [ ] 1.1 Verify every token
  - In `middleware/auth.js`, drop the "500 or more characters means decode only" branch and always call `jwt.verify`
  - Return HTTP 401 when the token is missing or invalid
  - Add Jest tests: a valid token passes; a forged token, a long garbage token and no token all fail
  - _Requirements: R1.6 · Findings: F4_
- [ ] 1.2 Separate team and volunteer access
  - Use `volunteer_auth.js` on every `/volunteers/*` action and on `/game/change_state`, and require `vid` in the token
  - Add auth to `/users/new_user` and `/game/add_clue` (volunteer or organiser only)
  - Remove `/game/get_next_clue` and `/game/update_balance`
  - Test that a team token is refused on each organiser route
  - _Requirements: R2.3, R8.3 · Findings: F3, F1_
- [ ] 1.3 Credentials
  - Hash passwords with bcrypt or argon2, and add a one-off migration script
  - Shorten token lifetime to the event day (about 18 hours)
  - Move secrets out of git, rotate the Firebase and JWT keys, and add `.env.example`
  - _Requirements: R1 · Findings: F5_

- [ ] 2. Make the server the only writer of game state
- [ ] 2.1 Write RTDB security rules
  - Phones may read their own team node, `start_datetime`, `base_url`, `last_clue` and a public `leaderboard` node
  - Phones may write nothing
  - Add `database.rules.json` to the repo and test it with the Firebase emulator
  - _Requirements: R4, R8 · Findings: F2_
- [ ] 2.2 Add `POST /validation/advance` for the validation app
  - Takes `tid`, `clue_no` and `vid`, and runs the R4.4–R4.5 checks on the server
  - Update `gamevalidate.dart` to call it instead of writing to RTDB
  - _Requirements: R4.4, R4.5 · Findings: F2, F9_
- [ ] 2.3 Add `POST /game/report_mock_location`
  - The server counts reports and bans the team after more than 3
  - Remove the app's own write of `state: "Banned"`
  - _Requirements: R8.1 · Findings: F2_

- [ ] 3. Compute every balance on the server, atomically
- [ ] 3.1 Add a `spend(tid, cost, extraUpdates)` helper
  - Use an RTDB `transaction()` on the team node: read the balance, check it covers the cost, write the new balance and the extra fields in one step
  - Unit-test it, including two spends at the same moment
  - _Requirements: R5.4, R6.3 · Findings: F1, F6_
- [ ] 3.2 Move the hint and card prices to the server
  - The hint price comes from the server clock and `prev_clue_solved_timestamp`
  - Each card's cost comes from a table on the server; ignore `current_balance` and `updated_balance` from the app
  - Update `HomeController` to send only the action and its target
  - _Requirements: R5.2, R5.3, R6 · Findings: F1_
- [ ] 3.3 Apply effects to two teams in one transaction
  - For Freeze and Reverse Freeze, write both team nodes with a single multi-path update after the checks pass
  - Remove `lockMap`, which the transaction replaces
  - _Requirements: R6.5, R6.7, R6.8 · Findings: F6_
- [ ] 3.4 Make login atomic
  - Set `is_logged_in` with a Firestore transaction, so that only one of two logins happening together succeeds
  - _Requirements: R1.3 · Findings: F7_

- [ ] 4. Replace timers with stored expiry times
- [ ] 4.1 Store the effect's end time instead of a flag
  - Store `frozen_until`, `meter_off_until` and `invisible_until` as server timestamps
  - Rules treat an effect as active while `now < *_until`
  - The app shows a countdown to `*_until`
  - _Requirements: R6.11 · Findings: F8, F9_
- [ ] 4.2 Start the game from stored data
  - A team counts as `Playing` when its state is `WaitingForGameStart` and `now ≥ start_datetime`
  - Keep `set_everyone_playing` as a manual backup
  - Remove `futureUndo`, `futureSetToPlaying` and `reset_future_undos`
  - _Requirements: R2.3 · Findings: F8_
- [ ] 4.3 Use one clock
  - Use `ServerValue.TIMESTAMP` (milliseconds since 1970, UTC) for all stored times
  - Parse old string dates only in a migration
  - _Findings: F9_

- [ ] 5. Leaderboard as derived data
- [ ] 5.1 Keep a public `leaderboard/<tid>` node with only `{rank fields, names, is_hidden}`
  - The server updates it in the same multi-path write as each advance or Invisibility change
  - Point `leaderboard.dart` at this node
  - _Requirements: R7 · Findings: F11_

- [ ] 6. Tidy up
- [ ] 6.1 Return real HTTP error codes (400, 401, 403, 409) and keep the `status` field for the current app
- [ ] 6.2 Move collection names (`dummy_teams`, `dummy_clues`, `test`) into config, set for each environment
- [ ] 6.3 Delete dead code (`register_team`, `getHintCommon`, commented-out blocks) and replace `console.log` with a small logger
  - _Findings: F12_

## Optional, depending on goals

- [ ] 7.1 Server-side meter: return distance bands ("< 100 m", "< 500 m", "far") instead of coordinates, if hiding the destination matters more than smooth meter animation (F10)
- [ ] 7.2 Append-only `events/` log of every action, for audits and disputes (see Design D)
