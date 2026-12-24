# QuickBdayCard 💌

A birthday site for her. This repo currently has the **cover page** — an envelope
that opens on click and pulls out a paper-textured card.

## Tech

Plain HTML + CSS + JS. No build step, no dependencies. Fonts load from Google Fonts.

## Deploy to GitHub Pages

```bash
git init
git add index.html README.md
git commit -m "Birthday site: envelope cover"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```

Then in the repo on GitHub: **Settings → Pages → Source: Deploy from a branch →
main / (root)**. The site goes live at
`https://<your-username>.github.io/<repo-name>/` within a minute or two.

## Where to build the main landing page

The cover's **Enter** button is wired up in `index.html` — search for
`window.location.href` (commented out) and point it at your landing page, e.g.
`landing.html`.
