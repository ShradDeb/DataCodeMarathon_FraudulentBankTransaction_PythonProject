# Fraudulent Bank Transaction Analysis

## Project Overview

This project analyzes simulated bank transaction data to identify unusual transaction behavior and potential fraud patterns. The workflow combines exploratory data analysis, feature engineering, anomaly detection, clustering, and baseline predictive modeling to understand which transaction attributes may indicate suspicious activity.

The analysis is built in Python using a Jupyter Notebook and focuses on transaction-level behavior such as transaction amount, account balance, login attempts, transaction duration, customer occupation, channel, and transaction timing.

## Business Problem

Financial institutions process thousands of transactions across online, ATM, and branch channels. Some transactions may look normal individually but become suspicious when compared against customer behavior, transaction frequency, login behavior, or transaction amount patterns.

The goal of this project is to explore transaction data and build analytical methods that can help flag transactions requiring further review.

## Key Objectives

- Clean and explore a simulated bank transaction dataset
- Analyze customer, transaction, channel, and account-level patterns
- Engineer time-based features using previous transaction timestamps
- Identify high-value and unusual transactions
- Apply unsupervised anomaly detection techniques
- Compare potential fraud detection approaches using clustering and Isolation Forest
- Build a baseline supervised model using simulated fraud labels
- Communicate insights through visualizations and model outputs

## Dataset

The dataset contains **2,512 transaction records** and includes banking transaction details, customer demographics, account activity, device information, and channel information.

### Main Dataset Files

- `Python_Capstone_bank_transactions_data_2.csv`  
  Original transaction dataset

- `updated_dataset_with_timedifference.csv`  
  Enhanced dataset with an additional `TimeDifference` feature

- `Fraudulent_Bank_transaction.ipynb`  
  Main analysis notebook

- `About the Project File.docx`  
  Dataset description and project reference notes

## Data Dictionary

| Column | Description |
|---|---|
| `TransactionID` | Unique transaction identifier |
| `AccountID` | Unique customer account identifier |
| `TransactionAmount` | Monetary amount of the transaction |
| `TransactionDate` | Date and time of the transaction |
| `TransactionType` | Credit or debit transaction type |
| `Location` | U.S. city where the transaction occurred |
| `DeviceID` | Device used to complete the transaction |
| `IP Address` | IP address associated with the transaction |
| `MerchantID` | Merchant identifier |
| `Channel` | Transaction channel such as Online, ATM, or Branch |
| `CustomerAge` | Age of the customer |
| `CustomerOccupation` | Customer occupation category |
| `TransactionDuration` | Time taken to complete the transaction, in seconds |
| `LoginAttempts` | Number of login attempts before transaction completion |
| `AccountBalance` | Account balance after the transaction |
| `PreviousTransactionDate` | Previous transaction timestamp for the account |
| `TimeDifference` | Time difference between transactions, generated during feature engineering |

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- K-Means Clustering
- DBSCAN
- Isolation Forest
- Random Forest Classifier

## Project Workflow

### 1. Data Loading and Initial Review

The project begins by importing the transaction dataset and reviewing its structure, shape, data types, missing values, and summary statistics.

### 2. Data Cleaning and Preprocessing

The notebook checks for missing values, validates unique counts, converts date fields, and prepares numerical and categorical variables for analysis.

### 3. Exploratory Data Analysis

Exploratory analysis includes:

- Distribution of transaction amounts
- Distribution of account balances
- Transaction duration patterns
- Login attempt behavior
- Transaction type frequency
- Channel-level transaction volume
- Customer occupation patterns
- Correlation analysis across numerical features

### 4. Feature Engineering

A time-based feature, `TimeDifference`, is created to measure the time gap between transactions. This feature helps analyze transaction frequency and identify unusual timing behavior.

### 5. High-Value Transaction Analysis

Transactions above the 95th percentile are flagged as high-value transactions. These records are analyzed by transaction amount, channel, and customer behavior to identify potential outliers.

