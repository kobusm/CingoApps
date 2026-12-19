# Cingo Apps

Landing page with download links for SiteTransfer, BetterSync and BetterCleaner, an App Store link for BetterLauncher, and an invite link for BetterTube, served at https://cingo-apps.pages.dev/ (Cloudflare Pages project `cingo-apps`).

The installers are hosted here in `site/downloads/` (Cloudflare Pages caps each file at 25 MiB). After a new release, replace that app's file there and update its link and version text in `site/index.html`.

Deploy after editing `site/`:

```bash
npx wrangler pages deploy site --project-name=cingo-apps --branch=main
```
