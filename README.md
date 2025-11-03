# 🧠 EEG Motor Imagery Classification (BCI Project)

This project implements a **Brain–Computer Interface (BCI)** pipeline for classifying **motor imagery EEG signals** into four categories:

- 🖐️ **Left Hand**
- 🤚 **Right Hand**
- 🦶 **Both Feet**
- 👅 **Tongue**

The goal of this project is to build a **machine learning-based pipeline** capable of decoding imagined movements from EEG signals, with the long-term vision of controlling a **robotic rover** in real time.

---

## 🚀 Project Overview

Motor imagery is a cognitive process where a person imagines performing a movement without actually executing it. EEG signals captured during motor imagery contain distinct neural patterns—especially over the motor cortex—that can be classified using machine learning.

This project implements the **full offline BCI classification workflow**:

✅ Data loading & preprocessing  
✅ Feature extraction (CSP, FFT, PSD, Wavelets)  
✅ ML/DL model training  
✅ Evaluation & visualization  
✅ Extendable design for real-time deployment  

---

## 📚 Dataset

This project uses the **BCI Competition Graz Motor Imagery Dataset**, which provides:

- Multi-channel EEG signals  
- **4-class motor imagery tasks**  
- Trial markers and event labels  
- Sampling rates: **250 Hz or 512 Hz**  

Typical dataset format includes:

- `.mat` files  
- Raw EEG signals  
- Event labels  
- Trial start–end boundaries  

---

## 🧩 Pipeline Architecture

### 🔹 1. Preprocessing
- Bandpass filtering: **1–45 Hz**
- Artifact removal  
- Epoch extraction  
- Signal normalization  
- Selecting motor cortex channels  

---

### 🔹 2. Feature Extraction
- **Common Spatial Patterns (CSP)** — key for MI classification  
- **FFT** (frequency-domain features)  
- **Power Spectral Density (PSD)** using Welch’s method  
- **Wavelet Transform** (time-frequency analysis)  

---

### 🔹 3. Model Training

Models tested include:

| Model | Description |
|-------|-------------|
| **SVM** | Best classical model for CSP features |
| **CNN** | Learns spatial–temporal EEG structure |
| **LDA** | Fast and reliable baseline classifier |
| **LSTM** | Captures temporal sequence patterns |

---

### 🔹 4. Evaluation
- Overall accuracy  
- Class-wise accuracy  
- Confusion matrix  
- Cross-validation performance  

---

## 🧪 Results Summary

- Successfully performed **4-class motor imagery classification**
- Achieved high classification accuracy after preprocessing  
- **CSP + SVM** pipeline delivered the best performance among classical ML methods  
- Deep learning architectures (CNN/LSTM) improved learning of spatial–temporal patterns  

---

## 📦 Tech Stack

- **Python**
- **MNE** – EEG preprocessing  
- **NumPy / Pandas** – data handling  
- **SciPy** – signal processing  
- **scikit-learn** – ML models  
- **matplotlib / seaborn** – visualizations  
- **PyTorch / TensorFlow** (optional for deep learning)

---

## ✅ Future Work
- Real-time EEG streaming  
- Live motor imagery detection  
- Integration with **Raspberry Pi**  
- Robotic rover movement control  

---

## 📌 Author
**Servani Veeranki**  
Machine Learning & BCI Enthusiast  
GitHub: [github.com/servaniveeranki](https://github.com/servaniveeranki)

---

## ⭐ Contributions  
Pull requests and suggestions are welcome!  
Feel free to open issues or contribute to improvements.

---