### 6. Anomaly Detection

The project uses multiple unsupervised techniques to detect suspicious transactions.

#### K-Means Clustering

K-Means is used to group transactions based on numerical features such as `TransactionAmount` and `TransactionDuration`. Transactions far from their cluster centroids are flagged as potential anomalies.

#### DBSCAN

DBSCAN is used to identify dense clusters and isolate noise points. Transactions classified as noise are treated as potential fraud outliers.

#### Isolation Forest

Isolation Forest is applied to detect unusual transactions using features such as:

- Transaction amount
- Transaction duration
- Account balance
- Login attempts

The model flags approximately 5% of transactions as potential anomalies based on the configured contamination rate.

### 7. Predictive Modeling

Because the dataset does not include a confirmed fraud label, a simulated `IsFraud` target variable is created for demonstration purposes. A Random Forest Classifier is then used as a baseline supervised learning model.

The model evaluation includes:

- Classification report
- Precision, recall, and F1-score
- Confusion matrix
- ROC curve

> Note: Since the fraud labels are simulated, the supervised model should be treated as a demonstration of modeling workflow rather than a production-ready fraud detection model.

## Key Findings

- Most numerical features show skewed distributions and outliers, especially `TransactionAmount`, `TransactionDuration`, and `AccountBalance`.
- Correlation between most numerical variables is weak to moderate, suggesting that fraud signals may require multivariate or anomaly-based approaches.
- K-Means and Isolation Forest each flagged a subset of transactions as potential anomalies.
- DBSCAN identified a smaller group of extreme outliers.
- Login attempts, transaction timing, account balance, and transaction amount are useful features for detecting unusual transaction behavior.
- The supervised fraud model struggled with fraud detection because the target label was simulated and imbalanced.

## Repository Structure

```text
.
├── Fraudulent_Bank_transaction.ipynb
├── Fraudulent_Bank_transaction copy.ipynb
├── Python_Capstone_bank_transactions_data_2.csv
├── Python_Capstone_bank_transactions_data_2 copy.csv
├── updated_dataset_with_timedifference.csv
├── About the Project File.docx
└── README.md
```

## How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd <your-repository-name>
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

```text
Fraudulent_Bank_transaction.ipynb
```

### 5. Update the Dataset Path

If needed, update the CSV file path in the notebook so it points to the dataset inside your local repository folder.

Example:

```python
df = pd.read_csv("Python_Capstone_bank_transactions_data_2.csv")
```

## Visualizations Included

The notebook includes visualizations such as:

- Histograms with KDE curves
- Boxplots
- Correlation heatmaps
- Pie charts for categorical variables
- Bar charts by transaction channel and transaction type
- Cluster plots for K-Means anomaly detection
- Isolation Forest anomaly scatter plots
- Confusion matrix
- ROC curve

## Limitations

- The dataset is simulated and should not be treated as real banking data.
- The dataset does not include verified fraud labels.
- Supervised modeling is based on a simulated `IsFraud` label.
- The current model is exploratory and should not be used in production without validated fraud labels, domain review, model calibration, and risk controls.

## Future Improvements

- Add real or validated fraud labels
- Improve feature engineering using account-level transaction history
- Add rolling transaction frequency features
- Add geolocation anomaly checks
- Add device and IP behavior scoring
- Tune Isolation Forest, DBSCAN, and K-Means parameters
- Compare additional models such as XGBoost, Logistic Regression, and Autoencoders
- Address class imbalance using SMOTE, class weights, or threshold tuning
- Build an interactive dashboard in Tableau, Power BI, or Streamlit

## Tableau Reference

A Tableau fraud transaction dashboard reference was included in the project notes. It can be used as inspiration for future dashboard development.

## Author

**Shraddha Debata**

## Acknowledgment

This project uses a simulated banking transaction dataset designed for fraud detection, anomaly identification, transaction behavior analysis, and machine learning practice.
