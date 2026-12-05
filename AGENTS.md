# GASMP Website — Agent Instructions

## Project identity
- Main website: https://store-gasmp.pages.dev
- Repository: https://github.com/LSPTP-studio/GASMP-web
- Platform target: Cloudflare Pages with Pages Functions and D1.
- This repository is separate from the GASMP ranking platform repository `LSPTP-studio/rank`.

## Working rules
1. Preserve the existing GASMP visual identity and multi-page navigation.
2. Do not remove or rename existing routes, assets, model previews, or tutorial media without checking their references.
3. Keep frontend behavior compatible with Cloudflare Pages and the current Pages Functions API.
4. Keep D1 schema changes in ordered migration files.
5. Never commit API keys, Discord sync secrets, passwords, session secrets, or other credentials. Use Cloudflare environment variables/secrets.
6. Validate links, asset paths, API routes, and mobile layouts after changes.
7. Do not claim a feature is live-tested unless it has actually been tested against the deployed site.

## Known project areas from the recovered source archive
- Multi-page storefront and community site
- Store, ranks, crates, cosmetics, guide, and staff pages
- Cloudflare Pages Functions API
- D1 migrations
- Catalog and 3D/model preview assets
- Rank font assets and tutorial videos

## Import status
The original recovered source archive is not yet fully present in this repository. Do not assume that a listed project area has already been imported. Verify the repository tree before editing or deploying.
