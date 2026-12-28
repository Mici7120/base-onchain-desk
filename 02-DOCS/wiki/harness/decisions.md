# Harness decisions

- Accepted plan `5c93df65f75a73068370edc181ad9e34de13ca54a77a79f6cb193f49b0725592`.
- Project kind: software.
- SDD: selected.
- 2026-12-28 — Onboarding scope & workflow: `software` (`complex`), `--workflow branches` (PRs into `main`), `--target antigravity`, `--emoji on`, `--knowledge local`.
- 2026-12-28 — Installed planned stack & architecture skills via `rsc add`: `nextjs`, `react`, `typescript`, `testing-web`, `api-connector-builder`, `api-design`, `error-handling`, `dashboard` (deferred deploy/hosting skills until hosting target selection; excluded offchain DB/ORM skills for 100% non-custodial onchain scope).
- 2026-12-28 — Ratified `02-DOCS/wiki/sdd/constitution.md` (`v1.0.0`) and `REVIEW.md`: 100% non-custodial invariant, external API keys strictly in Next.js Route Handlers (`src/app/api/*`) + `.env.example`, Base Sepolia (`84532`) default with explicit opt-in & warning banner for Base Mainnet (`8453`), mandatory pre-sign simulation (`simulateContract`/`estimateGas`), exact ERC-20 approvals, and `https://base.org/skill.md` conventions.

