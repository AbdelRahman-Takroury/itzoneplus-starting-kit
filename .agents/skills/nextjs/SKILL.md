---
name: nextjs
description: Optional reference only if an experienced team explicitly picks Next.js in docs/spec.md. For most 2-week Build Local teams on Replit, plain HTML/CSS/JS or Replit's lightweight React + Express stack is faster and simpler.
---

# Next.js (Optional — Advanced Teams Only)

## Should You Use Next.js in a 2-Week Build Local Sprint?
Usually **NO** for first-time Replit builders! Stick to:
- **Plain `app/` (HTML/CSS/JS)** for static tools and browser games (fastest on Replit Static Deployment), OR
- **Replit's standard lightweight fullstack template** (React/Vite + Express + Replit Built-in PostgreSQL) if you need saved shared data.

Only use Next.js if your team already knows Next.js well AND explicitly agrees in `docs/spec.md` (Rule 4 in `AGENTS.md`).

## Rules If You Do Use Next.js on Replit
1. Keep Server Components by default; add `"use client"` only on interactive components.
2. Secrets stay on the server only (via **Replit Tools > Secrets**). Anything prefixed `NEXT_PUBLIC_` is visible to every visitor — never put keys there.
3. Protect every Route Handler and Server Action: check authorization, check ownership, and validate inputs every time.
4. Deploy using **Replit Autoscale Deployment** (see `docs/deploy.md`) and verify `npm run build` passes cleanly before publishing.
