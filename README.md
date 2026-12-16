# Fraud Detection Dashboard - Power BI | Python | SQL | 100K Banking Transactions

Author: Gloris Prema | Hamilton, ON | Synthetic Banking Data
Stack: Python | SQL (SQLite) | GROUP BY, JULIANDAY | Power BI (DAX)

### Data Note
- Synthetic data - large transactions are capped at $150,000, which is why you see repeated max values in the High Risk table.

### Executive Dashboard
- 26K Fraud Count
- $15M Total Fraud Amount
- $2M Online Withdrawal Fraud
- $4.72M Q-Rule Impact
- Top Branch: Hamilton Downtown | Top Channel: Online
- ![Dashboard 1](Fraud%20Detection%20Dashboard.png)

### High-Risk Deep Dive - $3.01M Proof
- 54 High-Risk Transactions WHERE Amount > $5,000
- Channel: Online
- Funnel: 100K Raw -> 99,000 Cleaned -> 3,684 Online Withdrawal Fraud -> 54 High-Risk > $5,000 = $3.01M
- ![Dashboard 2](High%20Risk%20Online%20Transaction.png)

### Velocity Analysis - Fast Money Movement
- 237 Velocity Customers Checked
- Avg Days Between Deposit & Withdrawal: 4.10 days
- Most Withdrawals happen in 1 to 4 days - Money leaves fast
- ![Dashboard 3](Velocity%20Analysis.png)

### Phase 1: Python + SQL - Banking_project_cleaned.ipynb
- Q-Rule: Channel='Online' AND Amount>500 AND Is_Fraud=1 = 3,684 flags, $4.72M
- High-Risk: Channel='Online' AND Amount>5000 AND Is_Fraud=1 = 54 flags, $3.01M
- Velocity: JULIANDAY self-join to find Deposit within 7 days of Withdrawal

### Phase 2: Power BI - Fraud_Dashboard.pbix
- DAX: HighRiskAmount = CALCULATE(SUM(Amount), Channel="Online", Amount>5000)

### Files in this Repo
- Banking_project_cleaned.ipynb - Main code
- Fraud_Dashboard.pbix - Dashboard
- q_velocity_final.csv - Q-Rule + Velocity proof
- risk_view.csv - Risk Bucket proof
- Fraud Detection Dashboard.png - Executive screenshot
- High Risk Online Transaction.png - High-Risk screenshot 54 / $3.01M
- Velocity Analysis.png - Velocity screenshot 237 / 4.10 days

### Tools
- Python, SQL, Power BI, DAX

### Contact
- Gloris Prema | Hamilton, ON | Open to Data Analyst roles
