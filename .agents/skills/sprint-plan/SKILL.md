---
name: sprint-plan
description: Turn an approved docs/spec.md into a 3-milestone micro-task plan in docs/plan.md where every task takes 1-2 minutes to verify in Replit Preview. Use right after spec-review passes and before writing any code.
---

# Sprint Plan (Small-Step Roadmap for 2 Weeks on Replit)

Do not write any app code while running this skill.

## Step 1: Verify the Spec Is Ready
1. Read `replit.md`, `AGENTS.md`, and `docs/spec.md`.
2. If `docs/spec.md` still has `[GUESS]` marks, empty `...` lines, or no checked Build Local track, **stop** and tell the team to finish `spec-review` first.

## Step 2: Recommend the Simplest Replit Tech Stack
Based strictly on Section 4 of `docs/spec.md`, recommend in **2 plain sentences**:
- **Static Web App / Browser Game (`app/` with HTML, CSS, JS):** Choose this whenever Version 1 needs no shared database or login (fastest, fewest bugs, cheapest Replit Static Deployment).
- **Replit Fullstack (frontend + simple Express/FastAPI backend + Replit Built-in PostgreSQL):** Choose this ONLY if Section 4 clearly requires saved data shared across users or a secret server-side API call.

Wait for the team's agreement before setting up any new stack.

## Step 3: Draft 3 Milestones of Micro-Tasks
Break the build into the 3 milestones in `docs/plan.md`:
- **Milestone 1: Working Core Skeleton (Days 3–6)** — 4 to 6 tiny tasks that get the single main user action or 60-second game loop working end-to-end in Replit Preview (even if styling is basic). End with **Review Gate 1 (`review-and-improve`)**.
- **Milestone 2: Real Usage, Polish & Live Link (Days 7–9)** — 3 to 5 tiny tasks covering persistence (only if in spec), mobile layout (`responsive`), Arabic right-to-left (`rtl`) if needed, visual polish (`design` + `copy`), and publishing the live Replit URL (`launch`). End with **Review Gate 2** + first real testers (`docs/validation.md`).
- **Milestone 3: User Feedback Fixes & Submission (Days 10–13)** — Reserve slots for top real-user fixes from `docs/validation.md`, then `ship-check`, then `demo-pitch` (2-minute submission video).

## Micro-Task Rules (Never Break These!)
1. Every task is **one small, visible change** checkable in Replit Preview in **1 to 2 minutes**.
2. Every task line ends with `*(Test: exact 1-line check in browser)*`.
3. If a task needs the word **"and"** twice, split it into two tasks.
4. Never include anything listed under **"Not in version one"** in `docs/spec.md`.
5. Keep total Milestone 1 + Milestone 2 tasks under **10–12 tasks** so a 3-student team finishes comfortably before January 9 Code Freeze.

## Step 4: Wait for Approval, Then Write `docs/plan.md`
Show the proposed plan first. Only write it into `docs/plan.md` once the team says yes (or gives tweaks). Remind them to show `docs/plan.md` to their Unit Lead before starting Task 1.1 with `one-task`.
