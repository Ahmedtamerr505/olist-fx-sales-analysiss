# Olist E-commerce Sales and BRL/USD Exchange Rates

CS414 Introduction to Data Science, Semester Project 2026-2027 (Track 1: E-commerce sales and exchange rates).

## Description

**Research question.** Between January 2017 and August 2018, was the monthly change in the BRL/USD exchange rate
associated with the monthly change in BRL-denominated delivered sales, and how much of the change in USD-reported
sales is due to order volume, average order value and the exchange rate?

- H0: the Spearman correlation between the monthly % change of the rate and of BRL sales is zero. H1: it is not zero.
- Descriptive part: USD sales = orders x average order value (BRL) x effective rate, split with a log decomposition.

**Pipeline in `notebook.ipynb`** (runs top to bottom): setup, data gathering and merge (Olist CSVs + Frankfurter API),
data audit and cleaning (before/after audit table), missing values (missingno plots; deletion vs `SimpleImputer` mean
and median vs `KNNImputer` on `product_description_lenght`, with a before/after distribution plot), order-status scope,
customer geography, products and categories, time series and exchange rate, payments and baskets, statistical tests
(Spearman, Kruskal-Wallis, KS), ethics evidence, and final checks.

## Data sources and licences

| Source | Facet | Link | Licence |
|---|---|---|---|
| Olist Brazilian E-Commerce Public Dataset (CSV tables) | tabular CSV | https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce | CC BY-NC-SA 4.0 (attribution, non-commercial, share-alike) |
| BRL/USD daily exchange rates, Frankfurter API v2 | REST API / JSON | https://www.frankfurter.dev/ | Free to use, caching allowed; cite "Exchange rates: Frankfurter (frankfurter.dev)" |

The Olist CSV files are kept exactly as downloaded in `data/raw/olist/` and are never edited; every change is made in code.
The API is queried **once for the whole date range** (never per order) and the response is saved to
`data/raw/brl_usd_rates.json`, so later runs work offline. No API key is needed.

## How to run

1. Install the packages: `python -m pip install -r requirements.txt`
2. Check that `data/raw/olist/` contains the Olist CSV files (customers, geolocation, orders, order_items,
   order_payments, products, product_category_name_translation). `data/raw/brl_usd_rates.json` is included; if it is
   missing, the notebook downloads it automatically (internet needed, first run only).
3. Open `notebook.ipynb` from this folder and choose **Kernel > Restart Kernel and Run All Cells**.
   Results are written to `data/processed/` and the charts to `reports/figures/`.

Google Colab: upload the whole project folder (the notebook and `data/` side by side), then choose
**Runtime > Restart session and run all**. Do not mount Google Drive.

All paths are relative to the project folder. Random seed: `SEED = 42` (setup cell), used for every sampling and masking step.

## Project layout

```text
olist-fx-sales-project/
  README.md             description, sources and licences, how to run it
  requirements.txt      package versions
  notebook.ipynb        the full, reproducible analysis
  report.pdf            the final report (with the AI-Use Log and contribution notes as appendices)
  data/raw/olist/       the Olist CSV files exactly as downloaded
  data/raw/brl_usd_rates.json   the saved API response
  data/processed/       tables produced by the notebook
  reports/figures/      charts saved by the notebook
```

## AI use

AI-assisted code is marked `# AI-assisted` in the notebook. The AI-Use Log (tool, task, what we changed, how we
verified it) is in the appendix of `report.pdf`.
