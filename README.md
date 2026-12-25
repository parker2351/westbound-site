# westbound.app

The public website for Westbound, an iPhone app for Colorado's I-70 mountain corridor: home page, roadmap, privacy policy and support page. Plain HTML served by GitHub Pages at https://westbound.app.

- When the policy in `privacy/index.html` changes, update its "Effective" date.
- Fonts (Alfa Slab One, Zilla Slab, Work Sans, Space Mono, and Overpass for the roadmap's road signs; SIL Open Font License, texts in `assets/OFL-*.txt`) are self-hosted in `assets/` so pages make no third-party requests.
- `roadmap/index.html` is the public roadmap. It lives only here: update it here when a build ships.
- `CNAME` holds the custom domain. Don't delete it.
- The homepage's I-70 map is traced from the app's `Corridor/westbound_segments.json`. Its sticker art and screenshots are copies from the app repo.
- `robots.txt` and `sitemap.xml` are hand-written. Add any new page to `sitemap.xml`. When the app's price, availability or iOS version changes, update the homepage's "The basics" list and the JSON-LD block in its `<head>`.

## The roadmap page

`roadmap/index.html` is drawn as a drive. The script at the bottom draws the road, hills, trees and mountain around the signs, so changing the words is enough: nothing needs redrawing.

When a version ships:

1. Change the mile marker and the line under "You are here".
2. If a feature shipped, move it into the rearview mirror's list (`.built`), and move the "Next exit" tab to what's next.
3. Add one line at the top of the logbook (`#log`).

Keep the scenery general, not Colorado-only: Salt Lake City is next.
