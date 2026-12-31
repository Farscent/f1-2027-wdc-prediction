# F1 2027 World Drivers' Championship Prediction
<img width="2560" height="1707" alt="image" src="https://github.com/user-attachments/assets/a624a7c0-387c-44ed-a77c-8370e61aa11b" />


A fun data science project exploring whether historical Formula 1 results can help predict who will win the 2027 World Drivers' Championship (WDC).

## About the project

I wanted to see how much driver performance, qualifying, consistency and team competitiveness can tell us about the results of the next F1 season.

The project uses data from the 2018–2026 seasons, collected through the [Jolpica F1 API](https://api.jolpi.ca/ergast/f1/). The dataset contains 3,964 driver-race records across 196 Grands Prix.

## Methodology

- Collect and clean historical race results.
- Explore relationships between starting positions, finishing positions, driver performance and constructor performance.
- Create season-level features such as average points, win rate, podium rate and finishing position consistency.
- Use previous-season performance as input for a Ridge regression model to estimate championship points per race weekend.
- Rank the 2027 drivers by their predicted performance.

## 2027 prediction

Here are the top five drivers from the saved model predictions, assuming 24 race weekends.

| Position | Driver | Team | Predicted points |
| --- | --- | --- | ---: |
| 1 | Kimi Antonelli | Mercedes | 377 |
| 2 | George Russell | Mercedes | 309 |
| 3 | Max Verstappen | Red Bull | 275 |
| 4 | Lewis Hamilton | Ferrari | 273 |
| 5 | Charles Leclerc | Ferrari | 260 |

The model predicts **Kimi Antonelli** as the 2027 World Drivers' Champion. See the [full predicted standings](2027_WDC_Prediction.csv) for all 22 drivers.

## Project files

| File | Description |
| --- | --- |
| `2027_WDCF1_Prediction_DataExtraction.ipynb` | Data collection from the Jolpica F1 API |
| `2027_WDCF1_Prediction_Data.ipynb` | Exploratory data analysis and feature engineering |
| `all_seasons_results (1).csv` | Historical Grand Prix results |
| `driver_standings.csv` | Historical championship standings |
| `model_data.csv` | Prepared model dataset |
| `2027_WDC_Ridge_Model.joblib` | Saved Ridge regression model |
| `2027_WDC_Prediction.csv` | Predicted 2027 standings |

## Getting started

Clone the repository and install the Python libraries.

```bash
git clone https://github.com/Farscent/f1-2027-wdc-prediction.git
cd f1-2027-wdc-prediction
pip install notebook pandas numpy matplotlib seaborn requests scikit-learn joblib
jupyter notebook
```

Open the analysis notebook to explore the included dataset. Before running it, change the CSV path in the first code cell to `all_seasons_results (1).csv`. The extraction notebook can also be used to download the race data again.

The saved model and predictions are included, while the analysis notebook currently covers data preparation and feature engineering.

## Limitations

Formula 1 is unpredictable. Car development, regulation changes, driver transfers, reliability and race incidents can all affect the championship in ways historical data cannot fully capture. This project is for learning and fun, and I'll be interested to see how the predictions compare with the actual 2027 results.
