# Task C.2 – Data Processing 1
## 📌 Introduction

The initial v0.1 code required manually selecting training and test date ranges, used only the Close feature, and applied scaling incorrectly (leading to ISSUE #2).
For Task C.2, I implemented a new function load_and_process_data to address these limitations and fulfill all requirements (a)–(e).

## 🛠 Implementation Summary

Function: load_and_process_data(ticker, start_date, end_date, features, split_method, split_params, cache_dir="data", scale=True)

The function provides:

(a) Date range – allows specifying start_date and end_date for the whole dataset.

(b) NaN handling – missing values handled via forward-fill, backward-fill, and final drop.

(c) Flexible splitting – supports:

Ratio-based (e.g., 80/20)

Date-based (split at cutoff date)

Random split (with reproducibility via random_state)

(d) Caching – saves CSV + metadata locally for faster re-runs.

(e) Scaling – fits MinMaxScaler per feature on training only to prevent leakage, applies to both train/test, and stores scalers for reuse.

Return values: dictionary with

train_data, test_data (processed, scaled if enabled)

raw_train_data, raw_test_data (before scaling)

scalers (per-feature fitted scalers)

metadata (parameters, split info, cache path)

## 🔍 Explanation of Key Lines

Reshape for scaler: values.reshape(-1,1) → converts 1D array into 2D column vector required by scikit-learn.

Scaler fit on train only: prevents data leakage into test.

Cache naming: f"{ticker}_{start}_{end}.csv" ensures unique cache per dataset window.

Split methods:

Ratio → keeps chronological order.

Date → split exactly at user-defined cutoff.

Random → tests robustness, not time-series safe.

## 📸 Evidence & Screenshots

Figure 1: Sample of processed training data (first 10 rows).

Figure 2: Overview of raw vs scaled data, and multiple features.

Figure 3: Comparison of splitting methods (ratio vs date).

Figure 4: Scaling comparison for Close and Volume.

Figure 5: Requirements checklist (✓ for a–e).

(Insert images here – drag & drop PNGs or link from /reports/images/ folder.)

## ✅ Conclusion

The enhanced data processing function:

Fixes all major issues in v0.1,

Implements requirements (a)–(e),

Provides a reproducible and extensible pipeline for later tasks.

This lays the groundwork for improved model training in Task C.3 and beyond.