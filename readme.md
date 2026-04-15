# Bitcoin Sentiment vs Trader Performance Analysis

## Objective
Analyze relationship between Bitcoin Fear/Greed Index and trader performance using Hyperliquid historical trading data.

## Datasets Used
- Bitcoin Fear/Greed Index Dataset
- Hyperliquid Historical Trader Data

## Methodology
1. Cleaned and aligned sentiment/trade timestamps
2. Aggregated raw trades into trader-day metrics
3. Merged daily sentiment with trading activity
4. Performed performance and behavioral analyses across sentiment regimes
5. Conducted trader segmentation and strategic inference

## Key Findings
- Traders perform strongest during Fear/Extreme Fear regimes
- Extreme Greed correlates with weaker profitability for several accounts
- Distinct trader archetypes exist (contrarian vs momentum)
- Position sizing increases during Greed, suggesting elevated risk appetite
- High fee drag materially impacts some high-frequency traders

## Strategic Recommendations
- Favor contrarian volatility strategies in fearful regimes
- Reduce exposure during euphoric/Extreme Greed conditions
- Optimize fee efficiency for active strategies

## Files
- `assignment.ipynb` → Full notebook
- `outputs/` → Generated visualizations

## Statistical Validation
A Kruskal-Wallis H-test was conducted to evaluate whether daily trader PnL differs significantly across market sentiment regimes.

Result:
- H-statistic = 7.14
- p-value = 0.1286

Interpretation:
While descriptive analysis suggests variation in profitability across sentiment regimes, the differences are not statistically significant at the 5% significance level.

This may indicate:
1. Limited sample size (only 5 traders / 166 trader-day observations)
2. High intra-group PnL variance
3. Sentiment alone may not fully explain profitability

## Limitations
- Small trader sample size (5 accounts)
- Limited trader-day observations after aggregation
- Fear/Greed index is a coarse daily sentiment proxy
- External market/volatility variables not included