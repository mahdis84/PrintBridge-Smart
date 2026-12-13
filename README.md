![PrintBridge Smart](docs/images/banner.png)

# PrintBridge Smart

**Automatically print your online store's orders — A5 invoices and 80 mm thermal receipts — on your Windows PC. Built for WooCommerce stores. Free to download and use.**

🇮🇷 [نسخهٔ فارسی](README.fa.md) · ⬇️ [**Download (Releases)**](../../releases/latest)

PrintBridge Smart has two parts, both included in each release:

| Part | What it does |
|---|---|
| **WordPress plugin** (`printbridge-smart-x.x.x.zip`) | Queues a print job when an order reaches the status you choose |
| **Windows app** (installer `.exe`) | Receives jobs instantly and prints them silently |

## Features
- **One-code pairing** — generate a code in WordPress, paste it into the Windows app, done.
- **Near-instant delivery** — usually 1–2 seconds, with automatic fallback if your host blocks long requests.
- **Clear job states** — Queued → Received → Printing → Printed / Failed, visible in both apps.
- **Templates** — A5 invoice: Classic / Modern / Minimal. 80 mm receipt: Simple / Full / Compact.
- **Your logo** on every template.
- **Multilingual** — Windows app: فارسی, English, العربية, Español, 中文. Plugin: fa_IR, ar, es_ES, zh_CN + English.
- Document language and date follow Windows; Solar Hijri (Jalali) dates for Persian.
- **Secure** — every request is signed (HMAC-SHA256, timestamp, one-use nonce); the secret never travels over the network and is protected with DPAPI on Windows. HTTPS required (except localhost).
- Manual printing from the order screen and bulk actions.

## Installation
1. Download the latest files from **[Releases](../../releases/latest)**.
2. WordPress → *Plugins → Add New → Upload Plugin* → upload the plugin zip → activate (WooCommerce required).
3. Install and run the Windows app. If asked, press *Download print engine* (it uses [SumatraPDF](https://www.sumatrapdfreader.org/) for silent printing).
4. In WordPress open **PrintBridge** → *Create connection code* → copy it → paste it into the Windows app → *Connect*.
5. Press *Test print*. Done.

By default an A5 invoice prints when an order becomes *Processing*; everything is configurable on one page.

## Requirements
WordPress 6.4+, PHP 8.0+, WooCommerce 8.0+, Windows 10/11.

## Known limitations
- "Printed" means Windows accepted the print command, not that paper physically came out.
- If the app is closed mid-print the job is marked *Failed* and can be re-printed manually (no automatic retry, to avoid double prints).
- Jobs waiting more than 48 hours expire. Only one Windows app can be connected at a time.

## Third-party components
SumatraPDF (GPLv3, downloaded separately from its official site) · QuestPDF (Community license) · Noto Naskh Arabic (SIL OFL 1.1) · qrcode-generator (MIT).

## Support & feedback
Found a bug or have an idea? Open an [Issue](../../issues). Contact: msoftdevg@outlook.com

## License
Free to download and use. The source code of the Windows app is not published.

## Support the project (optional)
Everything here is free and nothing is locked behind a donation. If it saves you time and you'd like to support development:

| Asset | Network | Address |
|---|---|---|
| Bitcoin (BTC) | Bitcoin Mainnet | `bc1qua8ywq9khk7tt33pd76k3c84r2nz420fctetnn` |
| Ethereum (ETH) | ERC-20 | `0xD4947cc6f2c5AD504d237EF66740f865EdF301B4` |
| Tether (USDT) | TRC-20 (TRON) | `TQ2R4oSGmdHH6s2RcUHjYMRBYvp4khbhb3` |

![Support the project](docs/images/donate.png)

⚠️ Double-check the network before sending.

— Mahdi Shobeiri
