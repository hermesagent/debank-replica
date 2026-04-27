# Structured Defect List — DeFi Portfolio Analyzer
**Generated:** 2026-04-27  
**QA Cycle:** plan-task-14 (execute_tests)  
**Artifact:** `output/defi-portfolio.html`  
**Total Defects:** 9 (2 Critical · 3 Major · 4 Minor)

---

## CRITICAL DEFECTS

### DEF-001 — DeBank API Key Hard Requirement Blocks All Core Features

| Field | Value |
|-------|-------|
| **Severity** | 🔴 CRITICAL |
| **Test Categories Affected** | TC-1, TC-2, TC-3, TC-4, TC-7 |
| **File / Line** | `output/defi-portfolio.html`, line 1197–1198 |
| **Symptom** | Without a pre-configured DeBank AccessKey, `deBankFetch()` immediately throws `"DeBank API key not set. Add it in ⚙️ Settings."` The entire portfolio net worth panel, spam filter token data, DeFi position decoder, and risk surface panel all fail to load. The application is functionally non-operational for a new user with no API key. |
| **Root Cause** | ```javascript function deBankFetch(path) { const key = state.config.deBankKey; if (!key) return Promise.reject(new Error('DeBank API key not set. Add it in ⚙️ Settings.')); ``` `pro-openapi.debank.com` requires registration and an AccessKey, even for free-tier requests. |
| **Impact** | A new user who opens the HTML file and types an address sees only error banners in the Portfolio, DeFi, and Risk tabs. The 5-second load gate (TC-7) cannot be met. The claim that the app "opens correctly when served at any static path URL" is misleading — it opens, but renders no data. |
| **Acceptance Criterion Violated** | "Any valid EVM address or ENS name resolves and loads a populated portfolio view within 5 seconds"; "Net worth total and per-chain breakdown match DeBank's displayed values within a 2% margin" |
| **Recommended Fix** | Option A: Add a DeBank free-tier public endpoint (if any) or fallback to DefiLlama/Covalent for unauthenticated users, with DeBank as an optional enhancement. Option B: Pre-bundle a demo-mode dataset with mock API responses so the app renders useful data on first open. Option C: Display a prominent, blocked-cannot-miss onboarding wizard requiring API key entry before any wallet analysis proceeds, rather than silently failing per-panel. |

---

### DEF-002 — Approval Stale Timestamp: Hardcoded Block 19,000,000 Makes 90-Day Flag Non-Functional

| Field | Value |
|-------|-------|
| **Severity** | 🔴 CRITICAL |
| **Test Categories Affected** | TC-5 |
| **File / Line** | `output/defi-portfolio.html`, line 2144–2148 |
| **Symptom** | The 90-day stale approval flag **never triggers** for any approval created after approximately January 2024. All such approvals display as "Recent" (0 days old), regardless of actual age. Unlimited approvals from 2021, 2022, or 2023 that exceed the 90-day threshold are shown as "Medium Risk" (Unlimited + Recent) instead of the correct "High Risk" (Unlimited + Stale). |
| **Root Cause** | ```javascript const latestBlock = 19000000; // approximate state.approvals.forEach(a => { // Rough estimate: 12s per block, from latest const blocksAgo = Math.max(0, latestBlock - a.blockNum); a.estimatedTs = now - blocksAgo * 12; }); ``` Ethereum block 19,000,000 was mined in **January 2024**. As of April 2026, the actual latest block is approximately **21,500,000+**. For any approval with `blockNum > 19,000,000`, `Math.max(0, 19000000 - 21500000) = 0`, so `estimatedTs = now`, and `daysOld = 0`. |
| **Impact** | The core 90-day stale flag — a required success criterion — is completely non-functional for virtually all real-world wallets. Users cannot identify stale approvals that have existed since 2024 or later. Risk classification is systematically wrong: high-risk old unlimited approvals are misclassified as medium-risk. |
| **Acceptance Criterion Violated** | "Token approval scanner correctly identifies and flags at least unlimited and approvals older than 90 days" |
| **Recommended Fix** | Replace the hardcoded `latestBlock = 19000000` with a live RPC call to get the actual latest block, or fetch actual block timestamps from Etherscan's block endpoint. A simpler fix: use Etherscan's `timeStamp` field returned in approval log events when available (Etherscan `getLogs` may include it). Alternatively, compute a rolling latest block estimate: `const latestBlock = Math.floor((Date.now() / 1000 - 1438269988) / 13.2)` (genesis-based estimation). |

---

## MAJOR DEFECTS

### DEF-003 — Transaction Feed Lacks 30-Second Polling (Live Update Not Implemented)

