# Hybrid Machine Learning and Deep Learning Framework for Intrusion Detection in IoMT Using Grey Wolf Optimizer

## Overview
The rapid adoption of Internet of Medical Things (IoMT) devices in healthcare has significantly increased the attack surface for cyber threats. Traditional intrusion detection systems (IDS) are often rule-based and fail to detect evolving or zero-day attacks.

This project presents a hybrid intrusion detection framework that integrates optimization, machine learning, and deep learning techniques to improve detection performance in IoMT environments.

---

## Key Contributions
- Implementation of a **hybrid IDS** combining feature optimization and dual-layer detection
- Use of **Grey Wolf Optimization (GWO)** for selecting an optimal subset of features
- Deployment of **Random Forest (RF)** for accurate classification of known attacks
- Integration of an **Autoencoder (AE)** for detecting unknown and zero-day attacks
- Reduction of false positives while maintaining high detection accuracy

---

## Methodology

### 1. Data Preprocessing
- Removal of irrelevant attributes
- Handling categorical features using one-hot encoding
- Train-test split with stratification to preserve class distribution

### 2. Feature Selection (GWO)
Grey Wolf Optimization is used to search for an optimal feature subset.  
Each candidate solution represents a binary mask over features, evaluated using a fitness function based on macro F1-score.

### 3. Known Attack Detection (Random Forest)
A Random Forest classifier is trained on the selected features to identify known attack patterns.

### 4. Unknown Attack Detection (Autoencoder)
- Trained only on normal samples
- Learns compressed representations of normal behavior
- Uses reconstruction error to detect anomalies

### 5. Hybrid Decision Mechanism
- If Autoencoder classifies a sample as normal → Random Forest prediction is used  
- If Autoencoder detects anomaly → sample is classified as attack  

---

## Project Structure

```text
Hybrid-ML-DL-IDS-IOMT-GWO/ 
│
├── notebooks/
│   └── iomt_ids.ipynb
│
├── src/
│   └── model.py
│
├── data/
│   └── README.md
│
├── results/
│
├── README.md
│
├── requirements.txt
│
└── .gitignore
```
---

## Dataset
The project uses an ICU healthcare network dataset for intrusion detection.

Due to size and distribution constraints, the dataset is not included in this repository.

**Instructions:**
1. Download the dataset from the original source (e.g., Kaggle or research repository)
2. Place the files inside the `data/` directory

Expected files:
- `ICU Healthcare binary.csv`
- `ICU Healthcare 3 classes.csv`

---

## Installation

Clone the repository:
https://github.com/sabarishgopalk04/Hybrid-ML-and-DL-Framework-for-IDS-in-IoMT-Using-GWO


Install dependencies:
pip install -r requirements.txt


---

## Usage

Run the notebook:

notebooks/IoMT_IDS.ipynb

Or execute scripts (if modularized):

python src/model.py


---

## Evaluation Metrics
- Accuracy  
- Precision  
- Recall  
- F1-Score (Macro)  
- Confusion Matrix  

---

## Results
The hybrid model demonstrates:
- Improved detection of **known attacks** using Random Forest  
- Effective identification of **unknown attacks** via Autoencoder  
- Reduced false positives compared to traditional IDS approaches  

(Include graphs or confusion matrices in the `results/` folder for better presentation)

---

## Limitations
- Performance depends on dataset quality and representativeness  
- Autoencoder threshold selection may affect anomaly detection sensitivity  
- Computational cost increases with optimization iterations  

---

## Future Work
- Real-time deployment in IoMT environments  
- Integration with federated learning for privacy-preserving detection  
- Exploration of advanced deep learning architectures  

---

## License
This project is for academic and research purposes.
