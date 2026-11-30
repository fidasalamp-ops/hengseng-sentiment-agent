# Hang Seng Sentiment Agent

Sentiment analysis workflow and generated report artifacts for Hang Seng-related market and news/social data.

## Repository Contents

* `Untitled9.ipynb` — Jupyter notebook containing the data collection, sentiment scoring/analysis, and report generation workflow.
* `hengseng_report.csv` — Tabular sentiment report output with item-level or aggregated results.
* `hengseng_sentiment_report.png` — Visual summary chart of the sentiment analysis results.

## Workflow Overview

1. **Data Collection:** Gather source text/records (e.g., via scraper/API or dataset input) in `Untitled9.ipynb`.
2. **Sentiment Analysis:** Process and classify sentiment across entries.
3. **Reporting:** Export structured results to `hengseng_report.csv` and save visual summaries to `hengseng_sentiment_report.png`.

## Configuration & Secrets

* Store API keys or tokens (such as `APIFY_API_TOKEN`) in environment variables or a local `.env` file rather than hardcoding them inside notebooks.
* Avoid committing raw credentials or sensitive keys to version control.

## Usage

1. Open `Untitled9.ipynb` in Jupyter Notebook or Google Colab.
2. Set any required environment variables before running cells.
3. Run the notebook cells to reproduce or update `hengseng_report.csv` and `hengseng_sentiment_report.png`.

## Next Steps / Improvements

* Rename `Untitled9.ipynb` to a descriptive name (for example, `sentiment_agent.ipynb`).
* Add a `requirements.txt` file listing the Python packages used.
* Document the exact columns in `hengseng_report.csv` and the date range covered by the report.
