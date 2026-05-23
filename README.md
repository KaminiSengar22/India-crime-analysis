# 🔍 India Crime & Missing Persons Analysis
### Exploratory Data Analysis + Predictive Modeling | Python | Scikit-learn

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=flat&logo=pandas)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?style=flat&logo=scikit-learn)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-blue?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)

---

## 📌 Project Overview

This project performs an in-depth **Exploratory Data Analysis (EDA)** and builds a **Machine Learning model** on real-world India crime and missing persons data sourced from the **National Crime Records Bureau (NCRB)**.

The goal is to uncover hidden patterns in crime data — which cities are most unsafe, what types of crimes are most common, who are the most vulnerable victims, and can we **predict whether a case will be solved or not?**

---

## 🎯 Problem Statements Explored

- Which cities in India report the highest number of crimes?
- How has crime trended year-over-year?
- What are the most common crime types and weapons used?
- Are female victims more at risk in certain crime domains?
- Which states have the most missing persons?
- Can we predict if a reported case will be closed using ML?

---

## 📂 Project Structure

india-crime-analysis/
│
├── data/
│   ├── ipc_crimes.csv/
│   │   └── crime_dataset_india.csv      # Main IPC crimes dataset
│   └── missing_persons.csv/
│       └── cleandata.csv                # Missing persons dataset
│
├── notebooks/
│   └── crime_analysis.ipynb             # Main analysis notebook
│
├── outputs/
│   ├── chart1_top_cities.png
│   ├── chart2_yearly_trend.png
│   ├── chart3_crime_types.png
│   ├── chart4_gender.png
│   ├── chart5_monthly.png
│   ├── chart6_closure_rate.png
│   ├── chart7_weapons.png
│   ├── chart8_missing_state.png
│   ├── chart9_missing_gender_age.png
│   ├── chart10_heatmap.png
│   ├── chart11_feature_importance.png
│   └── crime_model.pkl                  # Saved ML model
│
├── requirements.txt
└── README.md


---

## 📊 Dataset Details

| Dataset | Source | Records | Features |
|---|---|---|---|
| IPC Crimes India | Kaggle (NCRB) | 40,160 | 14 |
| Missing Persons India | Kaggle (NCRB) | 2,127 | 12 |

---

## 🔎 EDA Highlights

| # | Chart | Key Insight |
|---|---|---|
| 1 | Top 10 Cities by Crime | Delhi, Mumbai lead in total reported cases |
| 2 | Year-wise Crime Trend | Steady increase from 2020 to 2022 |
| 3 | Top Crime Types | Theft, Assault, Kidnapping most common |
| 4 | Victim Gender Analysis | Female victims higher in specific crime domains |
| 5 | Monthly Crime Pattern | Certain months show crime spikes |
| 6 | Case Closure Rate | High variance across cities |
| 7 | Weapons Used | Blunt objects and poison most common |
| 8 | Missing Persons by State | UP, MP, Maharashtra highest |
| 9 | Missing — Gender & Age | Teens and young adults most vulnerable |
| 10 | Crime Heatmap | City vs Crime type cross analysis |

---

## 🤖 Machine Learning Model

**Objective:** Predict whether a reported crime case will be **Closed or Remain Open**

| Parameter | Value |
|---|---|
| Algorithm | Random Forest Classifier |
| Train/Test Split | 80% / 20% |
| Features Used | City, Crime Type, Victim Age, Gender, Weapon, Month, Year, Police Deployed |
| Target Variable | Case Closed (Yes/No) |
| **Model Accuracy** | **See notebook output** |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.10 | Core language |
| Pandas & NumPy | Data manipulation |
| Matplotlib & Seaborn | Visualizations |
| Scikit-learn | ML model |
| Joblib | Model saving |
| Jupyter Notebook | Analysis environment |

---

## ⚙️ How to Run Locally

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/india-crime-analysis.git
cd india-crime-analysis

# 2. Create virtual environment
python -m venv venv
venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Open notebook
jupyter notebook notebooks/crime_analysis.ipynb
```

---

## 👩‍💻 Author

**Kamini Sengar**
AI/ML Engineer | Python | NLP | Deep Learning

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://linkedin.com/in/YOUR_LINKEDIN)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=flat&logo=github)](https://github.com/YOUR_USERNAME)

---

## 📜 License
This project is open source under the [MIT License](LICENSE).