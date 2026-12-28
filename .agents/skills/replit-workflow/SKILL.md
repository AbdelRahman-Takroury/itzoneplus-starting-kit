---
name: replit-workflow
description: Guide first-time Replit users on Plan Mode vs Build Mode, saving Replit Agent credits, Checkpoints and Rollback, Replit Secrets, database choices, and 3-builder collaboration. Use when setting up Replit, managing credits, rolling back, or coordinating the team.
---

# Replit Workflow & Survival Playbook

Use this skill whenever the team has questions about working safely and efficiently in **Replit** and **Replit Agent**.

## 1. Plan Mode vs. Build Mode (Save Credits!)
- **Plan Mode** is for thinking: discussing `docs/spec.md`, reviewing `docs/plan.md`, running `review-and-improve`, reading errors, or asking `explain`. No files get rewritten by accident.
- **Build Mode** is ONLY for executing **one clear, approved micro-task** (`one-task`) or one agreed bug fix (`debug`).
- Never send vague mega-prompts like *"Build the whole app with login, dashboard, and dark mode."* That burns credits and creates hard-to-fix bugs.

## 2. Fresh Chat Hygiene
- Start a **brand-new Replit Agent chat** for each new task in `docs/plan.md`.
- Long chats lose focus and cost more tokens. Because `replit.md`, `AGENTS.md`, `docs/spec.md`, `docs/plan.md`, and `docs/review-log.md` live in files, every new chat starts smart immediately.

## 3. Checkpoints & the 2-Strike Rollback Rule
- Replit automatically saves **Checkpoints** (snapshots of code, packages, and state) as Agent works.
- **After every passing task:** Test it for 30 seconds in Replit Preview (desktop + phone width). Once confirmed green, note that clean Checkpoint in your head or `docs/review-log.md`.
- **2-Strike Rule:** If Replit Agent tries to fix a bug **twice** and it is still broken (or breaks something else), **STOP prompting**.
  1. Open Replit Checkpoint history and **Roll back** to your last working Checkpoint.
  2. Start a **fresh Agent chat**.
  3. Paste **Prompt 5E** from `docs/prompts.md` to try a simpler approach.

## 4. Replit Secrets & Database Rules
- **Secrets:** Put all API keys, tokens, or passwords in **Tools > Secrets** (never in source code, `.env` tracked by git, or chat messages).
- **Database:** If `docs/spec.md` needs saved shared data across users, use **Replit Built-in PostgreSQL** (simple, integrated, zero extra accounts). If it does NOT need shared data, stick to plain web files + `localStorage`.

## 5. Three Builders Working on One Replit Project
- Only **one builder prompts Replit Agent at a time** (screen-sharing with teammates or taking turns) so two prompts never overwrite each other.
- While Builder 1 drives Replit Agent (`one-task`), Builder 2 tests the live preview on a phone (`review-and-improve`) and Builder 3 prepares real content or runs user tests (`docs/validation.md`). Rotate roles every 2–3 days!
- Remember: **Only the max 3 registered builders** touch the Replit workspace and code.

## 6. Preview vs. Published Live Link
- Replit's editor Preview is for building. Before sending the link to real Jordanian testers or submitting on January 11, **Publish a real Deployment** (`docs/deploy.md`) and test the `.replit.app` link on a phone in incognito mode.
