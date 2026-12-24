# SaaS Customer Churn Prediction & Revenue Analytics

 

### SQL | Python | Machine Learning | Data Visualization

 

**Author:** Khizar Hanif 

**Industry:** Technology / Software-as-a-Service (SaaS) 

**Project Type:** Data Science Portfolio Project

 

---

 

## Project Overview

 

This project demonstrates an end-to-end data analytics and machine learning workflow focused on customer churn prediction and subscription revenue analysis in the Software-as-a-Service (SaaS) industry.

 

Using SQL, Python, and machine learning, the project explores customer behavior, subscription performance, recurring revenue, and factors associated with customer churn.

 

The analysis uses three connected synthetic datasets containing:

 

- 10,000 customers

- 10,000 subscriptions

- 10,000 product usage records

 

Two machine learning algorithms, Logistic Regression and Random Forest Classification, were developed and evaluated to explore customer churn prediction.

 

The project demonstrates how relational databases, exploratory data analysis, visualization, and predictive modeling can be combined to investigate business problems.

 

---

 

## Business Problem

 

SaaS companies depend on recurring subscription revenue and customer retention.

 

Customer churn occurs when customers discontinue their subscriptions.

 

Understanding churn patterns can help businesses investigate customer engagement, identify potential retention opportunities, and assess subscription revenue exposure.

 

This project investigates:

 

1. Which customer segments have higher churn rates?

2. How does subscription plan type relate to churn?

3. Does product usage differ between churned and retained customers?

4. How does customer satisfaction relate to churn?

5. What is the estimated revenue exposure associated with churn?

6. Can machine learning models distinguish churned subscriptions from non-churned subscriptions?

 

---

 

## Technologies Used

 

| Technology | Purpose |

|---|---|

| Python | Data analysis and machine learning |

| SQL | Data extraction and analysis |

| SQLite | Relational database management |

| Pandas | Data manipulation and cleaning |

| NumPy | Numerical computing |

| Matplotlib | Data visualization |

| Seaborn | Statistical visualization |

| Scikit-learn | Machine learning |

| Google Colab | Development environment |

| GitHub | Project documentation and version control |

 

---

 

## Dataset Description

 

The project uses three synthetic datasets.

 

### Customers

 

Contains:

 

- Customer_ID

- Industry

- Company_Size

- Region

- Signup_Date

 

### Subscriptions

 

Contains:

 

- Subscription_ID

- Customer_ID

- Plan_Type

- Monthly_Fee

- Contract_Length_Months

- Subscription_Status

- Churn_Flag

 

### Product Usage

 

Contains:

 

- Usage_ID

- Subscription_ID

- Monthly_Logins

- Features_Used

- Support_Tickets

- Customer_Satisfaction

 

### Database Relationships

 

The three datasets are connected using primary and foreign keys.

 

- Customers → Subscriptions

- Subscriptions → Product Usage

 

These relationships support SQL JOIN operations across multiple tables.

 

**All records are synthetic and do not represent actual SaaS customers or companies.**

 

---

 

## Project Workflow

 

### 1. Data Import and Exploration

 

- Imported CSV datasets using Pandas.

- Examined dataset dimensions.

- Reviewed column names and data types.

- Inspected descriptive statistics.

- Identified missing values and duplicate records.

 

### 2. Data Cleaning and Validation

 

- Validated customer information.

- Checked subscription amounts and contract lengths.

- Validated churn indicators.

- Checked product usage information.

- Verified relationships between datasets.

- Exported cleaned datasets.

 

The synthetic datasets passed the implemented validation checks without requiring record removal.

 

### 3. SQL Database Creation

 

Created a SQLite database containing three relational tables:

 

- customers

- subscriptions

- usage

 

Implemented primary keys, foreign keys, and relational integrity checks.

 

### 4. SQL Revenue Analytics

 

Used SQL queries to calculate:

 

- Monthly Recurring Revenue (MRR)

- Annualized Recurring Revenue (ARR)

- Revenue by subscription plan

- Average revenue per active subscription

- Subscription churn proportion

- Estimated monthly fee exposure associated with churn

 

### 5. Advanced SQL Churn Analysis

 

Used SQL JOINs to analyze churn across:

 

- Industry

- Company size

- Region

- Subscription plan

- Product usage

- Customer satisfaction

- Support ticket frequency

 

SQL techniques included:

 

- SELECT

- INNER JOIN

- GROUP BY

- ORDER BY

- CASE WHEN

- COUNT()

- AVG()

- SUM()

 

### 6. Data Visualization

 

Created visualizations using Matplotlib and Seaborn to examine subscription performance, customer engagement, and churn patterns.

 

### 7. Machine Learning

 

Developed two classification models:

 

- Logistic Regression

- Random Forest Classifier

 

Models were trained using customer characteristics, subscription information, and product usage variables.

 

A stratified 80/20 training and testing split was used.

 

Class weighting was applied to account for the smaller proportion of churned subscriptions.

 

---

 

## Key Business Findings

 

### SaaS Revenue Performance

 

| Metric | Result |

|---|---:|

| Total Customers | 10,000 |

| Total Subscriptions | 10,000 |

| Monthly Recurring Revenue (MRR) | $1,606,328 |

| Annualized Recurring Revenue (ARR) | $19,275,936 |

| Churned Subscriptions | 1,778 |

| Subscription Churn Rate | 17.78% |

