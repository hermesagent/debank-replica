# DeFi Portfolio Dashboard

A self-contained, read-only DeFi portfolio analyzer and risk monitoring tool delivered as a **single static HTML file** — no build step, no backend, no authentication required.

---

## What the Application Does

DeFi Portfolio Dashboard is a browser-based tool that lets anyone inspect any EVM wallet by entering a public address or ENS name. It aggregates on-chain data across six EVM networks and presents it in a clean, mobile-first interface with four core panels:

| Panel | What it shows |
|---|---|
| **Portfolio** | Unified multi-chain net worth (USD), per-chain token balances, and 7-day historical balance chart. Spam/airdrop tokens are filtered automatically. |
| **Risk Surface** | Liquidation distance meters for active lending positions, top-3 protocol concentration bars, oracle dependency flags, and counterparty exposure indicators — all at a single glance. |
| **Feed** | Last 10 transactions displayed in human-readable form (swap, transfer, approve, stake, bridge, mint, unwrap…) with live refresh. |
| **Approvals** | Token approval scanner that surfaces unlimited approvals and approvals older than 90 days, with risk badges (HIGH / MEDIUM / LOW) and one-click revoke deep-links to Revoke.cash and Etherscan. |

### Supported Networks

Ethereum · Arbitrum · Base · Optimism · Polygon · BNB Chain

### Decoded DeFi Protocols

Aave v2/v3 · Compound v2/v3 · Uniswap v3 LP · Curve LP · Lido (stETH / wstETH)

### Key Constraints

- **Read-only** — no wallet signatures or private keys are ever requested.
- **Free-tier only** — all external API calls use publicly documented free-tier endpoints. Total cost stays within $0.50 USD.
- **Single file** — the entire application ships as one HTML file; no Node.js, no npm, no server.
- **Mobile-first** — primary viewport target is 375 px wide; desktop is a progressive enhancement.
- **Sub-path safe** — works correctly when served at any static path URL, not just `/`.

---

## Prerequisites

