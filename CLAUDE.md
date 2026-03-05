# CLAUDE.md — Pintel Trading Platform

This file provides context for AI assistants (Claude and others) working in this repository. Read this before making changes.

---

## Project Overview

**pintel-trading** is a multi-exchange automated trading platform being built to integrate with:

- **HyperLiquid (HL)** — Primary derivatives/perps exchange
- **Arena** — Perps trading platform (adapter planned)
- **vDex** — Virtual DEX integration (adapter planned)
- **Arbitrum** — Blockchain layer for funding and bridging

The project is in **pre-alpha / Phase 1**. No live trading code exists yet. Work is focused on infrastructure setup, connectivity verification, and open-source framework research.

---

## Repository Structure

```
pintel-trading/
├── PLAN.md                  # Phased project plan and current blockers
├── CLAUDE.md                # This file — AI assistant context
├── LOG/
│   └── monitor.log          # Wallet sweep monitoring log
├── arena-integration/       # Placeholder for Arena perps adapter (not yet implemented)
└── vdex-integration/        # Placeholder for vDex adapter (not yet implemented)
```

> **Note:** The codebase is minimal. Most directories are stubs awaiting implementation. Do not assume any source files exist without reading them first.

---

## Development Phases (from PLAN.md)

### Phase 1 — Platform Foundation & HL Integration
- Set up infrastructure at `vault/01-projects/pintel-trading/`
- Verify `0x866f` Arbitrum-to-HL bridge status
- Research trading bot skills via `skills.sh` and GitHub
- Prototype `hl_status.py` — a basic Python script to query HL L2 balance and position status using `0x866f` credentials

### Phase 2 — Open Source Adoption & Orchestration
- Evaluate frameworks: **Hummingbot**, **CCXT**-based bots
- Spawn a "Strategist" subagent to review multi-exchange architecture and risk gates
- Draft adapter specs for `vdex` and `arena-perps` to ensure the platform model stays extensible

### Phase 3 — Safety & Auditing
- Implement `ALLOW_LIVE_TRADING.md` hard-gate before any live order execution
- Log every trade attempt and state change to `vault/01-projects/pintel-trading/LOG/`

---

## Critical Blockers

| Blocker | Status |
|---|---|
| HL Funds | `0x866f` bridge deposit from Arbitrum (initiated 2026-03-01) must clear before live API testing |
| Brave API / `web_search` | Verifying consistent functionality after config fix |

---

## Git Workflow

- **Main branch:** `master`
- **Active feature branches:** prefixed with `claude/` and suffixed with a session ID (e.g., `claude/add-claude-documentation-0eiQJ`)
- **Remote:** `http://local_proxy@127.0.0.1:60196/git/pintelligence9000/pintel-trading`

### Branch naming convention for Claude sessions
```
claude/<short-description>-<session-id>
```
Always push to the branch specified in session instructions. Never push to `master` directly.

### Standard push command
```bash
git push -u origin <branch-name>
```

---

## Key Conventions

### Safety First — Hard Gate for Live Trading
- **Never** execute live orders without an `ALLOW_LIVE_TRADING.md` file present in the vault
- This file acts as an explicit, human-authored opt-in for live trading
- All trading logic must check for this gate before submitting any order

### Logging
- All trade attempts and state changes must be written to `LOG/`
- Log format: `<timestamp>: <event description>`
- Example: `Sun Mar  1 18:28:01 UTC 2026: HL Sweep Monitor started. Current state: All wallets 0.0 USDC.`

### Modular Adapter Pattern
Each exchange integration lives in its own directory:
- `arena-integration/` — Arena adapter
- `vdex-integration/` — vDex adapter
- HL integration will follow the same pattern

Adapters should expose a consistent interface so the platform orchestrator can treat all exchanges uniformly.

### Wallet References
- Primary wallet: `0x866f...` (Arbitrum → HL bridge wallet)
- Monitoring wallet: `0xdea2...ff2e` (sweep monitor target)

Do not hardcode wallet addresses in source files — use environment variables or config files.

---

## Technology Expectations

| Layer | Expected Tech |
|---|---|
| Scripting / API prototyping | Python |
| Trading frameworks | Hummingbot, CCXT |
| Blockchain / Web3 | Arbitrum, HL L2 |
| Orchestration | Multi-agent (Strategist subagent pattern) |
| Logging | Plain text logs in `LOG/` |

No package manager, build system, or test framework is configured yet. When adding one, document it here.

---

## What AI Assistants Should Know

1. **This repo is in early planning stage.** Most structure is aspirational — verify file existence before referencing it.
2. **Do not execute live trades.** Even if credentials are available, the `ALLOW_LIVE_TRADING.md` hard-gate must exist first.
3. **Do not commit secrets.** Wallet private keys, API keys, and credentials must never appear in committed files. Use `.env` files (gitignored) or a secrets manager.
4. **Prefer small, safe, testable changes.** Risk gates and logging are non-negotiable.
5. **Keep adapters modular.** New exchange integrations go in their own directory under the repo root.
6. **Log everything meaningful.** Especially any state change related to wallets, positions, or orders.
7. **Update this file** when the tech stack, structure, or conventions change significantly.
