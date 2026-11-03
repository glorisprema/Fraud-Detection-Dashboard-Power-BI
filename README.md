# Fraud Detection Dashboard - Power BI | Python + SQL + Power BI | 100K Banking Transactions

**Author: Gloris Prema | Hamilton, ON | Synthetic Banking Data**

**Stack:** Python (Pandas) | SQL (sqlite3, CASE, GROUP BY, JULIANDAY) | Power BI (DAX)

## Data Note
**Note:** Synthetic data — large transactions are capped at $150,000, which is why you see repeated max values in the High-Risk table.

## Executive Dashboard

![Executive Dashboard](Fraud%20Detection%20Dashboard.png)

**KPIs:**
- 26K Fraud Count
- $15M Total Fraud Amount
- $2M Online Withdrawal Fraud
- $4.72M Risk Impact
- Top Branch: Hamilton Downtown | Top Channel: Online

## High-Risk Deep Dive - $3.72M Proof

![High Risk Detail](High%20Risk%20online.png)

- 665 High-Risk Transactions WHERE Amount > $2,500
- $3.72M Sum of Amount at Risk
- Channel: Online

**Funnel:**
100K Raw -> 99,002 Cleaned -> 3,437 Online Withdrawal Fraud -> 665 High-Risk > $2500 -> $3.72M

## Phase 1: Python + SQL - Banking_project_cleaned.ipynb

Output: q_velocity.csv (20,6) and risk_view.csv (99002,18)

Python: df.to_csv('Project2_banking_cleaned_final.csv'), sqlite3.connect('banking_project_cleaned.db'), df.to_sql('banking_transaction')

SQL with pd.read_sql:
- SELECT COUNT(*) -> 99,002
- SELECT Branch, COUNT(*) GROUP BY Branch -> Hamilton Downtown, Toronto Main
- SELECT Channel, COUNT(*) WHERE Is_Fraud=1 GROUP BY Channel
- SELECT Transaction_type, SUM(Amount), COUNT(*) GROUP BY Transaction_type
- SELECT Transaction_type, COUNT(*) as Fraud_count, SUM(Amount) WHERE Is_Fraud=1 GROUP BY Transaction_type
- SELECT Channel, Transaction_type, COUNT(*), SUM(Amount) WHERE Is_Fraud=1 GROUP BY Channel, Transaction_type ORDER BY Fraud_count DESC
- Q-Velocity (20,6): SELECT with JULIANDAY self-join to find Deposit within 7 days after Withdrawal -> q_velocity.csv
- Q-Rule: WHERE Is_Fraud=1 AND Channel='Online' AND Amount>500 -> Flagged_Txn, Blocked_Amount, Avg_Fraud_Amount
- Risk Measure: SELECT CASE WHEN Amount<500 THEN 'small' WHEN Amount BETWEEN 500 AND 5000 THEN 'medium' ELSE 'Large(>5k)-flag' END as risk_bucket, COUNT(*), SUM(CASE WHEN Is_Fraud=1 THEN Amount ELSE 0 END) GROUP BY risk_bucket -> small 62,970 / medium 35,978 / Large 54
- Risk Flags (99002,18): SELECT with CASE for is_online, is_online_withdrawal_fraud (SUM=3,437), q_rule_1_500, risk_bucket -> risk_view.csv

## Phase 2: Power BI - Fraud_Dashboard.pbix

DAX: HighRiskAmount = CALCULATE(SUM(Amount), is_online_withdrawal_fraud=1, Amount>2500) -> 665 / $3.72M
Visuals: Fraud by Branch, Fraud Count by Channel, Customer Detail

## Files in this Repo

- Banking_project_cleaned.ipynb - Main code
- q_velocity.csv - 20 rows, 6 cols proof
- risk_view.csv - 99,002 rows, 18 cols proof with 3,437 flags
- Fraud_Dashboard.pbix - Dashboard
- Fraud Detection Dashboard.png - Executive screenshot
- High Risk online.png - High risk screenshot 665 / 3.72M

## Tools
Python, SQL, Power BI, DAX

## Contact
Gloris Prema | Hamilton, ON | Open to Data Analyst roles
