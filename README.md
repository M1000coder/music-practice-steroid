# 🎵 Music Practice Steroid

**Practice minutes turned into steady progress.**

Built for musicians, students and teachers: twelve calculators that answer in seconds, plus a local **Practice log & pieces** board for the real follow-through — in one file, entirely in your browser, with no account and nothing uploaded.

![Music Practice Steroid](assets/hero.svg)

## Why it helps

Big platforms bury simple questions behind sign-ups and subscriptions. Here the number you need is one tap away, your inputs never leave your device, and the board remembers what you decided to do next.

## How it works (the proof)

Every tool shows its inputs with editable assumptions — factors, rates and prices are fields, not hidden constants — and recomputes live from standard formulas. Favourites, copyable summaries and JSON import/export are built in; the board persists in localStorage on this device only. The same formulas are exercised by automated tests (`node tests/test.js`), including that each result actually reacts when its first input changes.

## Try it in 60 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/music-practice-steroid/

Pick a tool, replace the example numbers with yours, read the result, then add one entry to the Practice log & pieces board (for example: Scales + new piece / 35 min).

## The 12 tools

- **Practice minutes per week** (min/week) — fields: Minutes per day, Days per week
- **Weeks to target tempo** (weeks) — fields: Current tempo (bpm), Target tempo (bpm), Increase per week (bpm)
- **Repetitions to plan** (repetitions) — fields: Hard sections, Repetitions per section
- **Notes per minute** (notes/min) — fields: Tempo (bpm), Notes per beat
- **Practice streak** (% of goal) — fields: Days practised, Goal days
- **Lesson cost per practice hour** (€/hour) — fields: Lesson price (€), Practice hours per week
- **Ear training accuracy** (%) — fields: Correct, Questions
- **Memorisation chunks** (chunks) — fields: Bars in piece, Bars per chunk
- **Takes for one good recording** (takes (expected)) — fields: Success chance per take (%)
- **Warmup share** (% of session) — fields: Warmup (minutes), Session (minutes)
- **Practice hours per year** (h/year) — fields: Hours per week, Weeks practised
- **Accuracy improvement** (points) — fields: Accuracy now (%), Accuracy at start (%)

## Honest limits

- Progress is not linear — these are planning estimates, not a promise of mastery by a date. Stop if practice hurts.
- Local-first means no shared multi-user sync, no payments and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load. Avoid storing sensitive personal details in the board.

## Run the tests

```bash
node tests/test.js
```
