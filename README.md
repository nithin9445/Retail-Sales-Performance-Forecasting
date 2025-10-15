# Retail Sales Performance & Forecasting (Ireland)

Ready-to-run project showcasing **end-to-end data analysis** (clean → analyze → visualize → forecast) on a realistic, synthetic **Irish retail** dataset (Jan 2022 – Sep 2025). Perfect for a **Data Analyst internship portfolio in Ireland**.

## 📦 What's Inside
- `data/raw/orders_ireland_2022_2025.csv` – synthetic daily orders (city/county, category, price, revenue, profit)
- `notebooks/01_eda.ipynb` – exploratory data analysis (KPIs, trends, cohorts)
- `notebooks/02_forecasting.ipynb` – monthly revenue forecasting (SARIMAX) + accuracy
- `src/data_prep.py` – reproducible data cleaning/feature engineering
- `src/forecast.py` – script version of forecasting pipeline
- `dashboards/PowerBI_instructions.md` – how to build the same KPIs in Power BI
- `reports/figures/` – saved charts
- `requirements.txt`, `LICENSE`, `.gitignore`

## 🚀 Quickstart
```bash
# 1) Create & activate a virtual environment (optional but recommended)
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 2) Install dependencies
pip install -r requirements.txt

# 3) Explore data
jupyter notebook notebooks/01_eda.ipynb

# 4) Run forecasting
jupyter notebook notebooks/02_forecasting.ipynb
# or from terminal:
python src/forecast.py
```

## 🧠 Business Questions Answered
- Which **cities/counties** drive revenue and profit in Ireland?
- Which **product categories** perform best?
- What are the **seasonal patterns** (e.g., Christmas, Black Friday)?
- What is the **forecasted revenue** for the next 6 months?

## 📊 Power BI (Optional)
See `dashboards/PowerBI_instructions.md` to import the CSV and build:
- Revenue & profit by month
- Top categories/subcategories
- City heatmap
- Forecast vs. actual

## ✅ Talking Points for CV/LinkedIn
- Built an end-to-end sales analytics pipeline on Irish retail data (2022–2025).  
- Created KPI dashboards and performed time-series forecasting (SARIMAX).  
- Demonstrated measurable forecasting accuracy on a holdout set.

---

**Author:** Gaddam Nithin Reddy  
**Location:** Dublin, Ireland
