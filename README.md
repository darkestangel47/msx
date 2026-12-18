# KINOGO TV for Media Station X

Static JSON-based Media Station X starter. No Node.js, React, Vite, backend, or scraper is required.

## Files

- `start.json` — MSX start object.
- `data/menu.json` — main MSX menu.
- `data/home.json` — TV-friendly launch tile for Kinogo.
- `data/about.json` — project information page.
- `.nojekyll` — disables GitHub Pages Jekyll processing.

## Publish with GitHub Pages

1. Upload all files and folders from this project to the root of `darkestangel47/kinogo-msx-tv`.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch `main`, folder `/ (root)`, then Save.
5. Wait until GitHub Pages reports the site is published.

## Verify

Open:

- https://darkestangel47.github.io/kinogo-msx-tv/start.json
- https://darkestangel47.github.io/kinogo-msx-tv/data/menu.json
- https://darkestangel47.github.io/kinogo-msx-tv/data/home.json

Each URL should show JSON, not a 404 page.

## Media Station X

The start object points to the menu JSON hosted on GitHub Pages. In MSX, use the Start Parameter setup and configure the HTTPS start URL according to the setup flow. If the setup wizard only accepts a host/path rather than a full URL, use the repository Pages path:
`darkestangel47.github.io/kinogo-msx-tv`

The secure/lock option should be enabled for HTTPS.

## Important limitation

The Kinogo tile uses the documented MSX `link:` action to open `https://kinogo.online/`. This does not guarantee that Kinogo's site or embedded video player will work on every Android TV device. We must test remote navigation and playback on the actual device. This starter does not bypass site restrictions or fetch Kinogo content from a backend.
