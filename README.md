# Lcino Editor — Landing Page

Static, crawler-first landing page for **editor.lcino.com**.
Pure HTML + CSS + a few lines of vanilla JS. No frameworks, no build step,
no client-side rendering — every word of copy is in the HTML source, which is
exactly what search crawlers and AI answer engines (GEO/AEO) want.

## Files

| File | Purpose |
|---|---|
| `index.html` | Home page: features with screenshots, comparison, pricing, FAQ, JSON-LD |
| `best-video-editing-software/` | The main article: 7 best video editors for Mac |
| `*-alternative/` | One article each: CapCut, Premiere Pro, Camtasia, Filmora, CreateStudio Pro |
| `refunds/`, `terms/`, `privacy/` | Legal pages; words in `tools/landing/legal.py` |
| `css/style.css`, `css/site.css` | Look of the page (app colours); logo animation, screenshots, footer and articles |
| `img/` | Screenshots of the app (customer version), icon, `og.png` for social cards |
| `sitemap.xml`, `robots.txt`, `llms.txt` | For search engines and AI answer engines |
| `_redirects`, `latest.json`, `wrangler.toml` | Download link, newest version, Cloudflare settings |

**The articles, the header and the footer are generated.** Change the words in
`tools/landing/articles.py`, then run `python3 tools/landing/build.py`. Do not
edit the article HTML by hand. Prices of other apps carry the date they were
read (`CHECKED`): read them again before you change that date.

See it on this Mac: `python3 -m http.server 8801 -d landing`, then open
http://127.0.0.1:8801 (opening the file directly will not find the styles).

## Deploy to Cloudflare (editor.lcino.com)

### Option A — Cloudflare Pages (recommended, git-connected)

1. Push this `landing/` folder to a GitHub repository (see below).
2. Cloudflare Dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
3. Pick the repo. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/` (if the repo root IS the landing folder) or `/landing` if it lives in a subfolder.
4. Deploy → you get `lcino-editor-landing.pages.dev`.
5. **Custom domain:** Pages project → *Custom domains → Set up a custom domain* → `editor.lcino.com`. Cloudflare creates the CNAME automatically if `lcino.com` is on the same account. Wait for the certificate (a minute or two).

### Option B — Workers (static assets)

```bash
cd landing
npx wrangler login
npx wrangler deploy
```
Then bind the domain: Workers & Pages → your worker → **Domains & Routes → Add → Custom domain** → `editor.lcino.com`.

### GitHub push (from this folder)

```bash
cd landing
git init
git add .
git commit -m "Lcino Editor landing page"
git branch -M main
git remote add origin git@github.com:<your-account>/<repo>.git
git push -u origin main
```

## A new version of the app

1. Raise `version` in `desktop/app/package.json`, run `./desktop/build.sh --dmg`.
2. Put it on GitHub: `gh release create v<version> desktop/dist/LcinoEditor-<version>.dmg -R LCINO/lcino-editor-landing`.
3. Put the new version in `_redirects` and `latest.json`, then deploy this folder.

## Editing copy & prices

The app's own plan card reads its prices from `data/plans.json`; keep both the same.

- Prices live in three places of `index.html`: the hero `<strong>` line, the
  comparison table rows, and the `#pricing` cards (plus the JSON-LD `offers`).
  They are plain text — search `$11.50` to find every spot.
- Feature claims map 1:1 to the shipped editor features; when a feature
  changes, update the same section name in `index.html`.

## SEO / GEO notes

- Static HTML pages; all copy server-rendered in the source (no hydration).
- `JSON-LD @graph`: `SoftwareApplication` (with offers + featureList),
  `Organization`, and `FAQPage` mirroring the visible FAQ word-for-word.
- Semantic outline: one `h1`, section `h2`s, real `<table>` for the comparison,
  `<details>` FAQ, descriptive `alt`/`aria-label`s, canonical + OG/Twitter tags.
- Every claim must be true for the app: the AI uses the customer's own key and
  sends text to their AI company, so never write "100% local" or "no API keys".
- Target queries: “After Effects alternative”, “Premiere Pro alternative”,
  “CapCut alternative for Mac”, “free video editor for Mac no watermark”,
  “video editor no subscription”.
