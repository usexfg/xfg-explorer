# XFG Explorer — stats branch

Public, zero-cost explorers for a self-hosted Fuego full node, built on
**one aggregate pull**: the node's `get_network_summary` RPC. No fan-out
of per-card RPC calls, no paid hosting.

This `stats` branch is the canonical home for the stats explorer
frontends and their deploy glue. The legacy PHP explorer lives on
`master`/`testnet`; the daemon-side summary fields this app consumes
(`tvl`, `xfg_supply.circulating_supply`, the `fci` group,
`recent_blocks`) live in **usexfg/fuego-suite** — build `fuegod` from a
revision that includes them (the `charming/xfg-explorer-network-stats`
branch at time of writing). Everything else needed to run the explorer
is in this branch.

Note for anyone coming from fuego-suite: the suite used to carry a
`charming/` folder (app sources, then a pointer README). That folder
has been removed entirely — there is intentionally no frontend copy
left in fuego-suite. This repo's `stats` branch is the single source
for the explorer frontends; the suite keeps only the daemon RPC.

## Architecture

```
Charming app / Cloudflare mirror (public page)
  -> read-only bridge (allowlist: /get_network_summary, /getheight, /getinfo, /peers)
  -> public HTTPS tunnel (ngrok or equivalent)
  -> fuegod core RPC on the operator's machine
```

Refresh model: one full summary pull per load, then a cheap
`getheight` tip check every 60 s; the full pull repeats only when the
height advances.

## Instances

| Instance | Where | Identity |
|---|---|---|
| Canonical explorer | Charming (`charming/`) | Gold badge `CANONICAL · CHARMING` — the promoted URL |
| Edge mirror | Cloudflare Workers (`cloudflare/`) | Orange/white `MIRROR · CLOUDFLARE` badge, `noindex` |
| Node status page | Bridge root (`bridge/bridge.mjs` at `/`) | Health only: height/network/version/peers |

Brand color per instance: canonical gold `#D4AF5F`; Cloudflare orange
`#F6821F` on white; future hosts should override only accent tokens
(Vercel black/white, Netlify teal `#00C7B7`, GitHub slate/white,
Streamlit red `#FF4B4B`). The Fuego logo and HEAT glyph stay gold
everywhere — host brand owns the chrome, not the product mark.

`usexfg/xfg-api` is **not** used as the data source: it is a REST
gateway over the same daemon and would fan the one-pull design back
out. Its only additive value is its continuously-polled Hearth candle
store (see `/v1/hearth/ohlcv` there) as a future historical-price feed.

## Run it

Prerequisites: a synced `fuegod` with core RPC, Node.js 18+, a public
HTTPS tunnel to the bridge port, and (for the Charming instance) a
Charming account.

1. **Bridge** — `bridge/bridge.mjs` forwards only the four read-only
   endpoints above; everything else is `403`.

   ```bash
   FUEGO_RPC_UPSTREAM=http://127.0.0.1:<daemon-rpc-port> \
   CHARMING_APP_URL=https://<your-app-url> \
   BRIDGE_PORT=<bridge-port> node bridge/bridge.mjs &
   ```

   Set `BRIDGE_CORS_ORIGIN=https://<owner>.github.io` only for the
   static-host variant whose browser JS fetches the bridge directly.

2. **Tunnel** — expose the bridge port over public HTTPS
   (e.g. `ngrok http <bridge-port>`). The printed origin replaces
   `https://YOUR-TUNNEL-ORIGIN` in:

   - `charming/package.json` → `charming.permissions.server.fetch`
   - `charming/server.js` → `FUEGO_RPC_URL`

   Never commit your real tunnel origin; replace it locally before
   publishing. If an ephemeral tunnel hostname changes, redo this step
   and republish.

3. **Charming instance** — syntax-check (`node --check charming/ui.js`),
   then publish the four files in `charming/` via the Charming API
   (`PUT /app/<APP_ID>` with `If-Match: W/"<revision>"` and a fresh
   `Idempotency-Key`); poll the build until `published`. Full
   publish/verify recipes live in the `free-service-explorer` skill
   (usexfg/fyrcraft).

4. **Cloudflare mirror** — see `cloudflare/README.md`. Proof deploys
   work with `npx wrangler deploy --temporary` (claim promptly);
   durable hosting needs `npx wrangler login` + `npx wrangler deploy`
   with `UPSTREAM_ORIGIN` set to your tunnel origin in
   `cloudflare/wrangler.toml` `[vars]` or dashboard variables.

## Verify

- `GET`-equivalent invariants on one pull: emitted + unminted = max
  supply; circulating = emitted − Eternal Flame burns − legacy
  deposits; `fci.hearthstone_usd` matches `price.hearthstone`;
  `recent_blocks` descending and unique.
- Open the public page logged out: expected card order (hero →
  difficulty → epoch audit → supply → HEAT collateral → Hearth Floor
  with spot meters → v12 pair → recent blocks → block activity →
  Protocol Held → FCI), no horizontal overflow, zero console errors.
