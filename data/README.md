# Dataset Documentation (`data/`)

## Source
- **Primary Benchmark:** LogHub `HDFS_v1` — https://github.com/logpai/loghub/tree/master/HDFS
- **Preprocessed Sequences:** Loglizer HDFS — https://github.com/logpai/loglizer/tree/master/data/HDFS

## Local Setup Instructions
Because `Event_occurrence_matrix.csv`, `Event_traces.csv`, `anomaly_label.csv`, and `HDFS.npz` exceed standard GitHub file-size best practices, they are excluded via `.gitignore`.
To run the full EDA notebook locally:
1. Download `HDFS_v1.zip` from LogHub and extract `anomaly_label.csv`, `Event_occurrence_matrix.csv`, `Event_traces.csv`, and `HDFS.log_templates.csv` into this `data/` folder.
2. Optionally extract `x_data.npy` and `y_data.npy` from `HDFS.npz.zip` into `data/`.
3. Run `notebooks/01_hdfs_eda_and_quality_audit.ipynb`.
