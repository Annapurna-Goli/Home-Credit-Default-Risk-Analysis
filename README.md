📊 Home Credit Default Risk Analysis

A financial risk analytics project built to identify patterns influencing loan default probability using customer financial and demographic data.
Interactive dashboards were developed to analyze borrower behavior, credit exposure, and high-risk customer segments.

🗂 Dataset

Source: Kaggle – Home Credit Default Risk Dataset

Dataset Characteristics

Rows: 307,511

Columns: 121

The dataset contains financial, demographic, and behavioral information about loan applicants.

Key variables analyzed include:

Financial Variables
AMT_CREDIT
AMT_INCOME_TOTAL
EXT_SOURCE_1
EXT_SOURCE_2
EXT_SOURCE_3

Demographic Variables
CODE_GENDER
NAME_FAMILY_STATUS
CNT_CHILDREN
NAME_EDUCATION_TYPE
OCCUPATION_TYPE
NAME_HOUSING_TYPE

Employment & Contract Information
NAME_INCOME_TYPE
NAME_CONTRACT_TYPE
FLAG_OWN_CAR

Target Variable
TARGET (1 = Default, 0 = Non-Default)

⚙️ Data Preparation

Data preparation was performed using Python and Microsoft Power BI.

Key steps:

Data exploration and correlation analysis (Python)

Removing irrelevant or high-null columns

Handling missing values

Data type corrections

Feature engineering

Creating calculated metrics for risk analysis

These steps ensured the dataset was suitable for analytical visualization.

📈 Feature Engineering

Calculated metrics were created to simplify risk interpretation.

Average External Source Score

List.Average({[EXT_SOURCE_1],[EXT_SOURCE_2],[EXT_SOURCE_3]})

Default Rate

Default Rate =
DIVIDE(
SUM(data[TARGET]),
COUNT(data[TARGET])
)

Credit Score Segmentation

Customers were grouped into risk categories:

Very Low Risk

Low Risk

Medium Risk

High Risk

📊 Dashboard Overview

The project consists of three analytical dashboards.

1️⃣ Executive Summary

High-level overview of borrower distribution.

KPIs

Total Applicants

Total Defaults

Average Income

Average Credit Amount

Visual Analysis

Default Risk by Customer Age Group

Default Risk by Contract Type

Default Risk by Gender

Default Risk by Employment Category

Default Risk by Education Type

Default Risk by Occupation Type

2️⃣ Financial Risk Analysis

Focuses on financial indicators influencing loan repayment risk.

Visual Analysis

Default Risk by Credit Score Range Group

Default Risk by Income Group

Credit Amount by Target and Customer Age

Default Risk by External Source 3

Default Risk by DTI Group

3️⃣ Customer Segmentation

Analyzes borrower segments based on demographic and financial attributes.

Visual Analysis

Default Risk by Housing Type

Default Risk by Car Ownership

Default Risk by Family Status

Default Risk by Income Type

Default Risk by Number of Children

Credit Amount by Credit Score Segmentation

Key Influencer analysis identifying factors driving default risk

📌 Key Insights

Lower external credit scores are associated with significantly higher default risk.

Credit score segmentation clearly separates high-risk and low-risk borrowers.

Income type influences repayment behavior across borrower segments.

Borrower demographics such as housing type, employment category, and family status show distinct default patterns.

Financial indicators such as credit amount and income group impact borrower risk distribution.

📊 Dashboard Preview

Executive Summary Dashboard

Financial Risk Analysis Dashboard

Customer Segmentation Dashboard

(Screenshots available in the repository)

📂 Repository Structure
Home-Credit-Default-Risk-Analysis
│
├── Home Credit Dashboard.pbix
├── executive_summary.png
├── financial_risk_analysis.png
├── customer_segmentation.png
└── README.md

📬 Contact
Annapurna Goli
Email: annugoli007@gmail.com
