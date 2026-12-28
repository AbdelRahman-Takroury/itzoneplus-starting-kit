# Example Spec — Track 1: Kill a Spreadsheet

Copy ideas from this structure into `docs/spec.md` if your team is building for **Kill a Spreadsheet** (replacing a manual Excel, WhatsApp, or paper workflow).

---

## 0. Team & Track

- **Product / Game Name:** Dawam Club (دوام النادي)
- **Registered Builders (max 3):** Builder 1, Builder 2, Builder 3
- **Build Local Track:**
  - [x] Kill a Spreadsheet (replace an Excel, WhatsApp, or manual workflow)
- **Language & Direction:** Arabic RTL (`dir="rtl"`)

---

## 1. One Line

Student volunteer club leads at Hashemite University use Dawam Club to record event attendance and volunteer hours with one 10-second check-in link so they stop chasing messy WhatsApp messages and broken Excel sheets.

---

## 2. The First Screen

When a club lead opens the Arabic right-to-left page on their phone, they see today's active event name, a live count of checked-in volunteers, and a single **"نسخ رابط الحضور" (Copy check-in link)** button. When a volunteer opens that link, they enter their name, university ID (last 4 digits for demo), and committee, then tap **"تأكيد الحضور"** and immediately see a green confirmation card with their total hours. The lead sees the attendance list update live and can tap **"تصدير CSV"** once the event ends.

---

## 3. Done Looks Like (Version 1 Test)

A club lead can create one event with a simple secret PIN, share the check-in link on WhatsApp, have 3 volunteers submit attendance from their phones, and see all 3 names and total hours appear in the live list.

---

## 4. Data & Tech Needs

- **Needs user accounts / login?** No full accounts in v1 — just a simple 4-digit event PIN for the organizer view.
- **Needs shared saved data seen by multiple users?** Yes — 2 simple tables in Replit Built-in PostgreSQL: `events` and `checkins`.
- **Needs an external API or AI key?** No.

---

## 5. User Validation Plan (Real Users in Jordan)

- **Official Build Local track validation target:** `[FILL IN FROM BUILD LOCAL RULES]`
- **Who are our first 10 real testers?** 3 Hashemite University student club leads + 15 student volunteers across 2 real club meetings/workshops.
- **How will we put the live Replit link in their hands by Day 7?** Test it live during an actual IT ZONE PLUS meeting and one friendly partner club session on campus.

---

## 6. Not in Version One

- Full university email login or password reset
- Automated PDF certificates
- QR code camera scanner
- Push notifications or WhatsApp API bot
- Multi-university admin dashboard

---

## 7. Words & Tone

- **Tone:** Calm, fast, and practical utility
- **Words users actually say (Use):** فعالية، متطوع، ساعات تطوع، تأكيد الحضور
- **Words to avoid (Never):** Dashboard، SKU، Onboarding، تسجيل دخول
