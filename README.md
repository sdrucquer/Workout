# Workout

A tiny personal workout log. Open it, see today's workout, tap ✓, done.

- **Today** — the next workout in your cycle, one big Start button. If you skip or swap a day, it picks up from the last workout you actually did (Push → Speed → Pull → Legs), so the order stays right. Runs and rest days stay on the calendar. Weights and reps prefill from last time; tap ✓ to log a set (starts a rest timer). Change set 1's weight and the rest of the sets follow. Each box shows a small "last …" with what you did on that same set last time, and the line under the sets compares only the sets you've checked, set by set ("Matched last time", "Set 2 +20 lb vs last time").
- **Week strip** — tap a day to see what you did; swipe it (or use the arrows) to go back to earlier weeks.
- **Quick log** — forgot to log a day? Tap **Log a day you missed** (or any past day in the week strip) and tap what you did: one of your workouts, Arms, a run, or type your own. No weights needed; open it later to add them. Your own workouts move the cycle along; the rest just count for the day.
- **Week line** — under the week strip: days lifting, days of cardio, and your streak of weeks in a row with 3 or more active days (fewer if your plan has fewer).
- **Bodyweight lifts** — tap the weight column header to switch between added weight (+lb) and assisted (−lb). Set your body weight in Settings and it shows what you're actually moving, plus a Load chart in Progress. Band exercises (Band Face Pull, Band Triceps Pushdown) show "Band" and never count your body weight.
- **Sharing / first-time setup** — on a phone browser, a new person first sees an animated walkthrough for adding the app to the Home Screen (iOS 26: ••• → Share → Add to Home Screen → Add; older iOS and Android get their own steps), because iPhone keeps the Home Screen app's data separate from Safari's. Then anyone can open the same link; each phone keeps its own data. A phone with no data gets a 3-step setup (name, units and body weight → a starter program: Shanin's hybrid, Push/Pull/Legs, Upper/Lower, Full body or from scratch → their places) and starts on the Neon theme. Settings → Send this app to a friend shares the link. Settings → Workouts has + to add a workout to any place, and the workout editor's ••• deletes one.
- **Locations** — tap the location pill on Today (School / Home / Travel) to switch where you're working out. Each location has its own Push, Pull and Legs; the cycle keeps moving whichever version you do, and Speed + Core and runs stay the same everywhere. Home is built for a rack, barbell, bench, 15–40 lb dumbbells, a band and a pull-up bar; Travel needs no equipment. **Add a location** copies the one you're at so you can edit it in Settings → Workouts (✕ removes it).
- **Neon theme** — Settings → Appearance → Neon: sunset colors, neon headings, a flash and "+1 set" when you check off a set, a pink pulse in the last 10 seconds of rest, and a Workout Complete stamp with new-best banners and a week tracker. It opens on an animated phone home screen (clock, this week's count, a badge when today's workout is waiting); tap Workout to go in, or turn it off under Opening screen.
- **Core** — a stand-alone ab workout (Dead Bugs 4×10, Russian Twists 3×20, Crunches 3×10, Scissor Kicks 3×60s, Plank 3×45s, 30s rest) with a Core chip on Today. It isn't part of the cycle, so it never bumps Push/Speed/Pull/Legs; any no-set-day workout can be switched between "In the cycle" and "Any time" in its editor.
- **Swapping lifts** — Pull-ups can switch to Lat Pulldown in one tap (each keeps its own history; next time starts with whichever you did last). Any exercise can be swapped for another from its ••• menu, optionally for good.
- **Timed stuff** — warm-ups can have reps or a time (e.g. Easy row 2:00) and timed sets (Side Plank) get a Start button. It opens a big countdown ring with Pause, Reset and +15s (or tuck it away to a small pill). Tap **3s countdown** under the ring for a 3-second get-ready in orange, then a ding and the set starts. The timer ticks at 3-2-1, chimes and buzzes at the end, checks the set off and starts your rest. With more sets to go, the same ring then counts down the rest (Skip, Pause, +15s) and starts the next set by itself, so 3 × 45s planks run start to finish on one screen. Time fields take plain digits on the number pad: 200 is 2:00, 45 is 0:45.
- **Edit workouts** — Settings → Workouts, or “Edit this workout” / ••• during a workout. Rename, change sets/reps/rest/type, edit warm-ups, add, remove or reorder exercises. Editing the workout you're doing updates it right away and keeps the sets you've logged; it's also saved for next time.
- **Progress** — every exercise with a sparkline; tap one for a chart (top set / est. 1RM, or distance / pace for runs), PR, and recent sessions.
- **History** — every workout; tap to edit or delete.

No build step, no backend, no account. Plain HTML/CSS/JS. Data lives on the device (localStorage), with Export/Import backup in Settings (gear icon).

## Run locally

```sh
npx http-server -c-1 .
# or: python3 -m http.server
```

## Put it on your iPhone

1. Repo → Settings → Pages → Deploy from branch → `main` / root.
2. Open the Pages URL in Safari → Share → **Add to Home Screen**.

Home-screen install matters: it opens full-screen, works offline, and iOS keeps its storage. Export a backup now and then anyway.

## Change the program

Easiest: Settings → Workouts in the app. Or edit `js/program.js` (that's the default; edits made in the app win over it). Each exercise's `k` is its history key — keep it the same when renaming so history carries over. After changing files, bump `VERSION` in `sw.js` so phones pick up the update.
