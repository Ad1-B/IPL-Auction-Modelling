# IPL Auction Valuation Analysis
This project explores the relationship between a cricket player's performance statistics and their market value in the Indian Premier League (IPL) auction. Using data from the 2025 IPL mega auction, the project employs web scraping, exploratory data analysis (EDA), and machine learning to identify the key drivers behind multi-million dollar player valuations.
## Features
- **Web Scraping:** Automated data collection of player statistics (Runs, Average, Strike Rate, etc.) from sports platforms using . `BeautifulSoup`
- **Data Integration:** Merging performance metrics with historical and current auction price data.
- **Exploratory Data Analysis:** Visualization of correlations between player age, performance, and financial value using `Seaborn` and `Matplotlib`.
- **Predictive Modeling:** Implementation of **Ridge Regression** to estimate player valuations while preventing over-fitting.
- **Iterative Analysis:** Comparative modeling between batsmen and bowlers to determine which categories are more "predictable" based on raw data.

## Project Structure
```
IPLAuction/
├── data/               # Raw and processed datasets
├── models/             # Saved machine learning models
├── sample.ipynb        # Main Jupyter notebook containing the analysis pipeline
├── requirements.txt    # Python dependencies
└── README.md           # Project documentation
```

## Insights from the Analysis

- **The Power of Reputation:** Statistical analysis suggests that a player's previous auction price is often a stronger predictor of their future value than their immediate past season's performance.
- **Age as a Metric:** For bowlers, age serves as a significant identifier of value, reflecting the premium placed on experience in high-pressure T20 environments.
- **Statistical Bias:** The model indicates that performance stats alone (like Strike Rate or Average) do not fully account for auction volatility, which is often influenced by brand value and specific team needs.


## Models

- **Model 1:** Basic Batsmen analysis using scraped data.
- **Model 2:** Enhanced Batsmen analysis using a larger dataset including historical prices.
- **Model 3:** Detailed Bowler analysis incorporating age and cross-validation.