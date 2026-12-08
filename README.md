//@version=6
indicator("KlevAi Prop Firm XAUUSD Risk & Drawdown Panel", shorttitle="KlevAi Prop Risk", overlay=true)

acctBalance   = input.float(100000.0, "Prop Account Balance ($)", minval=5000.0, step=5000.0, group="Prop Firm Rules")
dailyLossPct  = input.float(5.0, "Broker Daily Loss Limit (%)", minval=1.0, maxval=10.0, step=0.5, group="Prop Firm Rules")
safeGuardPct  = input.float(3.8, "Internal Safety Freeze (%)", minval=0.5, maxval=8.0, step=0.1, group="Prop Firm Rules")
dailyTpPct    = input.float(0.40, "Daily Profit Target (%)", minval=0.10, maxval=5.0, step=0.05, group="Prop Firm Rules")
lotPer25k     = input.float(0.02, "Base Total Lot per $25K", minval=0.01, maxval=0.50, step=0.01, group="XAUUSD Twin-Order Sizing")
slPips        = input.float(120.0, "Hard Stop Loss (Pips, 1 pip = $0.10)", minval=10.0, maxval=500.0, step=5.0, group="XAUUSD Twin-Order Sizing")
tp1Pips       = input.float(60.0, "Twin 1 Take Profit (Pips)", minval=10.0, maxval=500.0, step=5.0, group="XAUUSD Twin-Order Sizing")
tp2Pips       = input.float(180.0, "Twin 2 Runner Target (Pips)", minval=20.0, maxval=1000.0, step=10.0, group="XAUUSD Twin-Order Sizing")
panelPos      = input.string("Top Right", "Panel Position", options=["Top Right", "Bottom Right", "Top Left", "Bottom Left"], group="Display")
showEmaLock   = input.bool(true, "Plot 50 / 100 EMA Trend Lock", group="Display")

ema50  = ta.ema(close, 50)
ema100 = ta.ema(close, 100)
plot(showEmaLock ? ema50 : na, "EMA 50", color=color.new(#00f2fe, 10), linewidth=2)
plot(showEmaLock ? ema100 : na, "EMA 100", color=color.new(#f59e0b, 10), linewidth=2)

units25k       = acctBalance / 25000.0
totalLots      = math.round(units25k * lotPer25k * 100.0) / 100.0
twinLegLots    = math.round((totalLots / 2.0) * 100.0) / 100.0
usdPerPipTot   = totalLots * 10.0
slRiskUsd      = usdPerPipTot * slPips
slRiskPct      = (slRiskUsd / acctBalance) * 100.0
tp1ProfitUsd   = (twinLegLots * 10.0) * tp1Pips
tp2ProfitUsd   = (twinLegLots * 10.0) * tp2Pips
dailyMaxUsd    = acctBalance * (dailyLossPct / 100.0)
safeFreezeUsd  = acctBalance * (safeGuardPct / 100.0)
dailyTpUsd     = acctBalance * (dailyTpPct / 100.0)
lossesToFreeze = slRiskUsd > 0 ? math.floor(safeFreezeUsd / slRiskUsd) : 0
trendBias      = ema50 > ema100 ? "BULLISH (50 > 100)" : ema50 < ema100 ? "BEARISH (50 < 100)" : "NEUTRAL"
trendCol       = ema50 > ema100 ? color.new(#10b981, 0) : ema50 < ema100 ? color.new(#ef4444, 0) : color.new(#94a3b8, 0)

tPos = panelPos == "Top Right" ? position.top_right :
       panelPos == "Bottom Right" ? position.bottom_right :
       panelPos == "Top Left" ? position.top_left : position.bottom_left

var table riskTbl = table.new(tPos, 2, 10, bgcolor=color.new(#090d16, 8), border_color=color.new(#00f2fe, 55), border_width=1)

if barstate.islast
    table.cell(riskTbl, 0, 0, "KLEVAI PROP RISK PANEL", text_color=#00f2fe, text_size=size.small, bgcolor=color.new(#0f172a, 0))
    table.cell(riskTbl, 1, 0, "$" + str.tostring(acctBalance, "#,###"), text_color=color.white, text_size=size.small, bgcolor=color.new(#0f172a, 0))
    table.cell(riskTbl, 0, 1, "EMA Trend Lock", text_color=#94a3b8, text_size=size.small)
    table.cell(riskTbl, 1, 1, trendBias, text_color=trendCol, text_size=size.small)
    table.cell(riskTbl, 0, 2, "Twin-Order Split", text_color=#94a3b8, text_size=size.small)
    table.cell(riskTbl, 1, 2, str.tostring(twinLegLots, "0.00") + "L + " + str.tostring(twinLegLots, "0.00") + "L (" + str.tostring(totalLots, "0.00") + "L)", text_color=color.white, text_size=size.small)
    table.cell(riskTbl, 0, 3, "Hard SL Risk (" + str.tostring(slPips, "#") + "p)", text_color=#94a3b8, text_size=size.small)
    table.cell(riskTbl, 1, 3, "-$" + str.tostring(slRiskUsd, "#,##0.00") + " (" + str.tostring(slRiskPct, "0.000") + "%)", text_color=#f87171, text_size=size.small)
    table.cell(riskTbl, 0, 4, "TP1 (" + str.tostring(tp1Pips, "#") + "p) / TP2 (" + str.tostring(tp2Pips, "#") + "p)", text_color=#94a3b8, text_size=size.small)
    table.cell(riskTbl, 1, 4, "+$" + str.tostring(tp1ProfitUsd, "#,##0") + " / +$" + str.tostring(tp2ProfitUsd, "#,##0"), text_color=#34d399, text_size=size.small)
    table.cell(riskTbl, 0, 5, "Daily Profit Target", text_color=#94a3b8, text_size=size.small)
    table.cell(riskTbl, 1, 5, "+$" + str.tostring(dailyTpUsd, "#,##0.00") + " (+" + str.tostring(dailyTpPct, "0.00") + "%)", text_color=#fbbf24, text_size=size.small)
    table.cell(riskTbl, 0, 6, "Safety Freeze (-" + str.tostring(safeGuardPct, "0.0") + "%)", text_color=#94a3b8, text_size=size.small)
    table.cell(riskTbl, 1, 6, "-$" + str.tostring(safeFreezeUsd, "#,##0") + " (vs -$" + str.tostring(dailyMaxUsd, "#,##0") + ")", text_color=#f87171, text_size=size.small)
    table.cell(riskTbl, 0, 7, "SL Losses to Freeze", text_color=#94a3b8, text_size=size.small)
    table.cell(riskTbl, 1, 7, str.tostring(lossesToFreeze) + " full SL hits", text_color=#00f2fe, text_size=size.small)
    table.cell(riskTbl, 0, 8, "Runner BE Trigger", text_color=#94a3b8, text_size=size.small)
    table.cell(riskTbl, 1, 8, "+60p -> BE+5p Lock", text_color=#34d399, text_size=size.small)
    table.cell(riskTbl, 0, 9, "Risk Model", text_color=#64748b, text_size=size.tiny)
    table.cell(riskTbl, 1, 9, "KlevAi Prop Desk", text_color=#00f2fe, text_size=size.tiny)
