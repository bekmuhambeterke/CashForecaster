# CashForecaster.ai

![SynergyX Hackathon 2025](https://img.shields.io/badge/SynergyX-Hackathon%202025-3b82f6)
![FinTech Track](https://img.shields.io/badge/Track-FinTech-10b981)
![Live Demo](https://img.shields.io/badge/Demo-Live-ef4444)

**CashForecaster.ai** is an AI-powered predictive liquidity management system built for fintech companies and neobanks. It forecasts cash flow 14 days ahead, detects liquidity gaps before they happen, accounts for clearing delays and bank holidays, and recommends automated treasury actions—so teams move from reactive firefighting to real-time, data-driven decisions.

---

## The Problem

Treasury teams at high-growth fintechs face structural liquidity pain:

- **$15M+ idle reserves** — On average, companies hold ~$15M in excess reserves “just in case,” locking capital that could earn yield or fund growth.
- **2–3 day SWIFT delays** — International rails keep millions in transit, invisible to same-day balance views.
- **Reactive forecasting** — Spreadsheets and daily snapshots miss gaps until overdraft fees or failed settlements hit.
- **Manual rebalancing** — Internal transfers across entities and currencies take hours of coordination per week.
- **Partner settlement risk** — Merchant payouts, cashback, and acquirer settlements fail when coverage isn’t modeled against real clearing calendars.

---

## Our Solution

CashForecaster.ai delivers seven outcomes aligned with modern treasury needs:

1. **Reduce overdraft costs** — Early warnings 3–5 days before reserve breaches.
2. **Reduce frozen liquidity** — Reserve optimizer quantifies capital trapped above dynamic minimums.
3. **Increase forecast accuracy** — 14-day probabilistic bands (upper/lower) per account and rail.
4. **Automate treasury operations** — One-click rebalancing recommendations with fees and risk days eliminated.
5. **Increase payment infrastructure resilience** — Rail-specific clearing delays (SEPA, SWIFT, Card) in every projection.
6. **Improve capital efficiency** — Excess-capital alerts with overnight yield scenarios.
7. **Ensure settlement stability** — Partner obligations checked against forecasted coverage ratios.

---

## How It Works

1. **📥 Ingest** — Multi-account balances, daily inflows/outflows, rails, holidays, and scheduled obligations.
2. **🔮 Forecast** — `forecastBalance()` projects 14 days with variance, Friday spikes, month-end payout cycles, and holiday carry-forward.
3. **⚡ Act** — Alerts, rebalancing, reserve optimization, and obligation coverage drive the live dashboard.

---

## Core Features

| Function | Purpose |
|----------|---------|
| `forecastBalance(account, days)` | 14-day balance projection with clearing delay, holidays, and confidence bands |
| `generateAlerts(accounts)` | CRITICAL / WARNING / EXCESS alerts from forecast vs. minimum reserve |
| `generateRebalancing(alerts)` | Transfer recommendation from excess to critical accounts |
| `optimizeReserves(accounts)` | Compares frozen reserves to dynamic minimums and computes savings |
| `checkObligations(obligations, accounts)` | COVERED vs. AT_RISK status for partner settlements |

---

## Tech Stack

- **HTML5** — Semantic structure, accessible layout
- **CSS3** — Fintech dark theme, responsive grid, animations
- **Vanilla JavaScript** — No frameworks; all logic in-browser
- **SVG Charts** — Pure JS-drawn forecast visualization
- **GitHub Pages** — Zero-build static hosting

---

## Live Demo

Deploy the `cashforecaster-ai` folder to GitHub Pages:

**https://[username].github.io/cashforecaster-ai**

Open locally: double-click `index.html` in this folder.

Click **🔄 Run New Forecast** to re-run all algorithms with fresh variance—every KPI, chart, and table updates from live computation.

---

## Team

| Role | Focus |
|------|--------|
| **PM** | Product vision, hackathon narrative, stakeholder outcomes |
| **Analyst** | Liquidity model, obligations, reserve assumptions |
| **Designer** | Fintech UI system, alert hierarchy, data visualization |
| **Developer** | Forecast engine, SVG chart, dashboard integration |
| **Developer** | Alerts, rebalancing, obligations, GitHub Pages deploy |

---

## Hackathon

**SynergyX Hackathon 2025** · **FinTech Track** · **Astana 2025**

Built to demonstrate predictive treasury for neobanks and payment companies solving the **$15M+ frozen capital** problem worldwide.

---

## Quick Start

```bash
# Clone or copy this folder, then open:
cashforecaster-ai/index.html
```

No `npm install`, no build step. Only external dependency: [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts.

---

## License

MIT — hackathon submission, 2025.
