# Cingo Apps

Landing page with download links for SiteTransfer, BetterSync, BetterCleaner, BetterTube and BetterOrca, and an App Store link for BetterLauncher, served at https://cingo-apps.pages.dev/ (Cloudflare Pages project `cingo-apps`).

The installers are hosted here in `site/downloads/` (Cloudflare Pages caps each file at 25 MiB). BetterOrca is larger, so its DMG is on the GitHub releases of kobusm/BetterOrca, and its support and privacy pages are in `site/betterorca/`. After a new release, replace that app's file there and update its link and version text in `site/index.html`.

Deploy after editing `site/`:

```bash
npx wrangler pages deploy site --project-name=cingo-apps --branch=main
```
