# Ship Safely on Replit

Go through this list before sharing your live link with real users, and again before submitting on **January 11, 2027**.

1. **Secrets live in Replit Secrets, never in code.** API keys, passwords, tokens, and database URLs go in **Replit Tools > Secrets** (never inside files or pasted into AI chat). If a key ever gets exposed in code or a screenshot, rotate/change the key immediately.
2. **Never put real personal data in code or chat.** While building and testing, use made-up Jordanian names, fake phone numbers (e.g., `0790000000`), and fake emails.
3. **Protect saved user data.** If your app stores real people's submissions, names, or phones in a database, make sure visitors cannot read or edit other people's private records. Static apps and games with local browser storage avoid this risk completely.
4. **Never expose paid AI/API keys to the browser.** Any call using a secret API key must run on the server, never inside client JavaScript — and add a simple rate limit so nobody drains your quota during Demo Day.
5. **Keep your Replit project & GitHub repo private while building** (only the published `.replit.app` URL needs to be public) unless the competition explicitly asks for a public repo.
6. **Know what you ship (Amman Live Demo ready).** If you cannot explain what a file or feature does in plain words, run the `explain` skill before submitting.
7. **Test your live URL as a stranger.** Always verify in a private/incognito mobile browser so you know judges see the real working product, not a broken preview or login wall.
