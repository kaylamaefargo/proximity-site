# byproximity.com

Static HTML site for Proximity, served by GitHub Pages from `main` (root). Pushing to `main` publishes. The custom domain is set in `CNAME`.

## First-time setup on a new clone

    git config core.hooksPath .githooks

This turns on the pre-commit hook that keeps `sitemap.xml` `lastmod` and each page's `dateModified` schema current for the pages in a commit. When you add an indexable page, add it to `sitemap.xml` too. `.githooks/pre-commit --backfill` resets every date from git history. Edits made on github.com skip the hook.

## Files worth knowing

- `site.css`: shared styles. `analytics.js`: GA4 and click tracking.
- `404.html`: custom not-found page (uses root-relative links).
- `google876324b8becb386f.html`: Google Search Console verification. Keep it.
- The 32-character `.txt` file at the root is the IndexNow key. Keep it. After publishing, changed URLs can be submitted to `https://api.indexnow.org/indexnow`.
- FAQ answers appear twice on a page: visible in the FAQ section and in the `FAQPage` JSON-LD. Update both.

## Contact

`kayla@byproximity.com` is a live inbox.
