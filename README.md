# Predictive Patient Cirrhosis

## Overview

This project applies Machine Learning techniques to predict patient outcomes in cases of liver cirrhosis using clinical and laboratory data.

The objective is to compare different supervised learning algorithms and identify the most suitable model for predicting mortality risk in cirrhosis patients.

The study includes data preprocessing, feature engineering, model training, evaluation, and comparative analysis using K-Nearest Neighbors (KNN), Random Forest, and XGBoost.

---

## Dataset

The dataset contains clinical information from patients diagnosed with liver cirrhosis.

### Features

* Age
* Sex
* Ascites
* Hepatomegaly
* Spiders
* Edema
* Bilirubin
* Cholesterol
* Albumin
* Copper
* Alkaline Phosphatase
* SGOT
* Triglycerides
* Platelets
* Prothrombin
* Stage

### Target Variable

Patient outcome:

| Original Status | Description                      |
| --------------- | -------------------------------- |
| C               | Censored                         |
| CL              | Censored due to liver transplant |
| D               | Death                            |

For the final predictive analysis, the problem was transformed into binary classification:

| Class | Meaning           |
| ----- | ----------------- |
| 0     | Survived (C + CL) |
| 1     | Death (D)         |

This transformation was performed due to the low number of transplant cases, which negatively impacted multiclass classification performance.

---

## Data Preprocessing

Several preprocessing steps were applied before training the models.

### Feature Engineering

#### Age Conversion

The original age variable was stored in days.

Converted to years:

Age (years) = Age (days) / 365.25

#### Boolean Variables

The following variables were converted into binary format:

* Ascites
* Hepatomegaly
* Spiders

Mapping:

* Yes → 1
* No → 0

#### Sex Encoding

Mapping:

* Male → 1
* Female → 0

#### Edema Encoding

Categorical edema values were transformed into numerical values.

---

## Missing Value Treatment

Missing values were identified in several laboratory measurements.

Numerical variables were imputed using median values:

* Cholesterol
* Copper
* Triglycerides
* Platelets
* Alk_Phos
* SGOT
* Prothrombin
* Stage

Categorical variables were imputed using the most frequent value:

* Ascites
* Hepatomegaly
* Spiders
* Drug

---

## Machine Learning Models

Three supervised learning algorithms were evaluated.

### K-Nearest Neighbors (KNN)

Characteristics:

* Distance-based classifier
* Requires feature scaling
* Sensitive to class imbalance

### Random Forest

Characteristics:

* Ensemble learning
* Multiple decision trees
* Robust against overfitting
* Handles non-linear relationships

### XGBoost

Characteristics:

* Gradient Boosting framework
* State-of-the-art performance for tabular data
* Efficient handling of feature interactions
* Strong predictive capability

---

## Experimental Setup

### Train-Test Split

* Training Set: 80%
* Test Set: 20%

Stratified sampling was applied to preserve class distribution.

### Feature Scaling

Standardization was applied only to KNN:

* StandardScaler

Random Forest and XGBoost were trained using the original feature space.

---

## Results

### Model Performance

| Model         | Accuracy |
| ------------- | -------- |
| KNN           | 79.0%    |
| Random Forest | 86.9%    |
| XGBoost       | 86.9%    |

### XGBoost Classification Report

| Class    | Precision | Recall | F1-Score |
| -------- | --------- | ------ | -------- |
| Survived | 0.86      | 0.94   | 0.90     |
| Death    | 0.89      | 0.75   | 0.81     |

Overall Accuracy:

86.9%

Macro F1-Score:

86%

---

## Feature Importance Analysis

Feature importance was evaluated using:

* Random Forest Feature Importance
* XGBoost Feature Importance

The most relevant clinical variables were associated with liver function deterioration and disease progression indicators.

Examples include:

* Bilirubin
* Albumin
* Prothrombin
* Stage
* Copper

---

## Technologies Used

### Programming Language

* Python 3.10+

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* XGBoost
* SciPy

---

## Installation

Clone the repository:

```bash
git clone https://github.com/heitoliv/Predictive-Pacient-Cirrhosis.git
```

Enter the project directory:

```bash
cd Predictive-Pacient-Cirrhosis
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the environment:

Linux/macOS:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Open Jupyter Notebook:

```bash
jupyter notebook
```

Run:

```text
cirrhosis_predctive.ipynb
```

---

## Conclusion

The comparative evaluation demonstrated that XGBoost achieved the best predictive performance, reaching an accuracy of 86.9% in mortality prediction for cirrhosis patients.

The results indicate that ensemble learning methods, especially gradient boosting approaches, are highly effective for clinical outcome prediction using structured medical datasets.

---

## Author

Heitor Oliveira

Machine Learning | Data Science | Predictive Analytics
