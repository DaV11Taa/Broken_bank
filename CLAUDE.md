# Operation: Broken Bank CTF: instructions for Claude Code

This folder is a classroom Capture-the-Flag game for a DevTools lesson (students aged 15 to 17).
Everything is plain static HTML, so there is nothing to install, build or compile.

## What is in here

| Path | What it is | Public? |
|---|---|---|
| `site/index.html` | The fictional "Golden Byte Bank" site that students hack | YES, deploy this |
| `site/api/transactions.json` | The fake API the site fetches (one flag is hidden in it) | YES, part of `site/` |
| `scoreboard.html` | The teacher's live scoreboard. It contains ALL THE ANSWERS | NO, never deploy it |
| `TEACHER-GUIDE.txt` | The answer key and lesson notes | NO, never deploy it |

## Task 1: deploy the student site

Deploy ONLY the `site/` folder as a static site on Vercel:

```bash
cd site
npx vercel deploy --prod --yes
```

- If the Vercel CLI asks to log in, let the user log in (`npx vercel login`).
- If it asks for a project name, use `broken-bank-ctf`.
- No framework, build command or output directory: it is a static folder.
- Give the user the production URL at the end.
- Never deploy from the parent folder and never copy `scoreboard.html` or `TEACHER-GUIDE.txt` into `site/`.

Optional local test before deploying (it must be served over http, not opened as file://, because it fetches `api/transactions.json`):

```bash
cd site && python -m http.server 8080
# then open http://localhost:8080
```

## Task 2: open the scoreboard (teacher laptop only)

Open `scoreboard.html` in the browser directly from disk (double-click it, or run `start scoreboard.html` on Windows / `open scoreboard.html` on macOS). It does not need hosting. It receives solves live over Ably.

## Check that it works

1. Open the deployed URL and enter the team name `Teacher test`.
2. Open DevTools → Console and copy the first flag shown there; submit it.
3. The scoreboard should show "Teacher test" with points within a few seconds.
4. On the scoreboard, press "Clear scores" twice to reset it before class.

## Do not change

- Flags are stored encoded and checked by SHA-256 hash; do not "fix" or simplify that, or students could find the flags by searching the code.
- The hiding places (HTML comment, hidden div, disabled button, localStorage, 1px text and so on) are deliberate: they are the puzzles, not bugs.
- The Ably key and channel name in `site/index.html` must match the ones in `scoreboard.html`.
