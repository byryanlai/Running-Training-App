# Run Plan — changelog

Live app: https://byryanlai.github.io/Running-Training-App/ (hosted on GitHub Pages; the claude.ai copy was retired on 27 Nov 2026)

Version numbers: MAJOR.MINOR.PATCH. New features bump MINOR, fixes bump PATCH. The current version shows in Settings.

## 1.4.2 — 3 Dec 2026
- Log screen shows this week's progress at the top: km so far, a progress bar and a dot for each day.
- Saving a run is animated: the Save button turns orange, this week's bar fills up, the run's day pops, then the form clears. Shorter and without movement if your phone has Reduce Motion on.

## 1.4.1 — 1 Dec 2026
- Logging intervals: the overall Time field is gone, because it mixed warm-up, reps and jogs. Enter the total distance (counts towards weekly km), the average time per rep, and effort. The pace box shows your rep pace.
- Unscheduled interval runs let you pick the rep length (400m, 800m, 1000m or 1600m). Fartlek and pyramid sessions just need distance and effort.
- Rep times now feed your predicted times (lightly), instead of the meaningless overall interval pace.

## 1.4.0 — 1 Dec 2026
- Interval sessions vary: every other session is a benchmark (800s with a 2 min jog; 1000s for half and marathon goals), so you can compare like with like. In between, the app rotates 400s with a 200m jog, 1000s with a 400m jog, 1-minute fartlek (any route) and a pyramid (half and marathon: 1600s, 2-minute fartlek, 2000s). Each shows the time per rep and a warm-up and cool-down.
- When you log a 400s, 800s, 1000s, 1600s or 2000s session, you can add your average rep time. The next session of that kind shows it, e.g. "Last 800m reps: 3:52 average".
- Est. time for intervals and tempo now includes the warm-up, cool-down and recoveries.
- Compact week: the same weekly km in 3 runs (hard session, easy run, long run) instead of 4, so progression carries on. Set it for every week under Plan › Week format, or for one week in Adjust week. Compact weeks stop at 30 km so single runs don't get too long. Not available in Light mode, which is already 3 runs.
- Adjust week no longer drops runs; weeks you'd cut to 3 or 2 runs become compact weeks. Moving sessions and shifting run days work as before.
- New tab bar: a floating glass bar with a bubble you can tap or slide between Today, Log, Progress and Plan. Screens fade in from the direction you move.

## 1.3.1 — 27 Nov 2026
- Update check: when a newer version is published, a banner says "Version X is available". Tap Update to load it straight away, skipping the phone's cached copy. Checks on opening, when you switch back to the app, and every 30 minutes. Your data isn't affected.

## 1.3.0 — 27 Nov 2026
- Progress tiles: "Avg km/week" now includes the current week (from your first logged run), and "This week" shows runs and km including unscheduled runs. Replaces the old 4-week average and planned-runs count, which showed 0 and — in your first week.
- Mode badge (e.g. "Mode: Fast") at the top of Today and Plan. Tap it to go to the mode switch in Progress.
- New Settings screen (gear icon on Today and Plan, or Progress › Settings and data): appearance Auto, Light or Dark, plus export, import, best times, redo setup and reset.
- Dark mode across all screens, including the chart.

## 1.2.1 — 26 Nov 2026
- Ready for sharing by link: people who can't save to their Claude account (signed out, or outside your organisation) now save in their own browser instead of seeing a sync error. Everyone's data stays private to them.

## 1.2.0 — 26 Nov 2026
- Setup asks for your current weekly distance instead of a week-by-week log, then your race and time-trial times. Existing week-by-week entries are converted to a weekly figure.
- Time fields work with the iPhone number pad: type 2000 and it becomes 20:00 as you type (130000 → 1:30:00).
- Times and distances that can't be right (pace faster than 2:30/km or slower than 15:00/km) are rejected with a message.
- Entries like that already saved are left out of predictions. Bad best times are removed, and Today shows a note with a link to fix them.
- Redo setup (Progress › Your data) re-runs setup and keeps your logged runs.
- Edit goal now includes your current weekly distance.
- Fixed trend and review figures showing hours as huge minute counts (e.g. +7354:49).

## 1.1.0 — 26 Nov 2026
- Default run days are now Mon, Wed, Fri, Sat (long run on Saturday).
- Run days setting on the Plan tab: standard (Mon Wed Fri Sat) or shifted a day later (Tue Thu Sat Sun). Light mode: Mon Wed Fri or Tue Thu Sat.
- Adjust week: shift just this week or next week by a day.
- Edit logged runs (Recent runs › Edit).
- Version number shown on the Progress tab.

## 1.0.0 — 26 Nov 2026
- First working version: setup and catch-up, Today, Log, Progress, Plan and Adjust week.
- Adaptive plan engine: missed runs dropped, low weeks repeat or step back, overrun weeks halve the next increase, recovery week every 4th week, phases and taper for a race date, time trial every 6 weeks.
- Modes: Light (3 runs), Relaxed, Medium, Fast.
- Predicted times for 5k, 10k, half and marathon with trend chart; best times.
- Unscheduled runs, with offer to replace a matching planned session.
- Data synced to your Claude account, plus export and import.
