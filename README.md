# Ol' Crusty Legal & Support Site — Starter

This folder contains a static website starter for:
- `privacy.html` — Privacy Policy draft
- `terms.html` — Terms of Service draft
- `support.html` — Support contact page
- `delete-account.html` — Account deletion information
- `index.html` — Simple landing page linking the documents

## Important

These are **drafts**, not publication-ready legal documents. The Privacy Policy and Terms contain bracketed items that must be completed. Verify the live Supabase database/functions, ad network settings and data practices before publishing. Do not invent a support email; use an inbox you control and monitor.

## Hosting

You can host this static site on GitHub Pages for free:
1. Create a GitHub repository, e.g. `ol-crusty-legal`.
2. Upload all files in this folder to the repository root.
3. In repository Settings → Pages, enable publishing from the `main` branch and root folder.
4. Wait for GitHub Pages to publish and test each page in a private/incognito browser without signing in.
5. Use the resulting public HTTPS Privacy Policy URL in Google Play Console.

The final URL will resemble:
`https://YOUR-GITHUB-USERNAME.github.io/ol-crusty-legal/privacy.html`

## App integration

After hosting, replace the in-app Terms/Privacy/Support placeholder content and links with the final pages. The Android project currently routes the signup Privacy Policy tap to the same in-app `terms` route; this should be corrected so Terms and Privacy open the right content. The current Support page explicitly says email integration is not connected.

## Before going live checklist

- [ ] Confirm developer/operator legal name and country/address details required for public disclosures.
- [ ] Create and test a support/privacy email inbox.
- [ ] Confirm minimum age and whether the app is directed to children.
- [ ] Audit actual data collected by deployed Supabase tables and Edge Functions.
- [ ] Confirm account deletion behavior, timing, backups, and retention exceptions.
- [ ] Confirm all ad SDKs/mediation partners, identifiers collected, consent configuration, and partner privacy links.
- [ ] Confirm wallet address use and whether any token, payout, prize, or financial features are live or planned.
- [ ] Add governing law, dispute, liability, and other Terms clauses after legal review.
- [ ] Test public pages and URLs without login.
- [ ] Add Privacy Policy URL to Google Play Console and complete Data Safety accurately.
