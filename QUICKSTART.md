# Quick Start (5 Minutes)

## 1. Clone & Install

```bash
git clone https://github.com/yourusername/portfolio-analyzer.git
cd portfolio-analyzer
python3 -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## 2. Get a TickerTome API Key

1. Go to https://www.tickertome.net/api
2. Sign up (free tier available)
3. Copy your API key

## 3. Configure

```bash
cp config.example.json config.json
```

Edit `config.json`:
```json
{
  "api_keys": {
    "tickertome": "PASTE_YOUR_KEY_HERE"
  },
  "default_portfolio": ["AAPL", "MSFT", "NVDA", "SPY"]
}
```

## 4. Run

```bash
python portfolio_analyzer.py
```

Output: `output/portfolio-analysis-2026-04-14.md`

## 5. Read the Report

Open the generated report in your markdown editor. It shows:
- Holdings ranked by institutional + congressional signals
- New buy candidates
- Exit recommendations

---

## Common Tasks

**Analyze different tickers:**
```bash
python portfolio_analyzer.py --tickers TSLA COIN AFRM
```

**Run weekly (macOS/Linux):**
```bash
0 9 * * 1 cd /path/to/portfolio-analyzer && python portfolio_analyzer.py
```

Add to crontab: `crontab -e` then paste above.

---

## Troubleshooting

**"API key invalid"**
- Check your key in `config.json` matches TickerTome
- Ensure no extra spaces or quotes

**"House Stock Watcher API unavailable"**
- Congressional data sources can be down
- Tool continues with TickerTome analysis alone
- Try again in 5 minutes

**"No recommendations found"**
- Congressional insider activity varies
- Run again next week; new candidates may appear

---

**Next:** Read [README.md](README.md) for full documentation.
