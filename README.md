# 🛵 Food Delivery Time — Exploratory Data Analysis

Exploratory analysis of **1,000 food-delivery orders** to understand what drives delivery time: distance, weather, traffic, time of day, vehicle type, preparation time and courier experience.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-visualization-4C72B0)

<p align="center"><img src="assets/distance_vs_time.png" width="70%" alt="Distance vs delivery time"/></p>

## What's covered

- Data quality check: no duplicates, ~3% missing values in weather / traffic / time of day / experience (dropped).
- Vehicle mix and **average delivery time per vehicle type**.
- New feature: **delivery time after preparation** (`Delivery_Time_min − Preparation_Time_min`) to isolate the time spent on the road.
- Distance vs. on-road time, broken down by **weather** and **vehicle** — bikes cover short trips far faster than cars in traffic.

## Dataset

`data/Food_Delivery_Times.csv` — 1,000 orders, 9 columns:
`Order_ID, Distance_km, Weather, Traffic_Level, Time_of_Day, Vehicle_Type, Preparation_Time_min, Courier_Experience_yrs, Delivery_Time_min`

## Run it

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook notebooks/food_delivery_eda.ipynb
```

**Next step:** a regression model (e.g. gradient boosting) on these features to predict delivery time.

---
Built by **Mostafa Eliwa** · [GitHub](https://github.com/mostafaeliwaa)
