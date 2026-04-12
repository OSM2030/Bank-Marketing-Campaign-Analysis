# Bank Marketing Campaign Analysis
> Exploratory Data Analysis on UCI Bank Marketing Dataset

## What is this project?
A Portuguese bank ran phone call campaigns asking customers to subscribe 
to a term deposit. Out of 45,211 customers called, only 11.7% said yes.

I analyzed this data to figure out — who actually says yes, and why?

## Tools Used
- Python (Pandas, Matplotlib, Seaborn) — in Google Colab
- Tableau Desktop — for the interactive dashboard

## What I Found

**1. Students and retired people convert the most**
- Students: 28.7% conversion (almost 3x the average)
- Retired: 22.8% conversion
- Blue-collar workers convert the least at ~7%

**2. March is the best month to call customers**
- March hits 52% conversion rate
- September and December also perform well (~46%)
- May has the most calls but lowest conversion — waste of resources

**3. Richer customers subscribe more**
- Customers with negative balance: only 6.9% say yes
- Customers with high balance (2K-10K): 16.6% say yes
- Clear pattern — more savings = more willing to invest

**4. Previous campaign success is the biggest predictor**
- If a customer said YES before → 64.7% chance they say YES again
- This is 5x the average conversion rate
- Key insight: always prioritize previously successful contacts

## Business Recommendation
If I were advising this bank:
- Focus calls on students, retired, and high-balance customers
- Run campaigns in March, September, and December
- Build a priority list of customers who subscribed before
- Stop wasting budget calling blue-collar customers in May

## Files in this repo
- `BankingDataAnalysis.ipynb` — full Python analysis notebook
- `bank_marketing_tableau.csv` — cleaned dataset used for Tableau
- `dashboard_screenshot.png` — snapshot of the Tableau dashboard

## Tableau Dashboard
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/80fee2df-df41-4bb1-bf0d-e16bd5872178" />


## Dataset Source
UCI Bank Marketing Dataset — available on Kaggle
Original research: Moro et al., 2011 (EUROSIS)
