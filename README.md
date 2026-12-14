# جدول العادات · Arabic Habit Tracker

A small, offline-first habit tracker for Arabic speakers. One HTML file, right-to-left, no build step, no dependencies, no analytics, no accounts.

Live demo: https://nourinstinct.github.io/arabic-habit-tracker/ (add `?demo=1` to see it filled with sample data).

## What it does

- **اليوم (Today):** today's habits as checkboxes, with a ring showing how much of the day is done and a strip of days to jump back and forth.
- **الشهر (Month):** the whole month as a grid, habits down the side, days across the top, with a running total per habit and per day.
- **التقدم (Progress):** monthly completion donut, weekly bars, a daily line chart, the five most-kept habits, and a progress bar per habit.
- **العادات (Habits):** each month has its own habit list. A new month can copy last month's list or start empty, so changing habits in one month never touches the months before it.

Everything is stored in the browser's `localStorage`, on the device. Nothing is sent anywhere. The app installs to the home screen as a PWA (Safari: Share → Add to Home Screen).

## Run it

It is plain static files:

```
python3 -m http.server 8080
```

Then open http://localhost:8080. To deploy, put `index.html`, `manifest.webmanifest`, `sw.js` and the three icon files on any static host. The original instance runs on Cloudflare Workers.

Add `?demo=1` to the URL to fill the current month with sample habits and random ticks, which is handy for screenshots.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: markup, CSS and JavaScript in one file |
| `manifest.webmanifest` | PWA manifest (name, icons, standalone display) |
| `sw.js` | Service worker that caches the app for offline use |
| `icon-180.png`, `icon-192.png`, `icon-512.png` | Home screen and manifest icons |

## Built with Claude

The app was written with Claude as the coding assistant, from a hand-drawn habit sheet used as the design reference, and then deployed on Cloudflare Workers. It is published here as a real, working project, not a demo.

## License

MIT. See [LICENSE](LICENSE).
