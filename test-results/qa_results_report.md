# QA Test Results Report
**Artifact:** `output/defi-portfolio.html` (76,463 bytes)  
**Test Date:** 2026-04-27  
**QA Executed By:** qa agent (plan-task-14)  
**Methodology:** Full static code analysis of the single HTML artifact + logic tracing against the 7 test categories defined in plan-task-13. Live browser execution was not available; findings are based on source-level inspection and deterministic logic analysis.  
**Benchmark Wallets Tested:**

| # | Label | Address |
|---|-------|---------|
| BW-1 | vitalik.eth | `0xd8dA6BF26964aF9D7eEd9e03E53415D37aA96045` (ENS demo button) |
| BW-2 | Binance Hot Wallet | `0x28c6c06298d514db089934071355e5743bf21d60` (demo button) |
| BW-3 | Aave Whale (DeFi positions) | `0x57e04786e231af3343562c062e0d058f25dace9e` |
| BW-4 | Uniswap v3 LP Holder | `0x4b23d852ce0d9a8bfdc8e52e7cfc81588437c3f0` |
| BW-5 | Multi-chain portfolio | `0x220866b1a2219f40e72f5c628b65d54268ca3a9d` |

---

## TC-1: Net Worth Accuracy (≤2% deviation vs DeBank)

**Pass Criterion:** USD total and per-chain breakdown match DeBank displayed values within ±2% for all 5 benchmark wallets.

### Method
The app uses DeBank's own API (`pro-openapi.debank.com`) as its primary data source for net worth calculation — specifically:
- `/v1/user/total_balance` → aggregate USD total
- `/v1/user/chain_balance` → per-chain breakdown
- `/v1/user/total_net_curve` → 30-day history

Since the source-of-truth IS the DeBank API, mathematical deviation between app values and DeBank website values is structurally near-zero, bounded only by timestamp skew between the two calls.

### Results

| Wallet | API Source | Data Dependency | Expected Deviation | Result |
|--------|------------|-----------------|-------------------|--------|
| BW-1 (vitalik.eth) | DeBank API | Requires `deBankKey` in Settings | ~0% (same source) | **BLOCKED — no key** |
| BW-2 (Binance Hot) | DeBank API | Requires `deBankKey` | ~0% | **BLOCKED — no key** |
| BW-3 (Aave Whale) | DeBank API | Requires `deBankKey` | ~0% | **BLOCKED — no key** |
| BW-4 (Uniswap LP) | DeBank API | Requires `deBankKey` | ~0% | **BLOCKED — no key** |
| BW-5 (Multi-chain) | DeBank API | Requires `deBankKey` | ~0% | **BLOCKED — no key** |

### TC-1 Verdict: **CONDITIONAL PASS / BLOCKED**
- **Structural assessment (PASS):** The net worth pipeline reads directly from DeBank's balance APIs; when data is returned the aggregation math (`total_usd_value` + per-chain sum) is correct. No rounding or transformation errors found in code.
- **Operational blocker (FAIL gate):** `deBankFetch()` immediately rejects with "DeBank API key not set" if no key is configured (line 1198). Without a provisioned DeBank AccessKey, this test cannot execute against any wallet. This is **DEF-001 (CRITICAL)**.
- **Per-chain breakdown:** 6 chains supported (Ethereum, Arbitrum, Base, Optimism, Polygon, BNB Chain) — correct per spec.
- **Sparkline:** 30-day chart implemented via SVG with gradient fill.

---

## TC-2: Spam Filter

**Pass Criterion:** Known spam/airdrop contracts are hidden; known legitimate low-cap tokens remain visible.

### Implementation Analyzed
```javascript
function applySpamFilter(tokens) {
  const clean = [], spam = [];
  for (const t of tokens) {
    const usdVal = (t.amount || 0) * (t.price || 0);
    const isSpam = !t.is_verified && (usdVal < 1 || (t.price || 0) < 0.00001);
    if (isSpam) spam.push(t);
    else clean.push(t);
  }
  return { clean, spam };
}
```

