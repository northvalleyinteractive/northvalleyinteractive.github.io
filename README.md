# North Valley Interactive website

Static website, ready for GitHub Pages preview. No build step, external fonts, JavaScript, cookies or analytics. Art is derived from the Little Trades M2.6 candidate art pack; confirm publication approval before release. The minimal mountain mark in the header is a provisional website mark.

## Deployment
1. Create a public repository `northvalleyinteractive.github.io` under the studio organization (confirm the exact organization login). Upload the **contents** of this folder to `main`, not the containing folder. Include `.nojekyll` if possible.
2. Settings > Pages > Build and deployment > Deploy from a branch > `main` > `/ (root)` > Save.
3. Check the home page and `/games/little-trades/privacy/` in an incognito browser. Do not enter the policy URL in Play Console until the review below is complete.

## Before public release — mandatory owner review
- The owner has confirmed the legal controller identity, dedicated Gmail support address (northvalleyinteractive@gmail.com) and retention of support correspondence for 12 months after resolution. Mailto links are configured in Support and Privacy. Review actual support handling, implement the retention period, and confirm legal bases and international transfers before release.
- Remove pre-release draft notice and statements about future verification ONLY after final review, set an effective date. Do not claim legal compliance without reviewing the final policy.
- Inspect release merged Android manifest, dependencies (including transitive SDKs), network behaviour, backup configuration, app store-provided diagnostics and analytics. Align privacy policy with actual data flows and Play Console Data safety. Review audience/children's requirements. The updated M3 draft describes the implemented Firebase Analytics, Crashlytics, RevenueCat and Google Play Billing features. Compare against the signed Android release, verify actual telemetry defaults and withdrawal, retention settings, purchase verification, deletion procedures, processor terms and international transfer safeguards. Do not treat this draft as a final legal notice. The intended audience is teenagers and adults; verify regional consent capacity and Play Families requirements before enabling telemetry.
- Add privacy policy link in app settings and Play Console. Verify public access without login.
- Verify campaign/endless feature claims against final build; add actual screenshots and store link after publication. Do not publish private code or credentials in this repository.

## M3 update — 16 December 2026
- Privacy and Support now describe the intended Android release and its optional telemetry, purchase restoration and local progress.
- The game page explains the planned free chapter and single paid unlock. Keep the pre-release status until store availability is verified.
- Review the private game repository's `docs/privacy-data-inventory.md`, `docs/firebase-setup.md` and `docs/revenuecat-setup.md` against the signed release. Confirm the effective date and approve the final public policy before using it in store declarations.

## Paths
- `index.html` — studio home
- `games/little-trades/index.html` — game
- `games/little-trades/privacy/index.html` — pre-release privacy draft
- `games/little-trades/support/index.html` — support

## Sources for owner review
- https://firebase.google.com/support/privacy/
- https://firebase.google.com/docs/android/play-data-disclosure
- https://support.google.com/analytics/answer/7667196
- https://www.revenuecat.com/dpa
- https://www.revenuecat.com/docs/platform-resources/google-platform-resources/google-plays-data-safety
- https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/
- https://support.google.com/googleplay/android-developer/answer/10144311
- https://support.google.com/googleplay/android-developer/answer/10787469
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages

## Internal-testing alignment — 16 December 2026
- Compared the website with private release candidate commit 43eb2c8: no public release claim, 12 free levels, 48 total, sequential progression, Beyond after level 48, native opt-out advertising ID and separate optional telemetry, verified store ownership, restricted reviewer session and local progress.
- Added draft Terms of Service at /games/little-trades/terms/ and linked it from the game, support, privacy and footer. Before entering its URL in Play Console, verify the final trader identity/contact/address, consumer disclosures, tax/payment arrangements, support/update obligations and effective date. Do not treat this as legal approval.
- No reviewer credentials or identity values are published. Promo redemption, live purchases/restore, RTDN, reviewer entitlement isolation, signed manifest/SDK runtime data, privacy retention/deletion and audience consent gates remain open until evidence is recorded. Do not claim production availability or final compliance.
- Check public Pages URLs after deployment and verify the actual Privacy and Support links in the installed app. Sources: https://support.google.com/googleplay/android-developer/answer/17594752 and https://support.google.com/googleplay/answer/15574897 .

## Managed website content — 17 December 2026

The home page and game, support, privacy and terms HTML are managed from the studio's approved public-safe source. Reconcile any direct edits with that source before synchronization. The shared stylesheet is also managed from the studio source. Binary artwork is maintained separately. Never add private source, internal run logs, credentials or customer information to this repository. Preserve internal-testing status and pre-release legal drafts until actual availability and final declarations are approved. Verify GitHub Pages after every content update.

Mobile artwork preserves intrinsic aspect ratios; the hero and desktop game card may crop proportionally by design. Check mobile and desktop layouts after stylesheet changes.
