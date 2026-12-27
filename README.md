# CANDLE HACK — Deployable Static Project

This package contains the complete static-site source for the CANDLE HACK visual demo and a Quotex-page bookmarklet loader.

## Project files

- `index.html` — main application page (the actual deployable entry point)
- `styles.css` — responsive glass/fire visual styling
- `app.js` — timeframe selection, scanner dashboard, radar/candle animation, cancel/reset and timed decorative arrow
- `assets/candle-hack-logo.jpg` — original supplied logo
- `CANDLE_HACK_BOOKMARKLET.js` — bookmarklet loader; set `APP_URL` to the final Render URL before using
- `legacy/ORIGINAL_CANDLE_HACK_BOOKMARKLET.js` — supplied original self-contained bookmarklet retained for reference

## Deploy with GitHub + Render Static Site

1. Extract this ZIP.
2. Create a GitHub repository (for example `candle-hack`).
3. Upload **all contents inside this folder**, not the outer folder as a nested ZIP. `index.html` must be at the repository root.
4. In Render, choose **New → Static Site**, connect the GitHub repository.
5. Set **Build Command** to blank (or leave the default empty) and **Publish Directory** to `.`.
6. Deploy. Render will provide a URL similar to `https://your-site.onrender.com`.
7. Open `CANDLE_HACK_BOOKMARKLET.js`, replace `https://YOUR-RENDER-STATIC-SITE-URL.onrender.com/` with your exact Render URL, and copy the entire single line beginning with `javascript:`.
8. In Chrome, create/edit a bookmark named `CANDLE HACK` and paste that entire line into the bookmark URL field.
9. Open Quotex, then tap the CANDLE HACK bookmark. Tap a timeframe in the bottom dock, then tap **AI HACK** to open the scanner dashboard.

## Demo flow

Bottom dock → choose timeframe → AI HACK → scanning dashboard → START SCAN → visual radar scan → decorative arrow display → automatic reset. The selected display duration is 5, 10, 15, 30 or 60 seconds (1m).

## Important limitations

This is a **visual-only demonstration**. It does not read Quotex chart data, analyze markets, predict prices, generate reliable trading signals, or place trades. The arrow is decorative and randomized. It must not be used as financial guidance. No backend/API integration was present in the supplied source ZIP, so none is claimed or invented.

The original uploaded project contained a self-contained bookmarklet JavaScript file, README and logo asset; it did not contain a standalone website entry point. This package preserves that original script under `legacy/` and adds the deployable `index.html`, CSS, app JavaScript and URL-based bookmarklet loader needed for the requested Render workflow.
