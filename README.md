# Supperwise — Android Dinner Planner (Version 4)

Supperwise is an installable, mobile-first web app (PWA) designed for Android phones. It is dinner-only, sized for households of 5–6 by default, with servings adjustable from 2 to 12. The recipe collection intentionally has no dietary restrictions or exclusions.

## What's included
- **87 dinner recipes** across chicken, beef, pork, turkey, pasta, seafood, vegetarian, soup, sandwiches, and casseroles
- Recipes inspired by a wide range of weeknight favorites and cuisines
- Recipe search by name, description, or ingredient; filters by category and cook time
- Recipe details with ingredients and step-by-step directions
- Serving-size adjustment; ingredient amounts scale from the six-serving baseline
- Favorites and a favorites-only filter
- Assign recipes to seven days and generate a suggested week
- Grocery list grouped by department, combining matching ingredient names when units match
- Estimated weekly dinner cost and an optional weekly budget target
- Shopping-list checkboxes and copy-to-clipboard
- Local device storage for meal plan, serving count, checked items, favorites, and budget target

## Grocery cost estimates
Recipe cost figures are rough planning estimates for six servings, scaled to the selected serving count. They are not live store prices or a guaranteed checkout total; prices vary by location, store, brand, package size, and sales. Pantry staples and leftovers can make the actual additional spend lower.

## Install on Android
The app needs to be hosted over HTTPS for Android Chrome to offer installation and offline service-worker support.

### Publish with GitHub Pages
1. Create a GitHub repository named `supperwise`.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
3. In repository **Settings → Pages**, enable deployment from the `main` branch and root folder.
4. Open the published HTTPS address in Chrome on your Android phone.
5. Tap Chrome's ⋮ menu → **Install app** (or **Add to Home screen**, depending on device).

## Notes
- Your plan, favorites, serving count, shopping checklist, and budget target are stored locally in that browser on that device. They do not automatically sync to another phone.
- The shopping list combines ingredients when ingredient name and unit match. It does not convert between units (for example, ounces and pounds).
- To see the latest published version, reopen the hosted app while online. If an older version remains cached, close and reopen it after a moment.
