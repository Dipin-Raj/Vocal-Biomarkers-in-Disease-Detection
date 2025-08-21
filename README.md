# Harmonizing Health: Vocal Biomarkers in COVID-19 Detection 🎤🧬

An innovative approach using **vocal biomarkers** to detect and monitor COVID-19 and other respiratory diseases. The system captures and analyzes subtle changes in voice and respiratory sounds to provide a **non-invasive, fast, and scalable diagnostic tool**.

---

## Authors
- @Dipin-Raj   

---

## Abstract
Vocal biomarkers are emerging as a **powerful, non-contact method** for detecting respiratory diseases. This project leverages **deep learning architectures** and audio signal analysis (MFCCs, spectrograms) to identify patterns in voice recordings linked to COVID-19.  

The system aims to **enhance early detection**, improve remote monitoring, and provide a **reliable complement to traditional medical diagnostics**.

---

## System Overview
The project employs deep learning models including **CNN, DNN, RNN, LSTM, GRU**, and **LGBM**, optimized with **Optuna** for hyperparameter tuning. Audio features such as **spectrograms, Mel Frequency Cepstral Coefficients (MFCCs), and time-frequency characteristics** serve as input to the models.  

The models classify voice and cough recordings from COVID-19 positive and negative patients, enabling **rapid, remote, and non-invasive screening**.

---

## Methodology

### 1. Data Collection & Preprocessing
- Voice and respiratory sounds collected from COVID-19 positive and negative cases.  
- Noise removal, normalization, and augmentation applied for consistency and robustness.  

### 2. Feature Extraction
- Spectrograms, MFCCs, and time-frequency features derived from respiratory sounds.  

![Cycle of Detection](https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/IMAGES/Cycle.png)

### 3. Model Training
- Models: CNN, DNN, RNN, GRU, LSTM, LGBM  
- Optimized with **Optuna** and validated using **k-fold cross-validation**  
- Performance measured using **accuracy, recall, F1 score, and confusion matrices**  

![Methodology](https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/IMAGES/methodology.png)

---

## Results
The models achieved **high accuracy and reliability** in differentiating COVID-19 positive from negative cases. CNN and DNN showed the best validation metrics, while LSTM and LGBM were effective in handling sequential respiratory features.

### Sample Outputs
- **Spectrogram Example**  
![Spectrogram](https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/IMAGES/SPECTO_1.png)

- **Sound Wave Example**  
![Sound Wave](https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/IMAGES/WAVE_1.png)

- **Interactive LSTM Results**: [View HTML Output](https://github.com/Dipin-Raj/Vocal-Biomarkers-in-Disease-Detection/blob/main/COV_19/RESULT/LSTM_COV_RESULT.html)

---

## Conclusion
This project demonstrates the **potential of vocal biomarkers** as a **non-invasive, efficient diagnostic tool** for COVID-19 and respiratory diseases.  

By combining **deep learning with audio analysis**, it lays the groundwork for **future smartphone applications**, enabling real-time personal health monitoring and early intervention.

---

## Code
The full codebase for **COVID-19 Vocal Biomarkers Detection** is available in this repository.  

---

## Documentation
Refer to the complete project documentation for **detailed methodology, model architectures, and experimental results**.