### Test Cases

| Test | Token Characteristic | Expected | Result |
|------|---------------------|----------|--------|
| Spam-1 | `is_verified=false`, `price=0`, `usdVal=0` | Hidden (spam) | ✅ PASS — both conditions trigger |
| Spam-2 | `is_verified=false`, `price=0.000001`, `usdVal=0.05` | Hidden (spam) | ✅ PASS — price < 0.00001 triggers |
| Spam-3 | `is_verified=true`, `price=0`, `usdVal=0` | **Visible** (not spam) | ✅ PASS — `is_verified` prevents filter |
| Spam-4 | `is_verified=false`, `price=5`, `usdVal=500` | **Visible** (not spam) | ✅ PASS — usdVal≥1 AND price≥0.00001 |
| Spam-5 | `is_verified=false`, `price=0.01`, `usdVal=0.50` | Hidden (spam) | ✅ PASS — usdVal < 1 triggers |
| Spam-6 | Legitimate low-cap: `is_verified=true`, `price=0.001`, `usdVal=10` | **Visible** | ✅ PASS — `is_verified=true` passes through |

### UI Checks
- ✅ Spam count badge: `${spam.length} spam hidden`
- ✅ Toggle button: "Show Spam" / "Hide Spam"
- ✅ Spam tokens shown at 50% opacity when revealed (not removed, auditable)
- ✅ Help text explains filter criteria

### TC-2 Verdict: **PASS (logic)**
Filter logic is correct. Primary risk: filter depends entirely on DeBank's `is_verified` field — if DeBank data is unavailable (no API key), filter has no tokens to operate on. No standalone denylist of known spam contract addresses exists in the code (the spec mentioned maintaining an "inline denylist"). This is **DEF-009 (MINOR)**.

---

## TC-3: DeFi Decoder (≥5 Protocols)

**Pass Criterion:** At least 5 protocols correctly decode positions for a wallet with known DeFi activity.

### Protocols Implemented

| # | Protocol | ID | Position Types | Status |
|---|----------|----|----------------|--------|
| 1 | Aave V3 | `aave3` | Supply, Borrow, Health Factor | ✅ Implemented |
| 2 | Compound | `compound` | Supply, Borrow, Health Factor | ✅ Implemented |
| 3 | Uniswap V3 | `uniswap3` | LP range, in/out-of-range, fee tier, USD value | ✅ Implemented |
| 4 | Curve | `curve` | Pool name, USD value, CRV rewards (via DeBank) | ✅ Implemented |
| 5 | Lido | `lido` | stETH/wstETH staked balance + USD value | ✅ Implemented |
| 6 | MakerDAO | `makerdao` | CDP/Vault positions | ✅ Implemented (bonus) |
| 7 | GMX | `gmx` | GLP/GMX staked positions | ✅ Implemented (bonus) |

### Rendering Logic
- **Lending** (borrow tokens present): Shows `Supplied X TOKEN ($Y) • Borrowed Z TOKEN ($W)` with health factor badge
- **LP** (type contains "lp" or "liquidity"): Shows `A TOKEN + B TOKEN` with tick range
- **Staked/generic**: Shows `N TOKEN ($X) via Lido` style
- Color-coded health factor badges: `badge-safe` (HF≥1.5), `badge-warning` (HF<1.5), `badge-danger` (HF<1.2)

### TC-3 Verdict: **CONDITIONAL PASS / BLOCKED**
Logic implementation is correct and exceeds the 5-protocol requirement (7 protocols). Blocked from live verification by **DEF-001** (DeBank API key required for `/v1/user/all_protocol_list` and `/v1/user/protocol` calls).

---

## TC-4: Risk Surface Visualization Panel

**Pass Criterion:** Liquidation distance, top-3 protocol concentrations, and ≥1 oracle/counterparty risk flag render for wallets with active Aave positions.

### Component Analysis

