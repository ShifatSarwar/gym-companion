# Gym Companion

A mobile-first, static personal workout tracker hosted on GitHub Pages.

## Features
- Monday home routine, Wednesday heavy gym, Friday morning gym.
- Fallbacks: Monday → Tuesday, Wednesday → Thursday, Friday → Sunday.
- Set-by-set logging of reps, weights, and manual heart rate.
- 60-second minimum rest and manual BPM below 120.
- Progress chart and conservative progressive overload suggestions.
- Workout logs saved instantly in your browser's localStorage.
- JSON backup download and import.

## Hosting
GitHub repo Settings → Pages → Deploy from a branch → main / (root).

## Data privacy
The public `workouts.json` is a template without personal logged sessions. Your actual history stays in localStorage on the device/browser you use. Back up periodically with the Export button. Clearing Safari/browser site storage, switching devices, or private browsing can lose access to local logs.

## Maintenance
You can edit `ux.json` for theme changes and `workouts.json` for workout templates. Neither file contains API keys. No backend or Google Drive permissions required.
