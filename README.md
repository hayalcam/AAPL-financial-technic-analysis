# 📈 Automated Technical Analysis & Decision Support System
# Enter the ticker symbol and company name you want to analyze below:
# Examples: "AAPL" (Apple Inc.), "MSFT" (Microsoft), "NVDA" (NVIDIA), "THYAO.IS" (Turkish Airlines)
# Update the TICKER and COMPANY_NAME variables below and run the script.(92th line)
A Python application that fetches historical price data via Yahoo Finance (`yfinance`), computes **52 technical indicators**, generates trading decisions using a multi-factor scoring model, and exports the results into a **44-chart PDF** and a **13-sheet Excel** report.

## 🚀 Features

- **Data Ingestion:** Automatically downloads complete daily OHLCV historical data from IPO to the present for the selected stock ticker.
- **52 Technical Indicators & Risk Metrics:** Calculates Trend (SMA, EMA, WMA, MACD, ADX), Momentum (RSI, Stochastic, CCI, ROC), Volatility (ATR, Bollinger Bands), Volume (OBV, CMF, MFI, VROC, A/D), and Risk metrics (Sharpe, Sortino, Calmar, 95% VaR, 95% CVaR, Maximum Drawdown).
- **Scoring & Decision Engine:** Evaluates indicators using weighted factors (Trend 35%, Momentum 30%, Volume 25%, Volatility 10%) to generate a Technical Score (`0–100`), alongside ATR-based Stop-Loss levels and 1R/2R/3R take-profit targets.
- **Visualization & Reporting:**
  - `44` high-resolution technical analysis charts (`PNG`)
  - `68-page` comprehensive executive and technical analysis report (`PDF`)
  - `13-sheet` workbook with all generated charts embedded (`XLSX`)

## 🛠️ Installation & Usage

1. Install the required libraries:
   ```bash
   pip install yfinance pandas numpy matplotlib fpdf2 openpyxl Pillow
