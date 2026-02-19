# Enhanced Bike-Sharing Demand Prediction Using Explainable AI (XAI)

## 📖 Project Overview
This project investigates bike-sharing demand prediction using ensemble machine learning models and Explainable AI (XAI) techniques. 

Multiple city datasets (Seoul, London, San Francisco, and UCI Bike Sharing) are used to evaluate predictive performance and interpret feature contributions using SHAP.

The objective is to assess both model accuracy and interpretability across diverse urban environments.

---

## 📂 Repository Structure

```bash
bike-sharing-xai/
│
├── notebook/
│ ├── seoul/
│ ├── london/
│ ├── sf/
│ └── uci/
│
├── .gitignore
└── README.md
```

Each city folder contains:

1. `01_*_prepare.ipynb` – Data preparation  
2. `02_*_baselines.ipynb` – Baseline model training  
3. `03_*_gridsearch_tuning.ipynb` – Hyperparameter tuning  
4. `04_*_shap_explainability.ipynb` – SHAP explainability analysis  

---

## 🖥 How to Access the Project

To view the notebooks online:

1. Open this repository in your browser.
2. Navigate to the `notebook/` folder.
3. Click any `.ipynb` file to preview it in GitHub.

Note: GitHub allows viewing notebooks but does not allow executing them.

---

## ▶️ How to Run the Notebooks Locally

### Step 1 — Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/bike-sharing-xai.git
cd bike-sharing-xai
```
### Or download as ZIP:
```bash
Click Code
Click Download ZIP
Extract the folder
```

### Step 2 — Create Python Environment

### Using Anaconda (recommended):

```bash
conda create -n bike-xai python=3.10
conda activate bike-xai

Install required libraries:

pip install numpy pandas matplotlib seaborn scikit-learn shap xgboost catboost
```
### Step 3 — Launch Jupyter
```bash
jupyter lab
```
### Then navigate to:
```bash
notebook/seoul/
```
### Open the notebook and run cells from top to bottom.


