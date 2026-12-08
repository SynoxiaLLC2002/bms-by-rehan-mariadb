# BMS by Rehan — MariaDB edition

A content management system for fast content sites: block editor, SEO tools, menus, forms and a Claude connector. This edition runs on an ordinary Node.js host (cPanel "Setup Node.js App", Plesk or a VPS) with a MariaDB or MySQL database. Public pages are rendered by Astro.

Version 2.0.3.

## What you need

- Node.js 22 on the host
- A MariaDB or MySQL database (cPanel's MySQL Databases screen is enough)

## Install

1. Upload the files to your Node.js app folder and run **NPM Install**.
2. Copy `release/env.example` to `.env.local` and fill it in: the database address, `AUTH_SECRET` and your site address. The file explains each value.
3. Start the app and open `/admin/setup` to create the first admin account.

`release/README.md` has the longer guide for shared hosting and VPS setups. Parts of it were written for the older Postgres version: where it says Postgres, use MariaDB or MySQL.

## After the site is live: turn HTTP/3 and ECH off

If the domain is on Cloudflare (recommended for SSL and caching): Cloudflare switches on HTTP/3 (QUIC) for every new domain. It runs over UDP, and some routers, internet providers, VPNs, antivirus programs and office firewalls block or break UDP. Visitors behind them see `ERR_CONNECTION_RESET`, `ERR_QUIC_PROTOCOL_ERROR` or "This site can't be reached" while the site is actually up (it opens fine on phone data). HTTP/2 does not break that way, and the speed difference is small.

Save the Zone ID and the "BMS Speed" API token in **Admin → Speed → Cloudflare** (the page shows how, with a video). BMS then switches HTTP/3 off and checks once a day that it stays off; the **HTTP/3 (QUIC)** switch on that page shows the state. Without a token, switch it off by hand: Cloudflare dashboard → the domain → Speed → Optimization → Protocol Optimization → HTTP/3 (with QUIC) → off.

Do the same for **Encrypted Client Hello (ECH)**, the next switch on that page. With ECH on, Chrome connects with the name `cloudflare-ech.com`, and some internet providers reset it: `ERR_CONNECTION_RESET` in Chrome only, even with HTTP/3 off, while the site opens with a VPN. Cloudflare's dashboard has no switch for ECH; BMS turns it off through the API and keeps it off.

## Updating

Upload the new files over the old ones, keep your `.env.local`, run **NPM Install**, then restart the app.

## License

All rights reserved. You may read this code; using, copying or redistributing it needs written permission from the author.
