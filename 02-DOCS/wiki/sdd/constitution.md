---
type: constitution
title: base-terminal — Constitution
description: The non-negotiable principles every rsc-sdd phase obeys for base-terminal on Base L2.
tags: [sdd, constitution, base, web3, security]
timestamp: 2026-12-28T21:06:00Z
topic: sdd
version: v1.0.0
---

# base-terminal — Constitution

> Version: v1.0.0 · Ratified: 2026-12-28 · Last amended: 2026-12-28
> The non-negotiable principles every rsc-sdd phase obeys. Stack and domain mechanics live in
> `02-DOCS/wiki/stack/base-web3-stack.md` and `02-DOCS/wiki/domains/architecture.md`; this file ratifies the enforceable bars.

## Known facts (from onboarding)

- **Project**: `base-terminal` (`base-onchain-desk`) — Non-custodial DeFi & Onchain Trading Hub on Base L2.
- **Goal**: Build `base-terminal`, a 100% non-custodial DeFi and onchain trading hub on Base (Sepolia `84532` default, Mainnet `8453` opt-in) with modular EVM adapters for `web3` core, `portfolio`, `swap`, `defi` lending/vaults, and `perps`.
- **Project kind & scope**: `software` · `complex` · primary assistant: Google Antigravity (`antigravity`, Orchestrator + `/swarm` or `/goal`).
- **How code changes land**: branches closed with a pull request; `main` is closed to direct work (`--workflow branches`).

## 1. Stack canon

1. **Runtime & strict TypeScript**: Node.js 22+ and TypeScript with `"strict": true` (and `noUncheckedIndexedAccess: true`), validated at runtime boundaries with `zod`. Detail: `02-DOCS/wiki/stack/base-web3-stack.md`.
2. **Application & query stack**: Next.js (App Router), React, Tailwind CSS, and TanStack Query. Replacing a core framework requires a MAJOR constitutional amendment.
3. **EVM & Base L2 stack**: `wagmi` v2, `viem` v2, and `@coinbase/onchainkit` supporting multi-wallet connectivity (Coinbase Smart Wallet, MetaMask, Rabby, WalletConnect) across Base Sepolia (`84532`) and Base Mainnet (`8453`).

## 2. Quality bar

4. **Clean lint & format**: Every commit passes the repository linter and formatter with zero errors or warnings.
5. **Zero-error strict typecheck**: `tsc --noEmit` passes cleanly before merge; untyped `any` across ABI calls, protocol adapters, or Route Handlers is forbidden.
6. **Tests gate merges**: Vitest + React Testing Library verify domain logic, adapter contracts, hooks, and safety invariants (pre-sign simulation failures, exact ERC-20 approval amounts, chain-switch guards, and `perps` missing-key fallback) before merge.

## 3. Conventions

7. **Modular domain boundaries**: Code is partitioned into five decoupled domain modules—`web3` (core), `portfolio`, `swap`, `defi`, and `perps`—where external DEXs, aggregators, lending markets, and perps protocols sit behind typed TypeScript adapter interfaces. Detail: `02-DOCS/wiki/domains/architecture.md`.
8. **Decoded errors & Base standards**: Contract reverts and ABI custom errors are decoded via `viem` into actionable messages before reaching the UI, and Base integrations follow `https://base.org/skill.md` and `https://docs.base.org/llms.txt` conventions (`02-DOCS/wiki/stack/base-web3-stack.md`).
9. **Server API envelope**: Next.js Route Handlers (`src/app/api/*`) validate inputs with `zod` and return typed, consistent JSON error envelopes without leaking upstream secrets or stack traces.

## 4. Branching & shipping

10. **Branch + PR workflow**: All work happens on feature branches off `main` and merges via Pull Request; direct commits or pushes to `main` are prohibited.
11. **Git authorship is the human's**: Commits and PRs are authored solely by the configured human git user—no AI `Co-Authored-By` trailers or "generated with" footers. Enforced at the `ship` phase.

