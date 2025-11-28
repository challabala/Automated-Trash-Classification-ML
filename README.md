# 📦 Automated Trash Classification using MobileNetV2

A Machine Learning + Deep Learning hybrid system for automated waste classification using **MobileNetV2** feature extraction and classical ML models (LRC, NBC, RFC).  
This project uses a **Tkinter GUI**, **OpenCV** for visualization, and stores training data/models in Google Drive due to size limits.

---

## 📁 Project Folder Structure

```
Automated-Trash-Classification-ML/
│── Main.py
│── requirements.txt
│── README.md
│── .gitignore
│── assets/                  # optional screenshots
│
├── NOT INCLUDED IN GITHUB (Stored in Google Drive)
│── garbage_classification/  # dataset
│── Testimages/              # sample test images
│── model/                   # saved npy files + ML .pkl models
```

---

## 🔗 Google Drive Links (Dataset + Models)

| Component | Drive Link |
|----------|------------|
| **Garbage Classification Dataset** | https://drive.google.com/drive/folders/1CmMzJSRWfbodkuEIGdEutAydwOme6V_y?usp=drive_link |
| **Model Files (.npy, .pkl, features)** | https://drive.google.com/drive/folders/1Je8BpVGuH4TDhjICy4cULHaqId7wAzSG?usp=drive_link |
| **Test Images Folder** | https://drive.google.com/drive/folders/1Ifh7oDdChkaGl5Dn37W11rXwCEgYiP85?usp=drive_link |

⚠️ These files are large, so they are stored externally (not on GitHub).

---

## 🧠 Project Workflow

### 1️⃣ Upload Dataset  
Select dataset root folder → auto-detect class names.

### 2️⃣ Feature Extraction (MobileNetV2)  
- Converts images to 331×331  
- Extracts CNN features  
- Saves features to:
  ```
  model/X.npy
  model/Y.npy
  ```

### 3️⃣ Train/Test Split  
- 80% training  
- 20% testing  

### 4️⃣ ML Model Training  
Models used:

| Model | Purpose |
|-------|---------|
| Logistic Regression | Baseline model |
| Multinomial Naive Bayes | Lightweight classifier |
| Random Forest | **Proposed best model** |

### 5️⃣ Evaluation Metrics  
✔ Accuracy  
✔ Precision  
✔ Recall  
✔ F1-score  
✔ Confusion matrix  
✔ Classification Report  

### 6️⃣ Prediction  
User uploads image → CNN features → classifier → result displayed on image using OpenCV.

---

## 🖥️ GUI Layout (Tkinter)

- Upload Dataset  
- MobileNetV2 Feature Extraction  
- Train–Test Splitting  
- Existing LRC  
- Existing NBC  
- Proposed Random Forest Model  
- Upload Test Image  
- Exit  

---

## 📚 Requirements (requirements.txt)

```
numpy
pandas
matplotlib
seaborn
opencv-python
tensorflow
keras
joblib
scikit-learn
scipy
catboost
imblearn
scikit-image
tk
```

---

## ▶️ How to Run

### Step 1 — Install Dependencies
```
pip install -r requirements.txt
```

### Step 2 — Run Main Application
```
python Main.py
```

Dataset & model folders must be stored as per Drive links.

---

## 🎯 Conclusion

This project provides an efficient waste-classification system using **MobileNetV2 feature extraction + ML classifiers**.  
It is suitable for:
- Smart bins  
- Waste management automation  
- Municipal recycling facilities  
- IoT-integrated trash sorting  

---

## ✨ Authors  
**Ch Balaji**
**M Pavan**

