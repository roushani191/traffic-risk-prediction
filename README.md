# 🚦 Traffic Risk Prediction Model

A Machine Learning-based web application designed to predict traffic accident risk using traffic-related data and provide insights that can support safer road transportation.

## 📌 Project Overview

Traffic accidents are a major road safety concern. This project explores the use of Machine Learning techniques to analyze accident-related data and predict traffic risk.

The application uses a trained machine learning model integrated with a Flask web interface to accept user inputs and generate risk predictions.

## 🎯 Objectives

- Analyze traffic accident-related data.
- Apply Machine Learning for traffic risk prediction.
- Develop a web interface for user interaction.
- Generate predictions based on input features.
- Explore technology-driven approaches to road safety.

## ✨ Key Features

- Machine Learning-based risk prediction.
- Data preprocessing and cleaning.
- Trained model integration using Pickle.
- Flask-based web application.
- Interactive prediction interface.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **Backend:** Flask
- **Frontend:** HTML, CSS
- **Data Processing:** Pandas, NumPy
- **Model Storage:** Pickle
- **Tools:** VS Code, Git, GitHub

## 📂 Project Structure

```text
traffic-risk-prediction/
│
├── datasets/
│   └── (Local datasets - not uploaded)
│
├── model/
│   └── risk_model.pkl
│
├── static/
│   └── style.css
│
├── templates/
│   ├── home.html
│   └── predict.html
│
├── app.py
├── data_processing.py
├── train_model.py
└── .gitignore
```

## 🔄 Methodology

1. **Data Collection:** Obtain traffic accident-related data.
2. **Data Preprocessing:** Clean and prepare the dataset.
3. **Model Training:** Train a Machine Learning model using prepared data.
4. **Model Saving:** Save the trained model for later use.
5. **Web Integration:** Integrate the trained model with Flask.
6. **Prediction:** Accept user inputs and generate traffic risk predictions.

## 🚀 Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/roushani191/traffic-risk-prediction.git
```

### 2. Navigate to the project folder

```bash
cd traffic-risk-prediction
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install flask pandas numpy scikit-learn
```

### 6. Run the application

```bash
python app.py
```

Open your browser:

```text
http://127.0.0.1:5000/
```

## 🔮 Future Enhancements

- Improve prediction performance.
- Incorporate additional traffic and environmental factors.
- Develop interactive data visualizations.
- Integrate real-time traffic information.
- Explore advanced Machine Learning algorithms.

## 👩‍💻 Project Information

**Project Domain:** Machine Learning

**Application Framework:** Flask

**Repository:** [Traffic Risk Prediction Model](https://github.com/roushani191/traffic-risk-prediction)

---

⭐ Thanks for visiting this project! Feel free to explore the repository.