| Field | Value |
|-------|-------|
| **Severity** | 🟠 MAJOR |
| **Test Categories Affected** | TC-6 |
| **File / Line** | `output/defi-portfolio.html`, transaction fetch module (~line 1944–1970) |
| **Symptom** | The transaction feed is fetched once when a wallet is loaded. It never auto-refreshes. No "live" indicator is displayed. After 30+ seconds, new transactions that occurred post-load are not shown. |
| **Root Cause** | No `setInterval` or equivalent polling mechanism exists in the JavaScript. The `fetchTransactions()` function is called once in the main `analyzeWallet()` flow and never again. |
| **Impact** | Users watching a wallet for real-time activity will see stale data. The wallet-watching "feed" experience is static, not live. Plan-task-8 explicitly required `poll_interval_seconds: 30` with a visual live indicator. |
| **Acceptance Criterion Violated** | Plan-task-8: "poll for new transactions every 30 seconds with a visual 'live' indicator" |
| **Recommended Fix** | Add `setInterval(() => fetchTransactions(state.address).then(renderFeedPanel), 30000)` triggered after the initial wallet load, storing the interval ID so it can be cleared when a new wallet is loaded. Add a pulsing green "● LIVE" badge to the transaction feed card header. |

---

### DEF-004 — ENS Resolution Timeout 300s Violates 10s Specification

| Field | Value |
|-------|-------|
| **Severity** | 🟠 MAJOR |
| **Test Categories Affected** | TC-7 |
| **File / Line** | `output/defi-portfolio.html`, line 1189 (`fetchWithTimeout` default) + line 1029 (`ethCall`) |
| **Symptom** | When an ENS name is entered and the Cloudflare RPC endpoint is unresponsive or slow, the UI is blocked in a loading state for up to **5 minutes** instead of the specified 10 seconds. No user-visible timeout countdown or intermediate feedback is shown. |
| **Root Cause** | `fetchWithTimeout` defaults to `timeout = 300000` (5 minutes). The `ethCall` function called during ENS resolution does not override this default. Plan-task-3 required `ens_resolution_timeout_ms: 10000`. |
| **Impact** | On an unreliable network, a user typing an ENS name could be blocked for up to 5 minutes with only a "Resolving ENS name..." spinner and no ability to abort (no cancel button). The 5-second load gate (TC-7) is violated for ENS inputs on slow connections. |
| **Acceptance Criterion Violated** | Plan-task-3 constraint: `ens_resolution_timeout_ms: 10000`; success criterion: "loads a populated portfolio view within 5 seconds on a mobile connection" |
| **Recommended Fix** | Change `ethCall` to explicitly pass a 10,000ms timeout: `await fetchWithTimeout('https://cloudflare-eth.com', {...}, 10000)`. Also add a secondary ENS resolver (e.g., Alchemy, eth.link) as fallback if the primary times out. Add a "Cancel" button visible during ENS resolution. |

---

### DEF-005 — Duplicate METHOD_ID Key Silently Overwrites Transaction Label

| Field | Value |
|-------|-------|
| **Severity** | 🟠 MAJOR |
| **Test Categories Affected** | TC-6 |
| **File / Line** | `output/defi-portfolio.html`, lines 1144 and 1152 |
| **Symptom** | Transactions invoking method selector `0x2e1a7d4d` (Uniswap v2 `removeLiquidityETHWithPermit`, also used by some WETH unwrap calls) are always labeled `"📤 Withdraw ETH"` instead of the more generic `"📤 Withdraw"`. |
| **Root Cause** | JavaScript object literal with duplicate key: the first definition (`'0x2e1a7d4d': '📤 Withdraw'`) at line 1144 is silently overwritten by the second definition (`'0x2e1a7d4d': '📤 Withdraw ETH'`) at line 1152. ```javascript const METHOD_IDS = { ... '0x2e1a7d4d': '📤 Withdraw', // line 1144 — OVERWRITTEN ... '0x2e1a7d4d': '📤 Withdraw ETH', // line 1152 — wins }; ``` |
| **Impact** | Minor label inaccuracy for some transactions. More importantly, indicates a copy-paste error in the method ID table that may mask other incorrectly mapped selectors. |
| **Acceptance Criterion Violated** | Plan-task-8: "decode each transaction into a human-readable action string" (accuracy) |
| **Recommended Fix** | Remove the duplicate key at line 1144 or consolidate to one correct label. Audit all METHOD_IDS entries for additional duplicates or incorrect selectors. |

---

## MINOR DEFECTS

### DEF-006 — Token Logo Images Loaded from External DeBank CDN

| Field | Value |
|-------|-------|
| **Severity** | 🟡 MINOR |
| **Test Categories Affected** | TC-2, General |
| **File / Line** | `output/defi-portfolio.html`, line 1511 |
| **Symptom** | Token logos are fetched from whatever URL is in `t.logo_url` (a DeBank CDN URL at runtime). While the image fails gracefully (`onerror="this.style.display='none'"`), the file is not fully self-contained for visual assets. |
| **Root Cause** | `${t.logo_url ? \`<img src="${t.logo_url}" ...\` : ...}` — logo URLs are dynamic from API responses and cannot be pre-bundled. |
| **Impact** | Low: images degrade gracefully. No functional breakage. Technically contradicts "all assets self-contained" but consistent with the practical interpretation (dynamic data URLs are inherently external). |
| **Recommended Fix** | Use emoji or letter-based fallback icons for all tokens (already implemented as fallback). Document in help text that token logos load from external sources. |

