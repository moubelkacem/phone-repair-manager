# PhoneRepair Manager

Desktop app for US phone shops: sell phones tracked by IMEI, check in and
track repairs, manage stock, purchases and customers, and print US-standard
invoices and repair tickets. Works fully offline on an encrypted database.

Two editions are built from this code:
- **Free** (Microsoft Store): one computer, no network features.
- **Full** (source edition): adds local network and online sync between the
  shop's computers, with the optional server.

Everything else (features, architecture, tests, Microsoft Store release,
buyer packaging) is in [docs/README.md](docs/README.md).

## Requirements

Desktop app:
- [Node.js](https://nodejs.org) 22 LTS or newer
- [Rust](https://www.rust-lang.org/tools/install) stable
- Tauri prerequisites: <https://tauri.app/start/prerequisites/>
- Windows only, to build the encrypted database: [Strawberry Perl](https://strawberryperl.com/) and [NASM](https://www.nasm.us/) on PATH (build time only)

Online server (optional):
- Docker with Compose, a domain name pointing at the server
- or Rust stable + PostgreSQL 14+

## Build

```bash
# desktop app
npm install
npm run tauri dev          # run the full edition in development
npm run dev:free           # run the free edition in development
npm run tauri build        # full edition installer in target/release/bundle/

# free edition for the Microsoft Store: MSIX package in target/msix/
# (Windows + Windows SDK; one-time setup in docs/STORE.md)
npm run build:store

# online server (its own Cargo workspace)
cd crates/server && cargo build --release
docker build -f crates/server/Dockerfile -t shop-server .   # from the repo root

# buyer package: full source + HTML help file, zipped, in buyer-package/
npm run package:buyer
```
