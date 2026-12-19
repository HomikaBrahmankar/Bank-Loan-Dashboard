# Bank-Loan-Dashboard

1. Bank Loan Dashboard: 
A multi-page interactive business intelligence dashboard built to monitor lending activity, portfolio health, borrower profiles and loan repayment performance across Summary, Overview and Details views.

3. Short Description: 
The Bank Loan Report is a multi-page Power BI dashboard built as my first dashboard project (learned via YouTube) to track loan applications, funded principal, repayments, interest rates, and debt-to-income (DTI) metrics across borrower segments. It separates healthy "Good Loans" from "Bad Loans" while offering drill-down filtering by loan status, purpose, grade and state to support lending risk and portfolio analysis.

4. Tech Stack: 
The dashboard was built using the following tools and technologies:
A)Power BI Desktop – Main data visualization platform used to design the multi-page report (Summary, Overview, and Details).
B)SQL – Used for querying, aggregating, and analyzing the loan dataset.
C)DAX – Used for KPI calculations, Month-to-Date (MTD) and Month-over-Month (MoM) tracking, Good vs. Bad loan segmentation and dynamic measure selection.
D)File Format – .pbix for development and .png for dashboard previews.

5. Data Source: 
I got the data from a YouTube channel in Excel format.
The dataset covers 38.6K loan applications totaling $435.8M in funded amount and $473.1M in amount received. It includes loan attributes such as loan status (Fully Paid, Current, Charged Off), issue date, term (36 months, 60 months), borrower state, employment length, loan purpose, home ownership (MORTGAGE, RENT, OWN), loan grade/sub-grade, interest rate, installment and borrower DTI.

6. Business Problem:
The bank needs to closely monitor its lending portfolio and repayment health, yet raw loan records make it difficult to quickly assess overall performance and borrower risk.
Key questions such as: How much total amount has been funded and received overall (as well as MTD and MoM)? What share of loans are not being repaid? Which loan purposes drive the most applications, and which loan terms carry higher repayment risk?
• Goal of the Dashboard: To give the bank one simple place to track Good vs. Bad Loans, top loan purposes, funded and received amounts (with MTD/MoM trends), and individual loan details.

8. Key Insights:
* Total funded amount is $435.8M against $473.1M received across 38.6K applications, with MoM growth across applications (6.9%), funded amount (13.0%) and
  repayments (15.8%).
* 86.2% of applications are Good Loans while 13.8% are Bad Loans (Charged Off), leaving a $28.2M gap between funded ($65.5M) and received ($37.3M).
* Charged Off loans show a higher average interest rate (13.88%) and DTI (14.00%) than Fully Paid loans (11.64% interest, 13.17% DTI).
* Monthly repayments grow consistently from $28M in January to $58M in December.
* 36-month loans account for 62.3% of repayments versus 37.7% for 60-month loans.
* Repayments are led by Debt consolidation, borrowers with 10+ years of tenure, and MORTGAGE / RENT segments.
* The largest $35,000 funded loans in the details view mostly sit in grades E–G at 19%–23% interest.

8. Business Impact:
the bank can make smarter and safer lending decisions. It helps them spot high-risk loans early and set stricter checks for borrowers with higher debt or lower credit grades, which can lower the number of unpaid loans. It also shows which terms and customer groups bring in the most reliable repayments, allowing the bank to promote safer 36-month loans and focus on steady borrowers like those consolidating debt or with 10+ years of work experience. Finally, tracking monthly trends and repayments in one place helps the bank manage its cash flow and plan ahead for busy year-end periods.

9. Report Snapshots
![Dashboard Preview ](https://github.com/HomikaBrahmankar/Bank-Loan-Dashboard/blob/main/Summary%20Dashboard.png)





                                

