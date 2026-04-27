# DeFi Portfolio Dashboard — Sprint Tracker
**Sprint Start:** 2026-04-27 (Day 1)  
**Sprint End:** 2026-05-10 (Day 14)  
**Delivery:** Single self-contained `index.html` — no build step, no backend  
**Budget Ceiling:** $0.50 USD (free-tier APIs only)  
**Single Developer Sprint**

---

## API Key Provisioning Checklist
> ⚠️ ALL keys must be provisioned and recorded before **Day 3 (2026-04-29)** EOD

| Service | Purpose | Free Tier Limit | Status | Config Variable |
|---|---|---|---|---|
| [Etherscan](https://etherscan.io/apis) | Tx history, token approvals, ERC-20 Approval logs | 5 req/s · 100k req/day | ☐ PENDING | `ETHERSCAN_KEY` |
| [Alchemy](https://www.alchemy.com/) | RPC + token APIs (Eth, Arb, Base, Opt, Poly, BNB) | 300M compute units/mo | ☐ PENDING | `ALCHEMY_KEY` |
| [CoinGecko Demo](https://www.coingecko.com/en/api) | Token price lookups | 30 req/min · 10k req/mo | ☐ PENDING | `COINGECKO_KEY` |
| [DefiLlama](https://defillama.com/docs/api) | Protocol TVL, yield, price fallback | No key required | ✅ NO KEY NEEDED | — |
| ENS Resolution | ENS → address (via Alchemy eth_call) | Bundled with Alchemy | ☐ PENDING (via Alchemy) | — |
| [The Graph (optional)](https://thegraph.com/studio/) | Uniswap v3 LP subgraph | 100k queries/mo free | ☐ OPTIONAL | `GRAPH_API_KEY` |

### API Usage Quota Tracker (update daily)
| Service | Free Daily Limit | Day 3 | Day 5 | Day 8 | Day 10 | Day 13 |
|---|---|---|---|---|---|---|
| Etherscan | ~100k req/day | — | — | — | — | — |
| Alchemy | ~10k req/day (free) | — | — | — | — | — |
| CoinGecko | 30 req/min · ~333 req/hr | — | — | — | — | — |

---

## Day-by-Day Milestone Checklist

### 🗓 Day 1–2 · Apr 27–28 · Design + Scaffold
> Goal: Approved wireframe, HTML skeleton with routing, mobile-first CSS reset

- [ ] **D1** Sketch mobile-first wireframes (375px): nav, portfolio summary, DeFi panel, feed, approvals
- [ ] **D1** Agree on component layout order (net worth → chains → DeFi positions → risk panel → tx feed → approvals)
- [ ] **D1** Create `index.html` skeleton with semantic sections and CSS custom properties
- [ ] **D1** Ensure no root-relative asset refs (sub-path URL compatibility from the start)
- [ ] **D2** Mobile-first CSS grid/flex layout (375px primary, 768px+ desktop enhancement)
- [ ] **D2** Tab/section navigation (vanilla JS — no router library)
- [ ] **D2** Draft in-page "How to use" instructions section
- [ ] **D2** Wallet address + ENS input UI (no logic yet — UI only)
- [ ] **D2** Confirm API key sign-ups initiated → **🚨 BLOCKER if Etherscan/Alchemy not started**

**✅ Day 2 Exit Criteria:** `index.html` opens in browser, renders correct skeleton at 375px, all sections navigable.

---

### 🗓 Day 3–5 · Apr 29–May 1 · Core Data + Wallet
> Goal: Working wallet resolver, multi-chain net worth, token list with USD prices

- [ ] **D3** 🔑 Confirm all API keys provisioned (Etherscan + Alchemy minimum) — **HARD GATE**
- [ ] **D3** ENS → address resolver (Alchemy `eth_call` to ENS registry contract)
- [ ] **D3** EVM address validation + EIP-55 checksum normalization
- [ ] **D3** `alchemy_getTokenBalances` integration for Ethereum mainnet
- [ ] **D4** Extend multi-chain: Arbitrum, Base, Optimism, Polygon, BNB via Alchemy RPC URLs
- [ ] **D4** CoinGecko `/simple/price` bulk fetch → USD valuation per token per chain
- [ ] **D4** Spam/scam token filter (zero-value threshold + dust amount heuristic)
- [ ] **D5** Net worth aggregation: sum all chains → single USD total display
- [ ] **D5** Per-chain breakdown (collapsible rows with chain logo)
- [ ] **D5** Historical balance sparkline (7d) using DefiLlama or Alchemy historical data
- [ ] **D5** Graceful degradation: if chain RPC fails → show partial data + warning banner
- [ ] **D5** Load time test: any ETH address at Fast 3G ≤ 5 seconds (Chrome DevTools throttle)

**✅ Day 5 Exit Criteria:** Any ETH/ENS address resolves and loads net worth with per-chain breakdown within 5 seconds.

---

### 🗓 Day 6–8 · May 2–4 · DeFi Decoder + Risk Surface Panel
> Goal: ≥5 protocol decoders live; Risk Surface Visualization panel rendered

#### DeFi Protocol Decoders
- [ ] **D6** Aave v2/v3: supplied amounts, borrowed amounts, health factor, liquidation price
- [ ] **D6** Compound v2/v3: supplied, borrowed, utilization rate
- [ ] **D7** Uniswap v3 LP: position NFT range, current tick, in-range status, USD value
- [ ] **D7** Curve: LP shares → underlying token amounts + USD value
- [ ] **D7** Lido: stETH / wstETH balance → ETH equivalent + USD
- [ ] **D8** Bonus decoder: Convex, Yearn, or vesting schedule (time permitting)
- [ ] **D8** All decoders: accurate USD valuation via CoinGecko prices

#### Risk Surface Visualization Panel
- [ ] **D6** Design risk panel layout: liquidation gauge + concentration bar + oracle/counterparty flags
- [ ] **D7** Liquidation distance: `(health_factor − 1) / health_factor` as % bar (green/amber/red)
- [ ] **D7** Top-3 protocol concentration: USD exposure grouped by protocol (bar or mini-pie)
- [ ] **D8** Oracle dependency flag: Chainlink vs. Uniswap TWAP vs. custom oracle per detected protocol
- [ ] **D8** Counterparty risk flag: highlight if >50% of DeFi exposure is in a single protocol
- [ ] **D8** Empty state: panel shows "No active lending positions" gracefully

**✅ Day 8 Exit Criteria:** Risk panel renders correctly for wallet with Aave/Compound position; all 5 decoders return non-zero data on test wallets.

---

### 🗓 Day 9–10 · May 5–6 · Feed + Approvals + Layout
> Goal: Tx feed live, approval scanner complete, full responsive layout polish

#### Wallet-Watching Feed
- [ ] **D9** Etherscan `txlist` + `tokentx` → last 10 transactions
- [ ] **D9** Human-readable action labels: swap, transfer, approve, mint, stake, bridge, unwrap
- [ ] **D9** 4-byte selector decoder for common DeFi method IDs
- [ ] **D9** Manual refresh button (polling v0; WebSocket not required)
- [ ] **D9** AbortController hard timeout: 300s max per fetch operation

#### Token Approval Scanner
- [ ] **D9** `eth_getLogs` Approval events per ERC-20 token held
- [ ] **D10** Flag unlimited approvals (`amount === MaxUint256`)
- [ ] **D10** Flag stale approvals (last approved timestamp > 90 days ago)
- [ ] **D10** Risk badge: 🔴 HIGH (unlimited) · 🟡 MEDIUM (stale) · 🟢 LOW (limited + recent)
- [ ] **D10** One-click revoke deep-links → Revoke.cash and Etherscan write interface
- [ ] **D10** Spender name resolution (Etherscan label API)

#### Layout Polish
- [ ] **D10** Responsive pass: 375px → 768px → 1280px
- [ ] **D10** Dark/light theme toggle (CSS custom properties swap)
- [ ] **D10** Loading skeleton placeholders for all async sections
- [ ] **D10** Error toast/banner for every data fetch failure (non-blocking)

**✅ Day 10 Exit Criteria:** Approval scanner flags unlimited approvals on test wallet; tx feed shows 10 decoded transactions; layout verified at 375px.

---

### 🗓 Day 11–12 · May 7–8 · Integration
> Goal: All features wired end-to-end; single self-contained HTML file

- [ ] **D11** Inline all CSS (remove any `<link>` to external stylesheets)
- [ ] **D11** Inline all JS logic (no `<script src="...">` except documented free-tier API CDN callouts)
- [ ] **D11** Wire wallet input → parallel `Promise.allSettled` across all data fetches
- [ ] **D11** Confirm no wallet signature or private key prompts exist anywhere
- [ ] **D11** Sub-path URL test: serve from `/portfolio/` → all relative fetches work
- [ ] **D12** Full spam filter pass (zero-value, dust, known-scam-address heuristic)
- [ ] **D12** Finalize in-page help / usage instructions (non-technical language)
- [ ] **D12** API usage audit: Etherscan + Alchemy call counts vs. free-tier quotas — flag if approaching limits
- [ ] **D12** Performance pass: batch RPC calls; 5-min sessionStorage cache for prices
- [ ] **D12** Test 5 benchmark wallets end-to-end; log net worth vs. DeBank reference values

**✅ Day 12 Exit Criteria:** Single `index.html` loads all features, no external build required, no overages detected.

---

### 🗓 Day 13 · May 9 · QA
> Goal: All success criteria verified; failing items logged for Day 14

| # | Success Criterion | Result | Notes |
|---|---|---|---|
| SC-1 | Risk panel renders: liquidation distance + top-3 concentrations + ≥1 oracle flag | ☐ | |
| SC-2 | `index.html` opens at `/` AND at `/portfolio/` sub-path | ☐ | |
| SC-3 | Approval scanner flags unlimited + >90-day stale approvals with working revoke links | ☐ | |
| SC-4 | Mobile layout correct at 375px (iPhone SE simulation) | ☐ | |
| SC-5 | No single data-fetch exceeds 300s; failures degrade gracefully | ☐ | |
| SC-6 | Net worth ≤2% delta vs. DeBank on all 5 benchmark wallets (document values) | ☐ | |
| SC-7 | No signature or private key UI present anywhere | ☐ | |
| SC-8 | ≥5 DeFi decoders return non-zero output on applicable test wallets | ☐ | |
| SC-9 | Spam filter active: junk tokens hidden, legitimate low-caps visible | ☐ | |
| SC-10 | ENS name resolves + portfolio loads within 5s (Fast 3G throttle) | ☐ | |
| SC-11 | Tx feed displays last 10 txns with human-readable descriptions | ☐ | |
| SC-12 | In-page instructions understandable to non-technical user (peer review) | ☐ | |
| SC-13 | $0.00 API spend (all free-tier; no overages) | ☐ | |
| SC-14 | File opens with no Node.js/npm/build step required | ☐ | |

**✅ Day 13 Exit Criteria:** All SC rows checked OR failing items listed in Day 14 fix queue below.

---

### 🗓 Day 14 · May 10 · Fixes + Sign-Off
> Goal: All QA failures resolved; artifact shipped

- [ ] **D14** Fix all CRITICAL QA failures from Day 13
- [ ] **D14** Re-run all failing SC checks
- [ ] **D14** Final file size check (target < 500KB uncompressed)
- [ ] **D14** Minify inline JS/CSS if needed
- [ ] **D14** Final API quota audit — confirm $0.00 spend / no overage
- [ ] **D14** Stakeholder / peer sign-off on `index.html`
- [ ] **D14** Tag release: `v0.1.0` — commit single HTML artifact
- [ ] **D14** ✅ SHIP

**✅ Day 14 Exit Criteria:** `index.html` v0 artifact signed off, delivered, and tagged.

---

## Daily Blocker Log

| Day | Date | Blocker Description | Owner | Status |
|---|---|---|---|---|
| 1 | 2026-04-27 | _(none)_ | — | 🟢 Clear |
| 2 | 2026-04-28 | API key sign-ups must be initiated | Dev | ⬜ |
| 3 | 2026-04-29 | **HARD GATE: Etherscan + Alchemy keys must be active** | Dev | ⬜ |
| 4 | 2026-04-30 | — | — | ⬜ |
| 5 | 2026-05-01 | — | — | ⬜ |
| 6 | 2026-05-02 | — | — | ⬜ |
| 7 | 2026-05-03 | — | — | ⬜ |
| 8 | 2026-05-04 | — | — | ⬜ |
| 9 | 2026-05-05 | — | — | ⬜ |
| 10 | 2026-05-06 | — | — | ⬜ |
| 11 | 2026-05-07 | — | — | ⬜ |
| 12 | 2026-05-08 | API quota audit due | Dev | ⬜ |
| 13 | 2026-05-09 | QA failures → Day 14 fix list | Dev | ⬜ |
| 14 | 2026-05-10 | — | — | ⬜ |

---

## Free-Tier API Quick Reference

| Service | Sign-up URL | Free Tier | Key Notes |
|---|---|---|---|
| Etherscan | https://etherscan.io/register | 5 req/s · 100k req/day | Use Etherscan v2 API for multi-chain with one key |
| Alchemy | https://www.alchemy.com/ | 300M CU/mo | One app key works across all supported networks |
| CoinGecko Demo | https://www.coingecko.com/en/api | 30 req/min · 10k/mo | Use `/simple/price?ids=...` bulk to minimize calls |
| DefiLlama | https://defillama.com/docs/api | Unlimited public | No key; use for TVL + token price fallback |
| The Graph | https://thegraph.com/studio/ | 100k queries/mo | Optional; for Uniswap v3 LP subgraph queries |

---

## Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Alchemy free CU exhausted mid-sprint | Medium | High | sessionStorage price cache (5-min TTL); batch `eth_call` multicall |
| CoinGecko rate-limit hit during QA | Medium | Medium | Cache prices; use DefiLlama `/coins/prices` as fallback |
| Uniswap v3 subgraph slow or down | Low | Medium | Fallback to direct `NonfungiblePositionManager` contract reads |
| DeBank delta >2% on benchmark wallets | Medium | High | Identify source by Day 5; adjust price oracle if needed |
| Single HTML file >1MB | Low | Low | Minify inline JS/CSS; lazy-render non-critical sections |
| Etherscan Approval log scan too slow | Low | Medium | Limit to tokens currently held; paginate with `fromBlock` filter |

---

*Last updated: 2026-04-27 (Day 1) — Hermes Coordinator Agent*
