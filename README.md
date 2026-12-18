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


# Assignment 4 – HDFS Log Anomaly Detection

## Project Overview
This project focuses on detecting abnormal HDFS block sessions using machine learning techniques. It uses the **HDFS_v1** dataset from **LogHub**.

The project compares three classification approaches:
1. Majority Class Classifier (Baseline)
2. Logistic Regression
3. Random Forest

The objective is to identify anomalous HDFS sessions while considering the imbalance between normal and anomalous records.

## Dataset Information
The primary input files are:
- `Event_occurrence_matrix.csv`
- `anomaly_label.csv`

### Dataset Summary
- **Total block sessions:** 575,061
- **Normal sessions:** 558,223
- **Anomalous sessions:** 16,838
- **Event features:** E1–E29

> **Note:** The dataset files must be obtained separately and placed in the notebook's expected data directory. Do not assume they are included in this repository.

## Project Structure
```text
Group11_HDFS_Anamoly_Detection/
├── assignment-4/
│   ├── notebooks/
│   │   └── HDFS_Anomaly_Detection_A4.ipynb
│   ├── results/
│   │   ├── HDFS_Model_Comparison.csv
│   │   ├── HDFS_Feature_Importance.csv
│   │   ├── HDFS_Error_Analysis.csv
│   │   └── figures/
│   └── report/
│       └── Assignment_4_Report.pdf
├── README.md
├── requirements.txt
└── .gitignore

```
 ##References
1. Breiman, L. (2001). Random forests. Machine Learning, 45, 5–32. https://doi.org/10.1023/A:1010933404324
2. He, H., & Garcia, E. A. (2009). Learning from imbalanced data. IEEE Transactions on Knowledge and Data Engineering, 21(9), 1263–1284. https://doi.org/10.1109/TKDE.2008.239
3. Saito, T., & Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when evaluating binary classifiers on imbalanced datasets. PLOS ONE, 10(3), e0118432. https://doi.org/10.1371/journal.pone.0118432
4. Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. Journal of Machine Learning Research, 12, 2825–2830. https://jmlr.org/papers/v12/pedregosa11a.html


