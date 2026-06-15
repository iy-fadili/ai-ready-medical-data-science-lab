# AI-Ready Medical Data Science Lab

## Breast Cancer Analytics, KPI, and Machine Learning Classification

This project is a Jupyter Notebook data science workflow built with Anaconda/Python. It demonstrates how to transform a medical dataset into actionable analysis, KPI, machine learning models, evaluation results, and business-style recommendations.

## Project Objective

The objective is to show an end-to-end data science workflow:

- load and structure data
- check data quality
- enrich raw numeric measurements with analytical features
- create KPI and segment analysis
- visualize patterns
- train and compare machine learning models
- evaluate the best model
- generate concrete recommendations

## Main Notebook

Open and run:

```text
AI_Ready_Medical_Data_Science_Lab.ipynb
```

## Dataset

The project uses the built-in Breast Cancer Wisconsin dataset from scikit-learn:

```python
sklearn.datasets.load_breast_cancer
```

The dataset contains:

- 569 observations
- 30 numeric measurement features
- binary target: malignant or benign

No external data download is required.

## Tools and Libraries

- Python
- Jupyter Notebook
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- joblib

## How to Run With Anaconda

Create the environment:

```powershell
conda env create -f environment.yml
conda activate medical-data-science-lab
```

Launch Jupyter:

```powershell
jupyter notebook
```

Then open:

```text
AI_Ready_Medical_Data_Science_Lab.ipynb
```

## Alternative Setup With pip

```powershell
pip install -r requirements.txt
jupyter notebook
```

## Outputs

When the notebook is executed, it may create local output files such as:

- figures
- analysis-ready CSV files
- trained model file
- markdown summary report

These generated files are ignored by Git by default.

## Portfolio Relevance

This notebook is aligned with a Data Scientist / AI Data Expert profile because it demonstrates:

- data cleaning and validation
- feature engineering
- KPI creation
- exploratory data analysis
- machine learning modeling
- model evaluation
- explainability
- recommendation writing

## Ethical Note

This project is for educational and portfolio purposes only. It is not a medical diagnostic tool and must not be used for clinical decisions.

# ai-ready-medical-data-science-lab