| Estimated Monthly Fee Exposure From Churn | $354,272 |

 

### Revenue Analysis

 

Active subscriptions represented approximately $1.61 million in monthly recurring fees.

 

Annualizing this amount produced an estimated recurring revenue run rate of $19.28 million.

 

The dataset contained 1,778 churned subscriptions, representing 17.78% of all subscriptions.

 

The monthly subscription fees associated with churned accounts totaled $354,272.

 

This amount represents estimated monthly fee exposure rather than verified historical revenue loss.

 

---

 

## Machine Learning Model Performance

 

Two classification algorithms were compared against a baseline model.

 

### Model Comparison

 

| Metric | Logistic Regression | Random Forest | Baseline |

|---|---:|---:|---:|

| Accuracy | 63.50% | 74.30% | 82.20% |

| Precision | 27.63% | 33.47% | 0.00% |

| Recall | 64.89% | 44.94% | 0.00% |

| F1 Score | 0.3876 | 0.3837 | 0.0000 |

| ROC-AUC | 0.6785 | 0.6954 | 0.5000 |

 

### Logistic Regression Findings

 

Logistic Regression achieved:

 

- Accuracy: 63.50%

- Recall: 64.89%

- ROC-AUC: 0.6785

 

The model correctly identified 231 of the 356 actual churn cases in the test dataset.

 

Its relatively low precision indicates that many predicted churn cases were false positives.

 

### Random Forest Findings

 

Random Forest achieved:

 

- Accuracy: 74.30%

- Precision: 33.47%

- ROC-AUC: 0.6954

 

The model correctly identified 160 of the 356 actual churn cases.

 

Random Forest achieved higher accuracy, precision, and ROC-AUC than Logistic Regression.

 

However, Logistic Regression demonstrated stronger recall and a slightly higher F1-score.

 

### Baseline Model Findings

 

The baseline classifier achieved 82.20% accuracy but identified no churn cases.

 

This illustrates why accuracy alone can be misleading when evaluating imbalanced classification datasets.

 

### Model Comparison Conclusion

 

Random Forest achieved the highest observed ROC-AUC score.

 

Logistic Regression demonstrated stronger recall, identifying 71 more churn cases than Random Forest at the selected classification threshold.

 

These results highlight the tradeoff between detecting potential churn and generating false-positive predictions.

 

Further validation would be necessary before selecting a model for practical use.

 

---

 

## Data Visualizations

 

The project includes 13 visualizations.

 

### Business Analytics

 

1. Churn rate by industry

2. Churn rate by company size

3. Churn rate by subscription plan

4. Product usage versus churn

5. Customer satisfaction versus churn

6. Estimated revenue exposure by industry

 

### Machine Learning

 

7. Logistic Regression confusion matrix

8. Logistic Regression ROC curve

9. Random Forest confusion matrix

10. Random Forest ROC curve

11. Random Forest feature importance

12. Model performance comparison

13. ROC curve comparison

 

These visualizations illustrate relationships between subscription characteristics, customer behavior, and churn outcomes.

 

---

 

## Business Recommendations

 

### 1. Monitor Customer Churn

 

Develop dashboards tracking:

 

- Churn rates

- Subscription plans

- Customer segments

- Product engagement

- Customer satisfaction

 

### 2. Investigate Product Engagement

 

Analyze whether changes in monthly logins and feature usage are associated with subscription cancellation.

 

### 3. Monitor Customer Satisfaction

 

Examine relationships between satisfaction scores, support tickets, and churn outcomes.

 

### 4. Improve Predictive Modeling

 

Future improvements could include:

 

- Cross-validation

- Hyperparameter tuning

- Classification threshold optimization

- Probability calibration

- Additional predictive variables

- More representative datasets

 

---

 

## Project Limitations

 

This project uses synthetic SaaS data.

 

Important limitations include:

 

1. The dataset does not represent actual SaaS customers.

2. Churn outcomes were artificially generated.

3. Revenue calculations use simulated subscription fees.

4. Models were evaluated using a single held-out test split.

5. Predictive performance may not generalize to real SaaS customers.

6. Additional validation would be required before business implementation.

 

The models are educational demonstrations and are not intended for production customer-retention decisions.

 

---

 

## How to Run the Project

 

1. Download the Jupyter Notebook from this repository.

2. Download the three synthetic CSV datasets.

3. Open the notebook in Google Colab.

4. Upload the CSV files to the Colab environment.

5. Run the notebook cells sequentially.

6. Review the SQL analysis, visualizations, and machine learning results.

 

### Required Python Libraries

 

```python

import pandas as pd

import numpy as np

import sqlite3

import matplotlib.pyplot as plt

import seaborn as sns

import sklearn

```

 

---

 

## Future Improvements

 

Potential future development includes:

 

- Interactive SaaS analytics dashboards

- Additional SQL queries

- More advanced classification algorithms

- Feature engineering

- Cross-validation

- Customer segmentation

- Model explainability

- More representative datasets

 

---

 

## Author

 

**Khizar Hanif**

 

Aspiring Data Scientist | Insurance Claims Professional

 

Interested in applying SQL, Python, machine learning, and data analytics to solve business problems.

 

---

 

## Disclaimer

 

This project was developed for educational and portfolio purposes using synthetic data.

 

It does not contain actual customer information and should not be interpreted as validated SaaS industry performance.
