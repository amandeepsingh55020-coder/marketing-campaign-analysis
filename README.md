# 📊 Marketing Campaign Analysis — Facebook vs AdWords (2019)

A data analysis project comparing the performance of two advertising platforms using A/B Testing, Hypothesis Testing, Regression, and Time Series Analysis.

---

## 🎯 Objective

To determine which ad platform — **Facebook** or **AdWords** — delivers better ROI based on clicks, conversions, and cost efficiency.

---

## 📁 Project Structure

```
marketing-campaign-analysis/
│
├── data/
│   └── marketing_campaign.csv       # Raw dataset (365 days, 2019)
│
├── marketing_analysis.ipynb         # Main Jupyter Notebook
├── README.md                        # Project documentation
└── requirements.txt                 # Python dependencies
```

---

## 📦 Dataset

| Feature | Description |
|---|---|
| Date | Jan 1 – Dec 31, 2019 |
| Ad Views | Number of times ad was shown |
| Clicks | Number of clicks on the ad |
| Conversions | Desired user actions (sales) |
| Cost | Total ad spend |
| CTR | Click-Through Rate |
| Conversion Rate | Conversions / Clicks |
| CPC | Cost Per Click |
| Cost Per Conversion | Total cost / Conversions |

---

## 🔬 Techniques Used

- ✅ **A/B Testing** — Direct campaign comparison
- ✅ **Hypothesis Testing (T-Test)** — Statistical significance
- ✅ **Linear Regression** — Predict conversions from clicks
- ✅ **Time Series Analysis** — Weekly & monthly trends
- ✅ **Co-integration Test** — Ad spend vs conversions (long-term)

---

## 📈 Key Results

| Metric | Facebook | AdWords |
|---|---|---|
| Mean Daily Conversions | ~11.7 | Significantly lower |
| Days with >15 Conversions | 47 | 0 |
| Click-Conversion Correlation | 0.87 (Strong) | 0.44 (Moderate) |
| T-Statistic | 32.8 | — |
| P-Value | < 0.05 ✅ | — |
| Regression R² Score | 0.76 | — |

**Conclusion:** Facebook is statistically more effective. Null hypothesis rejected (p < 0.05).

---

## 💡 Business Insights

- 📅 **Monday & Tuesday** show peak conversions — ideal for campaign scheduling
- 💰 **May & November** have lowest Cost Per Conversion — best months for budget allocation
- 📉 **February** has highest CPCv — reduce ad spend this month
- 🔮 Regression model predicts **13 conversions at 50 clicks**, useful for budgeting

---

## 🛠️ Tech Stack

```
Python 3.x
Pandas
NumPy
Matplotlib / Seaborn
SciPy
Scikit-learn
Statsmodels
```

---

## ▶️ How to Run

```bash
# 1. Clone the repo
git clone https://github.com/your-username/marketing-campaign-analysis.git

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open the notebook
jupyter notebook marketing_analysis.ipynb
```

---

## 👤 Author

**Your Name**  
Aspiring Data Analyst | Python · SQL · Statistics  
[LinkedIn](#) · [GitHub](#)
