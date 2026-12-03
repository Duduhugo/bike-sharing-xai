# Dataset Download and Setup

This project uses four bike-sharing datasets. Raw data is excluded from Git by design. Download the original CSV files before running the preparation notebooks.

## 1. Seoul — Seoul Bike Sharing Demand

- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/560/seoul%2Bbike%2Bsharing%2Bdemand)
- Citation: Easwaramoorthy, S. (2020). Seoul Bike Sharing Demand. https://doi.org/10.24432/C5F62R
- Expected observations: 8,760 hourly records.

1. Open the source page and click Download.
2. Extract the archive.
3. Copy `SeoulBikeData.csv` to `data/raw/seoul/SeoulBikeData.csv`.

## 2. London — London Bike Sharing Dataset

- Source: [Kaggle — Hristo Mavrodiev](https://www.kaggle.com/datasets/hmavrodiev/london-bike-sharing-dataset)
- Coverage: 2015–2016, hourly rentals and weather.

1. Open the dataset page and click Download (sign in if required).
2. Extract the archive and locate `london_merged.csv`.
3. Rename it to `london_bike_sharing.csv`.
4. Copy it to `data/raw/london/london_bike_sharing.csv`.

## 3. San Francisco — SF Bay Area Bike Share

- Source: [Kaggle — Ben Hamner](https://www.kaggle.com/datasets/benhamner/sf-bay-area-bike-share)
- Coverage: August 2013 to August 2015.

1. Open the dataset page and download the trip and weather CSV files, or download and extract the full archive.
2. Locate `trip.csv` (if supplied as `trips.csv`, rename it to `trip.csv`) and `weather.csv`.
3. Copy both files to `data/raw/sf/`.
4. The station, status and SQLite files are not needed for these notebooks. The full archive may be large.

## 4. UCI — Bike Sharing (Capital Bikeshare, Washington DC)

- Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset)
- Citation: Fanaee-T, H. (2013). Bike Sharing. https://doi.org/10.24432/C5W894
- Coverage: 2011–2012; expected 17,379 hourly CSV records.

1. Open the source page and click Download.
2. Extract the archive.
3. Copy `hour.csv` to `data/raw/uci/hour.csv`. Do not substitute `day.csv`.

## Required directory structure

Create the following directories under the repository root if they do not exist. Preserve filename capitalization.

```text
bike-sharing-xai/
├── data/
│   ├── raw/
│   │   ├── seoul/
│   │   │   └── SeoulBikeData.csv
│   │   ├── london/
│   │   │   └── london_bike_sharing.csv
│   │   ├── sf/
│   │   │   ├── trip.csv
│   │   │   └── weather.csv
│   │   └── uci/
│   │       └── hour.csv
│   └── processed/
├── notebook/
├── requirements.txt
└── README.md
```

## Running the notebooks

From the repository root, activate a Python 3.10 environment and run:

```bash
pip install -r requirements.txt
jupyter lab
```

Open the relevant dataset folder under `notebook/` and execute its notebooks in numerical order (01–04). Use the notebook's directory as its working directory. Create `data/processed/` before running preparation.

## Reproducibility and attribution

- Keep the raw CSV contents unchanged; only rename files as indicated above.
- Check the source pages for licensing, attribution and usage conditions. The SF Kaggle listing reports an unknown license; do not assume redistribution is permitted.
- Record download dates and file hashes if exact experiment reproducibility is required.
- These are matching public dataset sources; the original research CSV files were not available for byte-for-byte comparison.
- Do not commit raw datasets to the repository.
