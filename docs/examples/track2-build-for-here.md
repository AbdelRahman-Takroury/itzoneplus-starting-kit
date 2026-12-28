# Example Spec — Track 2: Build for Here

Copy ideas from this structure into `docs/spec.md` if your team is building for **Build for Here** (solving a real everyday problem specific to Jordan).

---

## 0. Team & Track

- **Product / Game Name:** Basi HU (باصي — الهاشمية)
- **Registered Builders (max 3):** Builder 1, Builder 2, Builder 3
- **Build Local Track:**
  - [x] Build for Here (solve a real problem specific to Jordan)
- **Language & Direction:** Arabic RTL (`dir="rtl"`)

---

## 1. One Line

Hashemite University commuter students use Basi HU to check live student-reported bus queues and departure status at key Amman and Zarqa stops so they stop wasting 45 minutes guessing whether buses are moving.

---

## 2. The First Screen

When a student opens the Arabic right-to-left page on their phone, they immediately see the 5 main HU commuter routes (مجمع الشمال، صويلح، الزرقاء الجديدة، البوابة الرئيسية، المجمع الشرقي) as clean status cards showing the last reported crowd level (فاضي / وسط / أزمة) and "قبل X دقيقة" timestamp. Tapping any route opens one simple button — **"بلّغ عن الوضع الآن"** — where a student picks 1 of 3 crowd levels and optionally adds a 1-line note (e.g., "الباص تحرك قبل دقيقتين") in under 5 seconds, with no login required.

---

## 3. Done Looks Like (Version 1 Test)

A commuter student opens the live URL on their phone, sees all 5 routes with fresh timestamps, submits a new crowd report for مجمع الشمال in two taps, and immediately sees the card update for another student opening the page.

---

## 4. Data & Tech Needs

- **Needs user accounts / login?** No (use simple browser rate limiting of 1 report per 3 minutes to stop spam).
- **Needs shared saved data seen by multiple users?** Yes — 1 simple table in Replit Built-in PostgreSQL: `route_reports` (route, status, short_note, created_at).
- **Needs an external API or AI key?** No.

---

## 5. User Validation Plan (Real Users in Jordan)

- **Official Build Local track validation target:** `[FILL IN FROM BUILD LOCAL RULES]`
- **Who are our first 10 real testers?** 25+ HU commuter students in IT Faculty WhatsApp groups traveling between Amman/Zarqa and campus during morning and afternoon rush hours.
- **How will we put the live Replit link in their hands by Day 7?** Share the live `.replit.app` link in 3 HU student groups at 7:30 AM and 2:00 PM and watch real reports come in.

---

## 6. Not in Version One

- Live GPS map tracking on buses
- Student accounts, profiles, or karma points
- Carpool matching or driver payments
- Push notifications or mobile app store build
- Every university in Jordan (Hashemite University routes only for v1!)

---

## 7. Words & Tone

- **Tone:** Direct, friendly Jordanian student helper
- **Words users actually say (Use):** أزمة، فاضي، مجمع الشمال، البوابة، تحرّك الباص
- **Words to avoid (Never):** Transit Telemetry، Commuter Hub، تسجيل حساب
