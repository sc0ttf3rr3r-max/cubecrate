# Cubecrate

A mobile-friendly, installable Progressive Web App (PWA) for browsing a fan-made 3×3 speedcube leaderboard.

## Run locally
Open `index.html` for a quick preview. Search, brand/tier filters, sorting, cube details, favorites, and sharing work in the browser.

## Install on Android
PWAs need to be served from HTTPS (or localhost) for full installation and offline caching. The easiest free route:
1. Create a GitHub repository.
2. Upload the contents of this folder (not the ZIP itself).
3. In repository Settings → Pages, deploy from the `main` branch and `/ (root)`.
4. Open the published HTTPS URL in Chrome on your Redmi.
5. Tap Chrome's ⋮ menu → **Install app** or **Add to Home screen**.

## Important ranking note
The list and scores are an illustrative fan-made editorial draft, not an official ranking, measured review, or verified consensus. Some entries are different configurations of the same base cube. Check model/version details before relying on a score for a purchase. The app does not claim these are objective test results.

## Customize
Edit the `CUBES` array near the top of `app.js` to change names, brands, scores, tiers, and descriptions.
