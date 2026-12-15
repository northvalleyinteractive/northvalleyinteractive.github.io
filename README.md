# North Valley Interactive website

Static website, ready for GitHub Pages preview. No build step, external fonts, JavaScript, cookies or analytics. Art is derived from the Little Trades M2.6 candidate art pack; confirm publication approval before release. The minimal mountain mark in the header is a provisional website mark.

## Deployment
1. Create a public repository `northvalleyinteractive.github.io` under the studio organization (confirm the exact organization login). Upload the **contents** of this folder to `main`, not the containing folder. Include `.nojekyll` if possible.
2. Settings > Pages > Build and deployment > Deploy from a branch > `main` > `/ (root)` > Save.
3. Check the home page and `/games/little-trades/privacy/` in an incognito browser. Do not enter the policy URL in Play Console until the review below is complete.

## Before public release — mandatory owner review
- The owner has confirmed the legal controller identity, dedicated Gmail support address (northvalleyinteractive@gmail.com) and retention of support correspondence for 12 months after resolution. Mailto links are configured in Support and Privacy. Review actual support handling, implement the retention period, and confirm legal bases and international transfers before release.
- Remove pre-release draft notice and statements about future verification ONLY after final review, set an effective date. Do not claim legal compliance without reviewing the final policy.
- Inspect release merged Android manifest, dependencies (including transitive SDKs), network behaviour, backup configuration, app store-provided diagnostics and analytics. Align privacy policy with actual data flows and Play Console Data safety. Review audience/children's requirements. Current policy describes the offline development build; it does not cover future RevenueCat, Firebase or advertising integrations. Update before enabling any of them.
- Add privacy policy link in app settings and Play Console. Verify public access without login.
- Verify campaign/endless feature claims against final build; add actual screenshots and store link after publication. Do not publish private code or credentials in this repository.

## Paths
- `index.html` — studio home
- `games/little-trades/index.html` — game
- `games/little-trades/privacy/index.html` — pre-release privacy draft
- `games/little-trades/support/index.html` — support

## Sources for owner review
- https://support.google.com/googleplay/android-developer/answer/10144311
- https://support.google.com/googleplay/android-developer/answer/10787469
- https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site
- https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages
