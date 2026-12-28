---
type: architecture
title: base-terminal Modular Domain Architecture
description: Module boundaries, adapter interfaces, and safety invariants for web3, portfolio, swap, defi, and perps on Base.
tags: [architecture, domains, web3, portfolio, swap, defi, perps, base]
timestamp: 2026-12-28T21:06:00Z
topic: domains
---

# `base-terminal` — Modular Domain Architecture

`base-terminal` is organized around five decoupled domain modules with typed EVM protocol adapters so adding or swapping a Base DEX, lending protocol, or perpetuals venue never couples UI components to raw contract ABIs or vendor REST payloads.

```text
src/
├── app/
│   ├── (terminal)/          # App Router views composing domain widgets + Mainnet banner
│   └── api/                 # Server-only Route Handlers holding external API keys
│       ├── rpc/
│       ├── portfolio/
│       ├── swap/
│       ├── defi/
│       └── perps/
├── domains/
│   ├── web3/                # Core Base chains, fallback RPCs, simulation, error decoder, exact approvals
│   ├── portfolio/           # Wallets, Basenames/ENS, balances, USD valuation, tx history, gas monitor
│   ├── swap/                # DEX/aggregator adapter port + 0x / 1inch / Aerodrome implementations
│   ├── defi/                # Lending & vault adapter ports + Aave v3 / Morpho implementations
│   └── perps/               # Perps adapter port + Base venue (e.g. Avantis) + demo/simulation fallback
└── shared/                  # Pure formatting, branded types (Address, ChainId, TokenAmount), UI primitives
```

---

## Domain 1 — `web3` (Core EVM & Base Foundation)

Owns every cross-cutting chain, transport, simulation, approval, and error-decoding primitive consumed by the upper four domains:

- **Chain Guard & Mode State**:
  - Defaults to **Base Sepolia (`84532`)**.
  - Switching to **Base Mainnet (`8453`)** requires explicit user confirmation and activates a persistent Mainnet warning banner across the workspace.
- **RPC Transport Factory**:
  - Ordered `viem` `fallback` transports combining server-proxied RPC endpoints (`src/app/api/rpc/*`) with public Base endpoints.
- **Pre-Sign Simulation Engine**:
  - Standardized pipeline running `simulateContract` / `estimateGas` before any wallet signature prompt, returning gas estimates, expected output deltas, or decoded failure reasons.
- **Contract Error Decoder**:
  - Maps `viem` revert data, standard `Error(string)` / `Panic(uint256)`, and protocol-specific custom errors into structured `{ code, title, detail, recoverable }` objects.
- **Exact Allowance Manager**:
  - Inspects current ERC-20 `allowance(owner, spender)` and constructs exact-amount `approve(spender, exactAmount)` transactions—never `MaxUint256` by default.

---

## Domain 2 — `portfolio` (Wallets, Identity, Balances & Activity)

- **Multi-Wallet Session**: Coinbase Smart Wallet (`@coinbase/onchainkit`), MetaMask, Rabby, and WalletConnect via `wagmi` v2.
- **Onchain Identity**: Basenames (`*.base.eth`) and ENS reverse/forward resolution with avatar/badge support.
- **Asset & Tokenized Holdings**: Real-time native `ETH`, `USDC`, curated Base ERC-20 tokens, and tokenized/RWA assets on Base (`84532` / `8453`) with multicall batching.
- **Valuation & Telemetry**:
  - Live USD valuation via server Route Handler price proxy (`src/app/api/portfolio/*`) with Zod validation and stale-quote indicators.
  - Recent transaction history with deep links to `sepolia.basescan.org` or `basescan.org`.
  - Real-time Base gas monitor displaying L2 execution gas price + estimated L1 data fee.

---

## Domain 3 — `swap` (Spot & Tokenized Asset Swaps)

- **Adapter Contract (`SwapAdapter`)**:
  - Decouples UI quote/execution hooks from specific Base liquidity routers (**0x**, **1inch**, **Aerodrome**).
  - Operations: `getQuote(params)`, `buildSwapTx(quote, userAddress)`, `getSpenderAddress(chainId)`.
- **Server Key Isolation**:
  - Aggregator API keys (e.g., `ZEROX_API_KEY`, `ONEINCH_API_KEY`) live strictly inside `src/app/api/swap/*` Route Handlers; client hooks call internal `/api/swap/quote` endpoints.
- **Trade Safety Controls**:
  - Configurable slippage tolerance bounds (with high-slippage warnings), price impact calculation, multi-hop route preview, exact ERC-20 approval step, and mandatory pre-sign swap simulation.

---

## Domain 4 — `defi` (Lending Markets & Yield Vaults)

- **Adapter Contracts (`LendingAdapter`, `VaultAdapter`)**:
  - Typed protocol adapters for Base markets (**Aave v3**, **Morpho**).
  - Exposes normalized market snapshots (supply APY, borrow APY, LTV, liquidation threshold, available liquidity) and user position summaries.
- **Risk & Health Factor Engine**:
  - Pure, unit-tested calculator computing current **Health Factor** and projected post-action Health Factor before signing any `Supply`, `Withdraw`, `Borrow`, or `Repay` transaction.
  - Blocks or requires explicit risk acknowledgment when projected Health Factor approaches liquidation (`< 1.15`).
- **Execution Flow**:
  - Exact ERC-20 approval (for `Supply` / `Repay`) → `simulateContract` → wallet signature → receipt & BaseScan link → query invalidation.

---

## Domain 5 — `perps` (Onchain Perpetuals & Simulation Fallback)

- **Adapter Contract (`PerpsAdapter`)**:
  - Decoupled Base perpetuals venue adapter (e.g., **Avantis** on Base) exposing markets, mark/index prices, funding rates, open positions, and order calldata builders.
- **Leverage & Liquidation Calculator**:
  - Pure deterministic TypeScript module computing position size, required collateral, entry/liquidation price, fees, and unrealized PnL across long/short leverage tiers.
- **Graceful Demo / Simulation Fallback**:
  - When external perps/oracle API keys are absent in `.env`, the adapter automatically enters a clearly labeled **Simulation / Demo Mode** using deterministic or public Base feeds so the full calculator, risk preview, and order flow remain testable without crashing or failing silently.

---

## Multi-Agent Execution Model (Antigravity)

- **Lanes**: Read-only questions stay in **Answer**; focused single-module changes use **FTD** (`02-DOCS/wiki/ftd/`); cross-domain features or new protocol adapters run through **ASDD** (`specify` → `clarify` → `plan` → `tasks` → `analyze` → `implement` → `verify` → `review` → `ship`).
- **Parallelism**: Once `web3` core types and adapter interfaces are ratified on a base branch, `portfolio`, `swap`, `defi`, and `perps` can be developed in parallel via Antigravity Orchestrator (`/swarm` or `/goal`) on isolated feature branches/worktrees without cross-domain file collisions.

## Related

- [`constitution.md`](../sdd/constitution.md)
- [`base-web3-stack.md`](../stack/base-web3-stack.md)
- [`index.md`](../index.md)
