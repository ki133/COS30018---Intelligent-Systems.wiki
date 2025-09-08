# Introduction
In Task C.3, I extended the FinTech101 project to include visualization functions.
While Task C.2 focused on preprocessing (loading, cleaning, splitting, scaling), this task adds tools for exploring price movements and distributions.

The requirements were:

Implement a candlestick chart function (with n-day aggregation).

Implement a boxplot chart function (with moving windows).

Provide detailed code explanations, screenshots, and a summary of challenges.

# Implementation Summary
## Candlestick Chart
Function: plot_candlestick_chart(ticker, start_date, end_date, n_days=1, ...)

Key features:

* Loads OHLC data from Yahoo Finance.

* Aggregates into n-day candles: Open = first, High = max, Low = min, Close = last, Volume = sum.

* Draws candle body (rectangle) + wicks (lines).

* Colors: green for bullish, red for bearish.

* Returns chart + basic statistics (high, low, return).

## Boxplot Chart
Function: plot_boxplot_chart(ticker, start_date, end_date, window_size=20, ...)

Key features:

* Splits dataset into overlapping windows (step = 25% of window).

* Plots boxplots:

* * Box = Q1–Q3 (IQR),

* * Line = median,

* * Whiskers = 1.5 × IQR,

* * Dots = outliers.

* Adds subplot of volatility (std dev per window).

* Returns chart + window statistics + overall summary.

# Explanation of Key Code

n-day aggregation: Groups OHLC data in n-day blocks (iloc slicing).

Candlestick drawing: Rectangle patches = body, ax.plot = wicks.

Boxplot windows: step_size = window // 4 ensures overlap.

Quartiles & IQR: Calculated with np.percentile.

Volatility subplot: ax2.plot(...) tracks rolling std dev across windows.

# Evidence
## Candlestick Charts
* Daily (n=1) – shows daily price movement.

* Weekly (n=5) – aggregated candles across 5-day periods.

## # Boxplot Charts

Monthly (20-day windows):
<img width="2048" height="1263" alt="image" src="https://github.com/user-attachments/assets/b349bee5-452d-4c02-8175-4e5b19214065" />
* 252 trading days, 47 windows.

* Overall mean = 3.44, volatility = .80.

* Price range = 6.95–105.13.

Weekly (5-day windows):
<img width="2048" height="1276" alt="image" src="https://github.com/user-attachments/assets/e6768ee5-9c94-4f40-b2fa-101bdf80c370" />
* 105 trading days, 101 windows.

* Overall mean = 10.33, volatility = .13.

* Price range = 04.38–116.61.

# Challenges

* Aggregating n-day OHLC correctly.

* Formatting x-axis labels for readability.

* Designing overlapping windows without losing interpretability.

* Annotating figures with text boxes while keeping clarity.

# Conclusion

The visualization functions meet all requirements of Task C.3:

* Candlestick → trend and OHLC analysis.

* Boxplot → distribution, outliers, and volatility.

* Code is fully explained and complemented with figures.

This enhances the project’s ability to analyze stock patterns and prepares for advanced modeling tasks.