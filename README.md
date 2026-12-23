# Gold Price Forecasting

Uses a rolling historical window to demonstrate walk-forward validation on a synthetic gold-like price series.

## How it works

1. Generate a noisy series and derive current return, trend, and dispersion features.
2. Fit a regularized linear model using past data at each step, with a new fit for the next forecast.
3. Plot rolling absolute error alongside a no-change baseline.

## Run locally

**Stack:** Python, Jupyter Notebook, NumPy, pandas, Matplotlib.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook numpy pandas matplotlib
   jupyter notebook gold-price-forecast-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`gold-price-forecast-reimplementation.ipynb`](gold-price-forecast-reimplementation.ipynb): Project notebook.

## Scope

The series is generated. The notebook does not forecast gold prices or estimate investment returns.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