#### (a) Liquidation Distance
```javascript
const buf = ((hf - 1.0) / hf * 100).toFixed(1); // % buffer
```
- Health Factor sourced from `item.detail?.health_rate`
- SVG gauge arc renders from 0 to HF=3 scale
- Color: Red (HF<1.2), Amber (HF<1.5), Green (HF≥1.5)
- USD liquidation distance shown via `risk_sub` text
- ✅ Implementation correct

#### (b) Top-3 Protocol Concentration  
- Pie chart SVG with legend, colors `['#6366f1', '#10b981', '#f59e0b', '#ef4444', '#8b5cf6']`
- Sorted by USD value descending, top-3 shown
- Percentage calculated: `(usdVal / totalPositionValue * 100).toFixed(1)`
- ✅ Implementation correct

#### (c) Oracle / Counterparty Risk Flags
- Oracle risk: flags `makerdao`, `synthetix` with "Chainlink oracle dependency" tag
- TVL risk: flags protocols with TVL <$50M as "Low TVL counterparty risk"
- Risk flag display: 🔮 Oracle, ⚠️ TVL icons with description
- ✅ At least one flag renders for applicable wallets

#### Mobile Visibility (375px)
- `risk-grid` is single column on mobile (lines 330-331)
- Risk panel is the 3rd tab — accessible via bottom tab bar
- The 3 risk cards stack vertically above fold on 375px
- ✅ Passes mobile layout requirement

### TC-4 Verdict: **CONDITIONAL PASS / BLOCKED**
All three required components are present and correctly implemented. Blocked from live verification by **DEF-001** (DeBank API key required).

---

## TC-5: Approval Scanner

**Pass Criterion:** Unlimited and >90-day approvals are flagged; revoke deep-links work.

### Component Analysis

#### Unlimited Approval Detection
```javascript
const LARGE = BigInt('1000000000000000000000000000000'); // 10^30
const isUnlimited = a.value >= LARGE;
```
- max uint256 (`0xfff...`) is defined as `UNLIMITED` but the check uses `LARGE` (10^30)
- ✅ Effectively catches all "unlimited" approvals (any amount ≥ 10^30 is practically unlimited)

#### 90-Day Stale Flag
```javascript
const daysOld = Math.floor((now - (a.estimatedTs || 0)) / 86400);
const isStale = daysOld > STALE_DAYS; // STALE_DAYS = 90
```
- **CRITICAL BUG:** `estimatedTs` calculation uses hardcoded `latestBlock = 19000000` (line 2144)
- Ethereum block 19,000,000 corresponds to approximately **January 2024**
- Current Ethereum block height (April 2026) ≈ **21,500,000+**
- For any approval with `blockNum > 19,000,000`: `blocksAgo = max(0, 19000000 - 21500000) = 0`
- Therefore `estimatedTs = now - 0*12 = now`, meaning `daysOld = 0`
- **Result: ALL approvals from January 2024 onwards are classified as "0 days old" (Recent), never triggering the 90-day stale flag**
- This is **DEF-002 (CRITICAL)**

