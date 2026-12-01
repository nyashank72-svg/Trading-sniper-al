# TradeSniper AI — Deriv signals-only starter

Android-installable Progressive Web App with a Node.js scanner and Web Push relay. It does **not** place trades and does not request a Deriv account token.

## Important limitations
- This is a starter implementation, not a validated profitable trading system. The M15 EMA bias + M5 candle breakout filter is a simple example that must be tested on demo data.
- Deriv's public market-data API is used without account authentication. Check current Deriv API terms, availability and rate limits before production use.
- The default market discovery filters active Deriv symbols by market category and caps the scan at `MAX_SYMBOLS` (30). This is not literally every listed market. Set `SYMBOLS` to a comma-separated list to control the watchlist.
- The scanner polls candle history on a server. It is not a tick-by-tick execution system.
- Push subscriptions are stored in memory and are lost when the server restarts. Add a persistent database before production deployment.
- Risk rules (1% per trade, 2% daily stop, stop after 2 losses) are reminders only. The app has no account balance or trade-outcome connection and cannot enforce these limits.

## Run locally
1. Install Node.js 20+.
2. Run `npm install`.
3. Copy `.env.example` to `.env`.
4. Run `npm run vapid`; copy the generated public/private keys into `.env`.
5. Set `VAPID_SUBJECT` to a contact email.
6. Run `npm start` and open `http://localhost:3000`.

## Deploy on Render
1. Push this folder to a **private** GitHub repository.
2. In Render, create **New + → Web Service**, connect the repository.
3. Runtime: Node. Build command: `npm install`. Start command: `npm start`.
4. Add environment variables from `.env.example`, including VAPID keys generated locally with `npm run vapid`.
5. Deploy. Open the HTTPS Render URL on Android Chrome, choose browser menu → **Add to Home screen**, then enable notifications inside the app.
6. Keep the service running. Confirm `/api/status` shows `pushConfigured: true` and test on demo before use.

Never put passwords, Deriv tokens, VAPID private keys or other secrets in GitHub or in this chat. Add secrets only in Render's environment-variable settings.
