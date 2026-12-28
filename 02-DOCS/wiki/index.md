---
type: index
title: base-terminal Knowledge Map
description: Entry index for 02-DOCS/wiki covering harness profile/decisions, SDD constitution, Base Web3 stack, and modular domain architecture.
tags: [index, wiki, knowledge-map, base-terminal]
timestamp: 2026-12-28T21:06:00Z
topic: wiki
---

# `base-terminal` — Knowledge Map (`02-DOCS/wiki/`)

Read this index first at session start instead of scanning source directories blindly.

## Harness (`harness/`)

- [`harness/user-profile.md`](./harness/user-profile.md) — Communication register (`technical`), project kind (`software`), and goal (git-excluded per clone).
- [`harness/decisions.md`](./harness/decisions.md) — Append-only project & harness decision ledger.
- [`harness/installation-plan.md`](./harness/installation-plan.md) — Accepted `rsc onboard` plan receipt (`5c93df65f75a73068370edc181ad9e34de13ca54a77a79f6cb193f49b0725592`).
- [`harness/skill-audit-2026-12-28.md`](./harness/skill-audit-2026-12-28.md) — Baseline `rsc audit` report (41 skills installed, zero conflicts).

## Spec-Driven Development (`sdd/`)

- [`sdd/constitution.md`](./sdd/constitution.md) — Ratified `v1.0.0` non-negotiable rules (stack canon, 100% non-custodial floor, server-only API keys, Base Sepolia `84532` default + Mainnet `8453` opt-in banner, mandatory pre-sign simulation, exact ERC-20 approvals, PR branch workflow).

## Stack & Base Conventions (`stack/`)

- [`stack/base-web3-stack.md`](./stack/base-web3-stack.md) — Next.js App Router, strict TypeScript, Tailwind, TanStack Query, Zod, Vitest, `wagmi` v2 + `viem` v2 + `@coinbase/onchainkit`, RPC fallback, secret isolation, and `https://base.org/skill.md` conventions.

## Domains & Architecture (`domains/`)

- [`domains/architecture.md`](./domains/architecture.md) — Modular domain boundaries and typed adapter contracts for `web3` core, `portfolio`, `swap`, `defi`, and `perps` (including `perps` simulation/demo fallback).

## Feature Documents (`ftd/`)

- Everyday single-feature documents created by the `ftd` lane live under `02-DOCS/wiki/ftd/`.
