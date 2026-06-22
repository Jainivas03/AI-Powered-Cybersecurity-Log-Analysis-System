# 🛡️ AI-Powered Cybersecurity Log Analysis System

## 📌 Overview

The AI-Powered Cybersecurity Log Analysis System is an intelligent Security Operations Center (SOC) assistant designed to automate cybersecurity log monitoring, anomaly detection, attack classification, and incident reporting. The system leverages Machine Learning and AI techniques to analyze network traffic data, identify suspicious activities, classify cyber threats, and generate actionable security insights.

This project aims to reduce manual investigation efforts, improve threat detection accuracy, and accelerate incident response in modern cybersecurity environments.

---

## 🚀 Features

- Automated log preprocessing and feature engineering
- Anomaly detection using Isolation Forest
- Attack classification using Random Forest
- Detection of suspicious network behavior
- Automated incident analysis and reporting
- Explainable security insights
- Interactive dashboard for monitoring and visualization
- Scalable architecture for large cybersecurity datasets

---

## 🏗️ System Architecture

```text
Network Logs / Dataset
          │
          ▼
Data Preprocessing
(Cleaning & Feature Engineering)
          │
          ▼
Anomaly Detection
(Isolation Forest)
          │
          ▼
Attack Classification
(Random Forest)
          │
          ▼
Incident Analysis Layer
          │
          ▼
Automated Incident Report
          │
          ▼
Dashboard / User Interface
```

---

## 🛠️ Technologies Used

### Programming Language
- Python

### Libraries
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Joblib

### Machine Learning Models
- Isolation Forest
- Random Forest Classifier

### Dataset
- CICIDS2017 Dataset

---

## 📂 Dataset

The project uses the CICIDS2017 cybersecurity dataset, which contains both normal and malicious network traffic.

### Attack Categories
- DDoS
- Brute Force
- Port Scan
- Botnet
- Web Attacks
- Infiltration

---

## ⚙️ Workflow

### Step 1: Data Collection
Load cybersecurity traffic logs from the CICIDS2017 dataset.

### Step 2: Data Preprocessing
- Remove missing values
- Handle infinite values
- Perform feature engineering
- Encode target labels

### Step 3: Anomaly Detection
Use Isolation Forest to identify suspicious traffic patterns.

### Step 4: Attack Classification
Train a Random Forest classifier to categorize attacks.

### Step 5: Incident Analysis
Analyze detected threats and generate structured security insights.

### Step 6: Report Generation
Produce automated incident reports with recommendations.

---

## 📊 Model Performance

### Anomaly Detection
- Model: Isolation Forest
- Purpose: Detect abnormal network behavior

### Attack Classification
- Model: Random Forest Classifier

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-Score

---

## 📈 Sample Output

```text
Status: Suspicious

Attack Type: DDoS

Severity: High

Recommendation:
- Block source IP
- Enable traffic filtering
- Monitor network activity
```

---

## 💡 Future Enhancements

- Real-time log streaming using Apache Kafka
- SIEM integration (Splunk, QRadar, Sentinel)
- LLM-powered threat explanation
- MITRE ATT&CK framework integration
- Threat intelligence enrichment
- Cloud deployment support

---

## 🎯 Project Objectives

- Reduce manual log analysis effort
- Improve cybersecurity threat detection
- Minimize false positives
- Automate incident reporting
- Enhance SOC analyst productivity

---

## 📁 Project Structure

```text
Cybersecurity-Log-Analysis/
│
├── dataset/
│   ├── cybersecurity_clean.csv
│
├── models/
│   ├── anomaly_model.pkl
│   ├── classifier_model.pkl
│
├── notebooks/
│   ├── model_training.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── anomaly_detection.py
│   ├── attack_classification.py
│   ├── report_generator.py
│
├── app.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ▶️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/AI-Cybersecurity-Log-Analysis.git
cd AI-Cybersecurity-Log-Analysis
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Project

```bash
python app.py
```



---

## 📜 License

This project is developed for academic and research purposes.
