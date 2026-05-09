# 🎤 Speech Emotion Recognition

A Deep Learning project that recognizes human emotions from audio recordings using state-of-the-art machine learning techniques.

## 📋 Project Overview

This project implements a complete pipeline for **Speech Emotion Recognition (SER)** — from raw audio processing to real-time emotion prediction through an interactive interface.

## 🎯 Detected Emotions

The model can identify **8 human emotions**:

| Emotion | Description |
|---------|-------------|
| 😐 Neutral | No strong emotion |
| 😌 Calm | Relaxed and peaceful |
| 😊 Happy | Joyful and positive |
| 😢 Sad | Sorrowful |
| 😠 Angry | Frustrated or hostile |
| 😨 Fear | Scared or anxious |
| 🤢 Disgust | Strong aversion |
| 😲 Surprised | Unexpected reaction |

## 📊 Datasets Used

| Dataset | Description | Size |
|---------|-------------|------|
| **RAVDESS** | Ryerson Audio-Visual Database of Emotional Speech and Song | 1,440 files |
| **TESS** | Toronto Emotional Speech Set | 2,800 files |
| **Total** | Combined dataset | ~4,240 audio files |

## 🛠️ Tech Stack

- **Python 3.x**
- **TensorFlow / Keras** — Deep Learning model
- **Librosa** — Audio processing & feature extraction
- **Scikit-learn** — Data preprocessing & evaluation
- **Pandas & NumPy** — Data manipulation
- **Matplotlib & Seaborn** — Data visualization
- **IPyWidgets** — Interactive UI in Jupyter Notebook

## 🔬 Methodology

### 1. Feature Extraction
- Extracts **MFCC** (Mel-Frequency Cepstral Coefficients) from audio files

### 2. Data Augmentation
To improve model generalization:
- 🔊 **Noise Injection** — Adds random background noise
- ⏩ **Time Stretching** — Changes audio speed
- 🎵 **Pitch Shifting** — Shifts audio pitch up/down

### 3. Model Architecture
```
Input Layer (MFCC Features)
    ↓
Dense Layer (with ReLU activation)
    ↓
Dropout Layer (regularization)
    ↓
Dense Layer (with ReLU activation)
    ↓
Dropout Layer (regularization)
    ↓
Output Layer (Softmax — 8 classes)
```
- **Optimizer:** Adam
- **Loss Function:** Categorical Crossentropy
- **Training:** Up to 80 epochs with EarlyStopping

## 💾 Saved Outputs

| File | Description |
|------|-------------|
| `emotion_model.h5` | Trained deep learning model |
| `scaler.pkl` | StandardScaler for feature normalization |

## 🚀 How to Use

### Requirements
```bash
pip install tensorflow librosa scikit-learn pandas numpy matplotlib seaborn ipywidgets
```

### Run the Notebook
1. Clone this repository:
```bash
git clone https://github.com/Mohamedalaa822/Speech-Emotion-Recognition-project.git
cd Speech-Emotion-Recognition-project
```

2. Download the datasets:
   - [RAVDESS Dataset](https://zenodo.org/record/1188976)
   - [TESS Dataset](https://tspace.library.utoronto.ca/handle/1807/24487)

3. Open and run `speech_emotion_project.ipynb` in Jupyter Notebook

4. Use the **interactive widget** at the end of the notebook:
   - Upload a `.wav` audio file
   - Click **"Analyze Emotion"**
   - Get the predicted emotion instantly! 🎯

## 📁 Project Structure

```
Speech-Emotion-Recognition-project/
│
├── speech_emotion_project.ipynb   # Main Jupyter Notebook
├── emotion_model.h5               # Trained model (generated after training)
├── scaler.pkl                     # Feature scaler (generated after training)
└── README.md                      # Project documentation
```

## 👨💻 Author

**Mohamed Alaa**  
GitHub: [@Mohamedalaa822](https://github.com/Mohamedalaa822)
