# Pintel Trading Platform & vdex Integration (2026-03-01)

## Phase 1: Platform Foundation & HL Integration
- [ ] **Infrastructure Setup**: Create `vault/01-projects/pintel-trading/` as the new multi-exchange parent hub.
- [ ] **HL Connectivity**: Verify `0x866f` Arbitrum-to-HL bridge status (waiting for funds to land on HL).
- [ ] **Skill Research**: Search `skills.sh` and GitHub for low-risk HL/Perps/Trading bot skills.
- [ ] **Direct HL API**: Prototype a basic `hl_status.py` using `0x866f` credentials to check L2 balance and position status.

## Phase 2: Open Source Adoption & Orchestration
- [ ] **Research**: Identify high-quality OS trading frameworks (e.g., Hummingbot, CCXT-based bots) compatible with HL and Arena.
- [ ] **Subagent Feedback**: Spawn a "Strategist" subagent (Gemini 3 Pro) to review the multi-exchange architecture and risk gates.
- [ ] **Integration**: Draft `vdex` and `arena-perps` adapter specs to ensure the "Platform" model is extensible.

## Phase 3: Safety & Auditing
- [ ] **Risk Gates**: Implement `ALLOW_LIVE_TRADING.md` hard-gate in the project vault.
- [ ] **Logging**: Ensure every trade attempt or state change is logged to `vault/01-projects/pintel-trading/LOG/`.

## Critical Blockers
- **HL Funds**: `0x866f` bridge deposit from Arbitrum (initiated 2026-03-01) must clear before live API testing.
- **Brave API**: Still verifying if `web_search` is consistently working after the config fix.
