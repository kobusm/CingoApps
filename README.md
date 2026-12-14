# Cingo Apps

Landing page with download links for SiteTransfer, BetterSync and BetterCleaner, served at https://cingo-apps.pages.dev/ (Cloudflare Pages project `cingo-apps`).

The Download buttons link to each app's own hosted file, so after a new release update that app's link and version text in `site/index.html`.

Deploy after editing `site/`:

```bash
npx wrangler pages deploy site --project-name=cingo-apps --branch=main
```
