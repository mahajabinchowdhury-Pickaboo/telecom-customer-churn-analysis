# Telecom Customer Churn Analysis & Retention Strategy

## Programme Context

This project was developed as part of the **GCI World 2026 September Programme**, organized by the Matsuo-Iwasawa Laboratory at the University of Tokyo.

As part of the programme's practical learning experience in data science, machine learning, and business applications, this project applies predictive analytics to a real-world business problem: customer churn in the telecommunications industry.

**Programme:** GCI World 2026 September  
**Institution:** The University of Tokyo – Matsuo-Iwasawa Laboratory   
**Programme Website:** https://weblab.t.u-tokyo.ac.jp/en/lecture/gci/

## Project Overview

This project focuses on predicting customer churn in the telecommunications industry and developing a data-driven customer retention strategy using Python and LightGBM. The analysis identifies customers who are more likely to discontinue their services and explores how predictive analytics can support targeted retention initiatives.

The project combines Data Science and Business Analytics that includes data preprocessing, exploratory data analysis, machine learning applications, customer risk segmentation to translate results into actionable business recommendations.

## Business Problem

Customer churn is a major challenge for telecommunications companies because losing existing customers can affect revenue and long-term business growth.

The objective of this project is to analyze customer data, identify potential churn patterns, predict customers at risk of leaving, and propose targeted retention strategies to help improve customer loyalty.

## Project Objectives

- Analyze customer data to identify patterns associated with churn.
- Perform data cleaning, preprocessing, and exploratory data analysis (EDA).
- Develop a machine learning model to predict customer churn.
- Evaluate model performance using relevant classification metrics.
- Identify high-risk customer segments.
- Propose data-driven customer retention strategies.

## Dataset

The analysis uses two datasets:

- `Client.csv`
- `Record.csv`

The datasets are merged using `Customer_ID` to create a consolidated customer dataset.

**Note:** The original datasets are not included in this repository. Please ensure you have authorized access to the data before running the notebook.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- LightGBM
- Google Colab / Jupyter Notebook

## Methodology

The project follows these key steps:

1. **Data Loading & Integration:** Import and merge the two datasets using the customer ID.
2. **Data Preprocessing:** Examine missing values, assess data quality, and prepare the dataset for analysis.
3. **Exploratory Data Analysis:** Explore customer characteristics and identify patterns related to churn.
4. **Feature Preparation:** Prepare relevant features for machine learning while excluding unsuitable identifiers and selected variables.
5. **Model Development:** Train a LightGBM classification model to predict customer churn.
6. **Model Evaluation:** Assess predictive performance using accuracy, precision, recall, and ROC-AUC.
7. **Customer Risk Segmentation:** Identify high-risk customers for targeted retention efforts.
8. **Business Recommendations:** Develop a customer retention proposal based on the analytical findings.

## Model Performance

The LightGBM model achieved the following results on the held-out test data:

| Evaluation Metric | Result |
|---|---:|
| ROC-AUC | 0.694 |
| Accuracy | 63.5% |
| Recall | 64.2% |
| Precision | 63.0% |
| Top-decile Test Churn Rate | 78.96% |
| Held-out Churn Captured | 15.93% |

These results indicate that the model can help identify customer segments with relatively higher churn risk. However, its predictive performance is moderate and should be improved and validated before real-world deployment.

## Business Recommendations

Based on the analysis, the project proposes a 60-day controlled customer retention experiment.

The proposed strategy includes:

- Prioritizing the highest-risk 10% of customers.
- Offering tailored device-fit recommendations.
- Conducting personalized plan reviews.
- Providing service recovery support to customers experiencing service-related issues.
- Comparing retention outcomes against a randomized holdout group.

The proposed financial analysis uses illustrative assumptions. Actual retention improvements and financial benefits would need to be measured through the experiment.

## Limitations

- The model demonstrates moderate predictive performance.
- The proposed retention strategy has not been validated through a real-world experiment.
- Financial projections rely on assumptions rather than observed campaign outcomes.
- Further model tuning, validation, and testing on more recent customer data are recommended.

## How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries.
3. Obtain access to `Client.csv` and `Record.csv`.
4. Update the notebook's dataset paths to match your local environment or Google Drive location.
5. Open the notebook using Google Colab or Jupyter Notebook.
6. Run the cells sequentially to reproduce the analysis.

## Project Deliverables

- Jupyter Notebook containing the data analysis and machine learning workflow.
- A PDF file containing the business proposal outlining the customer retention strategy.
- Dataset folder containing two datasets used in this project
- Output folder containing visual results
