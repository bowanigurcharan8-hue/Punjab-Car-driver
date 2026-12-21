# Punjab Car Driving 3D — App package

This package wraps the current browser game prototype as an installable Progressive Web App (PWA).

## Important
- This is not a native Android APK or Windows EXE.
- The game uses Three.js from a public CDN, so an internet connection is needed to load the 3D engine.
- To install a PWA on Android/Windows, it must be served from an HTTPS website (or localhost for testing). Opening `index.html` directly from a file manager is not enough to install it.
- The service worker caches the app shell; it does not guarantee offline gameplay because the 3D engine is loaded from the CDN.

## Publish / install
1. Upload all files in this folder to an HTTPS static website (for example, a static hosting provider).
2. Open the HTTPS site in Chrome on Android or Edge/Chrome on Windows.
3. Android: browser menu → Install app / Add to Home screen.
4. Windows: browser menu → Apps → Install this site as an app.

## Controls
- Mobile: on-screen steering, brake, accelerator, camera and horn.
- Computer: WASD or arrow keys.

This is an early prototype. Coins are in-game points only and do not represent real money.
