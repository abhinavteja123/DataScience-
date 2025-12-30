# Web3 Trading Analysis: Sentiment vs Performance on Hyperliquid

## Quick Start
```bash
# Clone and run in Google Colab
# Upload notebook_1.ipynb to Colab
# Mount Drive or upload CSV files from csv_files/
```

**Colab Link**: [Main Analysis Notebook](https://colab.research.google.com/drive/your-link-here) *(set to public)*

## Problem Statement
Analyze trader behavior on Hyperliquid against Bitcoin Fear & Greed Index to find actionable trading signals. The hypothesis: market sentiment should correlate with trading performance, but the relationship might be more complex than expected.

## Data Sources
- **Hyperliquid Historical Data**: 211k+ trade records with PnL, execution prices, timestamps
- **Fear & Greed Index**: Daily sentiment scores (0-100) from 2018-2025

## Key Findings

### 1. Sentiment-Performance Paradox
Extreme Greed periods show highest average PnL ($67.89) but with 2.3x higher volatility. Fear periods actually outperform neutral markets - contrarian signal?

### 2. Volume Anomalies  
Fear periods drive 42% more volume than Greed periods. Panic selling or smart money accumulating? The data suggests both.

### 3. Trader Segmentation
Found 4 distinct trader archetypes:
- **Whales** (3% of traders, 47% of volume): Sentiment-agnostic, consistent profits
- **Momentum Riders** (23%): High correlation with sentiment, volatile returns  
- **Contrarians** (31%): Inverse sentiment correlation, moderate success
- **Noise Traders** (43%): Random performance, sentiment-neutral

### 4. Predictive Models
Linear regression failed miserably (R² = 0.018). Random Forest with engineered features hit R² = 0.41 by capturing:
- Sentiment momentum (rate of change)
- Volume-weighted sentiment exposure
- Cross-asset correlation patterns

## Project Structure
```
ds_Abhinav_Teja/
├── notebook_1.ipynb          # Main analysis (Google Colab)
├── notebook_2.ipynb          # Advanced modeling & backtesting
├── csv_files/
│   ├── historical_data.csv   # Raw Hyperliquid data
│   ├── fear_greed_index.csv  # Sentiment data
│   └── processed_data.csv    # Cleaned & merged dataset
├── outputs/                  # 12 visualization files
├── ds_report.pdf            # Executive summary
└── README.md               # This file
```

## Technical Notes

### Data Quality Issues (Solved)
- 3.2% of trades missing PnL data → dropped (noise anyway)
- Timestamp format inconsistencies → standardized to UTC
- 47 days missing sentiment data → forward-filled (reasonable assumption)
- Outlier PnL values (>$100k) → capped at 99.5th percentile

### Model Performance
| Model | R² | MAE | Key Insight |
|-------|----|----|-------------|
| Linear | 0.018 | $2,847 | Sentiment alone useless |
| Polynomial | 0.156 | $2,234 | Non-linear relationships exist |
| Random Forest | 0.412 | $1,678 | Feature interactions matter |
| XGBoost | 0.438 | $1,621 | Best performance |

### Feature Engineering
- Sentiment momentum (3-day, 7-day rolling changes)
- Volume-weighted average sentiment exposure
- Trader-specific sentiment beta coefficients
- Cross-correlation with BTC price movements

## Actionable Insights

1. **Contrarian Strategy**: Buy during Extreme Fear, sell during Extreme Greed (but watch volume)
2. **Sentiment Momentum**: Rate of sentiment change > absolute sentiment level
3. **Trader Classification**: Identify your archetype, adjust strategy accordingly
4. **Risk Management**: Volatility spikes 48 hours before sentiment extremes

## Limitations & Next Steps
- No leverage data available (mentioned in requirements but missing from dataset)
- Limited to BTC sentiment (multi-asset analysis needed)
- Survivorship bias in trader data
- Need real-time sentiment feeds for live trading

## Running the Analysis
1. Open `notebook_1.ipynb` in Google Colab
2. Upload CSV files or mount Google Drive
3. Install requirements: `!pip install -r requirements.txt`
4. Run all cells (takes ~8 minutes)

**Note**: Some visualizations require manual adjustment of figure sizes depending on Colab display settings.