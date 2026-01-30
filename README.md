# Game Analytics Case Study

## 📌 Project Overview
This project analyzes player engagement, funnel conversion, A/B testing outcomes, and churn reduction in a mobile game using statistical modeling and data visualization. It demonstrates an end-to-end analytics workflow, from data exploration to actionable insights for retention and monetization.

---

## ⚠️ Important Note on Dataset
**Note**:  
This dataset is a small sample (100 rows) for reproducibility and confidentiality. The full dataset contains approximately 1 million rows, reflecting realistic player behavior in production environments. Analyses were performed on the complete dataset; use this sample for demonstration only.

---

## 🔍 Key Objectives & Scope
The project covers the following analytical stages:

- Data cleaning and quality checks
- Exploratory Data Analysis (EDA) of player patterns
- Funnel analysis across milestones (install → purchase)
- A/B testing for churn reduction (daily bonus impact)
- Statistical validation (z-tests, p-values, confidence intervals)
- Linear regression (OLS) for session time drivers
- Visualization of key metrics and regression effects
- Insight extraction for game design optimization

---

## 🛠️ Tools & Technologies
- **Python**
- **Pandas & NumPy** – data manipulation
- **Matplotlib / Seaborn** – visualization
- **Statsmodels** – statistical modeling
- **Jupyter Notebook** – analysis and experimentation

---

## 📊 Key Insights
- Daily bonus increases purchase conversion by 59.2% (1.6× uplift, p < 0.001).
- Level 5 completion boosts session time by +18.36 min, a critical churn point.
- Funnel shows highest churn at Level 5; optimizing here reduces drop-offs.
- Linear regression (R² = 0.871) identifies engagement drivers for retention.

---

## ▶️ How to Run the Project
1. Clone the repository:
   ```bash
   git clone https://github.com/Rana-Scientist/game-analytics-case-study.git
   
   ```
2. Navigate to the directory:
   ```bash
   cd game-analytics-case-study
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Run the main notebook:
   ```bash
   jupyter notebook Notebook/Game_Analytics.ipynb
   ```

---

## 📁 Repository Structure
- `Notebook/` – Jupyter notebooks (main analysis and data generation)
- `Data/` – Sample datasets
- `Images/` – Output visualizations
- `requirements.txt` – Python dependencies
- `Data_Dictionary.txt` – Data descriptions

---

## 📝 License
MIT

## 👤 Author
Rana Touqeer Attique 
Touqeerattiq@gmail.com
https://www.ranadatascientist.com/
https://www.linkedin.com/in/rprof
