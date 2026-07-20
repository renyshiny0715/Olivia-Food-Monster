# Olivia Ren — Mo the Hungry Monster

A friendly maze snack-hunt for young kids, created by **Olivia Ren**. Help Mo the hungry monster find snacks in hedge mazes while sneaking past grumpy guard monsters.

**Play:** open the homepage, then tap **Play Mo the Hungry Monster**.

## Site structure

| Path | What |
|------|------|
| `/` (`index.html`) | Landing homepage (Olivia Ren) |
| `/game.html` | The playable game |
| `robots.txt` / `sitemap.xml` | Search engine discovery |

## Local preview

Open `index.html` in a browser, or from this folder:

```bash
npx serve .
```

## Deploy to Vercel

This repo is a static site — ready for Vercel with no build step.

### Option A — Vercel CLI

```bash
npm i -g vercel
vercel
```

Follow the prompts, then for production:

```bash
vercel --prod
```

### Option B — GitHub import

1. Push this repo to GitHub (already at `renyshiny0715/Olivia-Food-Monster` if you use that remote).
2. Go to [vercel.com/new](https://vercel.com/new) and import the repo.
3. Framework preset: **Other**. Build command: leave empty. Output: leave empty (serves the root).
4. Deploy.

### After you get a Vercel URL

Update these files so SEO points at production (replace the GitHub Pages URLs):

- `index.html` — `canonical`, Open Graph, JSON-LD
- `game.html` — `canonical`, Open Graph
- `robots.txt` — Sitemap line
- `sitemap.xml` — all `<loc>` entries

Then submit the sitemap in [Google Search Console](https://search.google.com/search-console).

## SEO notes (Olivia Ren)

The site includes Person / VideoGame structured data, meta tags, and a sitemap targeting **Olivia Ren**. Ranking at the top of Google also needs a custom domain, Search Console verification, and links from other sites — tags alone cannot guarantee #1.

## How to play

- **Move Mo** with arrow keys / WASD, or tap — Mo pathfinds through the maze.
- **Munch** every snack to finish the level.
- **Guards** nap by some snacks; when awake they chase for 5 seconds.
- **3 lives**; hidden hearts add extras.

## Tech

Plain HTML, CSS, and Canvas JS. No framework. Sound via Web Audio API.
