# Harmonizing Health: Vocal Biomarkers in COVID-19 Detection 🎤🧬

An innovative approach using **vocal biomarkers** to detect and monitor COVID-19 and other respiratory diseases. By analyzing subtle changes in voice and respiratory sounds, this system provides a **non-invasive, fast, and scalable diagnostic solution**.

---

## Authors
- @Dipin-Raj  
- @Merry K P  

---

## Abstract
Vocal biomarkers are emerging as a **powerful, non-contact method** for detecting respiratory illnesses. Leveraging **deep learning architectures** and audio signal analysis (MFCCs, spectrograms), the system identifies patterns in voice recordings linked to COVID-19.  

It aims to **enhance early detection**, support remote monitoring, and provide a **reliable complement to traditional diagnostics**.

---

## System Overview
The system uses **CNN, DNN, RNN, LSTM, GRU, and LGBM**, optimized with **Optuna**. Features such as **spectrograms, MFCCs, and time-frequency characteristics** are extracted from cough and voice recordings.  

These models classify **COVID-19 positive and negative cases**, enabling **rapid, remote screening**.

---

## Methodology

### 1. Data Collection & Preprocessing
- Respiratory sounds collected from COVID-19 positive and negative patients.  
- Noise removal, normalization, and augmentation applied to enhance **data quality and model robustness**.

### 2. Feature Extraction
- Spectrograms, MFCCs, and time-frequency features extracted from audio recordings.  

<p align="center">
  <img src="https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/IMAGES/Cycle.png" width="500"/>
</p>

### 3. Model Training
- Deep learning models trained with **cross-validation** for better generalization.  
- **Optuna** used for hyperparameter tuning to maximize accuracy, recall, and F1 score.  

<p align="center">
  <img src="https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/IMAGES/methodology.png" width="500"/>
</p>

---

## Results

The models achieved **strong accuracy and reliability** in differentiating COVID-19 positive and negative cases.

### Algorithm Performance Comparison

| Algorithm | Accuracy | VAL ACC | Recall | F1_Score |
|-----------|---------|---------|--------|----------|
| CNN       | 0.88    | 0.83    | 0.84   | 0.85     |
| DNN       | 0.86    | 0.80    | 0.82   | 0.84     |
| GRU       | 0.78    | 0.79    | 0.00   | 0.00     |
| LGBM      | 0.80    | 0.78    | 0.94   | 0.88     |
| LSTM      | 0.82    | 0.80    | 0.96   | 0.89     |
| RNN       | 0.87    | 0.80    | 0.18   | 0.26     |

### Sample Audio Features

<p align="center">
  <img src="https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/IMAGES/SPECTO_1.png" width="450"/>
  <br>Spectrogram Example
</p>

<p align="center">
  <img src="https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/IMAGES/WAVE_1.png" width="450"/>
  <br>Sound Wave Example
</p>

- **Interactive LSTM Results:** [View HTML Output](https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/RESULT/LSTM_COV_RESULT.html)

---

## Conclusion
This study demonstrates the **power of vocal biomarkers** as a **non-invasive, accurate diagnostic tool**. By combining **deep learning and audio analysis**, it enables:

- Early detection of COVID-19 and other respiratory diseases  
- Remote monitoring for healthcare providers  
- Foundation for smartphone-based personal health applications  

Future work includes expanding datasets, improving models, and integrating **mobile app deployment** for real-time monitoring.

---

## Code
The full codebase for **COVID-19 Vocal Biomarkers Detection** is available in this repository.

---

## Documentation
Refer to the full documentation for detailed methodology, implementation steps, and experimental results.
