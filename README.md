# 909WHEELSITE — Static Wheel Prototype

A static HTML/CSS/JS prototype for Moses Huish / 909 Studios.

## Repos

| Site | Local path | GitHub repo | Live local |
|------|------------|-------------|------------|
| Static wheel site | `~/Projects/909wheelsite` | `modaddyyy/909wheelsite` | `python3 -m http.server 8888` → http://127.0.0.1:8888 |
| Vite React portfolio | `~/Projects/moses-huish-portfolio` | `modaddyyy/website-MeUp` | `npm run dev -- --host 127.0.0.1 --port 5173` → http://127.0.0.1:5173 |
| Original source branch | `~/Projects/Based` branch `design/spec-campaigns` | `based-agent-systems/Based` | commit `48a7d8894` contains the original unoptimized assets |

## Files

- `index.html` — homepage with 6-project scroll-to-focus wheel
- `pro-club.html` — dedicated Pro Club × GTA campaign page
- `pro-club/` — assets for the Pro Club page
  - `pro-club-gta-intro.mp4`
  - `pro-club-gta-characters.mp4`
  - `out-of-house/` — 5 web-optimized mockups
  - `out-of-house-text/` — 7 text strips

## Fonts required

- `EKModena-Heavy.ttf` (177 KB)
- `Dot.com.ttf` (17 KB)

Both fonts are now in the repo root and were copied from `~/Library/Fonts/`.

## Assets

All project videos and hero media are now in the repo root:

| Project | Slot video | Hero |
|---------|------------|------|
| Nike ACG | `nike-acg.mp4` | `nike-acg-hero.mov` |
| Crumbl | `crumbl.mp4` | `crumbl-hero.mp4` |
| Get Buck | `get-buck.mp4` | `get-buck-hero.mov` |
| Vitus | `vitus.mp4` | `VITUSREEL1-2.mp4` |
| Altra | `altra.mp4` | `altra-hero.mp4` |
| Pro Club | `pro-club.mp4` | `pro-club-hero.png` |

Pro Club page media lives in `pro-club/` as before.

## Local preview

```bash
cd ~/Projects/909wheelsite
python3 -m http.server 8888 --bind 127.0.0.1
```

Then open http://127.0.0.1:8888/ in Safari.

## Deployment options

Wix does not support static HTML hosting on a root domain. Options:

1. **Wix site builder** — recreate the layout in the Wix editor and upload videos/images to Wix Media Manager.
2. **External host + Wix DNS** — deploy to Cloudflare Pages / GitHub Pages / Vercel / Netlify and point a subdomain like `portfolio.moseshuish.com` to it.

## Last saved

Pushed to `modaddyyy/909wheelsite` main branch as of 2026-07-16.

## Next session priorities

1. Find and add `EKModena-Heavy.ttf` and `Dot.com.ttf` to the repo. ✅ Done
2. Verify Pro Club click navigation works in the browser. (paused — Safari JS automation blocked)
3. Choose Wix builder vs external host.
4. If external host: add a deploy script (Cloudflare Pages or GitHub Pages).
