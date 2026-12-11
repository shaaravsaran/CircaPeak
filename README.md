# CircaPeak

A daily energy and focus cockpit. Tell it when you wake and sleep, and it builds an hour-by-hour energy curve, then fits your tasks into the hours where you are actually sharp.
No build step, no backend, no install.

## The problem

Most planners treat every hour as equal. Your energy is not: you have a peak, an afternoon slump and sometimes a second wind. Deep work in a slump is slow and frustrating, and admin in your peak is a waste of it.

## What it does

| View | What you get |
| --- | --- |
| **1. Calibrate** | Set wake and sleep time, caffeine timing, gym timing and work style. A live preview shows your peak and slump map. |
| **2. Today's Cockpit** | A live "right now" energy reading with advice, a task list you can tag as Deep, Flow or Admin, an auto-scheduler that puts each task in the best-fitting hours, an alignment score, and focus sprints with a header timer. |
| **3. Weekly Map & Profiles** | A 7-day by 24-hour energy heatmap you can paint by hand, a smoothed energy curve, golden hours, crash hour, weekday vs weekend consistency, and saved profiles with JSON import and export. |

Also: copy your schedule as text, export it as a calendar file (.ics), skip hours that have already passed when planning today, undo painting with Ctrl/Cmd+Z, number keys 0 to 4 to pick a brush, and light and dark themes.

## How it works

- **Energy model.** For each hour awake, a rule-based curve gives an energy level from 1 to 4 (0 while asleep): a morning peak a few hours after waking, an afternoon dip, and a lower evening. Caffeine timing, workouts and work style nudge individual hours. Weekends shift your wake and sleep time by an hour.
- **Task matching.** Tasks are sorted Deep, then Flow, then Admin. Each gets the free block of hours that scores best for its type: Deep wants the highest average energy, Flow wants steady moderate-to-high energy, Admin goes in the middle. Blocks that overlap sleep are heavily penalized, and a task is flagged if it lands in a slump.
- **Alignment score.** The share of tasks that landed in a window that suits them.
- **Analytics.** Golden hours are the best 3-hour window across the week. The crash hour is the lowest awake hour. Consistency compares weekday and weekend curves.

## Tech

- Plain HTML, CSS and JavaScript in one file
- Inline SVG for the curves and charts, canvas for the animated background
- `localStorage` for your profile, tasks and saved profiles (guarded, so the app still works if storage is blocked)

## Run it

Open the HTML file in any browser.

## Limitations

- The energy curve is a rule-based estimate, not a medical or personal measurement. Use the heatmap to correct it with how you really feel.
- Everything is stored in your browser. Nothing syncs between devices; use the profile export to move data.
- Calendar export creates a file with floating local times. Where downloads are blocked, the calendar text is copied instead.

## Roadmap

- Learn from a daily "how did I feel" check-in
- Real calendar sync
- Notifications at the start of a golden hour

## License

MIT
