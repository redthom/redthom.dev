# redthom.dev

Source for [redthom.dev](https://redthom.dev), the personal site of Blake Smith.

Plain HTML and CSS, no framework and no build step. Served by Cloudflare Workers static assets.

## Status

Placeholder while the site is rebuilt from scratch: `public/index.html` holds only name, school and contact info, with inline styles. The previous design is in git history (commit `80cdf0f`).

## Layout

```
public/            everything that gets served
  index.html       the page (self-contained)
  404.html         served for unknown paths (not_found_handling: "404-page")
  _headers         response headers (not served)
wrangler.jsonc     Cloudflare config
```

## Local preview

Any static server works:

```sh
python3 -m http.server -d public 8080
```

Or with Cloudflare's own runtime (also applies `_headers` and the 404 rule):

```sh
npx wrangler dev
```

## Deploy

Pushing to `main` deploys automatically through the Cloudflare Workers Git integration.
Manual deploy: `npx wrangler deploy`.
