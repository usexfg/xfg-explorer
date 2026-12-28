# XFG Explorer

Blockchain explorer for Fuego (XFG), a CryptoNote-based privacy cryptocurrency.
It's a static HTML/JS frontend plus a small PHP backend that reads blocks,
transactions, and balances from your own `fuegod` daemon's RPC — nothing here
talks to a third-party API.

## Requirements

- A synced `fuegod` daemon (from [fuego-suite](https://github.com/usexfg/fuego-suite)) with RPC enabled
- PHP (for `q/index.php`, `funds.php`, and `config.php`)
- A web server that can serve static files + PHP (Apache config is in `.htaccess`)

## Setup

1. Start your `fuegod` daemon with RPC open and CORS enabled:

   ```bash
   ./fuegod --enable-cors=* -i --rpc-bind-ip=0.0.0.0 --rpc-bind-port=18180
   ```

2. Point the frontend at your daemon in `config.js`:

   ```js
   var api = 'http://127.0.0.1:18180';
   ```

   and the PHP backend in `config.php` (same `api` host/port, plus
   `blockTargetInterval` and `coinUnits` — defaults match mainnet XFG).

3. Copy this repository's files to your web root (e.g. `/var/www/html`).

## What's here

- `index.html`, `pages/*.html` — explorer UI (blocks, transactions, payment IDs, dashboard)
- `config.js` / `config.php` — daemon connection settings
- `q/` — PHP endpoints the frontend polls for live chain data
- `funds.php`, `check_txn.html`, `chktxn.html` — balance/transaction lookup tools

## Community

Join the Discord: https://discord.gg/5UJcJJg

## Credits

Based on code from the Conceal Explorer and Karbovanets/Karbowanec-Blockchain-Explorer.