---

### DEF-007 — Spam Filter Lacks Static Contract Address Denylist

| Field | Value |
|-------|-------|
| **Severity** | 🟡 MINOR |
| **Test Categories Affected** | TC-2 |
| **File / Line** | `output/defi-portfolio.html`, `applySpamFilter()` function |
| **Symptom** | The spam filter relies entirely on the DeBank `is_verified` field and price/value heuristics. There is no hardcoded denylist of known spam/airdrop contract addresses. Spam tokens that happen to have a listed price ≥$0.00001 AND USD value ≥$1 (some scam tokens are listed on DEXes at inflated prices) will pass through the filter. |
| **Root Cause** | The plan (plan-task-5) specified "maintain an inline denylist of known airdrop-spam contract addresses." This was not implemented. |
| **Impact** | Some sophisticated spam tokens (with DEX listings) may bypass the filter. The filter would perform better with a seed denylist of known bad actors. |
| **Recommended Fix** | Add a `SPAM_DENYLIST = new Set([...])` with 20–50 well-known spam contract addresses (easily sourced from public lists like the ERC20 spam token lists on GitHub). Check against this denylist before the heuristic filter. |

---

### DEF-008 — Etherscan Placeholder API Key May Cause Rate-Limit Failures

| Field | Value |
|-------|-------|
| **Severity** | 🟡 MINOR |
| **Test Categories Affected** | TC-5, TC-6 |
| **File / Line** | `output/defi-portfolio.html`, line 1208 |
| **Symptom** | When no Etherscan API key is configured, the code falls back to `'YourApiKeyToken'` — the default placeholder in Etherscan's example docs. Multiple simultaneous apps or users sending requests with this placeholder key share the same unauthenticated rate limit (5 req/sec global) and may receive 429 errors. |
| **Root Cause** | `const key = state.config.etherscanKey || 'YourApiKeyToken';` |
| **Impact** | Transaction feed and approval scanner calls may intermittently fail under load, or when Etherscan has already throttled the placeholder key. The error banner shows an unhelpful generic error rather than "Please add an Etherscan API key." |
| **Recommended Fix** | Replace the fallback with an empty string and show a friendly error: "Add your free Etherscan API key in ⚙️ Settings to view transactions and approvals." Mirror the DeBank key check pattern already implemented. |

---

### DEF-009 — WCAG AA Contrast Ratio Borderline for Muted Text

| Field | Value |
|-------|-------|
| **Severity** | 🟡 MINOR |
| **Test Categories Affected** | General (accessibility) |
| **File / Line** | `output/defi-portfolio.html`, CSS `:root` variables (~line 23) |
| **Symptom** | `--text-muted: #64748b` on `--bg: #0f1117` background has an approximate contrast ratio of **4.06:1**. WCAG AA requires 4.5:1 for normal-size text (<18px / <14px bold). This muted color is used for supplementary labels, tab bar inactive state, metadata, and small count badges — primarily at font-size 10–12px. |
| **Root Cause** | Color variables chosen without explicit contrast-ratio validation for the darkest background combination. |
| **Impact** | Low-vision users may have difficulty reading muted labels such as token amounts, timestamps, and approval age text at 10–12px sizes. |
| **Recommended Fix** | Increase `--text-muted` luminance slightly, e.g., `#6b7fa3` or `#718096`, to achieve ≥4.5:1 contrast on `#0f1117`. Run all text/background combinations through a WCAG contrast checker before final delivery. |

---

## Defect Summary Table

| ID | Title | Severity | Test | Status |
|----|-------|----------|------|--------|
| DEF-001 | DeBank API key blocks all core features | 🔴 CRITICAL | TC-1,2,3,4,7 | Open |
| DEF-002 | Approval stale timestamp: hardcoded block 19M | 🔴 CRITICAL | TC-5 | Open |
| DEF-003 | No transaction feed polling (30s) | 🟠 MAJOR | TC-6 | Open |
| DEF-004 | ENS timeout 300s vs required 10s | 🟠 MAJOR | TC-7 | Open |
| DEF-005 | Duplicate METHOD_ID `0x2e1a7d4d` | 🟠 MAJOR | TC-6 | Open |
| DEF-006 | Token logos from external CDN | 🟡 MINOR | TC-2 | Open |
| DEF-007 | No static spam contract denylist | 🟡 MINOR | TC-2 | Open |
| DEF-008 | Etherscan placeholder key causes rate limits | 🟡 MINOR | TC-5,6 | Open |
| DEF-009 | WCAG AA contrast borderline for muted text | 🟡 MINOR | General | Open |

**Engineering must resolve DEF-001 and DEF-002 (CRITICAL) and DEF-003, DEF-004, DEF-005 (MAJOR) before final delivery sign-off.**
