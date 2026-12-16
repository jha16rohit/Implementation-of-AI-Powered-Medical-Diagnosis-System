# 🩺 AI-Powered Medical Diagnosis System

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://implementation-of-ai-powered-medical-diagnosis-system-nkq94wqv.streamlit.app)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![GitHub](https://img.shields.io/badge/GitHub-jha16rohit-181717?logo=github&logoColor=white)](https://github.com/jha16rohit/Implementation-of-AI-Powered-Medical-Diagnosis-System)

A **Streamlit** web application that uses trained **machine learning** models to predict the likelihood of **Diabetes**, **Heart Disease**, **Lung Cancer**, and **Parkinson's Disease** from patient health data. The app offers a simple, user-friendly interface with real-time predictions to support early detection and healthcare awareness.

> ⚠️ **Disclaimer:** This project is for educational and research purposes only. It is **not** a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare provider for medical decisions.

---

## 🌐 Live Demo

**🔗 [Launch the app on Streamlit Community Cloud](https://implementation-of-ai-powered-medical-diagnosis-system-nkq94wqv.streamlit.app)**

The app is deployed from the `main` branch with `project_files/application.py` as the entry point. Any new commit pushed to `main` is automatically redeployed.

---

## ✨ Features

- 🧠 **Four disease prediction modules** powered by trained scikit-learn models
- 🖱️ **Interactive Streamlit UI** with a clean sidebar navigation and custom styling
- ⚡ **Real-time predictions** — enter patient parameters and get an instant `Positive` / `Negative` result
- 🏠 **Home dashboard** with AI-in-healthcare visuals, health benefits, and practical wellness tips
- 📦 **Pre-trained models** stored as `.sav` pickle files — no training required to run the app
- 📓 **Jupyter notebooks** documenting data exploration, preprocessing, training, and evaluation
- 📊 **Transparent performance** — model types, datasets, and reported test accuracies are listed below

---

## 🧠 Diseases, Datasets & Models

| Disease | Model | Dataset | Samples | Features | Test Accuracy* |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **Diabetes** | Support Vector Machine (`SVC`, linear kernel) | `diabetes_data.csv` (Pima Indians Diabetes) | 768 | 8 | — † |
| **Heart Disease** | Logistic Regression | `heart_disease_data.csv` (Cleveland Heart Disease) | 303 | 13 | **81.97%** |
| **Lung Cancer** | Logistic Regression | `survey lung cancer.csv` (Lung Cancer Survey) | 309 | 15 | **93.55%** |
| **Parkinson's Disease** | Support Vector Machine (`SVC`, linear kernel) | `parkinson_data.csv` (Parkinson's Voice) | 195 | 22 | **87.18%** |

\* Accuracies are reported on the held-out test split from the corresponding training notebooks (80/20 train–test split).
† The Diabetes training notebook is not included in this repository — only the dataset and trained model are provided.

### Dataset Label Distribution

| Dataset | Positive / Disease | Negative / Healthy |
| :--- | :---: | :---: |
| Diabetes (`Outcome`) | 268 | 500 |
| Heart Disease (`target`) | 165 | 138 |
| Lung Cancer (`LUNG_CANCER`) | 270 YES | 39 NO |
| Parkinson's Disease (`status`) | 147 | 48 |

---

## ⚙️ Tech Stack

