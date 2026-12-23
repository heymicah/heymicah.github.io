# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Personal site at https://heymicah.github.io: a Create React App frontend on GitHub Pages, plus a small Flask + MongoDB auth API on Render (`https://heymicah-github-io.onrender.com`).

## Commands

Frontend (run from `frontend/`):

```sh
npm start                                       # dev server on :3000
npm run build                                   # production build; also runs ESLint (no separate lint script)
npm run deploy                                  # builds, then pushes build/ to the gh-pages branch (publishes the live site)
CI=true npm test                                # run tests once (without CI=true it watches)
CI=true npm test -- src/App.test.js -t "name"   # single file / single test
```

The only test, `src/App.test.js`, is the unmodified CRA placeholder and currently fails: Jest can't resolve `react-router-dom` v7 (its `main` points to a missing file), and the test looks for "learn react" text that the app doesn't have. A failure there is not a regression.

Backend (run from `backend/`; needs `MONGODB_URI` and `JWT_SECRET_KEY` in `backend/.env`):

```sh
source .venv/bin/activate
pip install -r requirements.txt
python app.py                                   # port 5000, or $PORT
```

`requirements.txt` is UTF-16 with CRLF line endings; plain-text tools and appends can corrupt it.

## Branches

`gh-pages` is GitHub's default branch but holds only built output, with no history shared with the source branches. Source lives on `main`; branch from it and open PRs against it. Never merge source into `gh-pages`; it is written by `npm run deploy`.

## Architecture

**Auth flow.** `Login.jsx` posts to `/login`, stores the JWT in `localStorage.jwtToken`, then calls `/dashboard` to get the username. `yuwei` goes to `#/yuwei-dashboard`; everyone else goes to `#/dashboard`. `ProtectedRoute` in `App.js` checks only that a token exists. The username check happens inside each page, which refetches `/dashboard`. This gating is client-side only: letters and photos ship in the public bundle.

**API URL.** The Render URL is hardcoded separately in `Login.jsx`, `Register.jsx`, `Dashboard.jsx`, `YuweiDashboard.jsx` and `public/bouquet/index.html`. Local development therefore talks to the production API and database unless all of these are changed.

**Routing.** The app uses `HashRouter` because GitHub Pages can't rewrite paths, so in-app URLs look like `/#/login`.

**Dashboard content.** `YuweiDashboard.jsx` holds an `images` array pairing each photo in `pages/images/` with a letter from `pages/letters.js`. A new milestone needs the image file and import, a `letters.js` entry, and an `images` entry. The text of the main "reveal letter" modal is inline in the JSX.

**Bouquet page.** `frontend/public/bouquet/` is a standalone vanilla HTML/JS/SVG page served at `/bouquet/`. It is outside the React build, so it isn't bundled or linted and can't import from `src/`. It repeats the auth check itself and redirects to `/#/login?next=bouquet`, which `Login.jsx` handles after login. The card text lives in `message.js` (`window.CARD`), kept apart so it can be edited without touching the page; blank lines in `message` separate paragraphs.
