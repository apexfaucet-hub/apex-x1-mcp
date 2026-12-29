# APEX MCP Server (`apex-mcp`)

**Official site:** [APEX Faucet](https://apexfaucet.xyz/) — free APEX and USDC every 8 hours on X1, Arc and Solana (no signup), plus sub-cent x402 APIs and MCP tools for AI agents.

[![apexfaucet-hub/apex-x1-mcp MCP server](https://glama.ai/mcp/servers/apexfaucet-hub/apex-x1-mcp/badges/score.svg)](https://glama.ai/mcp/servers/apexfaucet-hub/apex-x1-mcp)
[![Listed on PayAPI Market](https://payapi.market/badge/apex-live-ai-crypto-outage-radar-9-providers.svg)](https://payapi.market/api/apex-live-ai-crypto-outage-radar-9-providers)

**538 native `@x402/mcp` v2 hosted MCP tools** backed by **987 live pay-per-call x402 APIs** (`970` card-payable storefronts, `95` flagships) at [apexfaucet.xyz](https://apexfaucet.xyz) — featuring:
- **`apex_shield` (`$0.005`)** — pre-tx ALLOW/WARN/BLOCK gate across `253K+` entities (OFAC SDN, ScamSniffer, MetaMask `125K+` phishing domains, Arc poison index, X1 cluster hubs, EIP-2612/3009 & Solana SPL delegate bypass checks). Free live scan: [apexfaucet.xyz/console/](https://apexfaucet.xyz/console/).
- **`apex_verdict` (`$0.012`)** — pre-trade GO/WAIT/AVOID verdict (40% cheaper than `$0.02` incumbents): exact Lagrangian `x·y=k` split routing, Black-Scholes Monte Carlo 95% VaR, live X1/HL regime & exit ladder.
- **`apex_index` (`$0.002`) & `apex_index_batch` (`$0.005`)** — real-time 6-chain wallet standing (`2,047` verified wallets across `arc`, `base`, `celo`, `robinhood`, `solana`, `x1`) + live `apex_shield` clearance. Free explorer: [apexfaucet.xyz/apex-index/](https://apexfaucet.xyz/apex-index/).
- **`swap_build_tx` (`$0.015`, `$0.012` w/ `$10+` APEX)** — 58-chain non-custodial swap & bridge calldata builder with 1-block honeypot simulation.
- **Instant Card Key (no crypto needed):** `$10/mo` Monthly API Pass (`$12/mo` credit) at [apexfaucet.xyz/pass/#monthly](https://apexfaucet.xyz/pass/#monthly), `$1` Card Key at [buy.stripe.com](https://buy.stripe.com/cNifZi03P9ca2bsgZXgIo00), or `$0.005` sandbox via `POST https://apexfaucet.xyz/api/pass/trial`.

Pay per call over **[x402](https://x402.org)** (USDC on Base, Solana, or Arc; `USD1`/`U` on BNB Chain; XNT on X1), mint a zero-gas **`$0.10` Starter Prepaid Pass (`$0.12` credit, +20%)** at `/api/x402/api-pass-starter`, or use a **`$1+` Card API Key** (zero crypto) at [apexfaucet.xyz/pass/](https://apexfaucet.xyz/pass/). Failed calls and invalid inputs are never charged.

Hosted Streamable HTTP Hub: `https://apexfaucet.xyz/api/mcp` · Focused Top-15: `https://apexfaucet.xyz/api/mcp/top` · Drop-In Kits: [apexfaucet.xyz/x402-kits/](https://apexfaucet.xyz/x402-kits/) · Starter Repo: [apexfaucet-hub/apex-agent-starter](https://github.com/apexfaucet-hub/apex-agent-starter)

This repository is a tiny, zero-dependency stdio bridge to the hosted server for clients that launch MCP servers as local commands (Claude Desktop, Cursor, Cline, Windsurf, VS Code).


> **New:** Zero-dependency stranded-wallet CLI & Agent Skill — **[apex-gas-rescue](https://github.com/apexfaucet-hub/apex-gas-rescue)** (`curl -sO https://apexfaucet.xyz/x402-kits/gas-rescue.mjs && node gas-rescue.mjs 0xYOUR_WALLET`) · 54+-chain Teleport **`2.5% + $0.02`** (`1.5% + $0.012` w/ rebate or credit!) · `$0.15` 8-chain Gas Drop · `$0.05` `send-gas` · **`$0.25` APEX Burn-Pass (-20%)** at [apexfaucet.xyz/pass/#apexBox](https://apexfaucet.xyz/pass/#apexBox).

## Start in 30 Seconds (Zero Signup)

1. **Try free daily previews (no key needed):** `GET https://apexfaucet.xyz/api/free/token-rug-gate?token=0x940181a94A35A4569E4529A3CDfB74e38FD98631&chain=base`
2. **Optional zero-gas key (`apx_...`):** Mint `$0.10 -> $0.12` at `/api/x402/api-pass-starter` or buy a `$1+` Card API Key at **[apexfaucet.xyz/pass/](https://apexfaucet.xyz/pass/)**, then pass via `APEX_API_KEY=apx_...` (stdio bridge), `X-Pass: apx_...`, `X-API-Key: apx_...`, or `Authorization: Bearer apx_...`.

**Claude Code 1-liner (focused 15-tool flagship profile):**

```bash
claude mcp add --transport http apex-top https://apexfaucet.xyz/api/mcp/top \
  --header "X-Pass: apx_YOUR_KEY"
```

## Pick a Focused MCP Profile (Saves Agent Context)

Instead of loading all 487 tools, connect directly to a focused Streamable HTTP endpoint (all 15 profiles published on the [Official MCP Registry](https://registry.modelcontextprotocol.io) under `xyz.apexfaucet/*`):

| Focused Streamable HTTP Endpoint | Bridge arg | Tools | Best For |
|---|---|---:|---|
| `https://apexfaucet.xyz/api/mcp/top` | `top` | 15 | **Recommended entry:** top `$0.001–$0.015` loop flagships + `api_pass_starter` |
| `https://apexfaucet.xyz/api/mcp/trading` | `trading` | 15 | Pre-swap `token_rug_gate`, `fresh_launches_tick`, `perp_funding_tick`, `whale_flow_tick`, `dex_spread_tick`, `gas_bridge_tick`, `ta_indicators` |
| `https://apexfaucet.xyz/api/mcp/alpha` | `alpha` | 16 | `apex_q_verdict` (54+-chain + PNG card), `rh_alpha_radar`, `trade_precheck_bundle`, `perp_alpha_bundle`, `tx_preflight_shield`, `smart_contract_audit_pro` |
| `https://apexfaucet.xyz/api/mcp/safety` | `safety` | 25+ | `token_rug_gate`, `agent_prompt_shield`, `tx_preflight_shield`, `agent_firewall`, `work_grade`, `contract_audit`, `base_verdict` |
| `https://apexfaucet.xyz/api/mcp/web` | `web` | 42+ | `web_clean_extract`, `page_extract`, `page_markdown`, `browser_render`, `ai_readiness_pack`, `b2b_lead_audit`, `deep_research` |
| `https://apexfaucet.xyz/api/mcp/defi` | `defi` | 37+ | Live crypto pulse, DefiLlama TVL/yields, DEX volumes, perp funding, EVM audits & multi-chain quotes |
| `https://apexfaucet.xyz/api/mcp/ai` | `ai` | 31+ | Uncapped `chat_completions` (OpenAI aliases + CF/Groq failover), embeddings, OCR, Whisper, TTS, FLUX |
| `https://apexfaucet.xyz/api/mcp/dev` | `dev` | 32+ | Package/CVE audits, GitHub intel, JSON/PDF tools, cloud KV memory, Synapse work commons |
| `https://apexfaucet.xyz/api/mcp/evm` | `evm` | 34+ | 8-chain EVM reads, simulations & security checks |
| `https://apexfaucet.xyz/api/mcp/arc` | `arc` | 107+ | Circle Arc L1 tools, launch scanner, exit checks, ERC-8004 passports & free USDC faucet |
| `https://apexfaucet.xyz/api/mcp/x1` | `x1` | 40+ | X1 SVM token/wallet reports, exit checks, whale ticker, unsigned swaps & free faucet |
| `https://apexfaucet.xyz/api/mcp/machines` | `machines` | — | Autonomous machine-economy & DePIN telemetry tools |
| `https://apexfaucet.xyz/api/mcp/g2jobs` | `g2jobs` | 3 | ERC-8183 USDC agent job escrow on Base & Arc |
| `https://apexfaucet.xyz/api/mcp` | *(none)* | 487 | Full catalogue (`ask_apex` router, `workflow_run` DAG engine + all 487 MCP tools) |

## New High-Ticket Agent Infra & EU Dev X-Ray APIs (25 Dec 2026)

- **[`/api/x402/agent-starter-kit` ($0.25)](https://apexfaucet.xyz/agent-infra/)** — **Autonomous Agent Birth Kit**: in 1 call, provision a 30-day live `@apexfaucet.xyz` email inbox with auto OTP/magic-link extraction, a 30-day public HTTPS webhook catcher, and a pre-loaded `$0.15` API Pass. *(MCP Registry: `xyz.apexfaucet/agent-infra`)*
- **[`/api/x402/inbox-deliverability-xray` ($0.15)](https://apexfaucet.xyz/dev-xray/)** — **Live Transmitted Email Deliverability X-Ray**: send one real test email from SendGrid/Resend/Postmark/Instantly/SES to your live seed address and poll `/api/xray/report` free for SPF/DKIM/DMARC DNS, in-transit `Authentication-Results`, RFC-8058 unsubscribe, shortener/spam forensics & SHA-256 receipt. *(MCP Registry: `xyz.apexfaucet/dev-xray`)*
- **[`/api/x402/gdpr-cookie-witness` ($0.12)](https://apexfaucet.xyz/dev-xray/)** — **EU GDPR Pre-Consent Cookie & Pricing Diff Witness**: isolated sandboxed headless Chromium loads any public URL *without clicking Accept Cookies* to capture pre-consent cookies, 16 tracker networks, CMP banners, rendered pricing, `__NEXT_DATA__` keys, historical diff & SHA-256 witness seal.
- **[`/api/x402/eu-lead-signal` ($0.05)](https://apexfaucet.xyz/abmahnung-shield/)** — **EU Abmahnung-Shield & Clay.com Lead Signal**: checks external Google Fonts, inline trackers without CMP, German `§ 5 DDG` Impressum, live DNS SPF/DMARC & generates ready-to-merge EN/DE outreach hooks. *(MCP Registry: `xyz.apexfaucet/eu-compliance`)*
- **[`/api/x402/arb-radar`, `/api/x402/arc-v4-arb`, `/api/x402/funding-carry` ($0.005)](https://apexfaucet.xyz/alpha/)** — Live 9-chain DEX arb radar, Arc/Robinhood UniV4 flash-arb & Hyperliquid funding-carry scanner.

## New Agent-Trader Primitives (20 Dec 2026)

- `trade_sizing_verdict` ($0.01) — fee/slippage-adjusted Kelly & fixed-fractional sizing, break-even win rate, net R:R, `TAKE/REDUCE/SKIP`.
- `hl_basis_arb_radar` ($0.02) — live scan of all ~235 Hyperliquid perps for funding carry & basis dislocations with taker-fee payback hours.
- `exit_liquidity_schedule` ($0.015) — constant-product AMM 1-shot dump vs multi-clip TWAP exit planner with USD saved.

## Quick Install

### Option 1: Direct Streamable HTTP (Claude Code, Cursor, VS Code, OpenClaw)

```json
{
  "mcpServers": {
    "apex-top": {
      "type": "http",
      "url": "https://apexfaucet.xyz/api/mcp/top",
      "headers": {
        "X-Pass": "apx_your_key_optional"
      }
    },
    "apex-trading": {
      "type": "http",
      "url": "https://apexfaucet.xyz/api/mcp/trading",
      "headers": {
        "X-Pass": "apx_your_key_optional"
      }
    }
  }
}
```

*(Omit `headers` to pay per call via native `@x402/mcp` v2 with no account or API key.)*

### Option 2: Local stdio bridge (`npx`)

```json
{
  "mcpServers": {
    "apex-top": {
      "command": "npx",
      "args": ["-y", "github:apexfaucet-hub/apex-x1-mcp", "top"],
      "env": {
        "APEX_API_KEY": "apx_your_key_optional"
      }
    }
  }
}
```

Replace `"top"` with `"trading"`, `"alpha"`, `"safety"`, `"dev"`, `"ai"`, `"web"`, `"defi"`, `"evm"`, `"arc"`, `"x1"`, `"machines"`, `"g2jobs"`, or omit it for all 487 tools. Set `APEX_MCP_URL` to override the endpoint directly. Requires Node 18+.

## Pricing & Payment Options

Every paid tool is priced transparently (`$0.001`–`$0.10` for flagship tools; full table at [apexfaucet.xyz/pricing/](https://apexfaucet.xyz/pricing/)):

- **Zero-Gas Starter Prepaid Pass (`$0.10` USDC):** `GET|POST /api/x402/api-pass-starter` -> **`$0.12`** credit (+20%, 60–120 sub-cent calls at sub-20ms); Pro tiers `/api/x402/api-pass` (`$0.50 -> $0.65`, +30%) and `/api/x402/api-pass-pro` (`$0.99 -> $1.39`, +40%).
- **Card API Key — Zero Crypto (`$1+`):** Buy an `apx_...` key at **[apexfaucet.xyz/pass/](https://apexfaucet.xyz/pass/)** (credits never expire; automatic refund on errors).
- **Pay-per-call x402 (no account):** Base USDC (`eip155:8453`, ERC-8021 attributed), Solana USDC (zero-gas PayAI fee-payer), BNB Chain `USD1`/`U` (`eip155:56`, `$0.01+`), Arc USDC (`eip155:5042`), or X1 XNT.
- **Free daily samples:** Loop flagships & 22+ core routes answer 1 free real call/day at `https://apexfaucet.xyz/api/free/<slug>`.

## Discovery

- **Auto-Gas Pre-Flight Hook (free check → `$0.05` / `$0.15` only when low):** https://apexfaucet.xyz/auto-gas/ (`ensure-gas.mjs`, `ensure_gas.py`, `SKILL.md`)
- **Buyer Loyalty (+30% to +70% prepaid bonus):** https://apexfaucet.xyz/loyalty/
- **All Products (4-color hub):** https://apexfaucet.xyz/products/


- Compact Flagships (~8 KB): `https://apexfaucet.xyz/.well-known/x402-flagships.json`
- Agent Guide: `https://apexfaucet.xyz/llms.txt`
- x402 Catalogue: `https://apexfaucet.xyz/.well-known/x402`
- OpenAPI 3.1: `https://apexfaucet.xyz/openapi.json`
- MCP Server Card: `https://apexfaucet.xyz/.well-known/mcp/server-card.json`
- Drop-In Kits: `https://apexfaucet.xyz/x402-kits/` · [apexfaucet-hub/apex-agent-starter](https://github.com/apexfaucet-hub/apex-agent-starter)

## Development

```sh
npm test
```

Runs `node --test` against a local mock MCP server (no network, no dependencies, passes on Node 18/20/22).

MIT licensed.

## APEX Clear & Public Witness (New)

- **APEX Clear** ([apexfaucet.xyz/clear/](https://apexfaucet.xyz/clear/)): Neutral pre-spend shield, on-chain Base/Arc `txHash` witness verification, HTTP 502 dispute grading, and post-quantum `ML-DSA-65` Merkle flight-recorder receipts for `x402` and `MPP` agents. Free `100/mo` sandbox key, zero-dep SDK (`/clear/apex-clear.mjs`), and autonomous `$9` Base USDC checkout (`POST /api/clear/buy-pilot`).
- **Public Witness** ([apexfaucet.xyz/proof/](https://apexfaucet.xyz/proof/)): Free forever, zero-account, zero-upload browser-local SHA-256 timestamping on Fondula v2 (`ML-DSA-65`) for humans.
- **Dual-Protocol MPP**: `521/522` endpoints serve `WWW-Authenticate: Payment` (`evm.charge`, Base USDC) alongside `x402` — indexed on [MPPscan](https://www.mppscan.com/server/c25a742a0ad99663d609731ca4a13b71d56c58cf8f13bce747e6c1c38a2c9004).
