# SmartPiece Site

Static public site for `smartpiece.mesikalabs.com`.

This repo is intentionally separate from the SmartPiece game repo.

The Godot runtime is maintained separately in eliran-mesika/SmartPiece.

## Files

- `index.html`
- `support/index.html`
- `privacy/index.html`
- `terms/index.html`
- `assets/`
- `robots.txt`
- `sitemap.xml`
- `llms.txt`
- `CNAME`

## Local Smoke Test

```sh
python3 -m http.server 8095 --bind 127.0.0.1
```

Then check `http://127.0.0.1:8095/`.

## Landing pages

GitHub Pages publishes main at the repository root. With .nojekyll the checked-in static tree is the deployable output. Serve the root with the command above. No package install or cross-repository build is needed. Verify / and /he/ and the pages below before rollout. Public store availability must be checked again before publishing.

Check /support/, /terms/, /privacy/ and /app-ads.txt. Only the App Store listing with ID 6786677545 is public at the time of this redesign. Closed Android tracks must stay off the public page.

Shared CSS and local font licenses are in assets/studio. Compare the shared studio.css with its counterparts before a family-wide change. The static HTML owns its own navigation. There is no remote include.

Swipe or drag the hero spread on / and /he/. Test the arrow buttons and left/right keys through all eight characters, including wraparound. Check the selected character against the video, exercise and logbook. Confirm Escape pauses playback and restores focus. The static page uses local showcase.js and cast.js for these interactions. With scripting disabled check the store link, all eight direct MP4 links and the native logbook disclosure.
