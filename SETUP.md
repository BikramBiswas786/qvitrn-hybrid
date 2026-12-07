# Hybrid-4 and hybrid-4s reviewer walkthrough

Two profiles. Do not treat them as the same contract, and do not treat either as Mode 1.

Nothing in steps 1 and 2 sends a transaction.

| Profile | Source | Deployed? | What a reviewer can check |
|---------|--------|-----------|---------------------------|
| hybrid-4 | `contracts/qvitrn-hybrid-4.compact` | No | Compiles with Compact 0.37.0. The file header says it is not a deployed profile. |
| hybrid-4s | `contracts/qvitrn-hybrid-4s.compact` | Preview only, existing contract | Compiles. Register and issue are on `ca9d320d58383b9d78caf4eb16b212620749a229e93d65a568739a82fc7d5b39` (register block 436643, issue block 436694). Authority was not replaced. There is no transfer spend. The next preimage is not public. |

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

The hybrid-4s rows are the deploy, register, and issue on `ca9d320d…`. Key generation alone is not this check. A second deploy is not required and must not be done to "complete" the package.

## What is not READY

- hybrid-4: not deployed.
- hybrid-4s: not a full lifecycle. No spend, no authority replacement.
- Preprod: not READY. No Preprod credential and no funded disposable Preprod wallet.
- Mainnet: not authorized and not performed.
