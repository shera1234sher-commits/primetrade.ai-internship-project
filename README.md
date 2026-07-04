 Primetrade.ai Data Science Assignment: Trader Performance vs Market Sentiment

Candidate: gaurav sharma 
Role: Data Science/Analytics Intern

 1. Setup & How to Run
1. Clone the repository:`git clone <your-repo-link>`
2. Install dependencies: `pip install -r requirements.txt`
3. Execute the Analysis: Open `analysis.ipynb` in Jupyter Notebook/Lab and run all cells sequentially. 



 2. Methodology
Data Preparation & Alignment: Standardized Unix timestamps into granular daily formats to successfully execute an inner join between the high-frequency Hyperliquid trade logs and the daily Bitcoin Fear/Greed index. Handled string case-mismatches in the 'Side' column to ensure accurate mathematical ratios.
Feature Engineering: Aggregated transaction-level data into daily trader profiles, calculating Daily PnL, Win Rate, Average Trade Size, Trade Count, and Long/Short Ratios (implementing an epsilon `1e-9` addition to prevent zero-division errors).
Statistical Rigor: Utilized the Median for behavioral metrics (Trade Size, Trade Count) rather than the Mean. Financial volume data is heavily right-skewed; utilizing the median provided a robust measure of central tendency that was not artificially inflated by extreme outliers .
Deployed the 75th Percentile to segment 'Frequent' vs. 'Infrequent' traders, mathematically isolating the true upper-quartile power users rather than diluting the segment with average retail behavior.

3. Key Insights
1 Fear Induces High-Frequency Shorting: During "Fear" states, total trade counts explode, completely dwarfing "Greed" volume. However, the median Long/Short ratio drops to ~0.89, indicating that algorithms and retail users alike are highly reactive, rapidly scalping or hedging on the short side to manage downside risk.
3. The "Extreme Greed" Overconfidence Trap:"Extreme Greed" triggers the absolute highest average capital allocation per trade and the heaviest Long-side bias (a ratio spiking to 0.96). Traders trade less frequently here, but place highly confident, outsized directional bets.

4. Actionable Strategy Recommendations
Based on the empirical evidence, I propose the following algorithmic rules of thumb:

Strategy 1 (Liquidity Optimization during 'Fear'): Rule: Dynamically increase maker-fee rebates for the 'Frequent' (algorithmic) segment during classified 'Fear' days. 
Logic: Since 'Fear' triggers massive volume spikes as retail panics, the platform requires deep liquidity. Incentivizing the HFT/bot segment to provide liquidity during these stress periods ensures smoother execution and captures higher overall taker-fee revenue.

Strategy 2 (Dynamic Risk Caps during 'Extreme Greed'):
Rule: Automatically tighten margin requirements and enforce stricter maximum leverage limits specifically for Long positions when sentiment hits 'Extreme Greed'.
Logic: The data proves traders drastically increase their position sizes and skew heavily Long during euphoric markets. Constraining risk parameters here protects both the users from catastrophic drawdowns and the exchange from sudden, cascading liquidations when the inevitable market correction occurs.

