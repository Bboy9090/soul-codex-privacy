# Privacy policy alignment — 2026-12-05

Source of truth for app behavior: Bboy9090/Ultimate-SoulCodex @ 15bb7ac3d8bed4c5870a4250811e896505c2b626
(`legal/privacy`, `legal/account-deletion`, `legal/support`, `governance/release-audits/V4_1_APP_STORE_CONNECT_PRIVACY_RECEIPT.md`, AndroidManifest, Info.plist, package.json).

## Mismatches fixed in index.html
- Was iOS-only and "local by default"; app has accounts, server storage, Soul Circle, push alerts, purchases (Stripe, Apple/Google), AI providers, Nominatim, FCM.
- Removed unverifiable claims: end-to-end encryption, regular security audits, "industry standards", 12-month analytics, 30-day crash logs, cloud sync "if available", "does not collect payment info".
- Removed "What we do NOT collect" claims that contradicted coarse-location/user-ID/purchase records and the store receipt.
- Added: retention section (7-day logs, no scheduled backups, billing audit records, push tokens), deletion instructions, support contact, "no Firebase Analytics", Soul Circle sharing rules.
- Dropped the standalone GDPR/CCPA sections (specific legal claims not in the app's policy) pending legal review.
- Mobile CSS (<=600px) added; Playwright check: no horizontal overflow at 390px, no console errors.

## Owner actions (not done here)
1. Legal review of the full text, incl. whether CCPA/GDPR sections should return and which lawful bases/DPAs to state.
2. App Store Connect privacy receipt is still unsigned (precise-location discrepancy on the public listing is unresolved).
3. Google Play Data Safety form: confirm it matches the categories in the ASC receipt (name, email, user ID, coarse location, sensitive info, purchase history, other user content); no ads/tracking.
4. Confirm which AI providers (code references Gemini and OpenAI) are live in production and name them if required.
5. Confirm the hosted URL (app repo uses bboy9090.github.io/Ultimate-SoulCodex/privacy/) vs this repo's page, and that privacy@/support@soulcodex.app mailboxes are monitored.
6. Account deletion URL for Play Console should point to the app's /account-deletion page.
