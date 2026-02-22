# 🔌 Global EV Charging Infrastructure Gap Analysis

A data analysis project identifying underserved countries in EV charging 
infrastructure and simulating optimal investment strategies for 10,000 new chargers.

---

## 📌 Project Overview

As EV adoption accelerates globally, charging infrastructure hasn't kept pace — 
especially in developing markets. This project quantifies the gap between EV 
stock and charger availability across 60 countries, ranks them by a custom 
deficit score, and models three distinct investment allocation strategies.

**Key Questions Answered:**
- Which countries are most underserved relative to their population?
- How does charger coverage correlate with EV adoption?
- What's the most equitable way to allocate 10,000 new chargers?

---

## 📊 Key Findings

| Metric | Value |
|---|---|
| Countries analyzed | 60 |
| Countries with full data | 28 |
| Best covered country | Lithuania (20.67 per 100k) |
| Most underserved country | China (deficit score: 1.0000) |
| Average coverage | 0.85 chargers per 100k people |

---

## 🗂️ Data Sources

| Dataset | Source | Countries |
|---|---|---|
| EV Stock (BEV + PHEV) | IEA Global EV Data Explorer | 42 |
| Charger locations | Open Charge Map API | 68 |
| Population | World Bank API | 208 |

---

## 📐 Metrics Explained

- **chargers_per_100k** — Total chargers per 100,000 population. Primary coverage metric.
- **chargers_per_ev** — How many EVs share one charger. Lower = better infrastructure.
- **deficit_score** — Min-max normalized inverse of chargers_per_100k. Score of 1.0 = most underserved.

---

## 💰 Investment Simulation (10,000 new chargers)

Three strategies were modeled:

| Strategy | Logic | Top Recipient |
|---|---|---|
| Equal | 167 chargers per country | All equally |
| Population-weighted | Proportional to population share | India |
| Gap-weighted | Proportional to deficit score | Austria |

---

## 📁 Project Structure
```
ev-infrastructure-analysis/
│
├── data/
│   ├── merged_clean.csv          # Final cleaned dataset (60 countries, 7 cols)
│   ├── world_bank_population_raw.csv
│   ├── ocm_chargers_raw.csv
│   └── iea_ev_data_raw.zip
│
├── notebook/
│   └── ev_gap_analysis.ipynb     # Main analysis notebook (51 cells)
│
├── charts/
│   ├── chart1_top_covered.png
│   ├── chart2_underserved.png
│   ├── chart3_simulation.png
│   └── chart4_scatter.png
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## ⚙️ Setup & Running
```bash
# Clone the repo
git clone https://github.com/Rishit2105/ev-infrastructure-analysis.git
cd ev-infrastructure-analysis

# Create and activate virtual environment
python -m venv venv
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Launch notebook
jupyter notebook notebook/ev_gap_analysis.ipynb
```

---

## ⚠️ Known Limitations

- Fast charger ratio is estimated at 25% for all countries (OCM API returned 0 for this field)
- 32 of 60 countries lack IEA EV stock data, so chargers_per_ev is only available for 28 countries
- Country name standardization required manual mapping across 3 datasets

---

## 👤 Author

**Rishit Gupta**  
[GitHub](https://github.com/Rishit2105)