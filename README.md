🧠 EEG Motor Imagery Classification (BCI Project)

This project implements a Brain–Computer Interface (BCI) pipeline for classifying motor imagery EEG signals into four categories:

🖐️ Left Hand

🤚 Right Hand

🦶 Both Feet

👅 Tongue

The goal of this project is to build a machine learning-based pipeline for decoding imagined movements from EEG signals and design a system that can be extended to real-time robotic rover control.

🚀 Project Overview

Motor imagery is a cognitive process where a person imagines performing a movement without actual execution. EEG activity during motor imagery contains discriminative patterns—especially over the motor cortex—allowing ML models to classify the imagined movements.

This project covers the complete offline BCI pipeline:

 Data loading & preprocessing
 Feature extraction (CSP, FFT, PSD, Wavelets)
 ML/DL model training
 Evaluation & visualization
 Extendable structure for real-time deployment

📚 Dataset

We use the BCI Competition Dataset (Graz Motor Imagery Dataset), containing:

Multiple EEG channels

4-class motor imagery tasks

Properly annotated trials

Sampling frequency: 250 Hz / 512 Hz (varies based on version)

Data format typically includes:

.mat files

signal, event, label, trial boundaries

🧩 Pipeline Architecture
1. Preprocessing

Bandpass filtering: 1–45 Hz

Removal of artifacts

Epoch extraction

Normalization

Channel selection (motor cortex region)

2. Feature Extraction

CSP (Common Spatial Patterns) – primary feature for MI classification

FFT (Frequency domain features)

PSD using Welch method

Wavelet Transform for time–frequency representation

3. Model Training

Tested ML/DL models:

Model	Description
SVM	Best conventional classifier for CSP features
CNN	Learns spatial–temporal patterns

4. Evaluation

Accuracy

Confusion matrix

Class-wise performance

Cross-validation


🧪 Results Summary

4-class motor imagery classification
Achieved strong multi-class accuracy (based on dataset + preprocessing)
CSP + SVM pipeline performed best among classical ML techniques


📦 Tech Stack

Python

MNE – EEG preprocessing

NumPy / Pandas – data manipulation

SciPy – signal processing

scikit-learn – ML models

matplotlib / seaborn – visualization

PyTorch / TensorFlow (optional for DL models)
