# Retail Demand Forecasting with XGBoost

Also available as an interactive notebook on Kaggle: https://www.kaggle.com/code/tahsinbillah2k6/demand-forecasting

Predicting weekly units sold at the store-product level, using the Analytics Vidhya
JanataHack Demand Forecasting dataset.

**Status: these results are provisional.** Model, feature and encoding choices were made
on the same 2013 data used for scoring, and one price feature averages over future dates.
I am fixing both.

**Current model (2013, one week ahead):** R² 76.80%, MAE 14.31, RMSLE 0.4247.
A naive last-week-again baseline has MAE 19.79.

Each forecast uses the real sales of earlier weeks and assumes that the target week's
price and promotions are already known.

## What's in here

I found and worked on two problems in my own evaluation:

- A train/test leakage bug where I was testing the model on data it had trained on
  (fake R² of 72.32%, corrected to 66.74% at that stage).
- A cross-validation ordering bug where `TimeSeriesSplit` was splitting by product
  instead of by time. Sorting by week reduced the problem, but folds can still cut a
  week in half. This is being replaced.

I also tried one-hot encoding for store/product IDs and a 50/50 ensemble blend. Neither
helped on the 2013 data. Both comparisons need re-checking on proper validation folds.

**Known limitation:** the final version has worse under-forecasting in some high-volume
stores than the simpler one. I changed the target scale, encoding and features together,
so I don't yet know which change caused it.

## Dataset

[JanataHack: Demand Forecasting](https://www.kaggle.com/datasets/aswathrao/demand-forecasting) (Kaggle)

## How to run

Open `demand-forecasting.ipynb` on Kaggle, or download it and run it locally. The first
cell installs the libraries and the notebook fetches the dataset automatically.

To install the libraries yourself first:

    pip install -r requirements.txt