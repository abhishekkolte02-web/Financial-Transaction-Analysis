# Financial-Transaction-Analysis
## Overview
This project analyzes financial transaction data to understand customer behavior, transaction trends, and fraud patterns.

## Tools Used
- SQL (MySQL)
- Python (Pandas)
- Power BI

## Key Insights
- Identified top-performing channels and cities
- Analyzed customer spending patterns
- Calculated fraud transaction percentage
- Built an interactive dashboard

## Files Included
- SQL Queries
- Python Notebook
- Raw & Cleaned Dataset
- Power BI Dashboard
- Project Report

### SQL Querries 
use financial;
select * from Transactions;
-- What is the overall transaction volume and value
Select COUNT(Transaction_ID) as Total_Transaction, sum(Amount) AS Total_value, avg(Amount) as Avg_value from transactions;

-- Which Payment channel is most used and generates highest value?
select Channel, round(sum(Amount),2) as Total_value, count(transaction_ID) as Total_transaction from Transactions
group by Channel
order by Total_value desc;

-- which merchant category generates most revenue
select Merchant_Category,round(sum(Amount),2) as Total_value from Transactions
group by Merchant_Category 
order by Total_value desc;

-- Which cities contribute the most to transaction value?
select City, round(sum(Amount),2) as Total_value from Transactions
group by City
order by Total_value desc;

-- which Income group contribute more to spending
select Income_Bracket, round(sum(Amount),2) as Spendings from transactions 
group by Income_Bracket 
order by Spendings desc;
 
 -- Which Account Type has a higher transaction value
 select Account_Type, round(sum(Amount),2) as Transaction_value from transactions 
group by Account_Type 
order by Transaction_value desc;

-- What is percentage of fraud transactions 
select (sum(case when Fraud_Flag = 1 then 1 else 0 end)*100/count(transaction_id)) as fraud_percentage from Transactions;

-- Which Channel has more fraud transactions 
select Channel,sum(case when Fraud_Flag = 1 then 1 else 0 end) as Fraud_Transaction from Transactions
group by channel
order by Fraud_Transaction desc; 

-- How do transactions changes over time?

Select Month,Round(sum(Amount),
2) as Total_Amount from Transactions
Group by Month 
Order by Month ;

-- Top 5  Contributing cities or categories
select City,Round(sum(Amount),2) as Total_value from transactions
group by City 
order by Total_value desc
limit 5;

-- Top 5 Spending Customers 
select Customer_ID,round(sum(Amount),2) as Spendings from transactions
group by  Customer_ID
Order by Spendings desc
limit 5; 
## Outcome
Developed an end-to-end data analysis solution from raw data cleaning to dashboard visualization.


##Dashboard
<img width="1283" height="715" alt="image" src="https://github.com/user-attachments/assets/7449136d-223a-46b6-bc17-297229618b4c" />

