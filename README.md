# BETH Dataset: Anomaly Detection and Machine Learning Analysis

A comprehensive cybersecurity anomaly detection project using the BETH dataset, featuring exploratory data analysis, feature engineering, and machine learning model implementation for identifying malicious activity in honeypot systems.

## 📊 Project Overview

This project analyzes the **BETH (Behavioral Event Tracking in Honeypots) dataset**, a large-scale cybersecurity collection designed for anomaly detection research. The dataset contains over **8 million real-world data points** collected from 23 honeypots deployed on a major cloud provider, capturing both benign and malicious activity.

### What is BETH?

The BETH dataset captures kernel-level process events and DNS network traffic from Ubuntu 18.04 hosts running in Docker containers. Using eBPF (extended Berkeley Packet Filter), it tracks low-level system activity including:
- Process creates, clones, and kills
- DNS queries
- Modern benign OS/cloud activity
- Real attacks (botnet setup, cryptomining, lateral movement)

**Dataset Source**: [BETH on Kaggle](https://www.kaggle.com/datasets/katehighnam/beth-dataset) | [GitHub Project](https://github.com/JamBelg/Beth-project)

## 🎯 Project Goals

This project implements and evaluates multiple machine learning approaches for:
1. **Anomaly Detection**: Identifying suspicious and malicious activity in honeypot systems
2. **Binary Classification**: Distinguishing between benign and malicious process events
3. **Feature Engineering**: Extracting meaningful patterns from kernel-level process logs
4. **Model Comparison**: Benchmarking various ML algorithms on real-world cybersecurity data

## 📁 Dataset Structure

### Data Collection
- **Duration**: ~5 non-contiguous hours
- **Honeypots**: 23 stand-alone systems vulnerable via SSH
- **Total Events**: 8,004,918 process and network events
- **Benchmark Subset**: 1.14M process logs from 13 hosts
- **Data Split**: 60% train / 20% validation / 20% test

### Features

| Feature Category | Examples | Description |
|-----------------|----------|-------------|
| **Process Logs** | `processId`, `userId`, `eventId`, `returnValue`, `args` | 14 raw features capturing kernel-level process events |
| **Network Logs** | `SourceIP`, `DnsQuery`, `DnsAnswerTTL` | DNS traffic providing holistic network view |
| **Labels** | `sus` (suspicious), `evil` (malicious) | Manually applied binary labels |

### Key Features Used in Models
- `processId`: Process identifier
- `parentProcessId`: Parent process identifier
- `userId`: User identifier (binarized: <1000 indicates OS processes)
- `mountNamespace`: Namespace information
- `eventId`: Type of system event
- `argsNum`: Number of arguments
- `returnValue`: Return code (-1 for errors, 0/positive for success)

## 🔍 Exploratory Data Analysis (EDA)

The [EDA notebook](Notebooks/EDA.ipynb) includes comprehensive analysis:

### 1. **Data Exploration**
- Distribution analysis of `sus` and `evil` labels across train/validation/test sets
- Statistical summaries and data quality checks
- Timestamp analysis (time since reboot)

### 2. **Feature Analysis**
- Correlation analysis across all features
- Entropy and variation studies to compare datasets
- Process name distribution analysis
- Event type frequency analysis

### 3. **Data Insights**
- Strong correlation between `userId` and malicious labels
- High correlation between `processId` and `threadId` (potential redundancy)
- ~84% of test set contains malicious events
- Significant imbalance between benign and malicious samples

### 4. **Feature Engineering**
- Binary encoding of user IDs (OS vs external users)
- Return value mapping (error vs success states)
- Arguments field parsing and extraction
- Categorical variable encoding

## 🤖 Machine Learning Models

The [ML notebook](Notebooks/ML.ipynb) implements and evaluates four different approaches:

### Model Performance Summary

| Model | Accuracy | AUROC | F1-Score | Precision | Recall |
|-------|----------|-------|----------|-----------|--------|
| **Random Forest** | **95.05%** | **0.9451** | **0.9551** | 0.9624 | 0.9587 |
| **Isolation Forest** | 93.15% | 0.8500 | 0.9315 | 0.8920 | 0.9413 |
| **Logistic Regression** | 89.71% | 0.9021 | 0.9328 | 0.9125 | 0.9542 |
| **One-Class SVM** | 87.50% | 0.6050 | 0.9213 | 0.9013 | 0.9373 |

### Model Details

#### 1. Random Forest Classifier 🏆
- **Best performing model** with 95.05% accuracy
- Ensemble of 100 decision trees
- Excellent balance between precision and recall
- Robust to feature correlations and outliers

#### 2. Isolation Forest
- Unsupervised anomaly detection algorithm
- Contamination parameter: 0.1 (10% outliers)
- Strong performance on imbalanced dataset
- AUROC: 0.85

#### 3. Logistic Regression
- Baseline supervised learning approach
- Good interpretability with feature weights
- Solid performance for binary classification
- AUROC: 0.9021

#### 4. One-Class SVM
- Trained on non-outlier data only
- SGD optimization for scalability
- Lower AUROC (0.605) compared to other models
- Useful for pure anomaly detection scenarios

## 📈 Key Results

### Best Model Performance (Random Forest)
- **Test Accuracy**: 95.05%
- **Precision (Suspicious)**: 96.24%
- **Recall (Suspicious)**: 95.87%
- **F1-Score**: 0.9551
- **AUROC**: 0.9451

### Comparison to Benchmark
The original BETH paper reported Isolation Forest achieving **0.850 AUROC**. Our implementation achieves:
- ✅ Isolation Forest: **0.85 AUROC** (matches benchmark)
- ✅ Random Forest: **0.9451 AUROC** (outperforms benchmark by ~11%)

## 🛠️ Technologies Used

- **Python 3.x**
- **Data Processing**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: scikit-learn
  - `RandomForestClassifier`
  - `IsolationForest`
  - `LogisticRegression`
  - `SGDOneClassSVM`
- **Statistical Analysis**: scipy

## 📂 Project Structure

```
PFA1/
├── Data/
│   ├── labelled_training_data.csv
│   ├── labelled_testing_data.csv
│   ├── labelled_validation_data.csv
│   ├── New_train.csv (processed)
│   ├── New_test.csv (processed)
│   └── New_val.csv (processed)
├── Notebooks/
│   ├── EDA.ipynb           # Exploratory Data Analysis
│   └── ML.ipynb            # Machine Learning Models
└── README.md
```

## 🚀 Getting Started

### Prerequisites
```bash
pip install numpy pandas matplotlib seaborn scikit-learn scipy
```

### Running the Analysis

1. **Clone the repository**
```bash
git clone https://github.com/yousseftatii/PFA1.git
cd PFA1
```

2. **Download the BETH dataset**
   - Get the data from [Kaggle](https://www.kaggle.com/datasets/katehighnam/beth-dataset)
   - Place CSV files in the `Data/` directory

3. **Run the notebooks**
   - Start with `Notebooks/EDA.ipynb` for data exploration
   - Then proceed to `Notebooks/ML.ipynb` for model training

## 📊 Visualizations

The project includes comprehensive visualizations:
- Label distribution plots (evil/sus)
- Correlation heatmaps across datasets
- Entropy and variation violin plots
- ROC curves for model evaluation
- Confusion matrices
- Feature importance plots

## 🔬 Research Context

### Attack Scenarios in Test Set
The test dataset includes real-world attack scenarios:
- **Botnet deployment** (e.g., dota3.tar.gz download and execution)
- **Cryptomining** operations
- **Lateral movement** attempts
- **SSH access manipulation**
- **Memory information gathering**

### Label Definitions
- **`sus` (Suspicious)**: Outliers and unusual activity
  - External userId with systemd process
  - Infrequent daemon calls (acpid, accounts-daemon)
  - Close events without corresponding start events
  
- **`evil` (Malicious)**: Confirmed malicious external presence
  - Bash execution to list memory info
  - Removal of SSH access
  - Un-tarring of malicious files

## 📚 References

1. BETH Dataset Original Paper: [IEEE Xplore](https://ieeexplore.ieee.org/document/10179854/)
2. Dataset Repository: [GitHub - Beth-project](https://github.com/JamBelg/Beth-project)
3. Dataset Download: [Kaggle - BETH Dataset](https://www.kaggle.com/datasets/katehighnam/beth-dataset)

### Related Research
- Graph-based representations (8% AUROC improvement)
- Stream processing algorithms
- Random Forest + K-Means for behavioral profiling
- SMOTE for handling class imbalance

## 👨‍💻 Author

**Youssef Tati** ([@yousseftatii](https://github.com/yousseftatii))
- 1st Year Engineering Student at ENSIT (École Nationale des Sciences de l'Informatique de Tunis)
- Email: youssef.tati@ensit.u-tunis.tn

## 📝 License

This project is available for educational and research purposes. The BETH dataset is subject to its original license terms.

## 🙏 Acknowledgments

- BETH dataset creators and contributors
- ENSIT for academic support
- The cybersecurity research community

---

⭐ If you find this project useful, please consider giving it a star!

**Project Year**: 2024-2025 | **Institution**: ENSIT 
