# YatraPulse Navigator

A deployable React + Vite starter for a pilgrimage route companion.

## Run locally
1. Install Node.js 20 or newer.
2. In this folder run:
   ```bash
   npm install
   npm run dev
   ```
3. Open the local URL printed by Vite.

## Build
```bash
npm run build
npm run preview
```

## Deploy
- Vercel: import this folder/repository; framework preset Vite; build command `npm run build`; output directory `dist`.
- Netlify: build command `npm run build`; publish directory `dist`.

## Included
- Leaflet map with 8 itinerary pins and route line
- GPS permission request and current-location marker
- Stop selection and visited checklist (localStorage)
- Schedule simulator with itinerary warning rules
- Vegetarian food guide section
- Temple / heritage highlights section
- Expense tracker (localStorage)
- PWA manifest and basic service worker caching

## Important limitations
- This is a functional front-end prototype, not a live transit or official temple data service.
- No live MTC/TNSTC/railway tracking, seat availability, traffic-aware routing, verified platform/bay data, or automatic turn-by-turn directions are connected.
- GPS only gives the device's location after the user grants browser permission. It does not calculate road routes.
- Map tiles require network access unless previously cached by the browser.
- Restaurant and temple information is a planning shortlist. Verify current opening hours, pure-vegetarian kitchen status, prices, and access before travel.
- The itinerary dates, bus numbers, train numbers, fares and times supplied in the initial brief have not been independently verified. Confirm each connection on the travel date.
- Do not use the sample timetable as a guarantee or as the sole basis for making a connection.