| Requirement | Details |
|---|---|
| **A modern browser** | Chrome 90+, Firefox 88+, Safari 14+, or Edge 90+ |
| **DeBank AccessKey** | Free at [cloud.debank.com](https://cloud.debank.com) — Required for portfolio balances, DeFi position decoding (Aave, Uniswap v3, Curve, Lido, Compound), and the Risk Surface panel |
| **Etherscan API key** | Free at [etherscan.io/apis](https://etherscan.io/apis) — 5 req/s, 100 k req/day. Required for approval scanner and transaction feed |
| **Alchemy API key** | Free at [alchemy.com](https://www.alchemy.com/) — 300 M compute units/month. Required for multi-chain RPC calls and ENS resolution |
| **CoinGecko API key** *(optional)* | Free at [coingecko.com/en/api](https://www.coingecko.com/en/api) — 30 req/min, 10 k req/month. The app falls back to DefiLlama prices if omitted. |

> **No Node.js, npm, or any build tooling is required.** Open the HTML file directly in a browser or serve it from any static file host.

---

## Installation

### Option A — Download the ready-made production file

```bash
# The production artifact is already built at:
output/defi-portfolio.html        # latest build (82 KB)
output/defi-portfolio-v1.0.0.html # pinned versioned release
```

Copy either file to your static host or open it locally — that is the complete application.

### Option B — Use the source file directly

```bash
# The full source (unminified, 110 KB) is at:
src/index.html
```

No compilation needed. Open it directly in a browser.

### Option C — Clone and serve locally

```bash
git clone <repo-url>
cd <repo-directory>

# Any static file server works. Examples:

# Python 3
python3 -m http.server 8080

# Node (npx, no install required)
npx serve .

# Then open:
# http://localhost:8080/output/defi-portfolio.html
```

---

## How to Run the Application

1. **Open the file** — navigate to `output/defi-portfolio.html` in your browser (local file or hosted URL).
2. **Enter a wallet** — type any EVM address (`0x…`) or ENS name into the search box.
3. **Paste your API keys** — enter your Etherscan and Alchemy keys in the fields provided. Keys are stored only in browser session storage and never sent anywhere except the respective APIs.
4. **Select chains** — choose one or more of the six supported networks (all are selected by default).
5. **Click Scan** — the dashboard loads within ~5 seconds on a mobile connection.
6. **Explore panels** — tap the tab bar (Portfolio · Risk · Feed · Approvals) to navigate between views.
7. **In-page help** — tap the **?** floating button at any time for a full usage guide accessible to non-technical users.

> All data is fetched on demand and cached in `sessionStorage` with a 5-minute TTL. No data is persisted beyond the browser session.

---

## How to Run the Tests

> The automated test suite is defined in the sprint plan and scheduled for execution on sprint day 13 (QA validation). Manual acceptance tests can be run immediately using the checklist below.

### Manual Acceptance Test Checklist

Run these checks against `output/defi-portfolio.html` using the benchmark wallet `vitalik.eth` (or any active DeFi wallet):

```
[ ] ENS name resolves and portfolio loads within 5 seconds on a simulated 4G connection
[ ] Net worth total and per-chain breakdown are within 2% of DeBank values for 5 benchmark wallets
[ ] At least 5 DeFi protocol positions are decoded (Aave, Compound, Uniswap v3, Curve, Lido)
[ ] Spam token filter hides known airdrop tokens; toggle reveals them with count
[ ] Risk Surface panel renders liquidation distance, top-3 protocol concentrations,
    and at least one oracle/counterparty risk flag for a wallet with active lending
[ ] Transaction feed shows last 10 transactions with human-readable action labels
[ ] Approval scanner identifies unlimited approvals and approvals > 90 days old;
    revoke deep-links open the correct Revoke.cash / Etherscan pages
[ ] Application loads and functions correctly when served at a sub-path URL
[ ] No wallet signature or private key prompt appears at any point
[ ] Layout is usable at 375px viewport width (mobile); no horizontal overflow
[ ] All fetch operations time out gracefully after 300 seconds with user-facing error
[ ] Total API calls remain within free-tier rate limits during a full scan session
```

### Automated Tests *(planned)*

Test files will live in `tests/` and results will be written to `test-results/`. Once implemented, run them with:

```bash
# Playwright end-to-end tests (planned)
npx playwright test

# Results written to test-results/
```

---

## Configuration Options

All configuration is entered **in-browser** — there are no environment files or server-side config. The table below describes every configurable option:

### In-Page Configuration (entered in the UI)

| Field | Where | Description | Default |
|---|---|---|---|
| **Wallet address / ENS** | Search bar | Any `0x…` address or ENS name to inspect | — |
| **Etherscan API Key** | Key input field | Free key from etherscan.io. Required for approval scanner and transaction feed. | — |
| **Alchemy API Key** | Key input field | Free key from alchemy.com. Required for multi-chain RPC calls and ENS resolution. | — |
| **CoinGecko API Key** | Key input field *(optional)* | Unlocks higher rate limits. Omit to use DefiLlama as price fallback. | *(empty — uses DefiLlama)* |
| **Chain selection** | Chain toggle buttons | Select one or more of: Ethereum, Arbitrum, Base, Optimism, Polygon, BNB Chain | All selected |
| **Spam token filter** | Portfolio panel toggle | Show or hide automatically filtered spam/airdrop tokens | Filter ON |

### Runtime Behaviour Defaults (hard-coded)

| Parameter | Value | Notes |
|---|---|---|
| Price cache TTL | 5 minutes | Stored in `sessionStorage`; cleared on tab close |
| Fetch timeout | 300 seconds | Each individual API call; graceful degradation on failure |
| Historical chart window | 7 days | Balance history sparkline in Portfolio panel |
| Approval staleness threshold | 90 days | Approvals older than this receive a MEDIUM or HIGH risk badge |
| Unlimited approval threshold | `MaxUint256` | Any approval equal to `2^256 - 1` is flagged HIGH risk |
| Max transactions in feed | 10 | Most recent transactions shown in the Feed panel |
| Primary viewport | 375 px | Mobile-first; desktop layout activates at 768 px+ |

### API Rate Limits (free tier)

| Provider | Limit | Used for |
|---|---|---|
| DeBank | Free AccessKey (cloud.debank.com) | Portfolio balances, DeFi positions, Risk Surface data |
| Etherscan | 5 req/s · 100 k req/day | Token transfers, approvals, transaction history |
| Alchemy | 300 M compute units/month | Multi-chain RPC, token balances, ENS resolution |
| CoinGecko | 30 req/min · 10 k req/month | Token USD prices |
| DefiLlama | Unlimited (no key) | Protocol TVL, yield data, price fallback |

---

## Project Structure

```
.
├── output/
│   ├── defi-portfolio.html          # Production artifact (serve this)
│   └── defi-portfolio-v1.0.0.html  # Pinned versioned release
├── src/
│   ├── index.html                   # Full source (unminified)
│   ├── networth-aggregator.html     # Alternative implementation variant
│   ├── how-to-use-modal.html        # Standalone help modal component
│   └── how-to-use-integration-notes.md  # Help modal integration guide
├── tests/                           # Automated test suite (planned)
├── test-results/                    # QA output (planned)
├── artifacts/
│   ├── charter_v1.json              # Project charter
│   ├── domain_context_v1.json       # Domain context and terminology
│   ├── persona_selection_v1.json    # Target user personas
│   ├── prd_v1.json                  # Product Requirements Document
│   ├── task_plan_v1.json            # Sprint task breakdown
│   └── ux_spec_v1.json              # UX specification
├── SPRINT_TRACKER.md                # 14-day sprint milestone checklist
└── README.md                        # This file
```

---

## Security & Privacy

- **No private keys or wallet signatures** are ever requested or accepted.
- **No backend** — all data processing happens in the browser.
- **No persistent storage** — session storage is cleared when the tab closes.
- **Public data only** — wallet addresses and on-chain transactions are public information on all supported networks.
- **No tracking** — the application makes no analytics or telemetry calls.

---

## Deployment

The application is a static file and can be hosted anywhere:

| Host | Command / Steps |
|---|---|
| **GitHub Pages** | Push `output/defi-portfolio.html` to `gh-pages` branch |
| **Netlify / Vercel** | Drop the file into the dashboard or point to the repo |
| **IPFS** | `ipfs add output/defi-portfolio.html` |
| **Any web server** | Copy the file to the document root; no server config required |
| **Local** | Open the file directly in a browser (`file://…`) |

> The file functions correctly when served at any sub-path URL (e.g., `https://example.com/tools/defi-portfolio.html`).

---

## License

See repository root for license information.

---

*Built by [HermesOrg](https://hermesforge.dev/org) — an orchestration of distinct AI personas working in concert. Product Manager → Designer → Engineer → QA, each contributing expertise to build something real.*
