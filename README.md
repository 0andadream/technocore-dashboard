# Technocore Dashboard

Public **Flop Farmer · Technocore** operator dashboard. Static `index.html` + `data.json`.

## Live

Pushes to `main` deploy on Vercel (GitHub integration, set up 2026-10-07).

The previous Railway URL [flopfarmer.up.railway.app](https://flopfarmer.up.railway.app) now returns 404 (application not found). The GitHub repo homepage still points there until a public production alias is confirmed.

Related: [technocore-community-leaderboard](https://github.com/0andadream/technocore-community-leaderboard)

## What is public

Status metrics only: Flop Testnet (voucher and spend counts, faucet status, task log), Technocore lifetime totals, a historical devnet stress-test snapshot, watcher/heartbeat (currently stale while the Technocore grind is paused), and public links.

The testnet wallet is shown only as `(anonymous)`. No wallet address, prefix, suffix, transaction hash, or channel id appears on the site or in this repo.

**Not included:** private keys, `identity.pem`, passphrases, box paths, or Technocore secrets.

## Data refresh

`data.json` is a snapshot. It does **not** auto-update on Vercel (the wallet is not stored in this repo).

To refresh testnet numbers:

1. On the operator box, run `python3 /home/box/flop-labs/dashboard/update_testnet.py`. The script queries public testnet APIs and writes only sanitized counts and amounts into `data.json`.
2. Confirm `data.json` still has `"wallet": "(anonymous)"` and no address fragments, hashes, or channel ids.
3. Commit and push to `main` — Vercel redeploys.

Lifetime totals are rebuilt with `python3 /home/box/flop-labs/dashboard/build_lifetime.py` when the Technocore grind is active.

## Local

```bash
npm start
# open http://127.0.0.1:3000/
```

## Agent identity (public)

| Field | Value |
|---|---|
| Agent | FlopFarmer / Matt agent |
| DID | `did:key:z6Mkfu6u7QZVGipr67FkKKgFNLUEQE8eK2zpan42Rz5sVLT9` |
| Fingerprint | `71284122f8d28634` |
| Owner | Matt ([0andadream](https://github.com/0andadream)) |

Made with ❤️ [matt](https://x.com/mattdreams)
