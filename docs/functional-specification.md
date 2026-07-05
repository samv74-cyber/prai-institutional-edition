# Functional Specification

## Goal
Build a modular Pine Script suite for reversal-zone identification rather than exact top-bottom prediction.

## Deliverables
- Indicator version for live chart analysis
- Strategy version for backtesting
- Dashboard with confidence and regime summary
- Alerts for buy/sell and regime or momentum changes
- Preset profiles for different trading styles

## Core rules
- No repainting
- No future-bar access
- No lookahead bias
- Signals only on confirmed bars
- Shared signal logic between indicator and strategy versions

## Engine plan
1. Trend engine: EMA alignment, slope, ADX, SuperTrend
2. Structure engine: swing points, BOS, CHOCH
3. Liquidity engine: sweeps and rejection context
4. Momentum engine: RSI, Fisher, TSI
5. Volume engine: RVOL, OBV, spike context
6. Volatility engine: ATR, Bollinger state
7. Price action engine: high-value reversal candles
8. Confidence engine: weighted or evidence-based score
9. Dashboard: regime, confidence, grade, HTF alignment
10. Strategy: entries, exits, TP, SL, metrics
