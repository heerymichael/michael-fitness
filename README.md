# Michael Fitness

A workout logger that runs entirely in the browser. No server, no session to
lose. Every set is written to the phone's local storage the moment you log it,
so you can lock the screen, switch apps, take a twenty minute rest and come
back to exactly where you were.

## How it is organised

Three tiers, every time you open it:

```
Tier 1   What do you want to train?     Strength  |  Cardio
Tier 2   Which coach?                    Joe DeFranco · Pat Flynn · Aleks Salkin · None
         then which programme            Lean Bastard / Standardized Strength / Inner Circle #106–#123 / Original Strength …
         then week + day                 (or, under Cardio: Joner Soccer, then which session)
Tier 3   Add a challenge?                30 Days of Delts · Sleeve Season · None
```

**Strength → None → a challenge** is how a challenge-only day works.

**Logging for** sits above the two buttons on the opening screen and defaults
to today. Change it to back-date something you forgot to log: the date is
carried through every screen, stamped on the record, and used to work out which
challenge day it was. It resets to today once you have logged.

Each programme keeps its own place. Finishing the session the programme says is
next moves you on; running any other week or day is a one-off and leaves your
place alone. The week and day screen tells you which it is before you start.

Challenges run on their own 30-day calendars, independent of any programme.
Tapping one that has not started begins it with today as day 1. Delts attaches
to a lifting session (press hold before, lateral hold after) or gives you the
Y-hold on its own. Sleeve Season alternates by weekday: biceps Mon/Wed/Fri,
triceps Tue/Thu/Sat, Sunday off.

Cardio is a grid of numbered sessions. Tap the one you did, add a challenge if
you want, log it. That is all it does for now.

## The files

```
michael-fitness/
├── michael-fitness.Rproj   open this in RStudio
├── index.html              the whole app: styles, programme data, logic
├── manifest.json           lets it install to the home screen
├── sw.js                   offline caching (see "Updating" below)
├── sync.gs                 Google Apps Script, for the optional Sheet backup
├── robots.txt              keeps it out of search results
├── serve.R                 local preview, including on your phone over wifi
├── icons/                  home screen icons
└── README.md
```

## Running it locally

Open `michael-fitness.Rproj` in RStudio, then open `serve.R` and click Source.
It starts a local server and prints an address you can type into your phone on
the same wifi. Needs `install.packages("servr")` once.

## Putting it online

Push the folder contents to a GitHub repo, then Settings → Pages → deploy from
`main`, folder `/ (root)`. Open the URL on your phone in Safari and use Share →
Add to Home Screen. Run it from the icon, not a Safari tab: installed apps are
exempt from the seven-day storage clearout that hits ordinary tabs.

## Updating

**Bump `CACHE` in `sw.js` every time you change `index.html`.** It is currently
`mf-v26`; make it `mf-v27`, and so on. If you skip this, your phone keeps
serving the cached old version. After pushing, close the app fully from the app
switcher and reopen it, twice if needed.

## Look

The style is called Marker: warm white, black 2px borders, square corners, and
a flat block of colour behind the headline word on each screen. Colour has one
job, labelling where you are. Gold means yours (current programme, logged set,
your best). Red is Strength, green is Cardio, purple is a challenge or a rest
clock, lime is the next thing to do. The whole palette is a set of CSS variables
at the top of `index.html`, so a reskin is a CSS job, not a rebuild.

## Adding things

Everything the app trains is declared in the DATA block near the top of the
script. Nothing below it knows the names of specific programmes.

**A coach** goes in `COACHES`: `id`, `name`, `short`. Add `series:'Inner
Circle'` if their programmes come as numbered issues; the heading then reads
"Which Inner Circle?" rather than "Which programme?".

