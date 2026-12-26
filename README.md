# Immich Android TV — companion auth server

Phone-facing sign-in companion for the Immich Android TV app. The TV shows a QR
code linking here; the phone completes sign-in and this server hands the resulting
host + API key back to the TV via the polling `GET /config/:code` endpoint.

Sign-in methods:

- **OAuth** (`/oauth`) — preferred. The companion calls Immich's
  `POST /api/oauth/authorize` and `POST /api/oauth/callback` server-to-server
  (caller-supplied `state` + PKCE, no cookies); the phone browser only visits the
  user's identity provider. The Immich session token obtained at callback is used
  request-locally to mint a scoped API key (`ImmichAndroidTV-<model>-<deviceCode>`, canonical
  permission list), previously minted companion keys for the account are deleted,
  and the session is logged out before the phone page responds — the token is never
  persisted or logged. The user's password is never entered on this server.
- **Username/password** (`/username`) — fallback for servers without OAuth.
  The password is sent to the user's own Immich server and exchanged there for a
  scoped API key (canonical permission list: `TV_API_KEY_PERMISSIONS` in `app.js`).
- **API key** (`/`) — paste an existing key.

## Admin setup for OAuth

1. Enable OAuth in Immich (Administration → Settings → OAuth) against your IdP.
2. Register this server's OAuth callback as a redirect URI on the IdP client
   used by Immich:

   ```
   https://<public-host-of-this-server>/oauth/callback
   ```

   This is a single fixed URI — it does not vary per device or per Immich server.
3. If this server runs behind a proxy/TLS terminator that does not forward the
   public scheme and host, set the environment variable
   `COMPANION_PUBLIC_URL=https://<public-host>` so the redirect URI sent to
   Immich/the IdP is correct.

Device codes (`POST /register-device`) and pending OAuth flows expire after
180 seconds; starting an OAuth flow refreshes the device code's window once.
If a code expires mid-flow the phone page shows an error and sign-in must be
restarted on the TV.

## Production deployment (homelab, 192.168.213.2)

Deployed 2026-12-26 at <https://apps.adolfrey.com/immich-tv-auth/>:

- Source on the host: `~/repo/immich-tv-auth/` (rsync of this repo's working
  tree, minus `node_modules`/`.git`), run with the committed
  `docker-compose.yml` (container `immich-tv-auth`, joins the external
  `proxy` network, no host port; secrets in `.env` next to the compose file —
  see `.env.example`).
- Caddy (`/opt/caddy/Caddyfile`, backup `Caddyfile.bak-immich-tv-auth-20261226`):
  `handle_path /immich-tv-auth/*` reverse-proxies to `immich-tv-auth:5000`;
  the bare `/immich-tv-auth` path is rewritten to `/`. `handle_path` strips
  the prefix, so the app serves root-relative routes;
  `COMPANION_PUBLIC_URL=https://apps.adolfrey.com/immich-tv-auth` (set in
  compose) makes rendered links/forms carry the prefix and fixes the OAuth
  redirect URI to `https://apps.adolfrey.com/immich-tv-auth/oauth/callback`.
  `DEFAULT_IMMICH_HOST=https://photos.adolfrey.com` (compose) prefills the
  Host field on all phone sign-in pages and is used when it is submitted empty.
- The TV app must be built with `authentication_url=https://apps.adolfrey.com/immich-tv-auth/`
  and `api_key` equal to this server's `API_KEY` (both in the gitignored
  `app/src/main/res/values/strings-other.xml`).
- Redeploy: rsync the working tree over, then
  `cd ~/repo/immich-tv-auth && docker compose up -d --build`.
  Caddy changes: edit `/opt/caddy/Caddyfile`, `caddy validate`, then
  `/opt/caddy/deploy.sh reload`.
