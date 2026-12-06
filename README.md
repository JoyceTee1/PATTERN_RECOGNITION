# CSD622 Pattern Recognition and Data Mining Portfolio

This repository contains the completed practical implementation portfolio for CSD622. The [combined notebook](Submission/CSD622_Portfolio.ipynb) is the main executable submission, and the [report](Submission/CSD622_Report.pdf) presents the methods, results, and interpretation. The four task folders contain standalone notebooks and the datasets they use. The original coursework tutorial is in `Reference/`.

## Contents

| Task | Notebook | Dataset and method |
| --- | --- | --- |
| 1: Heart disease classification | `Task_1_Heart_Disease/CSD622_Task1.ipynb` | Cleveland heart disease; Gaussian Naive Bayes, k-NN, pruned decision tree, and SVM |
| 2: Customer segmentation | `Task_2_Mall_Customers/CSD622_Task2.ipynb` | Mall customers; k-means, Ward clustering, and PCA visualisation |
| 3: Titanic survival | `Task_3_Titanic/CSD622_Task3.ipynb` | Titanic passengers; feature engineering and tuned Random Forest |
| 4: Spam and baskets | `Task_4_Spam_and_Retail/CSD622_Task4.ipynb` | SMS spam classifiers and FP-Growth retail association rules |

## Run the submission

Use Python 3.12. From the repository root on Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r Submission\requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

Open `Submission/CSD622_Portfolio.ipynb`, then choose **Kernel → Restart Kernel and Run All Cells**. Keep the folder structure intact because the notebook loads datasets from the task folders. Each standalone task notebook can also be run from its own folder. Initial package installation needs an internet connection; the analysis uses the included local datasets.

## Reproducibility and interpretation

The notebooks use random seed 42, retain executed outputs, and describe their data splits and validation methods. Classification and Titanic preprocessing is fitted inside scikit-learn pipelines. The report distinguishes held-out results from cross-validation results and states the limits of clinical, customer, and retail recommendations.

Dataset sources are linked in the notebooks. ChatGPT assistance with drafting, execution, and documentation is declared in the notebooks and report.
