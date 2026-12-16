Fraud Detection Dashboard - Power BI | Python | SQL | Power BI | 100K Banking Transactions
Author: Gloris Prema | Hamilton, ON | Synthetic Banking Data
Stack: Python | SQL (SQLite) | GROUP BY, JULIANDAY | Power BI (DAX)
Data Note
Note: Synthetic data — large transactions are capped at $10,000, which is why you see repeated max values in the High Risk table.
Executive Dashboard
KPIs:
26K Fraud Count$15M Total Fraud Amount$2M Online Withdrawal Fraud$4.72M Q-Rule ImpactTop Branch: Hamilton Downtown | Top Channel: OnlineHigh-Risk Deep Dive - $3.01M Proof
54 High-Risk Transactions WHERE Amount > $5,000Channel: OnlineFunnel: 100K Raw -> 99,000 Cleaned -> 3,684 Online Withdrawal Fraud -> 54 High-Risk > $5,000 = $3.01MVelocity Analysis - Fast Money Movement
237 Velocity Customers CheckedAvg Days Between Deposit & Withdrawal: 4.10 daysMost Withdrawals happen in 1 to 4 days — Money leaves fastPhase 1: Python + SQL - Banking_project_cleaned.ipynbpythonimport sqlite3, pandas as pd
con = sqlite3.connect('banking_project_cleaned.db')sql-- Q-Rule
SELECT COUNT(*) FROM transactions WHERE Channel='Online' AND Amount>500 AND Is_Fraud=1
-- Result: 3,684 flags, $4.72M

-- High-Risk Deep Dive
SELECT * FROM transactions WHERE Channel='Online' AND Amount>5000 AND Is_Fraud=1
-- Result: 54 flags, $3.01M

-- Velocity: JULIANDAY self-join to find Deposit within 7 days of WithdrawalPhase 2: Power BI - Fraud_Dashboard.pbix
DAX: HighRiskAmount = CALCULATE(SUM(Amount), Channel="Online", Amount>5000)
Files in this Repo
Banking_project_cleaned.ipynb - Main codeFraud_Dashboard.pbix - Dashboardq_velocity_final.csv - Q-Rule + Velocity proofrisk_view.csv - Risk Bucket proofFraud Detection Dashboard.png - Executive screenshotHigh Risk Online Transaction.png - High-Risk screenshot 54 / $3.01MVelocity Analysis.png - Velocity screenshot 237 / 4.10 daysTools
Python, SQL, Power BI, DAX
Contact
Gloris Prema | Hamilton, ON | Open to Data Analyst roles
