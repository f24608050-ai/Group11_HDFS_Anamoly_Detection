# Machine Learning-Based IT System Log Anomaly Detection and Early Warning System

**Course:** Data Science
**Group:** Group 11  
**Members:**
- Muhammad Hammad Malik (`F24608004`)
- Ali Asghar Hussain (`F24608064`)
- Muhammad Zain Alvi (`F24608040`)
- Syed Mohsin Ali Shah (`F24608050`)
- Chaudhry Muhammad Ibrahim (`F24608031`)

---

## Project Overview
Distributed storage systems such as the Hadoop Distributed File System (HDFS) generate massive volumes of operational log messages across NameNodes and DataNodes. Manually inspecting logs to identify replication failures, block corruption, or node exceptions is slow and error-prone. This project develops a supervised machine learning pipeline to classify block-level HDFS log traces (`BlockId` sessions) as **Normal** or **Anomalous**, evaluate early-warning prefix detection feasibility, and present actionable alerts on an IT operations monitoring dashboard.

## Repository Structure
```text
├── data/
│   ├── HDFS.log_templates.csv      # 29 Drain-parsed HDFS event templates (E1–E29)
│   └── README.md                   # Data dictionary & local dataset setup guide
├── notebooks/
│   └── 01_hdfs_eda_and_quality_audit.ipynb  # Task 4 & 5 Data Quality Audit & EDA Notebook
├── reports/
│   ├── figures/                    # High-resolution EDA visualizations (300 DPI)
│   └── Group11_Assignment3_Report.docx
├── src/
│   └── eda_pipeline.py             # Standalone Python script for Data Quality & EDA
├── .gitignore
├── README.md
└── requirements.txt
```

## Quickstart & How to Run
1. **Clone the repository and install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Place raw LogHub HDFS files in `data/`:**
   Copy `anomaly_label.csv`, `Event_occurrence_matrix.csv`, `Event_traces.csv`, and (optionally) `x_data.npy` & `y_data.npy` into `data/`.
3. **Run the Exploratory Data Analysis & Data Quality Audit:**
   - Open `notebooks/01_hdfs_eda_and_quality_audit.ipynb` in VS Code, Jupyter, or Google Colab and run all cells, **or**
   - Run the standalone script:
     ```bash
     python src/eda_pipeline.py
     ```

## References
1. Xu, W., Huang, L., Fox, A., Patterson, D., & Jordan, M. I. (2009). *Detecting large-scale system problems by mining console logs*. SOSP 2009.
2. Zhu, J., He, S., He, P., Liu, J., & Lyu, M. R. (2023). *Loghub: A Large Collection of System Log Datasets for AI-driven Log Analytics*. ISSRE 2023.
3. He, S., Zhu, J., He, P., & Lyu, M. R. (2016). *Experience Report: System Log Analysis for Anomaly Detection*. ISSRE 2016 (Loglizer).
