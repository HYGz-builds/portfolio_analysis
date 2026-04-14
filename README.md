# Portfolio Analyzer: Institutional + Congressional Signal Fusion

A Python tool that combines institutional quality analysis (via TickerTome API) with congressional insider trading data to rank portfolio holdings and identify high-conviction buy candidates.

## Overview

This tool runs dual-signal analysis on your stock portfolio:

1. **Institutional Signal**: Quality scores and valuation grades (via TickerTome)
2. **Congressional Signal**: Insider buying activity from House & Senate stock watcher APIs

Both signals are weighted equally (50/50) to produce a combined score that ranks holdings and surfaces new opportunities.

## Why This Works

- **Congressional insider buying is real data**: Members have informational advantages and must disclose trades
- **Institutional metrics are quantifiable**: Quality scores + valuation grades provide mathematical rigor
- **Dual-signal reduces noise**: Either metric alone can mislead; together they provide high-conviction signals

## Features

✅ Ranks current holdings by combined institutional + congressional score  
✅ Identifies holdings to review/sell based on weak signals  
✅ Discovers new buy candidates (5+ congressional buys + strong institutional metrics)  
✅ Generates detailed reports with scoring methodology  
✅ Maintains state between runs for trend analysis  
✅ Graceful API degradation (if one source fails, continues with the other)

## Quick Start

### 1. Clone & Setup

```bash
git clone https://github.com/yourusername/portfolio-analyzer.git
cd portfolio-analyzer
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure

Copy the template config:
```bash
cp config.example.json config.json
```

Edit `config.json` with your TickerTome API key and portfolio tickers:
```json
{
  "api_keys": {
    "tickertome": "YOUR_API_KEY_HERE"
  },
  "default_portfolio": ["AAPL", "MSFT", "NVDA", "SPY"],
  "refresh_frequency_hours": 24,
  "congressional_lookback_days": 90
}
```

### 3. Run

Analyze your default portfolio:
```bash
python portfolio_analyzer.py
```

Analyze specific tickers:
```bash
python portfolio_analyzer.py --tickers AAPL MSFT TSLA
```

## Output

Generates a markdown report with:
- **Executive Summary**: Top hold, top new buy, top exit candidate
- **Ranked Holdings**: All current positions scored and ranked
- **Detailed Analysis**: Per-ticker breakdown with institutional + congressional context
- **New Recommendations**: Highest-conviction buy candidates (score ≥ 50)
- **Congressional Activity Table**: Full 90-day insider buying history
- **Methodology**: Complete scoring algorithm explanation

## Configuration

### `config.json`

```json
{
  "api_keys": {
    "tickertome": "your_api_key_here"
  },
  "default_portfolio": ["AAPL", "MSFT", "NVDA", "BRK.B", "JPM"],
  "refresh_frequency_hours": 24,
  "congressional_lookback_days": 90
}
```

**Fields:**
- `api_keys.tickertome`: Your TickerTome API key (get one at https://www.tickertome.net)
- `default_portfolio`: List of tickers to analyze by default
- `refresh_frequency_hours`: How often to refresh API data (used internally)
- `congressional_lookback_days`: How far back to look for insider trades (90 days recommended)

### `state.json` (Auto-Generated)

Maintains state between runs for trend analysis:
```json
{
  "last_run_timestamp": "2026-04-14T19:06:09Z",
  "portfolio_tickers": ["AAPL", "MSFT"],
  "previous_scores": {
    "AAPL": {
      "tt_score": 85,
      "congress_score": 50,
      "combined": 67.5,
      "signal": "BUY"
    }
  }
}
```

## Scoring Methodology

### TickerTome Score (TT_SCORE): 0-100

Combines quality score with valuation assessment:

```
base = quality_score (from API, 0-100)

valuation_bonus:
  STRONG BUY → +20
  UNDERVALUED → +10
  FAIR VALUE → 0
  OVERVALUED → -15
  STRONG SELL → -25

grade_modifier:
  A → +10
  B → +5
  C → 0
  D → -5
  F → -10

TT_SCORE = clamp(base + valuation_bonus + grade_modifier, 0, 100)
```

### Congressional Score (CONGRESS_SCORE): 0-100

Based on insider buying activity:

```
buy_count_90d = House buys + Senate buys in last 90 days
CONGRESS_SCORE = min(buy_count_90d × 10, 100)

Example: 8 buys → 80 score, 10+ buys → 100 score (capped)
```

### Combined Score: 0-100

Equal weighting of both signals:

```
COMBINED = (TT_SCORE × 0.5) + (CONGRESS_SCORE × 0.5)
```

### Signal Labels

- **80-100**: STRONG BUY — High conviction
- **65-79**: BUY — Solid opportunity
- **50-64**: WATCH — Monitoring conditions
- **35-49**: HOLD — Continue holding, not attractive for new entry
- **0-34**: REVIEW/SELL — Poor risk/reward, consider exit

## API Requirements

### TickerTome

Provides institutional quality analysis.

```
GET https://www.tickertome.net/api/analyze/{ticker}
Headers:
  Authorization: Bearer {api_key}

