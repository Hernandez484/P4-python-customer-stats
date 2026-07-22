# Customer Personality Analysis: Identifying High-Value Customers

Statistical analysis of 2,240 retail customers, examining what actually distinguishes high-value customers from the rest — and testing the common assumption that "high-value" simply means "buys often."

## Key Findings

- **Income is the strongest single driver of spending** (r = 0.82), but it's not the whole story.
- **Household composition is nearly as strong a signal.** Customers with more children at home spend significantly less (r = -0.50), independent of income.
- **The most actionable finding: high-value customers don't shop more often — they spend more per visit.** Average spend per purchase roughly doubles at every value tier ($6.70 → $16.80 → $35.20 → $71.80), while purchase frequency plateaus after the second tier.

![Purchase frequency vs. spend per purchase, by customer segment](segment_comparison.png)

- **Recency of last purchase is unrelated to customer value** (r ≤ 0.03 with every other variable) — it can't be used as a shortcut for identifying high-value customers.

## Business Recommendations

1. Prioritize income-based targeting for premium product campaigns (wine, gourmet, gold products).
2. Don't treat customers with children as simply "low value" — design family-oriented offers instead.
3. Focus retention efforts for top customers on premium upselling and larger basket incentives, not frequency-based discounts.
4. Pair loyalty programs with income- and family-aware targeting; customer tenure alone is a weak predictor of value.
5. Run re-engagement campaigns across all value segments equally — recency isn't a useful proxy for customer value.

## Methodology

- **Data cleaning:** resolved missing values, inconsistent categorical labels, and statistical outliers (IQR-based)
- **Feature engineering:** derived Age, Total_Spending, Total_Purchases, Total_Children, and Customer_Tenure from raw transaction data
- **Descriptive statistics:** mean, median, mode, and standard deviation across key variables
- **Correlation analysis:** heatmap and scatter plot across seven customer variables
- **Customer segmentation:** quartile-based value tiers (Low / Mid-Low / Mid-High / High), profiled across six variables

Full analysis, code, and business narrative: [`customer_analysis.ipynb`](customer_analysis.ipynb)

## Dataset

[Customer Personality Analysis](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis) — 2,240 customers, sourced from Kaggle (originally compiled by Dr. Omar Romero-Hernandez).

## Tools

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## Repository Structure

```
├── customer_analysis.ipynb   # Full analysis with business narrative
├── marketing_campaign.csv    # Source dataset
├── segment_comparison.png    # Key chart, referenced above
├── requirements.txt          # Python dependencies
└── README.md
```

## Running This Analysis

```bash
pip install -r requirements.txt
jupyter notebook customer_analysis.ipynb
```
