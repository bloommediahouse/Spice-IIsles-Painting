# Spice Isles Painting, Inc. — website preview

Animated, responsive one-page site for Spice Isles Painting, Inc. (Pompano Beach, FL).

## 7-day availability

This preview is live until **9 December 2026, 16:41 (Brasília) / 19:41 UTC**.

- `.github/workflows/pages.yml` deploys the site to GitHub Pages on every push.
- A scheduled run checks every ~10 minutes. After the deadline it deploys only the
  "preview expired" page and removes `index.html` and `img/` from `main`.
- The page itself also locks in the browser at the exact deadline, as a backup to
  the scheduled check (GitHub can delay scheduled runs).
- `robots.txt` and `noindex` tags keep search engines from indexing the preview.

To change the deadline, edit `EXPIRES_AT` in the workflow **and** `SITE_EXPIRES` in `index.html`.

## Setup

Settings → Pages → Build and deployment → Source: **GitHub Actions**.
