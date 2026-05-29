# 📊 Dataset Information

This folder contains information about the datasets used in the research paper:
> **Adaptive Lightweight Ensemble Machine Learning for Real-Time IoT Intrusion Detection on Edge Device**
> *Published in IEEE — ICSFT 2026*

---

## 📁 Files & Links

| File | Description | Link |
|------|-------------|------|
| 📄 `IoT_Intrusion.csv` | Main IoT Intrusion Detection dataset used for training & testing | [Download](https://drive.google.com/file/d/1jypYbWgPJeGbK0iPUB091xfI5-eMXI7r/view?usp=drive_link) |
| 🖼️ `images/` | Result images, confusion matrix, charts | [View Folder](https://drive.google.com/drive/folders/1Ez9aOshGo8wwP4GCdlpJ8amSVTApaIHS?usp=drive_link) |
| 📄 `Cyber IOT` | Additional cybersecurity IoT data file | [Download](https://drive.google.com/file/d/1eXOdC5Rn4K2zUk5B8Zh21TMYhhNvqDGu/view?usp=drive_link) |

---

## 📌 Dataset Details

- **NSL-KDD** — Benchmark dataset for network intrusion detection
  - Source: [University of New Brunswick](https://www.unb.ca/cic/datasets/nsl.html)

- **TON IoT** — IoT & IIoT network traffic dataset
  - Source: [UNSW Sydney](https://research.unsw.edu.au/projects/toniot-datasets)

---

## ⚙️ Usage

These datasets were used to train and evaluate an ensemble ML model combining:
- Logistic Regression
- Random Forest
- Gradient Boosting

with **adaptive weight optimization** and **mutual information-based feature selection** (15 features).

---

## 📈 Results on These Datasets

| Metric | Score |
|--------|-------|
| ✅ Accuracy | 97.8% |
| ⚡ Inference Time | < 10ms |
| 📉 False Positive Reduction | 26% |
| 📊 Generalization Improvement | 1.4% |
