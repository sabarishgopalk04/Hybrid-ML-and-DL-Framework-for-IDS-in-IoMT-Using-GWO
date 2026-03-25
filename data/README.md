# Dataset Information

This project uses an ICU healthcare network dataset for intrusion detection in IoMT environments.

## Dataset Description
The dataset contains network traffic records labeled for intrusion detection tasks, including:
- Normal traffic
- Known attack classes (for supervised learning)
- Multi-class attack categories

It is used for:
- Binary classification (normal vs attack)
- Multi-class classification (different attack types)

## Files Required
Place the following files in this directory:

- ICU Healthcare binary.csv
- ICU Healthcare 3 classes.csv

## Data Source
The dataset is obtained from a publicly available research source / Kaggle dataset.

https://www.kaggle.com/datasets/faisalmalik/iot-healthcare-security-dataset

## Instructions
1. Download the dataset from the source
2. Place the files in this `data/` folder
3. Ensure file names match exactly as specified

## Notes
- The dataset is not included in this repository due to size and distribution constraints
- Preprocessing steps are handled in the notebook