# Bank-Marketing-Subscription-Predictor

**Project Overview**
This project aims to predict the success of bank marketing campaigns. Using a dataset of over 41,000 records, I built a machine learning model to determine if a client will subscribe to a term deposit (y). This is a binary classification problem involving various social, economic, and campaign-related features.

**Dataset**
The dataset used is the Bank Marketing (Additional-Full) dataset, which includes:

Customer Profiles: Age, job, marital status, education.

Economic Indicators: Employment variation rate, consumer price index, consumer confidence index, and Euribor 3-month rate.

Campaign Details: Number of contacts, days since previous contact, and outcome of previous campaigns.

**Technical Workflow**
Exploratory Data Analysis (EDA):

Verified data shapes and types.

Checked for duplicates (15 found) and null values.

Visualized feature correlations using Seaborn heatmaps.

**Preprocessing**:

Cleaned the dataset by dropping null values and removing duplicates.

Managed multicollinearity by calculating VIF (Variance Inflation Factor) for feature selection.

**Model Building**:

Implemented Logistic Regression as the primary classifier.

Split the data into training and testing sets to evaluate generalization.

**Evaluation**:

Measured performance using Accuracy Score from sklearn.metrics.

**Technologies Used**
Language: Python

**Libraries: Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn**

**How to Run**
Clone the repository.
Install dependencies: pip install pandas scikit-learn seaborn matplotlib.

Run the LogisticRegression.ipynb notebook in Jupyter or Google Colab.
Install dependencies: pip install pandas scikit-learn seaborn matplotlib.

Run the LogisticRegression.ipynb notebook in Jupyter or Google Colab.
