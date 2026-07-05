# PRAI Institutional Edition

PRAI Institutional Edition is a modular TradingView Pine Script project for building a non-repainting, explainable reversal trading system with indicator, dashboard, alerts, and strategy backtesting.

## Modules

- Foundation
- Trend Engine
- Structure Engine
- Liquidity Engine
- Momentum Engine
- Volume Engine
- Volatility Engine
- Price Action Engine
- Confidence Engine
- Dashboard
- Indicator
- Strategy

## Design principles

- No repainting
- No lookahead
- Confirmed-bar signals only
- Explainable scoring
- Separate indicator and strategy codepaths using a shared signal architecture
- Profile-based configuration for Scalping, Intraday, Swing, Positional, and Investment

## Repository structure

```text
prai-institutional-edition/
├── README.md
├── CHANGELOG.md
├── docs/
├── src/
└── test/
```

## Suggested Git workflow

```bash
git init
git add .
git commit -m "Initial scaffold for PRAI Institutional Edition"
git branch -M main
git remote add origin <your-github-repo-url>
git push -u origin main
```

## Next implementation order

1. Foundation and shared inputs
2. Trend engine
3. Structure and liquidity engine
4. Momentum, volume, and volatility engines
5. Confidence engine and grading
6. Dashboard and alerts
7. Indicator assembly
8. Strategy assembly and backtesting helpers
