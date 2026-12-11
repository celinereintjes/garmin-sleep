# What actually affects my sleep? Five years of my own wearable data

> One-paragraph summary: the question, the data, and the 2-3 most interesting findings. Write this LAST.

## Question
<!-- The main question and your 3-4 sub-questions. -->

## Data
- Source: my personal Garmin Connect data export (GDPR download), <!-- date range --> 
- <!-- n days, n nights, n activities after cleaning -->
- The raw export is **not** included in this repo (it contains personal and location data).

## Method
<!-- How you cleaned and joined the data (unit conversions, missing days, sleep-date shift),
     and which methods you used for each sub-question. -->

## Findings
<!-- One subsection per sub-question: chart from figures/ + 2-3 sentences. -->

## Limitations
<!-- n = 1, correlation not causation, device changes, Garmin's scores are proprietary estimates, ... -->

## How to run
```bash
pip install -r requirements.txt
# put your own Garmin export's DI_CONNECT folder in data/raw/
python src/load_garmin.py data/raw/DI_CONNECT data/processed
jupyter notebook notebooks/
```

## Project structure
```
src/load_garmin.py        # raw JSON -> daily.csv, sleep.csv, activities.csv
notebooks/01_cleaning.ipynb
notebooks/02_analysis.ipynb
figures/                  # charts used in this README
```
