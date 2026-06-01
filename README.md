# Ethiopian Restaurant Concept Demos

Static demo sites for three Ethiopian restaurants in California that currently have no owned website. Built as cold-outreach collateral — each demo shows the restaurant what a professional site could look like, and is shared as a direct link during outreach.

## Routes

| Route | Restaurant |
|---|---|
| `/` | Index — lists all 3 demos |
| `/rahel/` | Rahel Ethiopian Vegan Cuisine, Los Angeles |
| `/admas/` | Admas Ethiopian and Eritrean, Oakland (Dimond District) |
| `/zara/` | Zara Restaurant, Oakland (Downtown) |

## Deploying on Vercel

1. Go to [vercel.com/new](https://vercel.com/new)
2. Import the `MaximusAutomation/ethiopian-restaurant-demos` GitHub repository
3. Leave all settings at defaults (Framework Preset: Other, no build command needed — it is a static site)
4. Click Deploy

Vercel auto-serves static HTML from the repo root. The `vercel.json` enables clean URLs and consistent trailing-slash behavior so `/rahel/` routes to `rahel/index.html` correctly.

After deploy, each demo is available at:
- `https://ethiopian-restaurant-demos.vercel.app/` (or your custom domain)
- `https://ethiopian-restaurant-demos.vercel.app/rahel/`
- `https://ethiopian-restaurant-demos.vercel.app/admas/`
- `https://ethiopian-restaurant-demos.vercel.app/zara/`

## Privacy

All three demo `index.html` files include `<meta name="robots" content="noindex, nofollow">`. Google will not index these pages. Restaurant owners reach the demo only via a shared link sent during outreach.

Each demo also includes a footer attribution line: "Concept demo — designed for [Restaurant] by Nahom Wodajo. Not affiliated. View at the owner's invitation only."

## Notes

- Demo forms are not wired to email (noted inline in each demo). Full form integration is included in the build proposal.
- Photo placeholders throughout — real photography is sourced after the restaurant agrees to proceed.
- This repo is purely static HTML + CSS. No build step, no dependencies, no Node.
