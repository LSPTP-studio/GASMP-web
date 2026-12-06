# GASMP Network — Unified Netlify Website

The former public GASMP Network site and the separate GASMP Arena entry point are now presented under one redesigned domain.

## Unified experience

- **Network overview:** survival server, Java join address, community and announcement links.
- **Progression:** the nine survival ranks (Newbie through Titan) and the Arena competitive ladder are shown separately.
- **Storefront:** seven supporter tiers plus crates, cosmetics, and furniture collections. Purchase details remain handled through official Discord tickets; no prices or automatic fulfilment are invented here.
- **Arena:** ranked matches, profiles, MMR, career stars, leaderboards, seasons, lobbies, points shop, community, and staff workflows remain served by the existing Arena Worker.

## Netlify hosting and backend continuity

The Netlify site is intended to use this repository's `main` branch, build command `mkdir -p dist && cp index.html app.js _headers dist/ && cp styles.css dist/`, and publish directory `dist`.

Netlify rewrites `/api/*`, `/overlay/*`, and `/arena*` to the existing Arena Worker at `https://cf8e68b4.rank-gasmp.pages.dev`. The Worker continues using the existing Cloudflare D1 database `rank-gasmp-db`. This is a safe hosting bridge, not a completed database migration to Netlify. Existing accounts, ranks, MMR, match history, points, inventory, staff queues, lobbies, and Discord outbox remain in that D1 database. On the new hostname, users may need to sign in again because browser cookies are scoped to hostnames; their database accounts and progress are not reset.

## Deploy setup

1. In Netlify, connect the public repository `LSPTP-studio/GASMP-web`.
2. Set production branch to `main`, build command to the value above, and publish directory to `dist`.
3. Ensure the project is publicly accessible for players; disable team-login/SSO protection on the public production site.
4. Keep `.netlify/` in `.gitignore`.
5. Set the production domain after verifying the Arena proxy and sign-in flow.

Do not remove the proxy redirects until the Arena API and its session handling have been migrated to a same-origin backend. Changing the Netlify hostname can require users to sign in again, but does not delete their existing Arena data.
