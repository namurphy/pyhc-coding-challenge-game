# AGENTS.md

This file provides guidance to AI coding agents when working with code in this repository.

## What this is

PyHC Challenge Ladder: a classroom game where teams solve randomly dealt Python in Heliophysics Community (PyHC) coding tasks (hapiclient, Kamodo, pySPEDAS/PyTplot, pysat, SpacePy, …) on five rungs of increasing difficulty. An instructor approves each solution in person by entering a passcode.

## Running

```sh
uv run --with flask flask run    # serves http://127.0.0.1:5000/
```

- `/` is the player page (`static/index.html` + `static/app.js`).
- `/leaderboard` is the instructor display (`static/leaderboard.html` + `static/leaderboard.js`), which polls `/api/all_team_data` every 5 s and has a 120-minute start/pause timer (the README still says 90 minutes).

The only dependency is Flask (`requirements.txt`). There is no test suite, linter config, or build step. `app.py` opens `coding_tasks.json` by relative path, so run Flask from the repository root.

## Architecture

- **`app.py`**: single-file Flask back end. All game state lives in the in-memory `teams_data` dict keyed by team name, so restarting the server resets the game. The instructor passcode is the hard-coded `INSTRUCTOR_PASSCODE`; the front end checks it via `/api/verify_passcode/<passcode>` before calling the submit or skip-without-decrement endpoints (the back end doesn't enforce it on those endpoints). Starting hints (5) and skips (3) are set in `init_team`.
- **`coding_tasks.json`**: the task bank, `{"Rung_1": {"points": N, "tasks": [...]}, ..., "Rung_5": ...}`. Points are per rung (1, 4, 8, 16, 32). Each task has `task_number`, `title`, `description`, `hint`, and optionally `code` (an HTML `<pre><code>` snippet; `app.js` doesn't currently display it). `description`, `hint` and `code` are inserted with `innerHTML`, so they may contain HTML. **`task_number` must be unique across all rungs**: the back end finds a task's rung by scanning every rung for the number, and `completed_tasks`/`skipped_tasks`/`hinted_tasks` store bare task numbers. Task numbers currently run 1–45 in rung order.
- **`static/app.js`**: player front end. It keeps its own copy of state (`currentTasks`, `currentRung`, `highestUnlockedRung`) in `sessionStorage` under `pyhcGameState`, so a page reload restores the team; `highestUnlockedRung` exists only on the client. Submitting a task advances to the next rung. Holding "Submit Task" for 6 s triggers an instructor skip that doesn't use up the team's skips, meant for tasks that turn out to be broken mid-game.
- **`solutions/Rung N.ipynb`**: reference solutions, one notebook per rung, with a `#### Task N: <title>` heading per task matching `task_number` in `coding_tasks.json`. Keep them in sync when adding or editing tasks.
