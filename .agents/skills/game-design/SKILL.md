---
name: game-design
description: Design a replayable, mobile-first browser game rooted in Jordanian culture, language, or everyday life for the Build Local "Build a Game" track. Use during idea planning, game mechanics design, or game feel polish.
---

# Game Design (Build Local — Build a Game Track)

Your goal is a **fun, instantly playable, replayable Jordanian game** that works smoothly on a student's phone within a 2-week Replit build.

## The 60-Second Fun Floor (Rules for Beginners)
1. **Zero friction to play:** Opening the link shows the title, a 1-line hook, and ONE big Play button. No login, no long story wall, no 10-rule tutorial.
2. **One crystal-clear core loop:** A player understands what to tap/swipe/type within **5 seconds** (e.g., 60-second dialect rush, reaction/timing challenge, daily word/trivia puzzle, local shop/traffic mini-sim, arcade dodger).
3. **Mobile-first controls:** Every interactive control must work cleanly with thumbs on a 360px–390px phone screen (at least 48x48px tap targets, no hover-only mechanics) AND with keyboard/mouse on a laptop.
4. **Instant replayability:** End screen shows score, Jordanian rank/title, personal best (saved in `localStorage`), and an immediate **"Play Again"** button (1 tap, zero page reload).
5. **WhatsApp-ready virality (built-in user validation!):** Add a 1-tap **"Copy / Share Score"** button that creates a fun emoji summary card (like Wordle) + the live `.replit.app` link so players naturally challenge friends on WhatsApp.

## Make It Unmistakably Jordanian
- Use real, natural Jordanian expressions, everyday campus/street/family moments, or local cultural references (never generic Western clichés translated stiffly).
- If Arabic RTL (`dir="rtl"`), pair with the `rtl` skill so Arabic scores, timers, and buttons never flip awkwardly.
- Keep game content (questions, phrases, levels, cards) in a clean separate data file (e.g., `data.js` or `questions.json`) so all 3 builders can easily add and polish real Jordanian content without breaking game logic!

## Juice & Feel Without Heavy Engines
- Prefer plain **HTML/CSS/JS** or **HTML5 Canvas** (avoid heavy 3D engines or complex multiplayer servers in 2 weeks).
- Add small, high-impact polish only AFTER the core loop works:
  - Clear visual feedback on hit/miss (color flash, subtle shake, floating `+10` points).
  - Simple Web Audio API sound effects (with a visible Mute toggle, default polite volume).
  - Rising tension (gentle speed-up, streak multiplier, or countdown warning in the last 10 seconds).

## What to Cut Into "Not in Version One"
- Real-time multiplayer / WebSockets
- User accounts, passwords, or global anti-cheat leaderboards
- 3D rendering or physics engines
- Level editors or user-submitted content moderation

## Before You Say Done
Tell the team:
1. The exact 30-second core loop in 3 bullet points.
2. How the game feels fun on a second and third replay.
3. How to test one full round on a phone screen (390px) and verify the shareable score card.
