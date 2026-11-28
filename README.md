# S&P 500 Moving Averages and Crash-Day Detection

Exploratory analysis of S&P 500 daily closing prices (2019 to 2024): trend smoothing with moving averages and flagging large one-day drops.

## Question
What do the 7-day and 30-day trends look like, and how often does the index fall more than 2% in a single day?

## Data
- S&P 500 index (`^GSPC`) daily closing prices from Yahoo Finance via `yfinance`, 2019-01-01 to 2024-12-31

## Method
1. Download daily closing prices with `yfinance`.
2. Compute 7-day and 30-day moving averages.
3. Compute daily percentage change and flag **crash days** where the change is below -2%.
4. Plot price with both averages and mark crash days in red.
5. Export the cleaned data to `market_analysis.csv` for a Power BI dashboard.

## Repository contents
- `stockmarketanalysis.ipynb`: the analysis notebook

## Next steps
- Count and summarise crash days by year (for example 2020 versus other years)
- Add volatility measures (rolling standard deviation)
- Add the Power BI dashboard file and a screenshot

## Related
A price-prediction experiment on the same data: [stock-market-ai-analysis](https://github.com/sreyalakshmimk3-asw/stock-market-ai-analysis)

## How to run
```bash
pip install pandas numpy matplotlib yfinance
jupyter notebook stockmarketanalysis.ipynb
```

## Disclaimer
Educational project. Not financial advice.

## Author
Sreyalakshmi M K, M.Sc. Applied Statistics & Data Analytics, Amrita School of Arts and Sciences, Kochi