**A programme** goes in `PROGRAMMES`. Copy the shape of `lean_bastard`:
`id`, `name`, `by`, `coach` (a key from `COACHES`), `short` (two letters for the
row), `wname` (`'Workout'` or `'Day'`), `weeks`, `order` (the session letters or
numbers), `restMode:'manual'` if the author prescribes no rest, and `phases`.
The Inner Circle issues (#106–#123) show the compact way to do it: each one is
an immediately-invoked function that builds the four weeks from a small table,
using the `IC` helpers declared just above `PROGRAMMES` (`IC.ex`, `IC.sets`,
`IC.chk`, `IC.one`, `IC.rounds`, `IC.wk`) and the `ICV` map of recurring video
ids. Each issue has a `title` (the issue's name, shown after the number) and a
`summary` (the text behind the About tab). A phase has a week range, a
`warmup` list (or a `warmups` map keyed by session when the warm-up differs by
day), and `workouts` keyed by session. A block with `clock: 600` gets a
"Start 10:00 clock" button for timed AMRAP work; log the rounds with a set of
kind `reps` and `u:'rounds'`. A workout is an array of blocks;
a block is one screen. A block whose title starts with `Superset`, or carries
`pair:true`, is rendered round by round.

Set kinds: `wr` weight and reps, `reps` (give it `u:'rounds'` to relabel the
field), `time` (a stopwatch, with your best above it), `check` (one Confirm
button). An exercise's `v` is a YouTube id and opens in the in-app player (add
`vt: 43` to start 43 seconds in); the Open in YouTube button is the fallback. `{bw:25}` anywhere in a string renders
as 25% of the bodyweight in Settings.

**A challenge** goes in `CHALLENGES`. It has `days`, a `colour`, a `blocks`
map, and one of: `onLift`/`onRest` functions of the day number (for a challenge
that attaches to lifting sessions), a `byWeekday` function (for one that runs
on fixed days of the week), or a `daily` list of block ids (the same every
day). A finished challenge can be restarted from Tier 3.

**An Original Strength Institute strength block** is one `OSB({...})` call: an
id, a `short` square label, a `title` (the month), a `start` date, a `summary`,
and `A` and `B` functions of the week number that return the three standard
blocks, `STR([...])`, `CIRC(note, [...])` and `FIN(note, [...])`, each built from
`E(name, target, kind, note, { v, osi })`. `osi` is the post id (or full URL) of
the member video on osi-online.com; it shows as an "OSI video" button that opens
the site in a new tab. An RPE check is added to the end of every day.

**A general movement workout** goes in `MOVEMENT`: `{ id, short, name, mins,
sub, blocks }`, using the same block shape as a programme day, or a `build()`
function instead of `blocks` to make them when it starts. They appear under
Mobility → General movement workouts, run in the normal session screen, and log
as Mobility.

**A mobility routine** goes in `MOBILITY`: `{ id, name, by, days, moves }`,
where each move is `{ n, t, v }` (name, target, optional video id) and `days`
is the length of a round (21 for the Daily 21's). Mobility is its own button on
the opening screen and is deliberately separate from strength: it logs as a
one-screen checklist, never touches a workout in progress, and you can do it
any day alongside anything else. A new round starts automatically the first
time you log after the last one ends; Settings can restart a round early. Each block has `pos` (`start`, `end` or `any`), `k`
(`time`, `reps` or `check`), optional `wr:true` to also log a weight, `reps`
(the target text for a `check` block), `v` (a video id), and `t`, an optional
function of the day returning the instruction text.

**A cardio course** goes in `CARDIO`, under a provider: `{ id, name, sessions }`.
Twelve numbered sessions is all the app needs to know. A team sport with no
numbered sessions (St Brigid's 7-a-side) is a provider with `kind:'match'` and
a `types` list (`['Game','Training']`); each log records minutes, score, goals
and a note.

## History

More → History (or the "This week" strip on the opening screen) opens a month
calendar. Red squares are strength, green cardio, blue mobility, purple a
challenge. Tap a day
to see what you did, and "Log something for this day" to back-date a session to
it. The List tab is the old reverse-date list with CSV export.

## Backing up to a Google Sheet

Optional, and the app works fine without it. Once set up, finished sessions copy
themselves to a Sheet in the background with nothing to press.

1. Create a Google Sheet. Extensions → Apps Script. Delete the sample code.
2. Paste in the whole of `sync.gs`. **Press Cmd+S.**
3. Deploy → New deployment → Web app. Execute as **Me**, access **Anyone**.
4. Click through the "not verified" warning (Advanced → Go to project). It is
   your own script.
5. Copy the URL ending in `/exec` into Settings → Google Sheet backup.

If you edit `sync.gs` later: Deploy → Manage deployments → pencil → Version:
New version. Do not create a new deployment, that changes the URL. And save
first, every time.

The sheet gets two new columns with this version (`kind`, `challenges`). An
existing sheet is widened automatically the first time the new script runs.

On a new phone, paste the same URL into Settings and tap Restore from Sheet.

## Your data

Everything lives in `localStorage` on the one phone. Export CSV from History
gives you a copy any time; the Sheet sync is the better backup.

## Session screen (Dec 2026)
- Supersets / paired blocks show one round at a time ("Round 2 of 5" pips, tap a pip to jump). Ticking the last move of a round starts the rest timer and moves on to the next round.
- An exercise with several sets of the same kind shows one set at a time with pips.
- Blocks with a `clock` get an inline countdown (Start / Pause / Reset), which beeps at the end.
- Timed "as many rounds as you can" blocks show a big +1 round counter and a One round recipe.
- `mtn:{a,b,mode}` on a block turns it into a one-rung-at-a-time mountain (modes `climb`, `down`, `track`).
- Warm-up blocks show as a compact tick list (tap a row, or Tick them all). A phase can give each day its own warm-up with `warmups:{ '1':[...], '2':[...] }`; the Starter Program uses this for OSI's day-by-day warm-ups.
- Timed stations (a clock block whose sets are all "N min" of one move, e.g. Becoming Bulletproof) run themselves: Start → 5 sec get ready → work → rest → work … then the rest before the next station, after which the app moves to that station's page. Full-screen run view (`#metov`) with Pause / Set done / +30 sec / Skip rest / Hide.
- A block with `metro:[{l,bpm}]` gets a metronome (60-120 a minute in steps of 5, presets as goals, remembered in settings as `metroBpm`) that clicks during work periods only; the bpm is saved with each set. Velocity Wave uses it.
- iPhone sound: the app sets `navigator.audioSession.type='playback'` and plays a silent looping clip while a station runs, so the silent switch doesn't mute the clicks.
- Programmes whose phases are one week each get a plain "Week of N" picker; `dayNote` adds a line under the day chips.

## Timer screens (run mode, Dec 2026)
Sessions now open as full-screen timer screens by default (`S.runMode`, switch to List in Settings, or tap List mid-session).
- `runBuild()` turns `ACT.blocks` into steps: `list` (warm-up tick list), `work` (kinds `timed` for "N min/sec" checks, `stopwatch` for time sets, `manual` for reps/weights), `rest` (countdown from `restSec`, or open with 30s/60s/2m when the programme's `restMode` is manual or there's nothing to time), `block` (mountains, AMRAPs and other clocked blocks, shown in a card), `done` (summary, notes, Save).
- Supersets run one exercise at a time with the between-exercise rest, then the round rest. Loads and reps are logged on the rest screen that follows, pre-filled from the target, the previous set or last session (carries from `{bw:N}` if bodyweight is set).
- Timed work gets a 5-second get-ready only when no counted rest came before it. Loud clicks in the last 5 seconds of every countdown and a loud double tone at each switch; no spoken count. The metronome runs during timed work on `metro` blocks.
- `ACT.run` keeps the place `{ i, ph, end, left, t0 }`, so a reload or Resume picks it up.
- Home has a NEXT card for the programme you're on (`S.programme` + `S.pos`), opening the week/day screen pre-set, now with a preview of the session.
