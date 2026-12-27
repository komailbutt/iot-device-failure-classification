
# IoT Device Failure Classification using XGBoost

## Project Overview

This project focuses on analysing IoT device operational data and classifying different types of device failures using Machine Learning.

The project uses operational metrics such as CPU usage, memory consumption, battery level, network latency, packet loss, temperature, uptime, workload intensity and error count to identify potential device failure categories.

Exploratory Data Analysis (EDA) is performed to understand data distributions, investigate relationships between operational metrics and identify patterns across failure categories.

An XGBoost classification model is developed and evaluated to classify devices into five categories.

**Project Objective:** Explore how Machine Learning can support IoT device monitoring, failure identification and predictive maintenance applications.

## Project Objectives

- Analyse IoT device operational data.
- Perform data quality checks and Exploratory Data Analysis (EDA).
- Investigate relationships between sensor readings and failure categories.
- Develop an XGBoost multiclass classification model.
- Evaluate model performance using classification metrics.
- Analyse incorrect predictions.
- Identify important operational features.

## Dataset Information

**Dataset:** IoT Device Failure Prediction Dataset

**Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/ziya07/iot-device-failure-prediction-dataset)  

**Note:** The dataset was initially analysed and found to have issues with incorrect classification, so it has been updated and uploaded here with the name dataset.csv. 

| Property | Description |
|---|---|
| Total Records | 3,000 |
| Total Columns | 11 |
| Input Features | 9 |
| Identifier | Device_ID |
| Target Variable | Failure_Type |
| Data Type | Synthetic IoT operational data |

### Features Description

| Feature | Unit | Description |
|---|---|---|
| Device_ID | - | Unique device identifier |
| CPU_Usage | % | CPU utilization |
| Memory_Usage | % | Memory consumption |
| Battery_Level | % | Remaining battery charge |
| Network_Latency | ms | Network communication delay |
| Packet_Loss | % | Lost network packets |
| Temperature | °C | Device operating temperature |
| Uptime | Hours | Time since last restart |
| Workload_Intensity | Level | Operational workload (1–3) |
| Error_Count | Count | Number of recorded errors |

### Target Variable – Failure_Type

| Label | Failure Category |
|---|---|
| 0 | Normal |
| 1 | Battery Failure |
| 2 | CPU Failure |
| 3 | Network Failure |
| 4 | Overheat Failure |

## Project Workflow

![Pipeline](workflow.png)


## Exploratory Data Analysis (EDA)

### 1. Data Inspection and Quality Checks

- Dataset dimensions and data types.
- Missing value analysis.
- Duplicate record detection.
- Unique device identification.
- Statistical summary of numerical features.

### 2. Univariate Analysis

- Distribution of numerical operational metrics.
- Histograms with mean and median indicators.
- Analysis of skewness and data distribution.
- Workload intensity distribution.

### 3. Bivariate Analysis

- Comparison of operational metrics across failure categories.
- Boxplots to investigate feature distributions and outliers.
- Correlation analysis between numerical variables.
- Correlation heatmap to identify relationships between features.

## Model Development

### XGBoost Classifier

XGBoost (Extreme Gradient Boosting) was selected for multiclass classification.

It is a tree-based ensemble learning algorithm that builds decision trees sequentially, with each new tree attempting to improve predictions made by previous trees.

### Why XGBoost?

- Effective for structured and tabular datasets.
- Captures nonlinear relationships.
- Handles interactions between operational metrics.
- Provides feature importance scores.
- Does not require feature scaling.

### Model Configuration

| Parameter | Value |
|---|---:|
| n_estimators | 200 |
| max_depth | 5 |
| learning_rate | 0.05 |
| subsample | 0.8 |
| colsample_bytree | 0.8 |
| random_state | 42 |

### Training and Testing

The dataset was divided using an 80:20 train-test split.

| Dataset | Records | Percentage |
|---|---:|---:|
| Training | 2,400 | 80% |
| Testing | 600 | 20% |

Stratified sampling was used to maintain class distribution across training and testing datasets.

## Model Evaluation

The XGBoost model was evaluated using:

- Accuracy
- Macro Precision
- Macro Recall
- Macro F1-Score
- Classification Report
- Confusion Matrix

### Evaluation Results

| Metric | Score |
|---|---:|
| Accuracy | 97.67% |
| Macro Precision | 96.76% |
| Macro Recall | 95.33% |
| Macro F1-Score | 95.97% |

These results indicate strong classification performance on the synthetic test dataset.

## Prediction Error Analysis

Incorrect predictions were investigated to understand where and why the model misclassified devices.

The analysis included:

- Comparing actual and predicted failure categories.
- Inspecting operational features of incorrectly classified devices.
- Investigating overlapping patterns between CPU and overheating failures.
- Examining battery and network-related misclassifications.
- Evaluating whether sensor readings appeared consistent with assigned failure labels.

This investigation highlighted that some predictions appeared operationally reasonable despite differing from the dataset's assigned labels.

## Key Outcomes

- Analysed 3,000 synthetic IoT device records.
- Identified operational patterns across five failure categories.
- Developed an XGBoost multiclass classification model.
- Achieved 97.67% test accuracy and 95.97% macro F1-score.
- Investigated incorrect predictions using individual device features.
- Identified potential inconsistencies between operational readings and assigned failure labels.
- Highlighted the importance of data quality and label validation.

## Limitations

- The dataset is synthetically generated and may not fully represent real-world IoT device behaviour.
- Failure labels may not always perfectly align with observed operational metrics.
- Some failure categories have overlapping operational characteristics.
- The dataset contains device-level records rather than continuous real-time sensor time series.
- Battery percentage alone cannot fully establish battery health or confirm a battery failure.
- The model classifies existing operational records rather than forecasting future failures.


## Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Environment | Jupyter Notebook |
| Version Control | Git, GitHub |


## Install Dependencies

pip install -r requirements.txt. You can find requirements.txt file above.



## Disclaimer

This project is developed for educational and experimental purposes. The dataset is synthetic, and the reported model performance should not be interpreted as validated real-world IoT failure prediction performance. But it gives a good direction to learn how to process IoT dataset.

## 👤 Author

**Komail Butt**

[LinkedIn](https://linkedin.com/in/komail-butt) · [Portfolio](https://komailbutt.github.io/)

---
