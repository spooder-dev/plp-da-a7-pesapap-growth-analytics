# PesaPap Growth Analytics

## Project Summary

This project analyses growth and customer behaviour for **PesaPap**, a Kenyan digital payments platform. The goal is to provide the growth team with insights into user acquisition, transaction performance, customer value, retention behaviour and the impact of a simplified onboarding experiment.

The analysis combines SQL, Python, SQLite, customer segmentation and statistical testing to answer business questions and support growth decisions.

The project includes:

- Data validation and quality checks
- SQL-based business analysis
- KPI scorecard development
- RFM customer segmentation
- Cohort retention analysis
- A/B experiment evaluation
- Business recommendations

---

# Dataset Tables

The project uses three generated datasets:

## 1. users table

Stores registered customer information.

| Column | Description |
|---|---|
| user_id | Unique identifier for each user (Primary Key) |
| signup_date | Date the user registered |
| county | User location county |
| acquisition_channel | Channel through which the user was acquired |

**Primary Key:**

`user_id`

---

## 2. transactions table

Stores customer payment activity.

| Column | Description |
|---|---|
| txn_id | Unique identifier for each transaction (Primary Key) |
| user_id | User who completed the transaction (Foreign Key) |
| txn_date | Date of transaction |
| product | Payment product used |
| amount | Transaction value |

**Primary Key:**

`txn_id`

**Foreign Key:**

`user_id` references `users.user_id`

---

## 3. experiment table

Stores onboarding experiment results.

| Column | Description |
|---|---|
| user_id | User participating in experiment (Primary Key and Foreign Key) |
| group | Experiment group (A or B) |
| converted | Whether the user completed conversion |

**Primary Key:**

`user_id`

**Foreign Key:**

`user_id` references `users.user_id`

---

# Database Structure

The CSV files are loaded into a SQLite database:

```
pesapap.db
```

The database contains:

- users
- transactions
- experiment

The tables are connected through user identifiers to allow customer-level analysis.

---

# How to Run

## 1. Clone the repository

```bash
git clone https://github.com/<username>/plp-da-a7-pesapap-growth-analytics.git
```

Navigate into the project folder:

```bash
cd plp-da-a7-pesapap-growth-analytics
```

---

## 2. Install dependencies

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

---

## 3. Generate the datasets

Run:

```bash
python generate_data.py
```

This creates:

- users.csv
- transactions.csv
- experiment.csv

---

## 4. Run the analysis notebook

Open:

```
pesapap_analysis.ipynb
```

Run all cells from beginning to end.

The notebook will:

- create `pesapap.db`
- validate the data
- execute SQL analysis
- calculate KPIs
- perform RFM segmentation
- analyse retention
- evaluate the onboarding experiment

---

# Data Validation Note

A signup-date consistency check was performed to identify transactions occurring before a user's recorded signup date.

The analysis identified 3,737 affected transactions (31.14% of transactions). These records were retained because the dataset is synthetic and removing a large proportion of transactions would significantly affect behavioural analysis.

The limitation is documented and considered when interpreting growth metrics.

---

# Key Recommendation

The simplified onboarding experience should be considered for gradual rollout because the experiment analysis indicates improved conversion performance for users exposed to the new onboarding flow.

The rollout should continue to monitor conversion quality, retention and long-term customer value to ensure the improvement translates into sustainable growth.

---

# Project Files

```
.
├── README.md
├── generate_data.py
├── requirements.txt
├── .gitignore
│
├── pesapap_analysis.ipynb
│
├── sql
│   └── queries.sql
│
└── reports
    └── growth_memo.md
```
