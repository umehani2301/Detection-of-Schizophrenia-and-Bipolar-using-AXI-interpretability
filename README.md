# 🧠 Detection of Schizophrenia and Bipolar Disorder Using Handwriting Analysis

> **An AI/ML-based system for detecting Schizophrenia and Bipolar Disorder from handwriting patterns with AXI-based interpretability.**

## 📌 Overview

Mental health disorders can affect various aspects of human behavior and motor activity, including handwriting. Since handwriting involves coordination between the brain, nervous system, and motor skills, variations in handwriting patterns may provide useful information for research and analysis.

This project explores the use of **Machine Learning and handwriting-based features** to classify handwriting samples associated with:

* 🧠 Schizophrenia
* 🧠 Bipolar Disorder
* 👤 Control / Healthy samples

The project also incorporates **AXI (AI Explainability/Interpretability)** techniques to make the model's predictions more understandable and interpretable.

> ⚠️ **Disclaimer:** This project is intended for educational and research purposes only. It is **not a medical diagnostic tool** and should not be used as a substitute for professional medical evaluation or diagnosis.

---

## 🎯 Objectives

The main objectives of this project are to:

* Analyze handwriting-related features using Machine Learning.
* Detect patterns associated with Schizophrenia and Bipolar Disorder.
* Build a classification model for mental-health-related handwriting analysis.
* Provide an interpretable approach to understand model predictions.
* Develop a simple web-based interface for interacting with the trained model.

---

## ✨ Key Features

* 🧠 **Machine Learning-based classification**
* ✍️ **Handwriting pattern analysis**
* 🔍 **AI explainability / interpretability**
* 📊 **Processed dataset for model development**
* 🌐 **Web-based application using Flask**
* 📓 **Jupyter Notebook for experimentation and model development**
* 📄 **Project documentation and research report**

---

## 🛠️ Technologies Used

| Technology              | Purpose                               |
| ----------------------- | ------------------------------------- |
| 🐍 Python               | Core programming language             |
| 🤖 Machine Learning     | Classification and prediction         |
| 📊 Pandas               | Data processing and analysis          |
| 🔢 NumPy                | Numerical computation                 |
| 📈 Scikit-learn         | Machine Learning algorithms           |
| 🌐 Flask                | Web application                       |
| 📓 Jupyter Notebook     | Model development and experimentation |
| 💾 CSV / SAV            | Dataset and trained model storage     |
| 🔍 AXI / Explainability | Understanding model predictions       |

---

## 🏗️ Project Structure

```text
Detection-of-Schizophrenia-and-Bipolar-using-AXI-interpretability/
│
├── 📊 DataRepository.sav
├── 📄 Handwriting-Based_Detection_of_Schizophrenia_and_Bipolar_Disorder_Using_Machine_Learning.pdf
├── 📓 Notebook.ipynb
├── 🌐 app.py
├── 📝 flow chart.txt
├── 📈 processed.csv
├── 📦 requirements.txt
├── 💾 signup.db
└── 📖 README.md
```

---

## ⚙️ How It Works

The overall workflow of the project can be summarized as:

```text
Handwriting Data
       ↓
Data Preprocessing
       ↓
Feature Extraction
       ↓
Feature Analysis
       ↓
Machine Learning Model
       ↓
Prediction
       ↓
AXI / Interpretability
       ↓
Understand Model Decision
```

The handwriting-related data is processed and transformed into suitable features before being provided to the Machine Learning model.

The trained model then predicts the corresponding class, while the interpretability component helps provide insight into the factors influencing the prediction.

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/umehani2301/Detection-of-Schizophrenia-and-Bipolar-using-AXI-interpretability.git
```

### 2. Navigate to the project directory

```bash
cd Detection-of-Schizophrenia-and-Bipolar-using-AXI-interpretability
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

Run the Flask application using:

```bash
python app.py
```

After starting the application, open the local URL displayed in your terminal, typically:

```text
http://127.0.0.1:5000/
```

---

## 📓 Jupyter Notebook

The `Notebook.ipynb` file contains the experimentation and Machine Learning workflow used during development.

You can open it using:

```bash
jupyter notebook
```

or launch it through **JupyterLab / VS Code**.

---

## 📊 Dataset

The project uses processed handwriting-related data for Machine Learning analysis.

The repository contains:

* `processed.csv` — processed dataset
* `DataRepository.sav` — serialized data/model resource

The dataset is used for feature analysis, model development, and classification.

---

## 🔍 Explainability

A major aspect of this project is **model interpretability**.

Rather than treating the Machine Learning model as a complete "black box," the project explores how explainability techniques can help understand why a particular prediction was produced.

This is especially important in sensitive domains such as healthcare and mental-health research, where understanding model behavior is just as important as obtaining a prediction.

---

## 📈 Results

The model's performance and experimental results are documented in the accompanying project report:

**`Handwriting-Based_Detection_of_Schizophrenia_and_Bipolar_Disorder_Using_Machine_Learning.pdf`**

For reproducibility, the notebook containing the development and experimentation process is also included in the repository.

---

## ⚠️ Limitations

This project has several important limitations:

* Handwriting alone cannot provide a definitive diagnosis of a mental health disorder.
* Machine Learning predictions depend heavily on the quality and representativeness of the dataset.
* The system is intended for research and educational purposes.
* Predictions should not be interpreted as medical advice.
* Further validation with larger and clinically validated datasets would be required before considering real-world clinical applications.

---

## 🔮 Future Improvements

Potential improvements include:

* 📚 Using a larger and more diverse handwriting dataset.
* 🧠 Exploring deep learning approaches such as CNNs.
* 🔍 Improving model explainability and visualization.
* 📊 Adding more comprehensive evaluation metrics.
* 🌐 Improving the web application's user interface.
* 🧪 Conducting more extensive validation and testing.
* 🏥 Collaborating with domain experts for clinically meaningful validation.

---

## 📚 Project Documentation

Detailed information about the methodology, research, and implementation can be found in:

**`Handwriting-Based_Detection_of_Schizophrenia_and_Bipolar_Disorder_Using_Machine_Learning.pdf`**

---

## 👩‍💻 Author

**Umehani Mulla**

Diploma in Artificial Intelligence & Machine Learning

Currently pursuing Undergraduate studies in Artificial Intelligence & Data Science.

### 🔗 GitHub

[Detection of Schizophrenia and Bipolar Disorder using AXI Interpretability](https://github.com/umehani2301/Detection-of-Schizophrenia-and-Bipolar-using-AXI-interpretability)

---

## ⭐ If You Found This Project Interesting

Feel free to ⭐ star the repository and explore the implementation!

---

### 📄 License

This project is intended primarily for **educational and research purposes**.
