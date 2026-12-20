# COURT MODE

A mobile-first badminton training tracker built with HTML, CSS, and vanilla JavaScript. It is designed for a compact phone screen and works in current desktop and Android Chrome browsers.

## Open the app

Open `index.html` in a browser. No build step, package install, or server is required. The Space Grotesk and DM Sans fonts load from Google Fonts when the device is online; system sans-serif fallbacks are used if they are unavailable.

## Features

- Seven selectable days with the complete weekly badminton schedule.
- Editable rep input for every set. Values are saved automatically in browser localStorage.
- Exercise completion controls and weekly, daily, and rep progress.
- Drill Academy instructions with steps, technique tips, and mistakes to avoid.
- Rest timer presets for 30, 45, 60, and 90 seconds, with start, pause, resume, and reset controls.
- Mobile viewport, touch-friendly controls, safe-area spacing, and reduced-motion support.
- Add to Home Screen compatible page metadata and a self-contained inline app icon. A full offline PWA requires a service worker and manifest; the four-file constraint leaves those out.

## Data and editing

The current device's browser stores workout data under `court-mode-workout-v1`. The saved object has a version field and per-exercise set values and completion state, so a future sync adapter can map the same data to a cloud account. Clearing browser site data removes local workout logs. The weekly schedule and drill guidance are defined near the top of `app.js`.
