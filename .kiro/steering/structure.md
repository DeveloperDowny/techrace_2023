# Project structure

```
techrace_2023/
├── techrace_app/               Player app (Flutter)          ← in scope
│   └── lib/
│       ├── main.dart           Startup: permissions, Firebase, base URL, first screen
│       ├── api/                REST client (api.dart) and Dio wrapper (network_util.dart)
│       ├── controllers/        GetX controllers: Login, State, Waiting, Home
│       ├── model/              RTDB listeners feeding the controllers
│       │   ├── StateModel.dart     team/state → which screen to show
│       │   ├── WaitingModel.dart   start_datetime → countdown
│       │   └── HomeModel.dart      team node changes → clue, points, effects
│       ├── pages/              Login, registration (QR and admin beacon), waiting screens
│       ├── utils/              Leaderboard, meter and beacon (locmeter.dart), timers,
│       │                       power-card catalogue (PowerUps.dart), local storage
│       ├── client/             Location and Bluetooth permissions, automatic-time check
│       ├── home.dart, map.dart, gamesheet.dart, islandanim.dart   Main game UI
│       └── components/         Power-card duration widgets
├── techrace_backend/server/    Express API                    ← in scope
│   ├── index.js                App wiring and route mounting
│   ├── routes/                 game.js, login.js, users.js, volunteers.js, mtest.js
│   ├── controllers/            Request handlers; game.js holds the power-card rules
│   ├── models/                 RTDB and Firestore access (game, user, volunteer)
│   ├── middleware/             auth.js (used everywhere); volunteer_auth.js (unused)
│   ├── database/               Firebase Admin (RTDB) and Firestore client setup
│   ├── utils/GameStates.js     State name constants
│   └── tests/                  Jest tests
├── techrace_validation_app/    Volunteer app (Flutter)        ← out of scope
├── automation_script_for_adding_clues/        Python: bulk clue upload
├── automation_script_for_emailing_participants/
└── firebase_data/              Exports of RTDB and Firestore from the event
```

## Layering inside the backend

`routes → controllers → models → database`

- **Controllers** hold the business rules: costs, cooldowns, guess checking.
- **Models** read and write Firebase.
- **Timers** for power-card expiry live in the controller as `setTimeout` (see `futureUndo`).

## Layering inside the app

`pages and widgets → controllers (GetX observables) ← models (RTDB streams)`, plus `api/` for REST calls.

- The UI reacts to observables.
- Models push RTDB changes into the observables.
- REST responses mostly show a snackbar. The real state change arrives through the RTDB listener.

## Naming

- Dart files mix `PascalCase.dart` (controllers, models) and `snake_case.dart` (pages). Keep each folder's existing style.
- RTDB fields use `snake_case`. Some names keep their original spelling and are part of the data contract, for example `is_freezed` and `freezed_on`. Don't rename them without migrating the data.
- Clue IDs (`cid`) are `"<clue_no><route>"`. For example, `"72"` is clue 7 on route 2.
