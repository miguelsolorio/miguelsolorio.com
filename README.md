# Miguel Solorio's portfolio

The source for my personal site, built with [Hugo](https://gohugo.io) and [Tailwind CSS](https://tailwindcss.com).

## Project structure

- `content/` contains page content and front matter.
- `layouts/` contains Hugo templates, partials, and shortcodes.
- `assets/` contains styles and browser JavaScript processed by Hugo.
- `static/` contains media and standalone demos copied directly to the site.

Generated files in `public/` and `resources/` are not committed.

## Development

Install dependencies and start the local server:

```sh
npm install
npm run start
```

The development site runs at <http://localhost:1313> and includes draft content.

## Production build

```sh
npm run export
```

Run the production export before submitting changes.

## Deployment

Cloudflare Pages builds pushes to `master` and serves [miguelsolorio.com](https://miguelsolorio.com) and www. Check the production deployment in Workers & Pages to retry or roll back a build.

GitHub Actions verifies the Hugo build and Wordforge pages. No FTP credentials are needed for deployment. See [project deployments](docs/project-deploys.md) for independent sites and redirects.
