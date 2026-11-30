# Credit-Risk & Loan Default Intelligence

An end-to-end credit-risk analytics and early-warning system built to identify loan default patterns and high-risk borrower segments across a retail lending portfolio of **10,000 accounts** ($\text{₹}360.32\text{ Crore}$ principal).

## Key Features
* **Data Engineering Pipeline:** Automated deduplication ($10,120 \rightarrow 10,000$ records), stratified median imputation, 99th-percentile outlier winsorization, and domain risk banding.
* **Composite Credit Stress Index ($\text{CSI}$):** A custom $0\text{--}100$ borrower health metric combining Debt-to-Income ($\text{DTI}$), inverted credit score, past delinquencies, and credit utilization.
* **Predictive Default Scoring ($\text{PD}$):** A standardized Logistic Regression classifier ($\text{ROC AUC} = 0.8563$, $\text{KS} = 0.5482$) that flags active high-risk accounts ($\text{PD} > 25\%$) for early collections intervention.
* **Interactive Management Dashboard:** Built with **Python**, **Plotly**, and **Gradio**, featuring real-time KPI recalculation, regional/channel slicers, risk heatmaps, and a live high-risk borrower watchlist.

## Key Findings
* **Portfolio Baseline:** `13.67%` headcount default rate vs. `16.40%` principal-weighted Gross NPA ratio ($\text{₹}59.08\text{ Crore}$), indicating higher default severity on larger loan tickets.
* **The $\text{DTI} > 60\%$ Cliff:** Default rates surge to `66.5%` (Subprime), `50.1%` (Near-Prime), and `39.3%` (Prime) once borrower $\text{DTI}$ crosses $60\%$.
* **High-Risk Segments:** **Small Business (`16.71%`)** and **Medical Emergency (`16.29%`)** loans, along with **DSA Partner (`16.59%`)** originations, carry the highest delinquency rates.

## Quickstart
```bash
pip install pandas numpy scikit-learn plotly gradio
```
Upload `apex_fincorp_cleaned_loans.csv` into the working directory and run `Project_BA.ipynb` to launch the interactive Gradio dashboard.
