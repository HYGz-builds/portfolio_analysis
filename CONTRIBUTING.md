# Contributing to Portfolio Analyzer

Thanks for your interest in contributing! This document provides guidelines for reporting bugs, proposing features, and submitting improvements.

## Code of Conduct

Be respectful. This is a community-driven project.

## Reporting Bugs

Found a bug? Open an issue with:

1. **Title**: Clear, specific description (e.g., "TickerTome API returns 401 on certain tickers")
2. **Environment**: Python version, OS, installed versions (run `pip freeze`)
3. **Reproducible steps**: How to trigger the bug
4. **Expected behavior**: What should happen
5. **Actual behavior**: What actually happens
6. **Logs/error output**: Full error messages, stack traces

### Example:

```
Title: IndexError when congressional API returns empty results

Python: 3.11
OS: macOS Monterey
Steps to reproduce:
1. Run `python portfolio_analyzer.py --tickers UNKNOWN`
2. Observe IndexError on line 127

Expected: Graceful error message
Actual: Unhandled exception, script crashes

Error log:
...
```

## Proposing Features

Have an idea? Open an issue with:

1. **Title**: Feature name (e.g., "Add support for crypto holdings")
2. **Problem**: What problem does this solve?
3. **Solution**: How should it work?
4. **Alternatives**: Any other approaches?
5. **Example**: Show how you'd use it

### Example:

```
Title: Add support for cryptocurrency holdings

Problem: Users can't analyze crypto portfolios (only stocks)

Solution: Support ticker formats like BTC, ETH, or `BTC:USD` and fetch from CoinGecko API

Alternatives: Could use other crypto APIs (CoinMarketCap, Kraken), but CoinGecko is free + quality

Example usage:
python portfolio_analyzer.py --tickers AAPL ETH BTC
```

## Submitting Pull Requests

1. **Fork** the repository
2. **Branch**: Create a feature branch (`git checkout -b feature/my-feature`)
3. **Code**: Make your changes
4. **Test**: Ensure it works (manual testing is fine for now)
5. **Commit**: Clear commit messages (`git commit -m "Add XYZ feature"`)
6. **Push**: Push to your fork (`git push origin feature/my-feature`)
7. **PR**: Open a pull request with:
   - **Title**: Clear description
   - **Description**: What changed? Why?
   - **Testing**: How did you test it?
   - **Checklist**:
     - [ ] Code follows project style
     - [ ] Tested manually
     - [ ] No breaking changes
     - [ ] Updated README if needed

### Code Style

- Use Python 3.9+ idioms
- Meaningful variable names
- Comments for non-obvious logic
- Keep functions focused (single responsibility)

### Example PR:

```
Title: Add exponential backoff for API rate limiting

Description:
The tool currently fails if TickerTome rate limits (429 responses).
This PR adds exponential backoff with jitter to retry gracefully.

Changes:
- Added `retry_with_backoff()` function in api.py
- Applied to TickerTome API calls
- Logs retry attempts

Testing:
- Manually triggered 429 responses by rapid requests
- Verified backoff applies and retries succeed
- Confirmed no impact on normal flow

Checklist:
- [x] Code follows project style
- [x] Tested manually
- [x] No breaking changes
- [x] Updated docstring
```

## What We're Looking For

**High-priority contributions:**
1. Bug fixes
2. Improved error messages
3. Better documentation
4. API compatibility fixes
5. Performance improvements

**Medium-priority:**
- New data source support (alternative to TickerTome)
- Output format options (CSV, JSON, etc.)
- CLI improvements

**Lower-priority:**
- Niche features unless they solve a common problem
- Cosmetic changes

## Testing

While we don't have automated tests yet, please:

1. **Manual test** your changes with sample data
2. **Test edge cases** (empty portfolio, invalid tickers, API failures)
3. **Verify output** (report generates, state updates)

If you want to add automated tests, that's a **high-value contribution**—reach out first!

## Documentation

Found unclear docs? Suggest improvements:

- Update README if it's wrong or missing info
- Clarify methodology sections
- Add examples
- Fix typos

## Questions?

Open an issue with the label `question` or start a Discussion.

---

**Thank you for contributing!** Even small improvements make this tool better for everyone.
