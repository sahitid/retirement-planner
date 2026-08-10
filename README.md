# Retirement Planner — Landing Page

Marketing site for the privacy-first Windows retirement planner.

**Product:** [sahitid/retirement-planner-desktop](https://github.com/sahitid/retirement-planner-desktop)

## Design

| Token | Value |
| --- | --- |
| Paper | `#F7F4EF` |
| Ink | `#141414` |
| Accent | `#0F6B5C` (deep spruce) |
| Display | Instrument Serif |
| UI | DM Sans |

## Develop

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Output: `dist/` (static files, `base: './'` so relative asset paths work on any host).

Preview locally:

```bash
npm run preview
```

## Deploy

Any static host works. Examples:

### GitHub Pages

1. Push this folder (or its `dist/` contents) to a `gh-pages` branch, or enable Pages on the repo with a GitHub Action that runs `npm ci && npm run build` and publishes `dist/`.
2. If the site is served from a project subpath (`https://user.github.io/repo/`), set `base` in `vite.config.js` to `'/repo/'` and rebuild.
3. Custom domain: add a `CNAME` file in `public/` before building.

Minimal Actions workflow sketch:

```yaml
name: Deploy
on:
  push:
    branches: [main]
permissions:
  contents: read
  pages: write
  id-token: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - run: npm ci && npm run build
      - uses: actions/upload-pages-artifact@v3
        with: { path: dist }
  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment: { name: github-pages }
    steps:
      - uses: actions/deploy-pages@v4
```

### Netlify / Cloudflare Pages / Vercel

- Build command: `npm run build`
- Publish directory: `dist`
- No environment variables required

### Manual

Upload the contents of `dist/` to any S3 bucket, nginx root, or similar.

## Download CTA

Primary download buttons point at:

```
https://github.com/sahitid/retirement-planner-desktop/releases/download/v1.0.0/Retirement.Planner-1.0.0-portable.exe
```

Release notes:

```
https://github.com/sahitid/retirement-planner-desktop/releases/tag/v1.0.0
```

## Notes

- Pure static — no backend, analytics SDKs, or cookie banners.
- Respects `prefers-reduced-motion`.
- OG image: place `public/og.png` (1200×630 recommended) before deploy for social previews.
