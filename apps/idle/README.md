# @fallstack/idle

The static page shown when the rest of the stack is stopped, out of season.

## Role

- Shows a countdown to the event start date, or a message with links to NEI's site and social networks when no date is set. Both come from `season.json`, read at build time.
- Answers every path, so old links, shared profiles and printed QR codes land on it. Requests to `/api/*` get a `503` JSON response.
- Serves its own `/sw.js` that removes the old PWA service worker and its caches.
- Runs all year at low router priority, so traffic returns to the idle page whenever the live web app is stopped.

## Stack

Plain HTML, CSS and JavaScript with no runtime dependencies, served by a small nginx or Caddy image.

## Status

Scaffold only. The page, the image and the deploy setup arrive with this app.
