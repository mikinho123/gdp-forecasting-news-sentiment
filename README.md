# Forecasting US GDP with Twitter News Sentiment

MSc thesis in **Data Science and Advanced Analytics** — NOVA IMS, NOVA University Lisbon (2024).
Grade: **18/20**.

**Author:** José Miguel Matos

## Abstract

Can the sentiment of financial news on Twitter improve short-term forecasts of US GDP?
This thesis builds a pipeline that collects economic news from Twitter, scores it with
pre-trained FinBERT models, engineers sentiment features at multiple frequencies, and
compares a classical **ARIMA** benchmark against **ARIMAX** and **MIDAS** models that
incorporate the sentiment regressors. Forecast accuracy is compared with the
**Diebold–Mariano test**.

## Repository structure

| Path | Contents |
|---|---|
| `notebooks/01_news_handling_and_sentiment_creation.ipynb` | News collection and cleaning; sentiment scoring with pre-trained FinBERT models (FinBERT-tone, FinBERT-prosus) |
| `notebooks/02_gdp_handling.ipynb` | GDP series handling and alignment with the news data |
| `notebooks/03_feature_selection.ipynb` | Grouping and feature engineering of the sentiment signals |
| `notebooks/04_linear_regressions.ipynb` | Linear regression baselines on the engineered features |
| `notebooks/05_sarimax.ipynb` | ARIMA benchmark vs. ARIMAX with sentiment regressors; Diebold–Mariano test |
| `notebooks/06_paper_figures.ipynb` | Figures and tables used in the written thesis |
| `thesis/Using_Twitter_News_Sentiment_to_Forecast_US_GDP.pdf` | The submitted thesis (45 pages) |
| `data/dataset_links.txt` | Links to the public datasets used |

## Data and models (not included in this repo)

- The scraped news datasets are **not included** (third-party copyright and size).
  Public sources used are listed in [`data/dataset_links.txt`](data/dataset_links.txt).
- The sentiment models are public and can be downloaded from Hugging Face:
  - `ProsusAI/finbert` (FinBERT-tone)
  - FinBERT-prosus (Prosus AI financial sentiment model)
- GDP and macroeconomic series come from public sources (FRED / OECD / Kaggle mirrors
  linked in `data/dataset_links.txt`).

The notebooks reference these inputs under a relative `data/` folder; adjust the paths
to your local layout before re-running.

## Requirements

Python 3 with: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`,
`statsmodels`, `transformers`, `torch`, `openpyxl`, `tqdm`, `twscrape`,
`deep-translator`. See `requirements.txt`.

## Note on the thesis PDF

The PDF is the version submitted through Turnitin (July 2024); the Turnitin receipt and
similarity-report pages at the front were removed, but each page retains the
Turnitin header stamp of the submitted document.
