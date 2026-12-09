# Sentiment Price Prediction Agent (HKEX + KRX)

Python pipeline that combines price data, news sentiment and (where available) social-forum sentiment to forecast the next-day (n+1) price for 10 assets: 5 on HKEX and 5 on KRX.

## Assets
- **HKEX:** Tencent (0700.HK), Alibaba (9988.HK), Meituan (3690.HK), Xiaomi (1810.HK), SMIC (0981.HK)
- **KRX:** Samsung Electronics (005930.KS), SK Hynix (000660.KS), NAVER (035420.KS), Kakao (035720.KS), Hyundai Motor (005380.KS)

## Pipeline
1. **Prices:** 2 years of daily OHLCV from the Yahoo Finance chart API (UTC-aligned).
2. **News:** 5 recent articles per ticker (last 10 days) from the Exa search API, scored with a multilingual keyword lexicon (English, Chinese, Korean) using word-boundary matching.
3. **Social:** Apify actors were used to attempt scraping of forum posts (see "Limitations").
4. **Features per ticker:** price, support/resistance (20-day low/high), sentiment score, direction, position.
5. **Model:** Ridge regression on lagged price features (1-day return, 5-day volatility, 3-day momentum) predicting the next-day return. Validation is walk-forward (`TimeSeriesSplit`, 5 splits), so there is no look-ahead. It is compared against a naive baseline ("always predict up").
6. **Report:** `sentiment_report.html` has a chart and a table per exchange, sorted by social mentions and sentiment score.

## Tools and IDs (for reproduction)
- Apify actors: `apify~cheerio-scraper`, `apify~website-content-crawler`
- Exa endpoint: `https://api.exa.ai/search`
- Secrets are read from Kaggle secrets: `APIFY_TOKEN`, `EXA_API_KEY` (not committed to this repo)

## Results
Directional accuracy of the model is about 45-55% per ticker and is statistically indistinguishable from the naive baseline in most cases. Predicted n+1 moves are small (about -0.3% to +0.6%). This is expected for next-day prediction on a short feature set.

## Limitations (please read)
- **Social sources returned no usable data.** I attempted LIHKG, AAStocks, Naver Finance
