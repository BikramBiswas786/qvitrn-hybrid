# Hybrid-4 and hybrid-4s reviewer walkthrough

Two profiles. Do not treat them as the same contract, and do not treat either as Mode 1.

Nothing in steps 1 and 2 sends a transaction.

| Profile | Source | Deployed? | What a reviewer can check |
|---------|--------|-----------|---------------------------|
| hybrid-4 | `contracts/qvitrn-hybrid-4.compact` | No | Compiles with Compact 0.37.0. The file header says it is not a deployed profile. |
| hybrid-4s | `contracts/qvitrn-hybrid-4s.compact` | Preview | Compiles. Original `ca9d320d58383b9d78caf4eb16b212620749a229e93d65a568739a82fc7d5b39`: register 436643, issue 436694, then transfer and nft-mint (run 47877376507). Second contract `36b1f29bad7d3b02cc753bfea3104269dfbc0f636bbd3d51a6890dcd6704b78a` (run 47885973884) did deploy, register, issue, transfer, and nft-mint. Authority was not replaced. The next preimage is not public. |

## 1. Compile both

Needs Compact 0.37.0. Both compiles were run on 2026-12-07 and exited 0.

```sh
git clone https://github.com/BikramBiswas786/qvitrn-hybrid.git
cd qvitrn-hybrid
compact compile --skip-zk contracts/qvitrn-hybrid-4.compact managed/hybrid4
compact compile --skip-zk contracts/qvitrn-hybrid-4s.compact managed/hybrid4s
test -f managed/hybrid4/contract/index.js && test -f managed/hybrid4s/contract/index.js && echo COMPILE_OK
```

The same two commands exist in the main review repo as `npm run compile:hybrid4` and `npm run compile:hybrid4s`.

## 2. Re-check the hybrid-4s Preview rows

```sh
git clone https://github.com/BikramBiswas786/qvitrn-mode1.git
cd qvitrn-mode1
npm install
npm run check-evidence
```

Expected last line, re-checked 2026-12-07: `found 83, missing 0, other-contract 0, unlisted 0`.

The hybrid-4s rows are now in qvitrn-mode1 evidence. Re-check with `npm run check-evidence`. Expected last line on 8 December 2026: `found 92, missing 0, other-contract 0, unlisted 0`.

## What is not READY

- hybrid-4: not deployed. Compact 0.37.0 reports `serialization is not yet supported for curve type Curve25519Point`. Deploying the unbound `pkEncoded` account would not bind the signing key. `npm run hybrid4:deploy-gate` in qvitrn-mode1 exits 2.
- hybrid-4s: transfer and nft-mint are on Preview. SFT and data spends are not in those runs. Authority was not replaced.
- Preprod: not READY. No Preprod credential and no funded disposable Preprod wallet.
- Mainnet: not authorized and not performed.
