# accessguard-808
Access reviews for Hawaiʻi small businesses — real Okta single sign-on with passkey and MFA. Built by Kepani Digital LLC.
# AccessGuard 808

Access reviews for Hawaiʻi small businesses — real Okta single sign-on with passkey and MFA. Built by Kepani Digital LLC.

Live app: https://accessguard-808.lovable.app

## How it was built

- Gemini sketch — dark mode, sample dashboard (3 users, 4 apps, 1 needing review, 1 without MFA).
- PartyRock prototype — kept Private ("Only Me"), tested with Play.
- Lovable build — published at accessguard-808.lovable.app, link-only visibility.

## Real sign-in (Okta OIDC)

- Okta OIDC Web app "AccessGuard 808" — Active.
- Admin passkey enrolled in Google Password Manager under the personal Gmail.
- Login test PASSED Nov 29, 2026: passkey + PIN, email verified, dashboard reached.
- This is authentication + authorization, single sign-on + MFA.

## What it shows

- Two companies: Kepani Digital LLC and Kilo Labs LLC (sample data).
- Dashboard: 3 users, 4 apps, 1 account needing review, 1 without MFA. Test Account is the only flagged entry.
- Approve / Remove / Keep-with-MFA checklist.

## Passkey-first lesson

Enroll the passkey BEFORE starting an OAuth/app sign-in, never during it. Enrolling mid-flow timed out the first sign-in (OAuth state expired) after about 45 minutes.

## Microsoft button

- Removed Nov 29, 2026 — it was not wired. Returns after Entra ID is wired and tested.
- SailPoint button can be added after certification (needs a SailPoint tenant).

## Status

Live. Okta sign-in proven Nov 29, 2026.
