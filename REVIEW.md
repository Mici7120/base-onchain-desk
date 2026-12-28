# REVIEW.md — `base-terminal` Review Policy

Read this file alongside [`02-DOCS/wiki/sdd/constitution.md`](./02-DOCS/wiki/sdd/constitution.md) before reviewing any diff.

## Summary format

Start every review summary with an explicit count line before details, e.g.:
`2 findings: 1 blocker, 1 nit.` (or `0 findings: ready to ship.`).

## Nit cap

Report at most **3 nits** per review; drop lower-value style remarks beyond 3. Blockers have no cap.

## What failure looks like here (automatic blockers)

1. **Custody or key violation**: Any UI input, API payload, log, storage call, or test helper that asks for, stores, logs, or transmits a private key, seed phrase, or mnemonic.
2. **Client-exposed API secret**: Any external RPC, DEX aggregator (0x/1inch), valuation, or protocol secret referenced outside `src/app/api/*` Route Handlers, leaked via `NEXT_PUBLIC_*`, hardcoded in source, or undocumented in `.env.example`.
3. **Unsimulated state-changing transaction**: Calling `writeContract` / `sendTransaction` without first executing pre-sign simulation (`simulateContract` / `estimateGas`) and handling revert states.
4. **Unlimited ERC-20 approval by default**: Any `approve` call defaulting to `MaxUint256` (`2n ** 256n - 1n`) instead of the exact required token amount.
5. **Silent Base Mainnet execution**: Defaulting chain config to Base Mainnet (`8453`) instead of Base Sepolia (`84532`), or permitting Mainnet transactions without explicit user chain selection and the persistent Mainnet warning banner.
6. **Raw hex revert UX or brittle perps failure**: Surfacing raw hex revert data without `viem` ABI error decoding, or crashing `perps` flows when external API keys are absent instead of entering labeled demo/simulation fallback mode.
7. **Type or boundary erosion**: Introducing `any`, skipping `zod` validation on `src/app/api/*` inputs/upstream payloads, or coupling UI components directly to protocol vendor schemas instead of domain adapter interfaces.

## Paths to skip in review

- `.next/`, `node_modules/`, `coverage/`, `dist/`, `build/`
- `.rsc/skills/`, `.antigravity/rsc/` (managed by `rsc`)
- Lockfiles (`pnpm-lock.yaml` / `package-lock.json`), except to verify dependency provenance and single-lockfile discipline.

## Always-human paths (high-risk review required)

Changes touching any of the paths below must always be reviewed explicitly by a human before merging to `main`:

- `src/domains/web3/**` (chain defaults, RPC transports, transaction simulation, ERC-20 approval builders)
- `src/app/api/**` (server Route Handlers holding external API keys)
- `.env.example` and `01-TOOLS/**` (credential templates and provider connection scripts)
- `02-DOCS/wiki/sdd/constitution.md` and `REVIEW.md`

*(Note: Listing these paths here informs reviewers; to enforce risk escalation deterministically in `rsc risk` / Sello gates, mirror them in `.rsc-risk.json` / `.rsc/sello-config.json` when Sello is enabled.)*