## 5. Security & Web3 safety floor

12. **100% non-custodial**: The application never asks for, accepts, stores, logs, or transmits private keys, mnemonics, or seed phrases in any form. Every onchain signature is executed strictly inside the user's connected wallet.
13. **Server-only API keys**: All external RPC, DEX aggregator, price feed, and protocol API keys reside exclusively in server Route Handlers (`src/app/api/*`), are documented in `.env.example` (with standalone provider checks isolated under gitignored `01-TOOLS/<PROVIDER>/.env`), and are never exposed in `NEXT_PUBLIC_*` variables or client bundles.
14. **Base network guardrails**: Base Sepolia (`84532`) is the mandatory default network. Switching to Base Mainnet (`8453`) requires an explicit user opt-in action and renders a persistent, high-visibility Mainnet warning banner across all trading/DeFi views.
15. **Mandatory pre-sign simulation & exact approvals**:
    - Every state-changing transaction must run pre-sign simulation (`simulateContract` / `estimateGas`) and block signing on revert unless decoded and surfaced safely.
    - ERC-20 `approve` calls default strictly to the exact required token amount—never `MaxUint256` (`type(uint256).max`) by default.

## 6. UX / accessibility floor

16. **Complete transaction states & graceful fallback**: Every wallet/onchain view handles disconnected, wrong-network, simulating, awaiting-signature, pending (with BaseScan link), confirmed, and decoded-error states, meets WCAG 2.2 AA keyboard/contrast basics, and degrades gracefully (including `perps` demo/simulation fallback when external API keys are absent).

## 7. Performance & reliability budgets

17. **Resilient Base RPC transports**: `viem` / `wagmi` transports configure ordered fallback RPC endpoints (`fallback([...])`) so single-endpoint rate limits or outages do not break portfolio reads or pre-sign simulations.

## 8. Knowledge & decisions

18. **Decisions are logged**: Every significant architectural, protocol-adapter, or hosting decision is appended to `02-DOCS/wiki/harness/decisions.md` (and SDD feature logs under `02-DOCS/wiki/sdd/`) with date, options considered, and rationale.

## Definition of Done (the merge bar `verify` runs against)

A change ships only when ALL hold:

- [ ] Linter + formatter pass cleanly (principle 4).
- [ ] Strict TypeScript check (`tsc --noEmit`) passes with zero errors (principle 5).
- [ ] Vitest + React Testing Library suite passes, covering new logic and safety states (principle 6).
- [ ] Domain adapter boundaries, decoded EVM errors, and Zod Route Handler validation hold (principles 7–9).
- [ ] Landed on a feature branch for PR merge with human-only Git authorship (principles 10–11).
- [ ] 100% non-custodial; zero secrets in git or client bundles; `.env.example` updated if env vars changed (principles 12–13).
- [ ] Base Sepolia (`84532`) default + Mainnet (`8453`) explicit switch/banner, pre-sign simulation, and exact ERC-20 approvals verified on any Web3 path (principles 14–15).
- [ ] All async/tx UI states, graceful fallbacks, and RPC fallback transports verified where applicable (principles 16–17).
- [ ] Significant decisions recorded in `02-DOCS/wiki/harness/decisions.md` and wiki updated (principle 18).

## Amendment log (append-only)

| Date | Version | Change | Why |
|------|---------|--------|-----|
| 2026-12-28 | draft | Draft generated by `rsc onboard`. | The SDD floor needs a constitution; ratification is the `constitution` phase's. |
| 2026-12-28 | v1.0.0 | Ratified initial `base-terminal` constitution across stack canon, Base Sepolia/Mainnet safety, non-custodial & server-only secret baseline, mandatory simulation, and exact ERC-20 approvals. | Project onboarding accepted by user (`5c93df65f75a73068370edc181ad9e34de13ca54a77a79f6cb193f49b0725592`). |
