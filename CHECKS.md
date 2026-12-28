# Checks (Pre-Share & Pre-Submission)

Run these before sharing your link with real users, and again before the **January 11, 2027** Build Local submission.

Ask Replit Agent (in Plan Mode):
> `Use the ship-check skill. Run every check in CHECKS.md and docs/security.md and report each line as PASS or FAIL. Do not fix anything yet.`

Every check is **PASS** or **FAIL**. All PASS = Green (safe to publish and share). Any FAIL = Red (fix the cause, never delete the check, then re-run).

---

## 1. Core Kit Files in Place
- `replit.md`, `AGENTS.md`, `docs/spec.md`, `docs/plan.md`, `docs/review-log.md`, and `docs/validation.md` all exist.
- The app entry point exists (either `app/index.html` for a static/plain web app or `package.json` for a Replit fullstack/framework app).

## 2. Planning Docs Are Clean
- `docs/spec.md` has a selected Build Local track (no unselected checkboxes or placeholder `...` lines).
- `docs/spec.md` has no `[GUESS]` marks left.
- No leftover `TODO` or `FIXME` markers in `docs/` or main app code.

## 3. Secrets & Data Safety
- Nothing in the repo looks like a hardcoded API key, password, token, or private key (`sk-`, `AKIA`, `api_key = "..."`, `password = "..."`, `postgres://...`).
- Any real secrets are stored in **Replit Tools > Secrets** (never in source files or chat logs).
- If `.env` exists locally, `.gitignore` ignores `.env` and git does not track it.
- No real personal data (real student phone numbers, emails, IDs) is hardcoded in the code.

## 4. The App or Game Actually Runs
- The app starts cleanly in Replit with no red crash errors in the browser console or server logs.
- Every page has a `<title>` and a `<meta name="viewport" content="width=device-width, initial-scale=1">`.
- If using `app/`, `app/index.html` loads its CSS and JS files, local links resolve, and `app/app.js` has no syntax errors.
- If using `package.json`, the project builds/starts cleanly with no missing dependencies.

## 5. Matches Spec & Mobile/Arabic Quality
- The first screen immediately matches Section 2 of `docs/spec.md` (a stranger understands what to do in 5 seconds).
- Nothing listed under **"Not in version one"** in `docs/spec.md` was built.
- Works cleanly at phone width (**360px–390px**) with no sideways scrolling or cut-off buttons.
- If the product is Arabic or bilingual, `<html lang="ar" dir="rtl">` is set properly and mixed numbers/English text read cleanly.

## 6. Build Local Submission Readiness (Final Check Before Jan 11)
- Published **live Replit URL** opens cleanly in a **private/incognito browser window on a phone** (not just inside your logged-in Replit Preview).
- `docs/validation.md` has real user testing entries and honest feedback captured.
- `docs/review-log.md` has zero open **"Must Fix Now (Broken)"** items.
- The **2-minute demo video** is recorded, under 2:00, clearly shows the working live app/game, and has clear audio.
