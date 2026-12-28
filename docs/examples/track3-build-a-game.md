# Example Spec — Track 3: Build a Game

Copy ideas from this structure into `docs/spec.md` if your team is building for **Build a Game** (a replayable game rooted in Jordanian culture, dialect, or everyday life).

---

## 0. Team & Track

- **Product / Game Name:** شو القصة؟ (Jordanian Dialect & Street-Smart Rush)
- **Registered Builders (max 3):** Builder 1, Builder 2, Builder 3
- **Build Local Track:**
  - [x] Build a Game (replayable game rooted in Jordanian culture, language, or everyday life)
- **Language & Direction:** Arabic RTL (`dir="rtl"`)

---

## 1. One Line

Young Jordanians and university students play "شو القصة؟" in 60-second rounds to guess real Jordanian expressions, proverbs, and everyday scenarios before the timer runs out so they can beat their streak and challenge friends on WhatsApp.

---

## 2. The First Screen (Core 60-Second Game Loop)

When a player opens the Arabic right-to-left game on their phone, they see the bold title, today's Daily Challenge badge, and one big button: **"ابدا التحدي (60 ثانية)"**. No signup or tutorial wall! Tapping Play starts a fast 60-second round: each card shows a real Jordanian phrase or hilarious everyday situation (e.g., riding a service taxi, Friday mansaf rules, Zarqa–Amman traffic) with 4 big thumb-friendly choices. Correct answers give instant green feedback, streak multipliers, and a short witty Jordanian reaction; wrong answers flash red and show the real meaning briefly. At 0 seconds, the player sees their Jordanian rank title (e.g., "ابن بلد أصلي"), their score, an instant **"العب كمان مرة"** button, and a **"شارك نتيجتك على واتساب"** copy-paste emoji score card.

---

## 3. Done Looks Like (Version 1 Test)

A stranger opens the live URL on their phone, starts playing in 1 tap, finishes a full 60-second round with sound/visual feedback and streak tracking, sees their rank and WhatsApp-shareable result card, and can replay immediately.

---

## 4. Data & Tech Needs

- **Needs user accounts / login?** No!
- **Needs shared saved data seen by multiple users?** No for v1 — store personal best score, daily streak, and question bank cleanly in browser `localStorage` + a well-crafted `questions.js` file (plain static web app = super fast and 100% reliable on Replit Static Deployment!).
- **Needs an external API or AI key?** No.

---

## 5. User Validation Plan (Real Users in Jordan)

- **Official Build Local track validation target:** `[FILL IN FROM BUILD LOCAL RULES]`
- **Who are our first 10 real testers?** 30+ HU students, friends, and family across WhatsApp groups testing replayability (do they play 2+ rounds and actually share their score card?).
- **How will we put the live Replit link in their hands by Day 7?** Drop the live link with a challenge ("قدرت أجيب 14 — مين بغلبني؟") in campus & friend groups and ask 10 players for honest 1-minute feedback.

---

## 6. Not in Version One

- Real-time multiplayer lobbies or WebSockets
- User accounts, avatars, or global login leaderboards
- 3D graphics or heavy game engines
- User-submitted question moderation panel
- In-app purchases or ads

---

## 7. Words & Tone

- **Tone:** Playful, warm, unmistakably Jordanian (natural Amman/Zarqa everyday vibe — never stiff textbook Arabic)
- **Words users actually say (Use):** يلا، كفو، نشمي، تحدي اليوم، شارك نتيجتك
- **Words to avoid (Never):** Game Over (in English), High Score Engine, تسجيل الدخول للعب
