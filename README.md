# Stack — Personal Task Manager PWA

A mobile-first task manager and habit tracker. Priority-sorted daily view, swipe to complete, habit streaks.

## Deploy to GitHub Pages

1. Create a new GitHub repo (e.g. `my-stack`)
2. Upload all files: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`
3. Go to **Settings → Pages → Source** → set to `main` branch, root `/`
4. Your app will be live at `https://yourusername.github.io/my-stack`

## Add to Phone Home Screen

### iPhone (Safari)
1. Open the app URL in Safari
2. Tap the Share button → **Add to Home Screen**

### Android (Chrome)
1. Open the app URL in Chrome
2. Tap the three-dot menu → **Add to Home screen**

## Features

- **Today view** — tasks sorted by priority (high → med → low), swipe left or tap ✓ to complete
- **Progress bar** — shows % done and time remaining
- **Habits** — daily and weekly habits with streak tracking
- **Persistent** — all data saved in browser localStorage
- **Offline** — works without internet after first load (service worker)

## Usage

- Tap **+** to add a task or habit
- Tasks default to 30 min; choose from 15m → 2h
- Priority: Low / Med / High
- Habits: Daily (resets each day) or Weekly (resets after 7 days)
- Swipe task cards left on Today view to mark complete
- Tap ⚙ to manage/delete tasks and habits
