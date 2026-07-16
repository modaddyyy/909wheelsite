# 909WHEELSITE

Static HTML wheel prototype for Moses Huish / 909 Studios.

## Files

- `index.html` — homepage with 6-project scroll-to-focus wheel
- `pro-club.html` — dedicated Pro Club × GTA campaign page
- `pro-club/` — assets for the Pro Club page

## Fonts required

The site references two fonts that are not in this repo:

- `EKModena-Heavy.ttf`
- `Dot.com.ttf`

Place them in the repo root before deployment, or update the `@font-face` URLs in `index.html` and `pro-club.html`.

## Local preview

```bash
python3 -m http.server 8888
open http://localhost:8888/index.html
```

## Deploy to Wix domain

Wix does not support custom static file hosting on a root domain. Options:

1. **Use Wix built-in site builder** — upload assets to Wix Media Manager and recreate the layout in the Wix editor.
2. **Use an external host + DNS** — host these files on Cloudflare Pages, GitHub Pages, Vercel, or Netlify, then point `moseshuish.com` (or a subdomain like `portfolio.moseshuish.com`) to that host via Wix DNS.

See [DEPLOY.md](DEPLOY.md) for detailed Wix DNS steps.
