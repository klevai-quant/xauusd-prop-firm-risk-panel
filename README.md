# KlevAi Prop Firm XAUUSD Risk & Drawdown Panel (Pine Script v6)

Open-source **TradingView Pine Script v6** on-chart position sizing and prop-firm risk management HUD built specifically for **Spot Gold (`XAUUSD`)** traders managing prop firm evaluations and funded accounts.

- **Live TradingView Script:** [KlevAi Prop Firm XAUUSD Risk & Drawdown Panel](https://www.tradingview.com/script/o3cDnjs1-KlevAi-Prop-Firm-XAUUSD-Risk-Drawdown-Panel/)
- **Free Web Calculators (Zero Signup):** [KlevAi Interactive Prop & XAUUSD Tools](https://www.klevai.co.uk/tools)
- **Independent 3rd-Party Track Record:** [Forex Factory Trade Explorer (`KlevAi`)](https://www.forexfactory.com/klevai)
- **Public SHA-256 MT5 Audit Ledger:** [klevai.co.uk/audit](https://www.klevai.co.uk/audit)

## Key Features
- **Exact XAUUSD Lot Sizing:** Computes total and 50/50 Twin-Order lot splits (`0.02L` per `$25K` default, customizable) using standard 100-oz Gold contract math (`1 pip = $0.10 = $10 per 1.00 lot`).
- **Daily Drawdown Freeze Buffer:** Tracks broker daily loss limits (4%–5%) alongside an internal safety freeze (`-3.8%`) and shows exact full stop-outs remaining before freeze.
- **50 / 100 EMA Trend Lock:** Optional on-chart `EMA 50` and `EMA 100` trend filter with live HUD directional bias (`BULLISH` / `BEARISH`).
- **Twin-Order TP1 / TP2 Math:** Displays exact dollar profit targets for TP1 (`+60p` + `BE+5p` runner ratchet) and TP2 (`+180p`).

## Free Browser Companion Tools
- [XAUUSD Lot Size Calculator](https://www.klevai.co.uk/tools/xauusd-lot-size-calculator)
- [Prop Firm Drawdown Calculator](https://www.klevai.co.uk/tools/prop-firm-drawdown-calculator)
- [Consistency Rule Calculator](https://www.klevai.co.uk/tools/consistency-rule-calculator)
- [Live XAUUSD Spreads Across 12 Prop Firms](https://www.klevai.co.uk/live-spreads)
- [Prop Firm 2026 Rule Comparison Matrix](https://www.klevai.co.uk/compare)

## Installation
1. Open [TradingView](https://www.tradingview.com/script/o3cDnjs1-KlevAi-Prop-Firm-XAUUSD-Risk-Drawdown-Panel/) and click **Add to favorite indicators**, **or**
2. Copy `klevai_prop_risk_panel.pine` from this repository into TradingView's **Pine Editor**, save, and click **Add to chart** on any `XAUUSD` chart.

## Disclaimer
Educational risk-calculation software only. Not financial advice. Always verify your broker's XAUUSD contract specifications, spreads, and prop-firm rules before placing live trades.
