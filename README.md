
# Stock Market Volatility Forecasting Using Deep Learning

## Course
CS 4715 – Deep Learning, Fall 2026

## Team Members
- Alija Acharya
- Aaditya Dhungana
- Prabesh Tamang

## Project Overview

This project investigates whether a Multilayer Perceptron (MLP) neural network can predict stock market volatility more accurately than a traditional historical volatility method.

We predict stock return volatility over the next five trading days using historical data from 15 major U.S. companies.

We compare:
1. Historical Volatility Baseline
2. MLP Neural Network using PyTorch

We use Mean Absolute Error (MAE) to evaluate both methods. Lower MAE indicates more accurate predictions.

## Dataset

Source: Yahoo Finance (downloaded using yfinance)

Period: January 2010 – October 2026

The notebook downloads historical daily stock prices for 15 U.S. companies and SPY, which tracks the S&P 500 index.

The dataset contains:
- 67,007 historical price records
- 61,799 usable labeled observations
- 18 numerical input features
- Future five-day realized volatility as the prediction target

The features include historical returns, volatility, trading volume, price ranges, and market indicators.

Yahoo Finance data is subject to Yahoo's usage terms. Raw stock data is not included in this repository.

## Models

### Historical Volatility Baseline

The baseline uses previous stock return volatility to estimate future volatility.

We evaluate historical lookback periods of 5, 10, 15, 20, 30, and 60 trading days. The best lookback period is selected using validation data.

### MLP Neural Network

We implement an MLP using PyTorch.

The model:
- Uses 18 input features
- Has two hidden layers
- Uses ReLU activation in the hidden layers
- Uses a positive output activation (Softplus)
- Is trained using Adam optimization and MAE loss

We compare six combinations of hidden-layer sizes and learning rates using validation data.

## Data Splitting

We use chronological splits to prevent future information from leaking into earlier predictions.

- Training: 2010–2019
- Validation: 2020–2022
- Testing: 2023–2025
- Additional holdout: 2026

We also exclude observations whose future prediction windows cross a split boundary.

## Results

The following results were obtained from our final notebook.

| Method | Test MAE |
|---|---:|
| Original 20-day historical baseline | 12.417 |
| Validation-selected historical baseline | 12.712 |
| MLP (average across three seeds) | 10.116 |

MAE is reported in annualized volatility percentage points.

The MLP performed better than both historical volatility baselines on the test dataset.

We trained the MLP using random seeds 42, 43, and 44 to measure variation between training runs.

Our paired block-bootstrap 95% confidence interval for the MLP minus the tuned baseline was approximately [-3.479, -1.892] percentage points.

Although the MLP performed better overall, it had larger errors during some periods of unusually high volatility.

## How to Run the Project

### Option 1: Google Colab (Recommended)

1. Open https://colab.research.google.com/
2. Upload `Stock_Market_Volatility_Forecasting_Final(3).ipynb`.
3. Select Runtime > Run all.
4. The notebook installs yfinance and downloads the stock data.
5. Run all remaining cells in order.
6. Review the model results, graphs, and evaluation tables.

An internet connection is required to download historical prices.

### Option 2: Run Locally

Install Python and Jupyter Notebook.

Install the project dependencies:

```bash
python -m pip install -r requirements.txt
```

Start Jupyter:

```bash
jupyter notebook
```

Open `Stock_Market_Volatility_Forecasting_Final(3).ipynb` and run the cells from top to bottom.

The notebook was developed and executed in Google Colab. Exact package versions and hardware availability may differ in other environments.

## Dependencies

The notebook uses:
- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- yfinance
- Jupyter Notebook

Package versions from the recorded experiment are provided in `requirements.txt`.

## Reproducibility

The project uses random seeds 42, 43, and 44.

The notebook saves experiment outputs in the `results/` folder, including:
- Baseline tuning results
- MLP hyperparameter tuning results
- Test MAE scores
- Random-seed results
- Bootstrap confidence intervals and plots
- Error analysis

The notebook also creates `experiment_results.zip`.

Because Yahoo Finance may revise historical data or temporarily limit downloads, rerunning the notebook may produce slightly different results.

## Team Contributions

- Alija Acharya: Data preprocessing and historical volatility baseline.
- Aaditya Dhungana: MLP implementation, training, and hyperparameter tuning.
- Prabesh Tamang: Model evaluation, uncertainty analysis, and visualizations.

All three members contributed to interpreting the results and preparing the final project report.

## Limitations

Stock market volatility is difficult to predict because market conditions change over time.

Our model may not perform equally well on all stocks or during extreme market conditions. It predicts volatility, not whether a stock price will increase or decrease.

The model is intended for academic research and learning, not as a guaranteed investment or trading system.
