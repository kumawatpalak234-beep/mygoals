# My 2027 Vision Binder — Installable PWA

## Run locally
A PWA needs HTTPS or localhost. For a quick local preview:
- Open a terminal in this folder.
- Run `python -m http.server 8000`
- Visit `http://localhost:8000`

## Install on Android
1. Host the folder on an HTTPS static host (for example GitHub Pages, Netlify, or Cloudflare Pages).
2. Open the deployed URL in Chrome on Android.
3. Use Chrome menu → Install app / Add to Home screen.

## Included
- Goal progress sliders for five goals.
- Exactly three daily tasks, with date-specific completion.
- Income and savings trackers.
- Internship application counter and skill selector.
- Journal with saved entries and export.
- Local vision-board photo uploads.
- Offline cache via service worker.

## Data and privacy
Progress is saved in this browser's localStorage. It is not synced to an account or another device. Clearing browser site data can erase it. Journal entries and uploaded images remain on the device unless the user exports or separately backs them up.

## Personalization note
The original height target is represented as a healthy wellbeing routine. A specific adult height cannot be guaranteed or tracked as an actionable habit.
