# F1 2027 World Drivers' Championship | Portable edition

A preseason sports analytics case study using historical Formula 1 results to forecast expected championship points per race weekend and rank the 2027 grid.

## Reproduce the analysis

The original notebook remains available. The portable edition uses repository-relative file discovery and the bundled historical snapshots, with a separate output directory for regenerated artifacts.

Prerequisite: Python 3.13 (the pinned environment was tested with Python 3.13.3).

```powershell
git clone https://github.com/Farscent/f1-2027-wdc-prediction.git
cd f1-2027-wdc-prediction
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m notebook
```

Open [2027_WDCF1_Prediction_Portable.ipynb](2027_WDCF1_Prediction_Portable.ipynb) and choose **Run All**. Start Jupyter in the repository root or a subdirectory. On macOS/Linux, activate with `source .venv/bin/activate`.

Dependencies are pinned in [requirements.txt](requirements.txt). Jupyter and IPython provide the notebook environment, pandas and NumPy handle data, Matplotlib and Seaborn produce charts, Requests supports data extraction, scikit-learn and XGBoost provide models, SciPy calculates rank correlations, and Joblib serializes the model.

## Data and analysis

- Source: [Jolpica F1 API](https://api.jolpi.ca/ergast/f1/).
- Bundled GP observations: `all_seasons_results (1).csv`, 2018–2026 (3,964 driver-race records across 196 Grands Prix).
- Bundled championship results: `driver_standings.csv`.
- Prepared modeling snapshot: `model_data.csv`, containing historical target values and previous-season driver/constructor features for the 2027 lineup.
- Optional [extraction notebook](2027_WDCF1_Prediction_DataExtraction.ipynb) fetches race results from the API and writes `all_seasons_results.csv`. The portable analysis deliberately uses the included snapshot, including the separately prepared modeling CSV, to reproduce the forecast without network access.

The exploratory analysis examines grid position, teammate points and finishing-position variability. Linear regression, Ridge and XGBoost are compared against a previous-points baseline. Expanding chronological validation predicts 2023, 2024 and 2025. Feature exploration uses seasons through 2022. Median imputation and scaling are fitted inside the training pipelines. The independent 2026 season is held out before the final model is retrained on 2019–2026.

## Results

Reduced-feature Ridge regression achieved mean validation Spearman correlation 0.813 and MAE 2.359 points per weekend. The model missed the 2026 champion, predicting Lando Norris while Kimi Antonelli won according to the bundled standings. Major technical changes can disrupt relationships learned from previous seasons.

The 2027 forecast ranks Kimi Antonelli first (~377 points), George Russell second (~309) and Max Verstappen third (~275), assuming 24 race weekends.

Running the notebook writes `portable_outputs/2027_WDC_Prediction.csv` and `portable_outputs/2027_WDC_Ridge_Model.joblib`. The final publication-evidence cell summarizes the values used in the carousel.

## Limitations

Driver-season sample size is small. Historical performance cannot capture new car development, reliability, transfers or regulation-driven shifts with certainty. Points are independent regression estimates, clipped at zero, without a championship points-budget constraint or win probabilities. Increased sprint frequency can also affect the scoring projection. Future work could add regulation-era features, preseason testing and calibrated uncertainty through season simulation.

## LinkedIn case study

See [the carousel PDF](carousel/F1_2027_Case_Study.pdf) and [accompanying caption](carousel/LinkedIn_Caption.md).
