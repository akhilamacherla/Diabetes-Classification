# 🩺 Diabetes Prediction System using Machine Learning

A smart Machine Learning web application that predicts whether a person is likely to have diabetes based on medical input parameters.

Built using Python, Scikit-learn, and Streamlit with a clean and interactive user interface.

🚀 Live Features

✅ Predict Diabetes Risk Instantly
✅ Machine Learning Powered
✅ User-Friendly Streamlit Interface
✅ Data Preprocessing with StandardScaler
✅ Gaussian Naive Bayes Classification
✅ Fast & Lightweight Application

# 🧠 Machine Learning Workflow
Dataset → Data Preprocessing → Train-Test Split → 
Feature Scaling → Gaussian Naive Bayes Model → 
Prediction → Streamlit Deployment
📂 Project Structure
📦 Diabetes-Prediction-System
│
├── app.py                    # Streamlit web application
├── train_model.py            # Model training script
├── diabetes.csv              # Dataset
├── diabetes_model.pkl        # Saved ML model
├── requirements.txt          # Required libraries
└── README.md                 # Project documentation
🛠️ Technologies Used
Technology	Purpose
Python	Programming Language
Streamlit	Web Application
Scikit-learn	Machine Learning
Pandas	Data Handling
NumPy	Numerical Operations
Matplotlib	Data Visualization
# 📊 Dataset Features

The model uses the following medical parameters:

Pregnancies
Glucose Level
Blood Pressure
Skin Thickness
Insulin
BMI
Diabetes Pedigree Function
Age
# 🤖 ML Model Used

This project uses:

GaussianNB()
Why Gaussian Naive Bayes?
Fast and efficient
Works well for classification problems
Good performance on medical datasets
Simple and lightweight
⚙️ Installation Guide
1️⃣ Clone Repository
git clone https://github.com/your-username/diabetes-prediction-system.git
cd diabetes-prediction-system
2️⃣ Install Dependencies
pip install -r requirements.txt
▶️ Train the Model

Run:

python train_model.py

This will:

✅ Load Dataset
✅ Train ML Model
✅ Save Model as diabetes_model.pkl

🌐 Run Streamlit Application
streamlit run app.py
# 📈 Prediction Output

The model predicts:

Diabetic
Non-Diabetic

based on the user input values.

📸 Application Preview
Features of UI

✨ Simple Input Forms
✨ Instant Prediction
✨ Responsive Design
✨ Beginner-Friendly Interface

# 📦 Requirements
streamlit
scikit-learn
pandas
numpy
matplotlib
🔥 Future Improvements
Add Accuracy Score Display
Add Graph Visualizations
Deploy on Streamlit Cloud
Add User Authentication
Improve UI Design
