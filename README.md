# Sensotrend in WARIFA

A one-page site about Sensotrend's part in the [WARIFA project](https://www.warifa.eu/) (2021–2025), for https://warifa.sensotrend.com/. The plan is in [docs/PLAN.md](docs/PLAN.md).

## Preview

Plain HTML and CSS, with no build step:

```sh
python3 -m http.server 8768 --directory site
```

Then open http://localhost:8768/.

## Publish

Every push to `main` that changes `site/` publishes that folder to GitHub Pages. Nothing outside `site/` is on the website, but everything in this repository is public.

The custom domain is set in the repository's Pages settings.

## Assets

| File in `site/assets/` | Source |
|---|---|
| `warifa-logo.svg`, `favicon.png`, `apple-touch-icon.png` | WARIFA, from the project's website |
| `eu-emblem.svg` | European Union |
| `sensotrend-logo.svg` | Sensotrend |
| `hero.svg`, `share.png` | Made for this site |
| `fonts/roboto-latin*.woff2` | Roboto, SIL Open Font License (`roboto-OFL.txt`) |
