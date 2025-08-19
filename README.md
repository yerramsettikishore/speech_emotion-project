# 🎤 Speech Emotion Recognition System 😃😔😡

**Deep Learning-based Speech Emotion Classification using Python, Librosa, and Machine Learning**

![License](https://img.shields.io/badge/license-MIT-green.svg)
![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![ML](https://img.shields.io/badge/MachineLearning-ScikitLearn-orange.svg)
![Status](https://img.shields.io/badge/status-Completed-brightgreen.svg)

---

## 🧠 Project Overview

This project is a **Speech Emotion Recognition (SER) System** that classifies emotions from audio recordings such as **happy, sad, angry, neutral, fear, surprise, and disgust**.

It leverages **feature extraction techniques (MFCC, Chroma, Mel spectrograms)** with **machine learning models (SVM, Random Forest, or Deep Learning models)** to identify emotions from voice signals.

Such systems are useful in **virtual assistants, call centers, human-computer interaction, and healthcare applications**.

---

## ⚙️ Technologies Used

### 🖥️ Backend / Processing

* Python 3.8+
* Librosa (Audio Feature Extraction)
* NumPy, Pandas (Data Handling)
* Scikit-learn (ML Models)
* TensorFlow / Keras (Deep Learning, optional)
* Matplotlib / Seaborn (Visualization)

### 🎨 Frontend (Optional for Deployment)

* Flask / Streamlit (Web-based Interface)
* HTML, CSS (if Flask used)

---

## 📦 Key Features

✅ Recognizes multiple emotions from speech samples
✅ Extracts MFCC, Chroma, and Mel spectrogram features
✅ Supports traditional ML and Deep Learning classifiers
✅ Visualizes spectrograms and model performance
✅ Can be extended for real-time microphone input
✅ Dataset-independent (works with RAVDESS, CREMA-D, or custom datasets)

---

## 📁 Project Structure

```
Speech-Emotion-Recognition/
├── app.py                     # Flask/Streamlit app (if deployed)
├── train_model.py             # Model training script
├── requirements.txt           # Python dependencies
├── README.md                  # Documentation

├── data/                      # Audio datasets (RAVDESS, CREMA-D, etc.)
│   └── ...wav files...

├── models/                    # Saved models
│   └── emotion_model.pkl

├── src/                       # Core functionality
│   ├── feature_extraction.py  # MFCC, Chroma, Mel features
│   ├── train.py               # Training logic
│   ├── predict.py             # Emotion prediction
│   └── utils.py               # Helper functions

├── static/                    # CSS/images if Flask app used
│   └── style.css

├── templates/                 # HTML templates if Flask app used
│   ├── index.html
│   └── result.html

└── samples/                   # Sample audio files
    └── test.wav
```

---

## 🖼️ Screenshots

\| Audio Input ![Audio](https://github.com/user-attachments/assets/7e65c31e-voice1) | Feature Extraction (MFCC Plot) ![MFCC](https://github.com/user-attachments/assets/3e48b12d-mfcc2) | Predicted Emotion ![Prediction](https://github.com/user-attachments/assets/9a71a4a4-output3) |

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/Speech-Emotion-Recognition.git
cd Speech-Emotion-Recognition
```

### 2️⃣ Set Up Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate   # On Windows
# OR
source venv/bin/activate  # On macOS/Linux
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Train the Model

```bash
python train_model.py
```

### 5️⃣ Run Prediction / App

```bash
python app.py
```

Visit: [http://127.0.0.1:5000](http://127.0.0.1:5000) (if Flask used)

---

## 🔍 Future Enhancements

* Real-time microphone input classification
* Use LSTM / CNN for higher accuracy
* Multilingual emotion recognition
* Deploy as a web/mobile application
* Integrate with chatbots or call center systems

---

## 📬 Contact

**Kishore Yerramsetti**
📧 [kishoreyerramsetti48@gmail.com](mailto:kishoreyerramsetti48@gmail.com)

🔗 [Portfolio Website](https://kishoreyerramsetti-portfolio.netlify.app/)
🔗 [GitHub](https://github.com/yerramsettikishore)
🔗 [LinkedIn](https://www.linkedin.com/in/yerramsettikishore/)
