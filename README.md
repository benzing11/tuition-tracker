# Tuition Tracker

An offline attendance and fees manager for a single tuition class. Built for the admin — one person, one phone, no accounts and no server.

## What it does

- **Students** — name, class, school, phone / WhatsApp and monthly fee.
- **Attendance** — mark present or absent per weekday session (AM and PM), with today's totals and a this-week view.
- **Fees** — per-student monthly fee, an unpaid-this-month list, and a monthly fee reset.
- **Home** — total students, present / absent today, fees pending.
- Everything is saved in `localStorage`, so it keeps working with no connection.

## Stack

Vanilla HTML, CSS and JavaScript in `app/`, wrapped for Android with Capacitor 6. No framework and no build step for the web app.

## Run in the browser

Open `app/index.html`.

## Build the Android app

```bash
npm install
npm run build   # npx cap sync android, then assembleDebug
```

The APK lands in `android/app/build/outputs/apk/debug/`. On Windows the build script uses `gradlew.bat`; on macOS or Linux run `./gradlew assembleDebug` inside `android/` instead.
