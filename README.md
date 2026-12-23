
# Customer Churn Prediction

## Project Goal

The goal of this project is to predict which customers are likely to leave a company (churn) and explain the factors that influence their decision.

## Project Setup

### 1. Create a virtual environment

```bash
python -m venv .venv
```

### 2. Activate the virtual environment

For Git Bash:

```bash
source .venv/Scripts/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## Project Structure

| Folder | Description |
|---|---|
| `data/raw/` | Stores original datasets (not committed to Git). |
| `data/processed/` | Stores cleaned and processed datasets. |
| `notebooks/` | Contains Jupyter notebooks for analysis and experiments. |
| `src/churn/` | Contains reusable Python source code for churn prediction. |
| `tests/` | Contains project tests. |
| `reports/` | Stores analysis reports and findings. |
| `models/` | Stores trained machine learning models. |

## Requirements

Project dependencies and their exact versions are listed in `requirements.txt`.