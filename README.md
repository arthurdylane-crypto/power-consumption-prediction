# Power Consumption Prediction — Tetuan City

A machine-learning project that predicts the electrical power consumption of the
three distribution zones of **Tetouan City** from weather conditions, and
compares several regression models. Built as a **university group project at
Texas Tech University**.

---

## Team & roles

| Contributor | Responsibility |
|-------------|----------------|
| Precious | Data handling, preprocessing, and exploratory analysis |
| **Arthur Dylane Bounaga Ngueko** | **Model development, training, and evaluation** |
| Koulou | Interactive prediction interface |

## Problem

Given weather conditions (temperature, humidity, wind speed), can we predict how
much power each of the city's three zones will draw? Accurate forecasts help
utilities plan generation and balance load.

## Dataset

[Tetuan City Power Consumption](https://archive.ics.uci.edu/dataset/849/power+consumption+of+tetouan+city)
(UCI Machine Learning Repository) — 52,416 records at 10-minute intervals across
2017, with temperature, humidity, wind speed, diffuse-flow readings, and the
power consumption of Zones 1, 2, and 3.

## Approach

1. **Exploratory analysis** — pairplots and a correlation heatmap to understand relationships between weather and demand.
2. **Standardization** — weather features scaled to standard (z-score) units.
3. **Model training** — Linear, Lasso, and Ridge regression trained per zone by iterating over a dictionary of models (automated model selection), using a 67% / 33% train–test split.
4. **Evaluation** — MSE, MAE, RMSE, and R² on both train and test sets, with scatter and residual plots.
5. **Optimization view** — a from-scratch gradient-descent routine plots the cost function against the number of iterations.
6. **Overfitting analysis** — a regularized `DecisionTreeRegressor` (depth-limited) compares training vs. test error to check for overfitting.
7. **Interactive tool** — enter live temperature / humidity / wind speed and get a predicted consumption for each zone.

## Results

Across all three zones the linear models performed comparably. **Lasso regression
was selected as the best model by lowest test MSE**, and it powers the
interactive prediction tool. The decision-tree comparison was used to illustrate
the trade-off between training accuracy and generalization (overfitting).

## Run it

```bash
pip install -r requirements.txt
jupyter notebook power_consumption_prediction.ipynb
```

Run the cells top to bottom. Note: the final "User Interface" cell uses `input()`
to take live weather values, so run it interactively rather than headless.

## Tech

Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · Jupyter

---

*University group project — Texas Tech University.*
