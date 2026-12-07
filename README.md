# Wallet Migration UX Toolkit

A free, bilingual (English/Spanish), mobile-first web tool that helps ordinary Bitcoin holders understand their quantum exposure and prepare to migrate to quantum-resistant addresses.

Built by [Mojo Labs](https://www.mojolabsai.com) (Naples, Florida).

## What it does

1. **Plain-language explainers** — what the quantum risk is, what it is not (no funds are at risk today; there is no demonstrated break of secp256k1), and what "migrate" means.
2. **Read-only address exposure check** — paste a Bitcoin address and get an exposure classification from public on-chain data only. It never asks for, accepts, or touches private keys, seed phrases, or funds.
3. **7-step migration checklist** — inventory addresses, check exposure, choose a quantum-resistant destination when wallet support lands, move a small test amount first, verify, move the rest, verify again.
4. **Testnet rehearsal** — a 4-step practice flow using valueless testnet coins.

## What it is not

This is a toolkit, not a wallet. It does not move funds, sign transactions, or invent post-quantum cryptography. It defers to the Bitcoin developers' post-quantum address standards (drafts expected end of January 2027) and will track them, not invent its own.

## Use it

Open `index.html` in a browser, or use the live tool at https://mojolabsai.com/check-bitcoin. No install, no account, no tracking.

It is also installable as a progressive web app (PWA): add it to your home screen from the browser and it works offline. The GitHub Pages address, https://daniel18mobile-del.github.io/wallet-migration-ux-toolkit/, forwards to https://mojolabsai.com/check-bitcoin once it is live (Pages is not enabled yet, so that address is not live until then).

## License

MIT — see `LICENSE`.
