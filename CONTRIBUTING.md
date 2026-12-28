# Contributing to XFG Explorer

XFG Explorer is a static HTML/JS frontend with a small PHP backend for browsing
the Fuego (XFG) blockchain via a `fuegod` daemon's RPC.

## Making a change

1. Fork and branch from `master`.
2. Run a local `fuegod` with RPC enabled (see `README.md`) to test against real
   chain data.
3. Keep PHP endpoints in `q/` read-only — they should never submit transactions
   or expose daemon admin RPC methods.
4. Test against both a synced and a still-syncing daemon; several pages assume
   a fully synced chain.

## Reporting issues

Open an issue with the page URL, the daemon RPC response (if relevant), and
your browser/PHP version.

## Security

See `SECURITY.md` for how to report a vulnerability.
