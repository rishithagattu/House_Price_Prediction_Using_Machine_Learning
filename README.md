# House Price Prediction Using Machine Learning

[Open the executed notebook](House_Price_Prediction.ipynb) to explore 1,460 home sales in Ames, Iowa. The notebook predicts sale prices in dollars using 79 features.

## Results

XGBoost achieved the lowest mean RMSE across five training folds ($26,865). On the 292 reserved sales, its mean absolute error was $15,222, its RMSE was $24,536 and its R-squared was 0.922.

The comparison includes a mean-price baseline, linear regression, a decision tree and a random forest. Each fold fits its own preprocessing pipeline. The largest errors tended to occur among expensive homes.

## Run locally

From the repository root in PowerShell, run

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\jupyter.exe lab House_Price_Prediction.ipynb
```

Choose **Run All Cells**. The notebook downloads [OpenML dataset 42165](https://www.openml.org/d/42165) if no local file is present. To use [Kaggle House Prices](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data), place the labeled file at `data/train.csv` first.

## Generated files

- `outputs/metrics.csv` contains the validation leaderboard.
- `outputs/best_model.joblib` contains the fitted preprocessing and regression pipeline.
- `outputs/model_metadata.json` records the split, selected model and test scores.

The final example reloads the pipeline and estimates the price of a hypothetical home.
