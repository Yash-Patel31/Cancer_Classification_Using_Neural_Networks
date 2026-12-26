# Cancer Classification Using Neural Networks

A binary classification project developed in **Google Colab** using TensorFlow/Keras and Scikit-learn to predict whether a tumor is **Malignant** or **Benign** using the Breast Cancer Wisconsin dataset[cite: 2].

**Google Colab Notebook:** [Open in Colab](https://colab.research.google.com/drive/1SUoELgRqg3LxewZZXdy0tc8T-96luo03)[cite: 2]

---

## 🛠️ Tech Stack
- **Python 3.x**
- **NumPy & Pandas** — Data handling and preprocessing
- **Matplotlib & Seaborn** — Training curves and confusion matrix plots
- **Scikit-learn** — Dataset loading, train/test split, `StandardScaler`, and evaluation metrics
- **TensorFlow / Keras** — Sequential neural network[cite: 2]

---

## 🚀 How to Run in Google Colab
1. Click the **Open in Colab** link above (or upload `cancer_classification_using_neural_networks.py` / `.ipynb` to [Google Colab](https://colab.research.google.com/)).
2. Click **Runtime → Run all** (or press `Shift + Enter` cell by cell).
3. All required libraries are pre-installed in Google Colab—no local setup is needed.

---

## 📋 Workflow
1. **Data Collection:** Loads the Breast Cancer Wisconsin dataset via `sklearn.datasets.load_breast_cancer()` (30 numerical features, binary target: `0 = Malignant`, `1 = Benign`).
2. **Data Cleaning:** Checks for and removes missing values and duplicate records.
3. **Preprocessing:** Performs an 80/20 stratified train-test split (`random_state=42`) and scales features with `StandardScaler`.
4. **Model Architecture:**
   - `Input` layer (30 features)
   - `Dense(32, activation='relu')`
   - `Dropout(0.2)`
   - `Dense(16, activation='relu')`
   - `Dense(1, activation='sigmoid')`
5. **Training:** Compiled with `adam` optimizer and `binary_crossentropy` loss; trained for `50` epochs (`batch_size=16`, `validation_split=0.1`).
6. **Evaluation:** Outputs Accuracy, Precision, Recall, F1 Score, Classification Report, Training vs. Validation curves, and a Confusion Matrix.
7. **Prediction System:** Uses `predict_cancer(input_features)` to scale a new 30-feature sample and return the predicted class with confidence score[cite: 2].

---

## 👤 Author
**Patel Yash Vineshkumar**  
BCA (Artificial Intelligence & Data Analysis) — Semester 6  
SDJ International College, Vesu (Affiliated with VNSGU), Surat, Gujarat