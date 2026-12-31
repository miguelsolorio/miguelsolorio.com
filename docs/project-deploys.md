# Project deployments

Cloudflare Pages builds each project from its own GitHub repository. GitHub Actions runs separately for validation and any GitHub Pages mirrors. Pages requires no FTP credentials.

| Repository | Production domain |
| --- | --- |
| the-tithe | thetithe.miguelsolorio.com |
| outermost | outermost.miguelsolorio.com |
| hard-flip | hardflip.miguelsolorio.com |
| nightfall | nightfall.miguelsolorio.com |
| hallowmere | hallowmere.miguelsolorio.com |
| aster | aster.miguelsolorio.com |
| brickplay | brickplay.miguelsolorio.com |
| upside-down-campaign | upsidedown.miguelsolorio.com |

## Adding a project

1. Connect the repository to Pages. Set the production branch, build command, public output directory and required environment variables. Check the pages.dev site and verify that private files are excluded.
2. Add the custom subdomain in Pages and verify DNS and SSL. Check any backend origin allowlists.
3. Update the portfolio link. For migrated projects, keep both the exact legacy path and the wildcard path in `static/_redirects`. Test a nested URL with a query string.
4. Check the production commit in Workers & Pages. To roll back, select a known good production deployment. Retrying a GitHub Actions check does not republish the site on Cloudflare.

## Wordforge

The portfolio Pages build includes `projects/wordforge/` at its existing path. GitHub Actions checks the home, privacy and support pages. Preview locally with `python3 -m http.server -d projects/wordforge 8123`.

## Nightgazer

`projects/nightgazer/` holds the Nightgazer web app (built files only, exported from the app's own repository without a Google Maps key) and the privacy and support pages, which the app stores link to. A new web build replaces everything except `privacy.html`, `support.html` and `style.css`. Keep `404.html` out, so app paths such as `/sky` fall back to `index.html`. A Pages project of its own, connected to this repository, serves that folder at nightgazer.miguelsolorio.com: production branch `master`, no build command, output directory `projects/nightgazer`. Keep the privacy text the same as `privacy.ts` in the app. Preview locally with `python3 -m http.server -d projects/nightgazer 8124`.
