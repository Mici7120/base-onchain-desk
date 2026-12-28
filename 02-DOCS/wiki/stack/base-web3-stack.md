---
type: stack
title: Base L2 & Web3 Application Stack
description: Canonical stack, Base network rules, wallet connectors, secret boundaries, and base.org/skill.md conventions for base-terminal.
tags: [stack, base, nextjs, typescript, wagmi, viem, onchainkit, security]
timestamp: 2026-12-28T21:06:00Z
topic: stack
---

# Base L2 & Web3 Application Stack

Canonical technical mechanics implementing Principles 1–6 and 12–17 of [`constitution.md`](../sdd/constitution.md).

## 1. Core Application Stack

- **Framework**: Next.js (App Router, `src/app/`), separating Server Components / Route Handlers (`src/app/api/*`) from interactive wallet Client Components.
- **Language & Validation**: Strict TypeScript (`strict: true`, `noUncheckedIndexedAccess: true`) + `zod` schemas for all RPC/aggregator responses, environment variables, and user form inputs.
- **Styling & Async State**: Tailwind CSS + TanStack Query (`@tanstack/react-query`) integrated with `wagmi` v2 query keys.
- **Testing**: Vitest + React Testing Library (`@testing-library/react`), mocking RPC transports / protocol adapters deterministically without hitting live Mainnet in unit tests.

## 2. Base L2 & EVM Layer (`wagmi` v2 + `viem` v2 + `@coinbase/onchainkit`)

| Network | Chain ID | Role in `base-terminal` | Block Explorer |
| --- | --- | --- | --- |
| **Base Sepolia** | `84532` | **Default active chain** on initial load and disconnected sessions | `https://sepolia.basescan.org` |
| **Base Mainnet** | `8453` | **Explicit user opt-in only**; triggers a persistent Mainnet warning banner | `https://basescan.org` |

### Wallet Connectivity & Identity
- Supported connectors via `wagmi` v2 + `@coinbase/onchainkit`:
  - **Coinbase Smart Wallet** (passkey / AA support & OnchainKit identity components)
  - **MetaMask** & **Rabby** (EIP-6963 multi-injected provider discovery)
  - **WalletConnect** v2 (project ID configured via documented public env var)
- Identity resolution: **Basenames** (`*.base.eth`) on Base + fallback ENS resolution, formatted with copyable checksummed addresses (`getAddress` from `viem`).

### RPC Resilience & Transaction Safety Pipeline
1. **Fallback Transports**: Configure `viem` `fallback([http('/api/rpc/...'), http()])` per chain (`baseSepolia`, `base`) with retry/rank behavior so single-provider failures gracefully fail over.
2. **Mandatory Pre-Sign Simulation**:
   - Run `publicClient.simulateContract(...)` (or `estimateGas` + `call` for router calldata from DEX aggregators) **before** invoking `writeContractAsync` / `sendTransactionAsync`.
   - Surface estimated L2 execution gas + L1 data fee and post-transaction state deltas in the confirmation UI.
3. **Contract Error Decoding**:
   - Walk `viem` `BaseError` / `ContractFunctionRevertedError` / ABI error signatures to map revert reasons (insufficient balance, slippage exceeded, health factor below threshold, stale allowance) to clear user-facing diagnostics.
4. **Exact ERC-20 Approvals**:
   - Compute allowance deltas via `readContract` (`allowance(owner, spender)`).
   - When `allowance < requiredAmount`, build `approve(spender, requiredAmount)` for the **exact** `requiredAmount`—never `maxUint256` by default.

## 3. Base Ecosystem Conventions (`https://base.org/skill.md`)

`base-terminal` follows Base's official developer and agent guidance (`https://base.org/skill.md`):

- **Build-on-Base Documentation Sources**:
  - Agent-readable indexes: `https://docs.base.org/llms.txt` and `https://docs.base.org/llms-full.txt` (or remote HTTP MCP `https://docs.base.org/mcp` where supported).
  - Domain references:
    - DeFi integration on Base: `https://docs.base.org/get-started/integrate-defi`
    - Tokenized assets / RWA on Base: `https://docs.base.org/get-started/issue-rwa`
    - Base overview & agent tooling: `https://docs.base.org/build-on-base/overview` and `https://docs.base.org/get-started/resources-for-ai-agents`
- **Non-Custodial Boundary vs. Agent Wallet MCP**:
  - `base.org/skill.md` distinguishes **Use Base** (Coinbase Wallet MCP for agent-held wallets, which explicitly prohibits opening perpetual futures positions through Wallet MCP) from **Build on Base** (shipping Base applications).
  - `base-terminal` is strictly a **Build on Base** non-custodial web application: the AI coding assistant never holds user funds or signs trades, and all `swap`, `defi`, and `perps` transactions are constructed via typed in-app protocol adapters and signed directly by the end user's own browser/mobile wallet (or previewed in simulation/demo mode).

## 4. Secret & Environment Variable Policy

- **Never custodial**: Zero private keys, seed phrases, or signing secrets exist in `.env*`, server memory, localStorage, cookies, or logs.
- **Server Route Handlers (`src/app/api/*`)**:
  - All keyed upstream integrations (RPC providers such as Alchemy/Coinbase CDP, DEX aggregators such as 0x/1inch, price/valuation APIs, or perps metadata endpoints) are proxied through Next.js Route Handlers (`src/app/api/<domain>/route.ts`).
  - Every required and optional environment variable must be documented in root `.env.example` with placeholder values and comments indicating whether missing keys trigger a graceful fallback (e.g., public Base RPCs or `perps` demo/simulation mode).
- **Operational Tooling (`01-TOOLS/`)**:
  - Standalone CLI/script connection tests managed through `rsc`'s `connect-tool` skill store local credentials only inside gitignored `01-TOOLS/<PROVIDER>/.env` alongside `CREDENTIALS.md` and `test_connection.sh`.

## Related

- [`constitution.md`](../sdd/constitution.md)
- [`architecture.md`](../domains/architecture.md)
- [`index.md`](../index.md)
