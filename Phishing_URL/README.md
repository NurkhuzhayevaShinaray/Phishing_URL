# Phishing URL Detection with a Character-Level CNN

## Overview
Binary classification of URL strings into phishing (1) or legitimate (0). Compare a majority-class baseline, Logistic Regression, Random Forest and a Keras character-level CNN. Uses only URL text as model input.

## Dataset
Kaggle-hosted PhiUSIIL Phishing URL Dataset CSV supplied by the student, included at `data/PhiUSIIL_Phishing_URL_Dataset.csv`. Original source: https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset . The dataset contains 235,795 rows and 55 columns. This project uses the URL and label columns only. Original labels: 0 = phishing and 1 = legitimate; notebook converts to 1 = phishing. Check Kaggle and original source license/terms before redistributing.

## Setup
Python 3.10–3.12 recommended. In a clean environment run:

```bash
python -m pip install -r requirements.txt
jupyter notebook Phishing_URL_CharCNN_Final.ipynb
```

Run notebook cells from top to bottom. Training on the full dataset may take time; a GPU helps but is not required. Versions are bounded in requirements.txt; record the exact resolved versions for your final submission.

## Evaluation
Train/validation/test splits are grouped by hostname. Character vocabulary and numeric scaling are fitted on training data only. Hyperparameters and CNN decision threshold are selected on validation data. Test data is evaluated once at the end. Metrics: accuracy, precision, recall, F1, ROC-AUC, PR-AUC.

## Demonstration
Run the `predict_url()` cell after training. Do not browse URLs supplied for classification. The output is a model estimate, not a safety guarantee.

## Limitations
Hostname grouping cannot fully prevent campaign or registered-domain overlap. URL-only features cannot inspect page contents, DNS behavior, or real-time reputation. Dataset age and sampling may limit generalization. Check UCI usage terms before distributing data.

## Acknowledgments
Dataset: UCI PhiUSIIL. 