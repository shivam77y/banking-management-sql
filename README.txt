Banking SQL Practice Dataset

Files included:
- banking_demo_mysql.sql   -> Full MySQL database schema + insert statements
- branches.csv
- customers.csv            -> 500 customers
- employees.csv
- accounts.csv
- cards.csv
- loans.csv
- beneficiaries.csv
- transactions.csv

Dataset summary:
- Branches: 10
- Customers: 500
- Employees: 60
- Accounts: 759
- Cards: 430
- Loans: 131
- Beneficiaries: 1007
- Transactions: 14983

Practice ideas:
1. Basic SELECT, WHERE, ORDER BY, LIMIT
2. GROUP BY and HAVING
3. INNER JOIN / LEFT JOIN across customers, accounts, transactions, loans
4. Subqueries: customers with balance above average
5. Window functions: rank top spenders by month
6. Date and time analysis using YEAR(), MONTH(), DATE(), HOUR()
7. Stored procedures, triggers, views
8. CASE WHEN for transaction classification
9. Indexing and query optimization
10. Data cleaning checks:
   - failed transactions
   - dormant/closed accounts
   - pending KYC customers

Example tasks:
- Find top 20 customers by total balance
- Monthly transaction volume for each branch
- Customers who have loans but no credit card
- Average balance by account type
- Failed transaction percentage by mode
- Accounts with no transaction in last 180 days
- Daily deposits vs withdrawals
- Branch with highest number of active accounts
- Customers added in the last quarter of a year
- Highest EMI loan in each loan type
