#  EDITSCAPE AI
### AI-Powered Discovery of Cancer-Associated RNA Editing Events

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Domain](https://img.shields.io/badge/Domain-Bioinformatics-green)
![ML](https://img.shields.io/badge/Machine%20Learning-Scikit--learn-orange)
![Project](https://img.shields.io/badge/Project-Research%20Oriented-purple)

## 1. Project Overview

**EDITSCAPE AI** is a computational bioinformatics framework designed to investigate cancer-associated RNA editing patterns, with a particular focus on Adenosine-to-Inosine (A-to-I) editing.

RNA editing can alter RNA sequences after transcription and potentially influence gene expression, RNA processing, and cellular functions. Changes in RNA editing patterns may be associated with cancer development and progression.

This project combines statistical analysis, machine learning, and explainable AI to compare tumour and normal samples, identify potentially significant editing events, and explore their contribution to cancer classification.

## 2. Research Objectives

- Analyse RNA editing patterns across tumour and normal samples.
- Identify differentially edited sites.
- Investigate genes associated with altered editing patterns.
- Develop machine learning models for cancer classification.
- Evaluate classification performance using multiple metrics.
- Identify influential editing features using explainable AI.

## 3. Project Workflow

```text
RNA Editing Dataset
        |
        v
Data Preprocessing
        |
        v
Quality Filtering
        |
        v
RNA Editing Analysis
        |
        v
Differential Editing Analysis
        |
        v
Feature Matrix Construction
        |
        v
Machine Learning Models
        |
        v
Model Evaluation
        |
        v
Explainable AI (SHAP)
        |
        v
Biological Interpretation
```

## 4. Key Features

| Feature | Description |
|---|---|
| Data preprocessing | Cleaning and preparing RNA editing data |
| Quality filtering | Filtering events based on coverage and editing level |
| Editing analysis | Summarizing editing levels across samples |
| Differential analysis | Comparing tumour and normal groups |
| Machine learning | Training classification models |
| Model evaluation | Measuring predictive performance |
| Explainable AI | Identifying influential features |
| Visualization | Generating analytical plots |
| Result export | Saving analysis results and trained models |

## 5. Technologies Used

**Programming Language**
- Python

**Data Analysis**
- Pandas
- NumPy

**Statistical Analysis**
- SciPy
- Statsmodels

**Machine Learning**
- Scikit-learn
- Logistic Regression
- Random Forest
- Extra Trees Classifier

**Explainable AI**
- SHAP
- Permutation Feature Importance

**Visualization**
- Matplotlib
- Seaborn

**Development Environment**
- Jupyter Notebook
- VS Code

## 6. Machine Learning Evaluation

The project evaluates classification models using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- PR-AUC
- Confusion Matrix

Patient-aware data splitting is used where patient identifiers are available to reduce the risk of data leakage between training and testing datasets.

## 7. Explainable AI

EDITSCAPE AI incorporates explainability techniques to understand how individual RNA editing features influence model predictions.

The framework uses:

- Permutation Feature Importance
- SHAP Feature Attribution
- Feature Ranking

These techniques help investigate candidate editing sites that may contribute to differences between tumour and normal samples.

## 8. Installation

### Clone the repository

```bash
git clone https://github.com/DataQUEEN99/EDITSCAPE-AI.git
cd EDITSCAPE-AI
```

### Create a virtual environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install numpy pandas scipy scikit-learn matplotlib seaborn statsmodels joblib shap jupyter
```

## 9. Run the Project

To launch the Jupyter Notebook:

```bash
jupyter notebook EDITSCAPE_AI_code.ipynb
```

To execute the Python script:

```bash
python EDITSCAPE_AI_complete.py
```

## 10. Expected Outputs

The framework generates:

- RNA editing summary statistics
- Differential editing results
- Machine learning classification reports
- Confusion matrix
- ROC curve
- Precision-Recall curve
- Feature importance analysis
- SHAP explanations
- Exportable result tables
- Trained machine learning model

## 11. Potential Biological Data Sources

The framework can be extended using publicly available biological datasets.

| Database | Purpose |
|---|---|
| [REDIportal](http://srv00.recas.ba.infn.it/atlas/) | RNA editing information |
| [GDC Portal](https://portal.gdc.cancer.gov/) | Cancer genomic and transcriptomic data |
| [GTEx](https://gtexportal.org/) | Normal tissue expression data |
| [NCBI GEO](https://www.ncbi.nlm.nih.gov/geo/) | Public gene expression datasets |
| [Ensembl](https://www.ensembl.org/) | Genome and gene annotation |

## 12. Scientific Limitations

The included synthetic dataset is intended only to demonstrate the computational workflow. It does not represent real biological observations.

An A-to-G mismatch alone cannot establish an RNA editing event. Genomic variants, sequencing errors, alignment artefacts, repetitive regions, mapping quality, and strand orientation must be considered.

Matched DNA sequencing data can help distinguish RNA editing from underlying genomic variation.

Model results obtained from synthetic data should not be interpreted as clinical or biological evidence.

## 13. Future Enhancements

- Integration with real RNA-seq datasets.
- RNA editing detection using REDItools.
- Functional annotation of candidate editing sites.
- Gene interaction and pathway analysis.
- Multi-cancer RNA editing comparisons.
- Interactive Streamlit dashboard.
- Validation using independent datasets.

## 14. Author

Khushi Kumari

B.Sc. Bioinformatics | Bioinformatics & Machine Learning

GitHub: [DataQUEEN99](https://github.com/DataQUEEN99)

## 15. License

This project is developed for academic and research purposes. An open-source license can be added when the repository is published.

---

### 🧬 EDITSCAPE AI

*Exploring the hidden layer of cancer biology through RNA editing, statistical analysis, and artificial intelligence.*