| Layer | Tools |
| :--- | :--- |
| **Frontend / App** | [Streamlit](https://streamlit.io/) |
| **Machine Learning** | [scikit-learn](https://scikit-learn.org/) (`LogisticRegression`, `SVC`) |
| **Data Processing** | [pandas](https://pandas.pydata.org/), [NumPy](https://numpy.org/) |
| **Model Persistence** | Python `pickle` (`.sav` files) |
| **Notebooks / EDA** | Jupyter Notebook, Matplotlib, Seaborn, Statsmodels |
| **Deployment** | Streamlit Community Cloud |

---

## 📂 Project Structure

```text
Implementation-of-AI-Powered-Medical-Diagnosis-System/
├── README.md
└── project_files/
    ├── application.py                  # Main Streamlit application
    ├── requirements.txt                # Python dependencies
    ├── Models/                         # Pre-trained pickled models
    │   ├── diabetes_model.sav
    │   ├── heart_disease_model.sav
    │   ├── lungs_disease_model.sav
    │   └── parkinsons_model.sav
    ├── dataset/                        # Datasets used for training
    │   ├── diabetes_data.csv
    │   ├── heart_disease_data.csv
    │   ├── parkinson_data.csv
    │   └── survey lung cancer.csv
    └── code/                           # Training and analysis notebooks
        ├── Heart_Disease_Prediction.ipynb
        ├── Lung_Cancer.ipynb
        ├── Parkinson's_Disease_Detection.ipynb
        └── Thyroid.ipynb
```

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.9–3.12** recommended
- `pip` and `venv` (bundled with Python)

> ℹ️ `requirements.txt` pins `tensorflow==2.16.1`, which may not have wheels for newer Python versions. The Streamlit app itself does **not** import TensorFlow, so Python 3.9–3.12 is the safest choice for a full install.

### 1. Clone the repository

```bash
git clone https://github.com/jha16rohit/Implementation-of-AI-Powered-Medical-Diagnosis-System.git
cd Implementation-of-AI-Powered-Medical-Diagnosis-System
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r project_files/requirements.txt
```

### 4. Run the app

```bash
streamlit run project_files/application.py
```

The app will open at **http://localhost:8501**.

> 📌 Run the command from the **repository root**. `application.py` loads the models and datasets using relative paths such as `project_files/Models/...` and `project_files/dataset/...`.

---

## 🖥️ How to Use

1. Open the app (locally or via the [live demo](https://implementation-of-ai-powered-medical-diagnosis-system-nkq94wqv.streamlit.app)).
2. Choose a diagnosis type from the **sidebar**:
   - **Home** — overview, health tips, and disclaimer
   - **Diabetes**
   - **Heart Disease**
   - **Lung Disease**
   - **Parkinson's Disease**
3. Enter the requested health parameters / answer the Yes–No questions.
4. Click the **Predict** button.
5. The result is displayed as **Positive** or **Negative** for the selected disease.

### Input Parameters by Module

<details>
<summary><b>🩸 Diabetes</b></summary>

Pregnancies, Glucose, Blood Pressure, Skin Thickness, Insulin, BMI, Diabetes Pedigree Function, Age (8 features).
</details>

<details>
<summary><b>❤️ Heart Disease</b></summary>

Age, Sex, Chest Pain Type (0–3), Resting Blood Pressure, Cholesterol, Fasting Blood Sugar > 120 mg/dl, Resting ECG Results (0–2), Maximum Heart Rate Achieved, Exercise Induced Angina, ST Depression (`oldpeak`), Slope of Peak Exercise ST Segment (0–2), Number of Major Vessels (0–4), Thalassemia Type (0–3) (13 features).
</details>

<details>
<summary><b>🫁 Lung Cancer</b></summary>

Gender, Age, Smoking, Yellow Fingers, Anxiety, Peer Pressure, Chronic Disease, Fatigue, Allergy, Wheezing, Alcohol Consuming, Coughing, Shortness of Breath, Swallowing Difficulty, Chest Pain (15 features).
</details>

<details>
<summary><b>🧠 Parkinson's Disease</b></summary>

22 biomedical voice measurements loaded from the dataset columns: `MDVP:Fo(Hz)`, `MDVP:Fhi(Hz)`, `MDVP:Flo(Hz)`, `MDVP:Jitter(%)`, `MDVP:Jitter(Abs)`, `MDVP:RAP`, `MDVP:PPQ`, `Jitter:DDP`, `MDVP:Shimmer`, `MDVP:Shimmer(dB)`, `Shimmer:APQ3`, `Shimmer:APQ5`, `MDVP:APQ`, `Shimmer:DDA`, `NHR`, `HNR`, `RPDE`, `DFA`, `spread1`, `spread2`, `D2`, `PPE`.
</details>

---

## 📓 Notebooks & Model Training

| Notebook | Purpose | Status |
| :--- | :--- | :--- |
| `Heart_Disease_Prediction.ipynb` | EDA, Logistic Regression training & evaluation | ✅ Used in the app |
| `Lung_Cancer.ipynb` | Label encoding, Logistic Regression training & evaluation | ✅ Used in the app |
| `Parkinson's_Disease_Detection.ipynb` | Feature analysis, feature selection, linear SVM training & evaluation | ✅ Used in the app |
| `Thyroid.ipynb` | Data cleaning and Logistic Regression experiment on the hypothyroid dataset | 🧪 Experimental — not connected to the app |

**Notes**

- The **Diabetes** training notebook is not included in the repository; only `diabetes_data.csv` and the trained `diabetes_model.sav` are available.
- `Thyroid.ipynb` requires the `hypothyroid.csv` dataset, which is not included in `project_files/dataset/`, and there is no trained thyroid model or UI page yet.
- The models were saved with `pickle` using scikit-learn `1.0.2`. Loading them with newer scikit-learn versions works but may show a version-mismatch warning.

---

## ☁️ Deployment (Streamlit Community Cloud)

| Setting | Value |
| :--- | :--- |
| **Repository** | `jha16rohit/Implementation-of-AI-Powered-Medical-Diagnosis-System` |
| **Branch** | `main` |
| **Main file path** | `project_files/application.py` |
| **Live URL** | https://implementation-of-ai-powered-medical-diagnosis-system-nkq94wqv.streamlit.app |

To deploy your own copy, fork this repository, create a new app on [share.streamlit.io](https://share.streamlit.io/), and select `project_files/application.py` as the main file path.

---

## 🗺️ Roadmap / Future Improvements

- [ ] Add the missing Diabetes training notebook for full reproducibility
- [ ] Integrate the experimental Thyroid module (dataset, model, and UI page)
- [ ] Show prediction probabilities and model confidence instead of only Positive/Negative
- [ ] Surface model metrics and evaluation plots in the app
- [ ] Standardize feature encoding between the UI and training data
- [ ] Remove unused dependencies from `requirements.txt` to speed up deployment
- [ ] Add input validation, automated tests, and CI

---

## 🙏 Acknowledgements

- Datasets: UCI Machine Learning Repository (Pima Indians Diabetes, Cleveland Heart Disease, Parkinson's Disease voice data), Lung Cancer Survey dataset, and the Thyroid dataset used in the experimental notebook.
- Built with [Streamlit](https://streamlit.io/), [scikit-learn](https://scikit-learn.org/), [pandas](https://pandas.pydata.org/), and [NumPy](https://numpy.org/).

---

## 👤 Author

**GitHub:** [@jha16rohit](https://github.com/jha16rohit)

If you find this project useful, consider giving the repository a ⭐.
