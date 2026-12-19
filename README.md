# Attendance Tracker

[![Deploy Web to GitHub Pages](https://github.com/harshatula/Attendance-Tracker/actions/workflows/deploy-web.yml/badge.svg)](https://github.com/harshatula/Attendance-Tracker/actions/workflows/deploy-web.yml)

A cross-platform student attendance tracker (branded **Attendify** on the sign-in screen) built with **Expo (React Native + React Native Web)** and **Firebase (Authentication + Cloud Firestore)**. Track daily classes and labs against a customizable target percentage, preview the impact of attending or skipping a class before marking it, and sync everything across devices.

**Live Web App:** [https://harshatula.github.io/Attendance-Tracker/](https://harshatula.github.io/Attendance-Tracker/)

---

## Features

- **Home Dashboard & Action Plan**
  - Displays overall semester attendance percentage against your target goal.
  - Automatically switches between **Safe Zone** (number of safe bunks remaining) and **Critical Zone** (consecutive classes needed plus an estimated day count based on upcoming scheduled slots).
- **Interactive Timetable**
  - One-tap **Attend**, **Bunk**, and **Undo** actions with live **If Attend** / **If Bunk** percentage projections.
  - Automatic weighting: **Class = 1**, **Lab = 2**, while **Break** and **Activity** slots are excluded from attendance totals.
  - Per-slot **subject swap** overrides, per-class **notes**, and **Holiday Mode** toggles with selective class overrides for days when only specific sessions run.
- **Analytics & Breakdown**
  - Filterable by month (`Filter by Month`) or viewed across the full active semester.
  - Shows total conducted, attended, bunked, required/available classes, current attendance streak, and per-subject breakdowns.
- **Attendance History & Bunked Details**
  - Month-grouped day-by-day history with **All**, **Present**, and **Absent** filters.
  - Dedicated **Bunked Details** screen summarizing all missed classes grouped by month and day.
- **Settings & Personalization**
  - Edit display name, target attendance percentage, semester name, and semester start/end dates.
  - **Prior Attendance** import (percentage only) for mid-semester switchers, auto-estimated against the timetable from the semester start date.
  - **Saturday Mirrors** (`Holiday` or mirror `Mon`–`Fri`) and **Start Fresh** semester reset.
  - Dark, Light, and System theme modes with preset swatches and a color-wheel accent picker (automatically switches to `#ff3333` alert red when below target).
  - Account password updates and sign-out via Firebase Auth.
- **Cloud Sync & Data Hygiene**
  - Sign in with an email address or a short User ID (automatically mapped to `<id>@attendify.app`).
  - Syncs per-user state to Firestore under `users/{uid}`, migrates legacy ISO timestamp keys to local `YYYY-MM-DD_itemId` keys, and prunes records dated before the active semester start.
- **Optional Android Widget Bridge**
  - Includes `src/native/AttendanceWidgetModule.js` to push attendance totals and next-class details to an Android home screen widget and apply pending widget updates on startup (safely no-ops on web, iOS, or builds without the native widget module).

---

## Tech Stack

| Layer | Libraries / Tools |
| --- | --- |
| Framework | Expo `~55.0.26`, React Native `0.83.6`, React `19.2.0` |
| Web Runtime | React Native Web `^0.21.0`, `@expo/metro-runtime` `~55.0.12` |
| Navigation | React Navigation v7 (`native`, `native-stack`, `bottom-tabs`) |
| Backend & Auth | Firebase `^12.13.0` (Authentication, Cloud Firestore, Analytics where supported) |
| UI & Local Storage | `expo-blur`, `expo-font`, `@expo-google-fonts/bebas-neue`, `@react-native-community/datetimepicker`, `react-native-wheel-color-picker`, `@react-native-async-storage/async-storage` |
| Deployment | GitHub Actions → GitHub Pages (web), EAS Build config (Android/iOS) |

---

## Project Structure

```text
Attendance-Tracker/
├── .github/workflows/
│   └── deploy-web.yml          # Builds and deploys the Expo web app to GitHub Pages
├── assets/
│   └── adaptive-icon.png       # App icon and Android adaptive icon foreground
├── src/
│   ├── config/
│   │   ├── firebaseConfig.js   # Firebase app, Auth, Firestore, and Analytics setup
│   │   └── schedules.js        # Default timetable, semester metadata, and subject list
│   ├── context/
│   │   └── AppContext.js       # Global state, auth, Firestore sync, stats, and widget sync
│   ├── native/
│   │   └── AttendanceWidgetModule.js  # Optional Android native widget JS bridge
│   ├── screens/
│   │   ├── LoginScreen.js             # Sign-in and account registration
│   │   ├── DashboardScreen.js         # Home summary and Safe/Critical Zone action plan
│   │   ├── ScheduleScreen.js          # Daily timetable, marking, swaps, notes, holidays
│   │   ├── StatsScreen.js             # Analytics, month filter, streak, subject breakdown
│   │   ├── AttendanceHistoryScreen.js # Filterable day-by-day attendance log
│   │   ├── BunkedDetailsScreen.js     # Missed classes grouped by month and day
│   │   ├── ProfileScreen.js           # Settings, Saturday mirrors, theme, account controls
│   │   └── SubjectDetailScreen.js     # Present in repo; not currently mounted in App.js
│   └── utils/
│       └── semesterUtils.js    # Local date parsing, semester pruning, days-needed estimator
├── App.js                      # Font loading, custom pill tab bar, and navigation stacks
├── app.config.js               # Applies optional EXPO_BASE_URL for subpath web hosting
├── app.json                    # Expo app metadata, Android package ID, and EAS project ID
├── eas.json                    # EAS Build profiles (development, preview APK, production)
├── index.js                    # Expo root component registration
├── metro.config.js             # Default Expo Metro configuration
└── package.json                # Dependencies and npm scripts
```

---

## Attendance Calculations

Let $A$ be attended slots, $C$ be conducted slots, and $t = \text{target} / 100$.

- **Overall percentage:** `0%` when $C = 0$, otherwise `(A / C) × 100` (displayed to 1 decimal on Home, computed to 2 decimals internally).
- **Safe bunks** (when $C > 0$ and attendance ≥ target):
  ```text
  safeBunks = floor((A / t) - C)
  ```
- **Consecutive classes required** (when $C > 0$, attendance < target, and $t < 1$):
  ```text
  classesNeeded = ceil((t × C - A) / (1 - t))
  ```
- **Estimated days needed:** Walks forward day-by-day from today using unmarked non-break/non-activity slot weights (respecting `dailyConfigs` overrides and `saturdaySchedule`) until accumulated slots reach `classesNeeded`.

---

## Customizing the Timetable

The repository ships with the **B.Tech (R24), Semester VI (AY 2026–27) — CSE-AIML (CSM) Section B** timetable in [`src/config/schedules.js`](src/config/schedules.js) (default start date: `2026-11-24`).

To adapt the app for another branch, semester, or section:
1. Update `DEFAULT_SECTION`, `DEFAULT_SEMESTER_NAME`, and `DEFAULT_SEMESTER_START`.
2. Edit the `Mon`–`Sat` entries under `SCHEDULES` using `type` values `'Class'`, `'Lab'` (counts as `2`), `'Break'`, or `'Activity'` (excluded from totals).
3. Update the static section label in `src/screens/LoginScreen.js` and `src/screens/ProfileScreen.js` if you want the displayed label to match your section.

---

## Getting Started

### Prerequisites

- **Node.js 20+** (matches the GitHub Actions build environment) and **npm**
- Expo CLI is invoked via `npx expo` / npm scripts (no global install required)

### Run Locally

```bash
git clone https://github.com/harshatula/Attendance-Tracker.git
cd Attendance-Tracker
npm install
```

Available scripts from `package.json`:

| Command | Action |
| --- | --- |
| `npm start` | Start the Expo development server |
| `npm run web` | Run the app in a web browser |
| `npm run android` | Build and run on an Android device/emulator |
| `npm run ios` | Build and run on an iOS simulator/device |

### Firebase Setup (for Forks / Separate Instances)

`src/config/firebaseConfig.js` connects to Firebase Auth and Cloud Firestore (using `AsyncStorage` persistence on native platforms and `experimentalForceLongPolling: true` on Android). If you fork this project for your own deployment:

1. Create a Firebase project and replace the config object in `src/config/firebaseConfig.js`.
2. Enable **Email/Password** authentication and create a **Cloud Firestore** database.
3. Add your web hosting domain (for example, `<username>.github.io`) to **Authentication → Settings → Authorized domains**.
4. Configure Firestore Security Rules so each user can only read/write their own document under `users/{request.auth.uid}`.

---

## Deployment

### Web (GitHub Pages)

Every push to `main` or `master` (or a manual run via **Actions → Deploy Web to GitHub Pages**) runs [`.github/workflows/deploy-web.yml`](.github/workflows/deploy-web.yml), which:

1. Installs dependencies with `npm ci`.
2. Runs `npx expo export --platform web` with `EXPO_BASE_URL=/${{ github.event.repository.name }}` (picked up by `app.config.js`).
3. Adds `dist/.nojekyll` and copies `dist/index.html` to `dist/404.html` for SPA routing fallback.
4. Publishes `dist/` to GitHub Pages.

### Android (EAS Build)

Build profiles are configured in `eas.json`:

- `development` — Internal development client (`expo-dev-client`)
- `preview` — Internal Android APK (`buildType: "apk"`)
- `production` — Standard production build profile

---

## Known Notes

- The repository tracks only the Expo/JS source; generated `/android` and `/ios` folders are gitignored. The native Android widget implementation referenced by `src/native/AttendanceWidgetModule.js` is not included in this repository.
- `src/screens/SubjectDetailScreen.js` exists in the repo but is not currently registered in the navigation stack in `App.js`.
