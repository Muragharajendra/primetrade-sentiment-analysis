# PrimeTrade Sentiment Analysis

## 1) Objective
Analyze how market sentiment (Fear/Greed) influences trader behavior and trading outcomes, then translate findings into practical risk and execution rules suitable for a trading desk.

## 2) Data Cleaning Steps
- Standardized source files into:
  - `data/sentiment.csv`
  - `data/trader_data.csv`
- Removed duplicate trade rows.
- Converted timestamps to datetime and extracted trade-level `date`.
- Converted sentiment `Date` to daily date format for exact alignment.
- Normalized numeric fields (`closedPnL`, `size`, `execution_price`, `start_position`, `fee`).
- Standardized casing for categorical fields (`account`, `side`, `Classification`).
- Merged datasets on date (inner join) so each trade is mapped to that day's sentiment regime.

Note: The raw trade dataset does not include an explicit leverage column. A leverage proxy is engineered as:
`size / (abs(start_position) * execution_price)`, then clipped at 1st/99th percentiles to reduce extreme distortion.

## 3) Methodology
- **Data prep and alignment**: harmonized schema and joined sentiment with trades by date.
- **Core metrics**:
  - Daily PnL per trader
  - Win rate
  - Trade frequency
  - Average trade size
  - Leverage (proxy) distribution
  - Long/Short ratio
- **Core analysis**:
  - PnL distribution and mean by sentiment class
  - Behavioral shifts (leverage, size, win rate) by sentiment
- **Segmentation**:
  - High vs Low leverage (median split via `qcut`)
  - Frequent vs Infrequent traders (top 30% trade counts)
  - Consistent vs Inconsistent (PnL std median split)
- **Bonus modeling**:
  - Logistic regression to predict profitable trade bucket
  - KMeans clustering of trader profiles

## 4) Key Insights
- High-leverage traders show **1.18x larger average loss size in Fear vs Greed** regimes, indicating elevated downside sensitivity when sentiment deteriorates.
- Fear regimes are only slightly more volatile than Greed in this sample (**PnL std ratio: 1.01x**), so risk control should focus more on exposure concentration than broad volatility timing.
- Trader quality segmentation is meaningful: **Frequent traders win more often (41.66%) than infrequent traders (39.54%)**, and **consistent traders also outperform inconsistent traders on win rate (41.92% vs 39.84%)**.

## 5) Strategy Recommendations
- **Fear Regime Risk Brake**: reduce target leverage by ~30% for high-leverage traders on Fear/Extreme Fear days.
- **Selective Greed Scaling**: increase activity only for traders who are both frequent and consistent during Greed/Extreme Greed.
- **Consistency-Weighted Sizing**: cap position size for inconsistent traders when sentiment turns negative.

## 6) How to Run
1. Create and activate virtual environment:
```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn plotly
```

3. Open the notebook:
- `notebooks/analysis.ipynb`

4. Run all cells to reproduce outputs:
- Charts saved to `outputs/charts/`
- Tables saved to `outputs/tables/`

## Project Structure
```text
primetrade-sentiment-analysis/
├── data/
│   ├── sentiment.csv
│   └── trader_data.csv
├── notebooks/
│   └── analysis.ipynb
├── outputs/
│   ├── charts/
│   └── tables/
└── README.md
```
# primetrade-sentiment-analysis