Response:
{
  "ticker": "AAPL",
  "quality_score": 85,
  "valuation_label": "FAIR VALUE",
  "valuation_grade": "B"
}
```

**Get an API key**: https://www.tickertome.net/api

### Congressional Stock Watcher APIs

Public data on insider trades.

```
GET https://housestockwatcher.com/api
GET https://senatestockwatcher.com/api

Responses:
[
  {
    "ticker": "AAPL",
    "representative": "Name",
    "transaction_date": "2026-04-10",
    "transaction_type": "buy",
    ...
  }
]
```

These APIs are public and free.

## Usage Examples

### Example 1: Analyze Default Portfolio

```bash
$ python portfolio_analyzer.py

Loading config from config.json...
Fetching congressional data (90-day lookback)...
Analyzing AAPL via TickerTome...
Analyzing MSFT via TickerTome...
Analyzing NVDA via TickerTome...
Identifying new buy candidates...

✓ Report saved: output/portfolio-analysis-2026-04-14.md
✓ State updated: state.json
✓ 3 holdings analyzed, 2 new recommendations identified
```

### Example 2: Custom Tickers

```bash
$ python portfolio_analyzer.py --tickers TSLA COIN AFRM

Analyzing TSLA via TickerTome...
Analyzing COIN via TickerTome...
Analyzing AFRM via TickerTome...

✓ Report saved: output/portfolio-analysis-2026-04-14-custom.md
```

### Example 3: Weekly Automated Run

Add to crontab:
```bash
0 9 * * 1 cd /path/to/portfolio-analyzer && python portfolio_analyzer.py
```

This runs every Monday at 9am and generates a fresh report.

## Report Example

```
# Portfolio Analysis — 2026-04-14

**Last Run**: 2026-04-14 at 19:06 UTC

## Executive Summary

- **Top Hold**: PANW — 58.5/100 (WATCH) — Strong institutional backing with emerging congressional interest
- **Top New Buy**: [TICKER] — 72/100 (BUY) — High institutional score + 6 congressional buys in 90 days
- **Top Exit Candidate**: VNQ — 25/100 (REVIEW/SELL) — Weak on both institutional and congressional signals

## Ranked Holdings

| Ticker | TT Score | Congress Score | Combined | Signal | Valuation | Grade |
|--------|----------|---|---|---|---|---|
| PANW | 87 | 30 | 58.5 | WATCH | FAIR VALUE | B |
| VUG | 83 | 0 | 41.5 | HOLD | UNDERVALUED | B |
| BND | 81 | 0 | 40.5 | HOLD | FAIR VALUE | B |
| VNQ | 50 | 0 | 25 | REVIEW/SELL | OVERVALUED | D |

[... detailed ticker analysis ...]
```

## Error Handling

### If TickerTome API is down:
- Falls back to congressional data only
- Reports show Congress scores but TT_SCORE = N/A
- Continues normally

### If Congressional APIs are down:
- Analyzes current portfolio via TickerTome only
- Skips "New Recommendations" section
- Continues normally

### If ticker not found:
- Logs warning and skips that ticker
- Continues with remaining tickers
- Documents issues in report footer

## Limitations & Disclaimers

1. **This is not financial advice.** Use as a research tool only.
2. **Congressional data lags by 1-3 days.** Trades must be disclosed but not immediately.
3. **Survivorship bias is real.** Congress tends to buy winners.
4. **APIs can go down.** The tool handles gracefully, but you should verify data independently.
5. **TickerTome scoring is proprietary.** Understand their methodology before relying on scores.
6. **Insider buying ≠ guarantee.** Context matters (portfolio rebalancing vs. conviction).

## Contributing

Found a bug? Have an idea? Issues and PRs welcome!

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT License — see [LICENSE](LICENSE) for details.

## Authors

Built by [GitHub Username] — insights welcome at [email/Twitter/LinkedIn]

## Acknowledgments

- **TickerTome**: Institutional analysis API
- **House Stock Watcher**: Congressional trading data
- **Senate Stock Watcher**: Congressional trading data
- Value investing community for methodology feedback

---

## FAQ

**Q: Is this affiliated with TickerTome?**  
A: No. This is a standalone tool that uses their API. I have no financial relationship with them.

**Q: Can I use other data sources?**  
A: Absolutely. The scoring methodology is portable—substitute any institutional quality source.

**Q: How often should I run this?**  
A: Weekly is reasonable (congressional data updates weekly). Daily is overkill.

**Q: Will this make me rich?**  
A: No. It's a research tool to reduce analysis overhead. You still need domain knowledge.

**Q: Can I contribute improvements?**  
A: Yes! See CONTRIBUTING.md.

---

**Questions?** Open an issue or start a discussion in the Discussions tab.
