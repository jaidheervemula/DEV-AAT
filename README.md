# Exploring Global CO₂ Emissions: Trends, Drivers and Inequalities (1990–2022)

**Data Exploration and Visualization (23CS5PCDEV) – AAT Project, B.M.S. College of Engineering**

| Name | USN |
|---|---|
| Vemula Venkata Jaidheer | 1BF24CS333 |
| Thejesh Vepati Balaji | 1BF24CS319 |
| Yatin Dakshiraju | 1BF24CS336 |
| Talpuru Chethan Reddy | 1BF24CS314 |

**SDG addressed:** SDG 13 – Climate Action

## Dataset
Our World in Data – CO₂ and Greenhouse Gas Emissions: https://github.com/owid/co2-data
Raw: 56,269 rows × 79 columns · Cleaned: 7,181 rows × 27 columns, 218 countries, 1990–2022.

## Key findings
- World CO₂ grew **64.5%** from 1990 to 2022 (22.8 → 37.5 Gt); it dipped only in 2009 and 2020 (−5.3%).
- The **top 10 countries emit 68.6%** of world CO₂; China alone emits 31.2%.
- GDP per capita vs CO₂ per capita: **r = 0.91** (log-log).
- The lowest-emitting 50% of people produce only **14.1%** of CO₂.
- Carbon intensity of GDP fell on every continent (Europe −66.8%).
- India: 3rd-largest total emitter, but 1.98 t per person vs a world average of 4.67 t.

## Project structure
```
CO2_Emissions_EDA.ipynb      # full analysis (cleaning → EDA → statistics)
owid-co2-data.csv            # raw dataset
data/co2_cleaned_1990_2022.csv
figures/                     # 15 charts produced by the notebook
report/DEV_AAT_Report_CO2_Emissions.pdf
requirements.txt
```

## How to run

[Open in Colab](https://colab.research.google.com/github/jaidheervemula/DEV-AAT/blob/main/CO2_Emissions_EDA.ipynb)

**Google Colab (no installation needed):** open the notebook on GitHub → click "Open in Colab" (or go to colab.research.google.com → GitHub tab → paste this repo URL) → Runtime → Run all.

**On your own computer:**
```
pip install -r requirements.txt
jupyter notebook CO2_Emissions_EDA.ipynb
```
Then choose Kernel → Restart & Run All.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, pycountry-convert, Jupyter.
