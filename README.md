# Enhanced Bike-Sharing Demand Prediction Using Explainable AI (XAI)

## 📖 Project Overview

This project investigates bike-sharing demand prediction using ensemble machine learning models and Explainable AI (XAI) techniques.

Multiple city datasets (Seoul, London, San Francisco, and UCI Bike Sharing) are used to evaluate predictive performance and interpret feature contributions using SHAP.

The objective is to assess both model accuracy and interpretability across diverse urban environments.

---

## 📂 Repository Structure

```text
bike-sharing-xai/
├── notebook/
│   ├── seoul/
│   ├── london/
│   ├── sf/
│   └── uci/
├── .gitignore
├── requirements.txt
├── DATASETS.md
└── README.md
```

Each dataset folder contains four numbered notebooks:

1. `01_*` — Data preparation
2. `02_*` — Baseline model training
3. `03_*` — Hyperparameter tuning
4. `04_*` — SHAP explainability analysis

---

## 📊 Datasets

| Dataset | Source |
| --- | --- |
| Seoul | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/560/seoul%2Bbike%2Bsharing%2Bdemand) |
| London | [Kaggle](https://www.kaggle.com/datasets/hmavrodiev/london-bike-sharing-dataset) |
| San Francisco | [Kaggle](https://www.kaggle.com/datasets/benhamner/sf-bay-area-bike-share) |
| UCI Bike Sharing (Washington DC) | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/275/bike-sharing-dataset) |

Raw datasets are not included in this repository. See [Dataset Download and Setup (DATASETS.md)](DATASETS.md) for download instructions, required filenames, directory structure and attribution.

---

## 🖥 How to Access the Project

To view the notebooks online:

1. Open this repository in your browser.
2. Navigate to the [notebook/](notebook/) folder.
3. Click any `.ipynb` file to preview it in GitHub.

GitHub previews notebooks but does not execute them.

---

## ▶️ How to Run the Notebooks Locally

### Step 1 — Clone the Repository

```bash
git clone https://github.com/Duduhugo/bike-sharing-xai.git
cd bike-sharing-xai
```

Alternatively, select **Code → Download ZIP** on GitHub, extract the archive and open a terminal in the extracted repository folder.

### Step 2 — Create a Python Environment

Python 3.10 is recommended.

Using Anaconda or Miniconda:

```bash
conda create -n bike-xai python=3.10
conda activate bike-xai
```

### Step 3 — Install Dependencies

From the repository root:

```bash
python -m pip install -r requirements.txt
```

The [requirements.txt](requirements.txt) file specifies versions of the direct dependencies used for machine learning, SHAP, visualization and Jupyter. These versions are intended for Python 3.10; the complete environment has not been independently validated by rerunning all notebooks.

### Step 4 — Download and Prepare the Datasets

Follow [DATASETS.md](DATASETS.md) to download the datasets and place the CSV files in their required locations under `data/raw/`. Create the `data/processed/` directory before running the preparation notebooks.

### Step 5 — Launch JupyterLab

```bash
jupyter lab
```

Navigate to the desired dataset folder, for example `notebook/seoul/`. Open the notebooks in numerical order (01–04), select the Python kernel associated with the environment created above, and run each notebook from top to bottom.

Ensure that the notebook working directory is its dataset-specific notebook folder, as the existing notebooks use relative paths to locate data.

---

## Reproducibility

The notebooks preserve the original research methodology and recorded results. To reproduce the experiments, use the documented dependencies and dataset files, and execute each dataset's notebooks in order. Results may vary with library versions, hardware and dataset revisions.
