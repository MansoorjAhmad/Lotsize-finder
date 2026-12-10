# Lot Size Calculator: handoff

Single-page static app (plain HTML, CSS, JS). No framework, no build step, no dependencies.
Owner trades XAUUSD, BTCUSD, USOIL and GBPUSD. Rule: every trade risks $50 at the stop loss.

## Links
- Live app: https://lot-size-calculator-delta.vercel.app
- Android APK: https://github.com/MansoorjAhmad/Lotsize-finder/releases/latest

## Files (all at the project root)
- index.html: the whole app
- manifest.webmanifest, sw.js, icon-192.png, icon-512.png: installable PWA + offline support

## Do not change (verified against the owner's broker screenshots)
- The calculation logic and the instrument specs below
- The fonts (Manrope + Fraunces) and the overall design
- The colour palette picker (5 swatches, top right) and the light/dark toggle

| Pair | Contract size | Pip size used by the app | Platform "point" size |
|---|---|---|---|
| XAUUSD | 100 oz | 0.1 | 0.01 |
| BTCUSD | 1 BTC | 1 | 0.01 |
| USOIL | 1,000 barrels | 0.01 | 0.001 |
| GBPUSD | 100,000 | 0.0001 | 0.00001 |

Other instruments (XAGUSD, ETHUSD, US30, US100, NAS100, SPX500, all forex crosses) use assumed specs and are not verified.

Formula: pip value per lot (USD) = pip size x contract size x (quote currency to USD rate).
Lots = risk in USD / (stop in pips x pip value per lot), rounded DOWN to 0.01.
Pairs not quoted in USD and non-USD accounts use the editable "Market rates" panel (defaults are approximate, not live).

## Default behaviour on first open
Main tab (XAUUSD, BTCUSD, USOIL, GBPUSD), risk amount mode at $50, stop loss in Price mode, reward-to-risk 2.
Settings are remembered in localStorage (key "lotcalc2").

## Test cases (all must give 0.05 lots)
Use Price mode and "Risk amount" mode with the amount shown:
1. XAUUSD: entry 3784.41, stop 3804.41, risk 100 -> 0.05 lots (stop distance 200.0 pips, 2,000 pts)
2. BTCUSD: entry 49230.05, stop 50231.05, risk 50.05 -> 0.05 lots (1,001.0 points; risk per lot $1,001.00)
3. USOIL: entry 82.254, stop 82.657, risk 20.15 -> 0.05 lots (40.3 pips, 403 pts)
4. GBPUSD: entry 1.30430, stop 1.30650, risk 11 -> 0.05 lots (22.0 pips, 220 pts)
5. XAUUSD, stop distance 20.00, risk 50 -> 0.02 lots (0.025 rounded down, real risk $40)

Correction: test 2 originally used stop 50231.06 (distance 1001.01). At $1 per point per lot, 0.05 lots needs $50.0505, so the app correctly rounded down to 0.04. The stop is now 50231.05 so the distance is 1001.00 and $50.05 buys exactly 0.05 lots. The calculation logic is unchanged.

Also check on a 360px-wide screen: nothing overflows sideways, the bottom lot-size bar does not hide any field, and the quick buttons (risk %, stop options, RR) all work.

## Deploy to Vercel
Import the folder or repo, framework preset "Other", no build command, output directory = project root.
After it is live: open the URL, confirm manifest.webmanifest and sw.js load with no console errors.

## Android APK (pick one)
A) PWABuilder (fastest): pwabuilder.com, paste the Vercel URL, Package for Android.
   For the app to open without a browser address bar, host the generated /.well-known/assetlinks.json on the Vercel site.
B) Capacitor: put the five files in a www/ folder, then
   npm i @capacitor/core @capacitor/cli @capacitor/android
   npx cap init "Lot Calc" com.mansoor.lotcalc --web-dir www
   npx cap add android && npx cap sync && npx cap open android  (build the APK in Android Studio)
Test the APK on a real phone before sharing.

## Updating later
Whenever index.html changes, bump the cache name in sw.js (lotcalc-v1 -> lotcalc-v2) or phones keep the old version.

## Known limits
Market rates are manual (no live prices). Fonts load from Google Fonts; offline it falls back to system fonts.