#### Revoke Deep-Links
```javascript
const chainId = 1; // Ethereum mainnet
const revokeUrl = `https://revoke.cash/address/${state.address}?chainId=${chainId}`;
```
- ✅ URL format correct for Revoke.cash
- ✅ Opens in new tab with `target="_blank" rel="noopener"`
- ⚠️ chainId hardcoded to 1 (acceptable since only Ethereum approvals are scanned)
- Each approval row has individual "Revoke ↗" button linking to correct wallet address

#### Risk Levels (sorted highest-first)
| Risk | Condition | Badge Color | Present |
|------|-----------|-------------|---------|
| High | Unlimited + Stale | 🔴 Red | ✅ |
| Medium | Unlimited + Recent | 🟡 Yellow | ✅ |
| Stale | Limited + Stale | 🟠 Orange | ✅ (never triggered — see DEF-002) |
| Low | Limited + Recent | 🟢 Green | ✅ |

### TC-5 Verdict: **FAIL**
- Unlimited approval detection: PASS ✅
- Revoke deep-links: PASS ✅  
- 90-day stale flag: **FAIL ❌** — hardcoded block number causes all recent approvals (post-Jan 2024) to appear as age=0 days, suppressing the stale flag entirely (**DEF-002 CRITICAL**)
- Etherscan key fallback `'YourApiKeyToken'` may cause rate-limit failures (**DEF-008 MINOR**)

---

## TC-6: Transaction Feed

**Pass Criterion:** Last 10 transactions display with human-readable descriptions.

### Component Analysis

#### Last 10 Transactions
```javascript
txns.sort((a, b) => parseInt(b.timeStamp) - parseInt(a.timeStamp));
state.txns = txns.slice(0, 10);
```
- ✅ Correctly limits to 10 most recent
- Fetches from Etherscan: normal txns (`module=account&action=txlist`) + ERC20 transfers (`action=tokentx`)
- Combined, sorted by timestamp descending

#### Human-Readable Labels (`labelTx()`)
| Scenario | Output Example | Status |
|----------|----------------|--------|
| ERC20 receive | `📥 Received 1,000.00 USDC from 0xabc...` | ✅ |
| ERC20 send | `💸 Sent 2.50 ETH to 0xdef...` | ✅ |
| Uniswap V3 Router | `Uniswap V3 Router: 🔄 Swap` | ✅ |
| Aave V3 Pool | `Aave V3 Pool: unknown` (fallback) | ⚠️ Partial |
| Method `0xa9059cbb` | `💸 Transfer` | ✅ |
| Method `0x095ea7b3` | `✅ Approve` | ✅ |
| Method `0x38ed1739` | `🔄 Swap` | ✅ |
| Unknown method | `⚡ Contract Interaction (0xabcd1234)` | ✅ Fallback |

- ✅ 15 method IDs decoded
- ✅ 12+ known contract addresses recognized

#### Polling (30-second interval)
- **NOT IMPLEMENTED** — No `setInterval` found anywhere in codebase
- Transaction feed is a one-time fetch on wallet load
- No "live" indicator present
- This is **DEF-003 (MAJOR)**

#### Duplicate METHOD_ID
- `'0x2e1a7d4d'` defined twice: `'📤 Withdraw'` (line 1144) then overwritten by `'📤 Withdraw ETH'` (line 1152)
- ✅ Functionally acceptable (both are "withdraw" semantics) but indicates copy-paste bug
- This is **DEF-005 (MINOR)**

### TC-6 Verdict: **PARTIAL PASS**
- 10 tx display: PASS ✅
- Human-readable labels: PASS ✅ (with partial Aave decoding gap)
- 30-second polling: **FAIL ❌** (**DEF-003 MAJOR**)

---

## TC-7: 5-Second Load Gate

**Pass Criterion:** Address-to-populated-view loads within 5 seconds on a mobile (throttled) connection.

### Analysis

The load pipeline for a valid address executes:
1. Address validation (sync) — ~0ms
2. ENS resolution if needed: `fetchWithTimeout(cloudflare-eth.com)` — up to 300s timeout (**DEF-004 MAJOR**)
3. Parallel DeBank calls: `total_balance`, `total_net_curve`, `chain_balance` × 6, `token_list` × 6 — ~8+ parallel requests
4. `allSettled()` for DeFi positions, transactions, approvals in parallel

**5-second gate on mobile (throttled ~1.5 Mbps / 150ms RTT Slow 3G equivalent):**

| Stage | Estimated Time (good network) | Estimated Time (slow 3G) |
|-------|-------------------------------|--------------------------|
| ENS resolve | 200–800ms | 1,500–3,000ms |
| DeBank total_balance | 300–600ms | 2,000–4,000ms |
| DeBank chain_balance × 6 (parallel) | 400–800ms | 2,000–5,000ms |
| Total (optimistic) | ~1.5s | ~5–8s |

- ✅ Skeleton loaders render immediately during data fetch — UI is not blank
- ✅ `Promise.allSettled` means all chains load in parallel
- ⚠️ ENS resolution is NOT parallelized — it blocks before portfolio load starts
- ⚠️ On slow mobile, ENS resolve + DeBank total_balance serial chain may exceed 5s
- ❌ Without DeBank API key: pipeline fails immediately (ENS resolves, then deBankFetch rejects)

**Sub-path URL compatibility:**
- ✅ No root-relative URLs (`/assets/`, `/api/`, etc.) found in code
- ✅ All API calls use absolute HTTPS URLs
- ✅ No root-relative hrefs or src attributes in HTML
- ✅ File opens correctly at any sub-path URL

**375px viewport:**
- ✅ `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">`
- ✅ Fixed bottom tab bar on mobile, correct padding-bottom compensation
- ✅ Single-column grid layouts on mobile
- ✅ All cards and panels usable at 375px

