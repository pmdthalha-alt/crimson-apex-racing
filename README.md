# Crimson Apex GP

A colourful 3D F1 racing game starring the #27 Crimson Apex car against 7 AI rivals on a sunset circuit.

- Menu: 1 / 3 / 5 laps, Rookie / Pro / Legend rivals, how-to-drive
- F1 start lights, lap timing with best lap, live standings
- Track map and live minimap with all cars
- DRS boost with slipstream charging, three cameras, pause / finish screens with confetti
- Engine sound, touch pedals, WASD / arrow driving
- Animations: spinning / steering wheels, moving steering wheel and driver helmet, body roll and pitch, opening DRS flaps, blinking rain light, dust, tyre smoke, sparks and boost flames

## Play

Open `index.html` in a browser, or deploy this repo to Vercel — it is a static site, no build step needed.

## Install as an app (PWA)

This is an installable web app — no App Store needed:

- **iPhone / iPad (Safari):** open the live site, tap Share, then **Add to Home Screen**. It opens fullscreen like an app, with its own icon, and works offline after the first visit.
- **Android (Chrome):** open the live site, tap the menu, then **Install app** / **Add to Home screen**.
- **Desktop (Chrome / Edge):** click the install icon in the address bar.

It uses `manifest.webmanifest` and `sw.js` (service worker) to install and cache the game for offline play. Touch controls (GAS / BRAKE / steering / DRS) appear automatically on phones.

## The car

Built live in Blender 5.3 as `f1_car_live.blend` — 5.45 m long, 1.90 m wide, 3.40 m wheelbase, Crimson Apex livery, number 27.
