# Tech stack and conventions

> Reverse-engineered from the code. This describes what is there, not what is ideal. See `.kiro/specs/techrace-game/design.md` for known gaps.

## Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Player app | Flutter (Dart), GetX for state and navigation | Android and iOS |
| Backend | Node.js, Express, ES modules (Babel config present) | One process on port 5000 |
| Live game state | Firebase Realtime Database (RTDB) | Team nodes, start time, base URL, last clue number |
| Team login and clue content | Cloud Firestore | Team credentials (collection `test`), clues (`dummy_clues`), volunteer credentials |
| Auth | JSON Web Tokens (`jsonwebtoken`), HS256 shared secret | Token holds `tid` (team) or `vid` (volunteer) |
| Time | `moment-timezone` set to `Asia/Kolkata` on the server; `DateTime.now()` on phones | |
| Location | `geolocator` (GPS, mock detection), `google_maps_flutter` | |
| Proximity proof | iBeacon broadcast (`flutter_beacon`, `beacon_broadcast`) | Beacon UUID is derived from the team ID |
| Local storage | `get_storage` | Token, team ID, cached clue 1, map markers |
| HTTP client | `dio` | Form-data bodies, `Authorization: Bearer <jwt>` |
| Tests | Jest (backend; two small tests), `flutter_test` (one controller test) | |

## How the pieces talk

- **App → backend (REST):** login, logout, hints, power cards, clue text.
- **App ↔ RTDB (direct SDK):** it listens to its own team node, the whole teams node (for the leaderboard) and `start_datetime`. It also reads `base_url`. It writes directly in one case: setting `state: "Banned"` after repeated mock locations.
- **Validation app → RTDB (direct SDK):** it moves teams forward and changes their state.
- **Backend → RTDB (Admin SDK) and Firestore (web client SDK).**
- **Service discovery:** the app reads the backend address from RTDB `base_url` at startup and at login. This lets the server move (for example, to a new droplet or tunnel) without an app update.

## API conventions (as built)

- All endpoints use `POST`, except `GET /` and `GET /test`.
- Every response returns HTTP 200. Success or failure is in the body: `status: "1"` means success, `"0"` means failure, and `"2"` means a domain-specific outcome (wrong guess, or cheating detected at login).
- Field names use `snake_case`.
- Sentinel values replace `null`: `"-999"` means "not set" (hints, opponent ID, logout location). Unused timestamps hold a placeholder date in 2020.
- Timestamps are strings. Some are ISO 8601; some come from Dart's `DateTime.toString()` (for example `2023-01-29 14:44:13.520493`, with no time zone).

## Game constants (server, `controllers/game.js`)

| Constant | Value |
|----------|-------|
| `freezeDuration` | 600 s |
| `freezeCooldownDuration` | 900 s |
| `meterOffDuration` | 900 s |
| `invisibilityDuration` | 600 s |
| Hint 1 lock | 300 s |
| Hint 2 lock | 600 s |
| Starting balance | 40 |
| Points per clue | 20, plus a speed bonus of max(0, 60 − minutes) |
| Re-login radius | 250 m |
| Beacon start radius | 100 m |
| Meter animation radius | 500 m |

## Working rules for future changes

- Treat `.env`, `env/` and `mfirebase_config.js` as secrets. The repo includes them for teaching purposes only. Rotate them before reusing this code.
- Keep RTDB node names in one place. The app uses `fbTeam` in `main.dart`; the backend uses `teamRef` in each model file. Today they point at `dummy_teams`.
- Any rule that affects points or fairness belongs on the server, not in the app.