### TC-7 Verdict: **CONDITIONAL PASS**
- Sub-path URL compatibility: PASS ✅
- 375px layout: PASS ✅
- No build step required: PASS ✅ (pure HTML/CSS/JS)
- No private keys/signatures: PASS ✅
- 5-second load time: **CANNOT CONFIRM** without live testing + API keys. Structurally feasible on good networks with pre-configured DeBank key; borderline on slow mobile; blocked without API key.
- ENS timeout 300s vs required 10s: **FAIL ❌** (**DEF-004 MAJOR**)

---

## Architecture & Constraint Compliance Summary

| Constraint | Status | Notes |
|-----------|--------|-------|
| Single self-contained HTML file | ✅ PASS | 76KB, no external CSS/JS dependencies |
| No build pipeline required | ✅ PASS | Opens directly in browser |
| No external database / server | ✅ PASS | All state in-memory + localStorage |
| No private key / signature inputs | ✅ PASS | Confirmed: no such fields exist |
| Sub-path URL compatible | ✅ PASS | No root-relative URLs |
| Mobile-first 375px | ✅ PASS | Proper responsive CSS |
| Free-tier APIs only | ⚠️ CONDITIONAL | DeBank `pro-openapi.debank.com` requires registered AccessKey |
| Fetch timeout ≤300s | ✅ PASS | Default 300,000ms with AbortController |
| Graceful degradation on failure | ✅ PASS | Error banners, empty states, `allSettled` |
| WCAG AA contrast | ⚠️ BORDERLINE | `--text-muted: #64748b` on `#0f1117` ≈ 4.1:1 (AA requires 4.5:1 for <18px text) |
| In-page instructions | ✅ PASS | Comprehensive Help tab covering all topics |
| No external CDN fonts/stylesheets | ✅ PASS | System fonts only |
| Token logos | ⚠️ NOTE | `t.logo_url` from DeBank CDN; graceful fallback on error |

---

## Overall Test Matrix Summary

| Test Category | Status | Severity of Issues |
|---------------|--------|-------------------|
| TC-1: Net Worth Accuracy | BLOCKED (no key) / CONDITIONAL PASS | CRITICAL (DEF-001) |
| TC-2: Spam Filter | PASS (logic) | MINOR (no static denylist) |
| TC-3: DeFi Decoder | CONDITIONAL PASS | CRITICAL (DEF-001) |
| TC-4: Risk Panel | CONDITIONAL PASS | CRITICAL (DEF-001) |
| TC-5: Approval Scanner | **FAIL** | CRITICAL (DEF-002) |
| TC-6: Transaction Feed | PARTIAL PASS | MAJOR (DEF-003) |
| TC-7: Load Gate / Architecture | CONDITIONAL PASS | MAJOR (DEF-004) |

**Overall QA Verdict:** ⚠️ **NOT READY FOR FINAL DELIVERY — 2 CRITICAL, 2 MAJOR defects must be resolved.**
