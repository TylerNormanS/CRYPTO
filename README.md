# Crypto Factor Modeling and Return Prediction

## Overview

This project builds a cross-sectional cryptocurrency factor model using market data from the Kraken exchange and evaluates whether traditional asset-pricing factors and machine learning techniques can explain or predict future crypto returns.

The framework combines ideas from academic equity factor models (e.g., Fama-French and momentum factors) with crypto-specific liquidity and trading activity metrics. Daily observations are transformed into a panel dataset of cryptocurrencies and used to estimate factor exposures, assess statistical significance, and compare predictive performance across linear and nonlinear models.

---

## Research Objective

The primary goal is to answer the following question:

> Can readily observable market, momentum, size/liquidity, and volume-related factors predict future cryptocurrency returns?

To evaluate this, the project:

1. Constructs a liquid cryptocurrency universe using Kraken market data.
2. Builds several systematic factor return series.
3. Estimates factor relationships using OLS regression with HAC standard errors.
4. Creates a machine-learning feature set from technical and liquidity variables.
5. Compares factor models against Elastic Net, Random Forest, and XGBoost models using out-of-sample testing.

---

## Data Collection

### Exchange Data

Data is retrieved directly from the Kraken public API.

For each tradable asset pair:

- Last traded price
- Bid and ask prices
- Trading volume
- VWAP
- Daily high and low prices
- Opening price

A liquidity screen is then applied using:

```text
Dollar Volume = 24h Volume × VWAP
```

Only assets with at least:

```text
$1,000,000 of daily dollar volume
```

are retained in the investable universe.

---

## Historical Data

For each selected asset, daily OHLC data is downloaded and transformed into:

- Open
- High
- Low
- Close
- VWAP
- Trading volume
- Trade count

The resulting dataset forms a panel of daily observations across multiple cryptocurrencies.

---

## Factor Construction

### 1. Market Factor

Represents the aggregate return of the cryptocurrency market.

The factor is computed from daily asset returns using either:

- Equal-weighted returns
- Volume-weighted returns
- Alternative weighting schemes (future extensions)

This serves as the crypto analogue of the traditional market factor.

---

### 2. Liquidity / SMB Proxy Factor

Assets are ranked by trading activity.

The factor is computed as:

```text
Small (low-liquidity) portfolio return
−
Large (high-liquidity) portfolio return
```

Because market capitalization data is not available through Kraken, this factor should be interpreted as a liquidity-based size proxy rather than a true SMB factor.

---

### 3. Momentum Factor (WML)

Assets are ranked using trailing 30-day performance.

The factor is formed by taking:

```text
Winner Portfolio Return
−
Loser Portfolio Return
```

This is analogous to the Winner Minus Loser (WML) factor commonly used in equity markets.

---

### 4. Volume Factor

Assets are ranked using trading activity and liquidity measures.

The factor measures the return differential between:

```text
Low Liquidity Assets
−
High Liquidity Assets
```

This factor attempts to capture liquidity premiums and trading frictions in crypto markets.

---

## Machine Learning Feature Set

The project extends beyond factor modeling by creating a rich feature matrix including:

### Momentum Features

- 1-day return
- 7-day momentum
- 30-day momentum
- 90-day momentum
- Momentum acceleration

### Volatility Features

- 7-day realized volatility
- 30-day realized volatility

### Liquidity Features

- Dollar trading volume
- Trade count
- 7-day illiquidity
- 30-day illiquidity

### Volume Features

- 7-day volume growth
- 30-day volume growth

### Factor Features

- Market factor
- Liquidity factor
- Momentum factor
- Volume factor

---

## Prediction Target

The target variable is the forward 7-day log return:

```text
log(Price[t+7] / Price[t])
```

This provides a direct measure of future performance and creates a realistic forecasting problem.

---

## Statistical Factor Model

The baseline model is estimated using Ordinary Least Squares:

```text
Future Return =
α
+ β₁(Market)
+ β₂(Liquidity)
+ β₃(Momentum)
+ β₄(Volume)
+ ε
```

To address common issues in financial time series, heteroskedasticity and autocorrelation consistent (HAC) standard errors are used.

This provides:

- Factor loadings
- Statistical significance
- Model explanatory power
- Economic interpretation

---

## Machine Learning Models

Several predictive models are evaluated.

### Elastic Net

Combines:

- LASSO regularization
- Ridge regularization

Useful when predictors are correlated and feature selection is desired.

### Random Forest

An ensemble tree-based model that captures nonlinear relationships and interactions among variables.

### XGBoost

A gradient boosting model designed to identify complex nonlinear patterns and high-order feature interactions.

---

## Model Evaluation

The dataset is split chronologically:

- First 80% of dates → Training sample
- Last 20% of dates → Test sample

This prevents look-ahead bias and mimics a real-world forecasting process.

Performance is measured using:

```text
Out-of-Sample R²
```

where higher values indicate greater predictive power.

---

## Key Findings

Initial results suggest:

- Factor exposures are statistically significant.
- Overall explanatory power is low.
- Market and liquidity-related effects appear strongest.
- Machine learning models struggle to outperform the linear factor model.
- Return predictability in liquid cryptocurrency markets remains limited.

These findings are consistent with much of the asset-pricing literature, where return forecasting generally exhibits very low R² values.

---

## Limitations

Several limitations should be considered:

- Kraken-only data may omit important market information.
- Liquidity is used as a proxy for size.
- Market capitalizations are not incorporated.
- Forward returns overlap across observations.
- Crypto markets exhibit extreme non-normality and volatility.
- Additional on-chain, derivatives, and funding-rate data are not included.

---

## Future Improvements

Potential areas for extension include:

- CoinGecko or CoinMarketCap market-cap integration
- Funding rate factors
- Carry and basis factors
- On-chain activity metrics
- Network usage statistics
- Rolling factor exposure estimation
- Portfolio sort analysis
- Information coefficient testing
- Cross-validation and hyperparameter optimization
- More advanced boosting and neural network architectures

---

## Technologies Used

- Python
- pandas
- NumPy
- Statsmodels
- scikit-learn
- XGBoost
- Kraken API

---

## Disclaimer

This project is intended for educational and research purposes only. Results should not be interpreted as investment advice. Historical relationships may not persist, and cryptocurrency markets are subject to substantial risk and regime changes.

---

## Technologies Used

- Python
- pandas
- NumPy
- Statsmodels
- scikit-learn
- XGBoost
- Kraken API

---

## Disclaimer

This project is intended for educational and research purposes only. Results should not be interpreted as investment advice. Historical relationships may not persist, and cryptocurrency markets are subject to substantial risk and regime changes.
