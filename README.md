# Power Consumption Analysis

An end-to-end data analysis and machine learning project focused on exploring and modeling electrical power consumption data. 

## 📌 Overview
This project processes time-series data from IoT electrical devices (recording `voltage` and `current`) to compute `power` consumption and identify patterns, anomalies, and high-power usage segments. It was originally developed as a machine learning assignment and has since been refined into a standalone exploratory data analysis (EDA) and modeling project.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-Learn
- **Environment:** Jupyter Notebook

## 📂 Repository Contents
- **`test.ipynb`**: The main Jupyter Notebook containing all data cleaning, feature engineering (e.g., calculating power from voltage and current), exploratory data analysis, and machine learning models.
- **`for_assign.csv` / `for_assign.xlsx`**: The raw electrical time-series datasets containing `device_timestamp`, `voltage`, and `current`.
- **`high_power_segments.csv`**: An output dataset containing isolated segments where the power consumption exceeded typical thresholds.
- **Documentation**: Includes PDFs detailing the original business problem and project requirements.

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/farhanrhine/IoT-Power-Consumption-Analysis.git
   cd IoT-Power-Consumption-Analysis
   ```

2. **Install dependencies using `uv`:**
   This project uses `uv` for lightning-fast environment and dependency management.
   ```bash
   uv sync
   ```

3. **Run the Notebook:**
  manually open the jupyter notebook and run the cells

## 📊 Key Findings & Methodology
- **Data Transformation**: Engineered a `power` feature by computing `Voltage * Current`.
- **Exploratory Analysis**: Visualized power consumption categories (Idle, Low, Medium, High) to understand appliance energy usage.
- **Insights**: Conducted a thorough analysis of peak power times and isolated high-power usage segments for further evaluation.

---

