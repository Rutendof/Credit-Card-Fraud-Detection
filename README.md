# 💳 Credit Card Fraud Detection System

This project is a machine learning-based fraud detection system developed to identify potentially fraudulent credit card transactions in real time using predictive analytics and classification models.

The system was designed to simulate how financial institutions use machine learning to detect suspicious transaction patterns, reduce financial losses, and improve transaction security while minimizing false positives that negatively impact customer experience.

The project combines data preprocessing, class imbalance handling, machine learning model development, model evaluation, and Flask deployment into a production-style fraud detection pipeline.

---

#  Project Objectives

The main objectives of the project were to:

- Build a machine learning system capable of detecting fraudulent transactions
- Handle severe class imbalance in financial transaction datasets
- Compare multiple machine learning classification models
- Improve fraud recall while minimizing false positives
- Deploy a real-time fraud prediction API using Flask
- Simulate real-world financial fraud detection workflows

---

#  Key Features

- Real-time fraud prediction system
- Machine learning classification pipeline
- SMOTE-based class balancing
- Transaction risk scoring
- Multiple model evaluation
- Flask API deployment
- Scalable preprocessing pipeline
- Feature scaling and optimization

---

#  Technologies Used

## Machine Learning & Analytics
- Python
- Scikit-learn
- XGBoost
- Pandas
- NumPy

## Data Processing
- SMOTE
- StandardScaler
- Feature Engineering
- Data Preprocessing

## Deployment & APIs
- Flask
- REST APIs

## Visualization & Analysis
- Matplotlib
- Seaborn

---

#  Machine Learning Workflow

The project followed a complete end-to-end machine learning workflow from raw transaction processing to real-time prediction deployment.

---

## 1. Data Preprocessing

I cleaned and prepared the financial transaction dataset by:
- Handling missing values
- Scaling numerical features
- Normalizing transaction data
- Splitting training and testing datasets
- Preparing structured model-ready inputs

Proper preprocessing improved model stability and prediction consistency.

---

## 2. Handling Class Imbalance

One of the major challenges in fraud detection is extreme class imbalance, where fraudulent transactions represent only a very small percentage of total transactions.

To address this problem, I implemented:
- SMOTE (Synthetic Minority Oversampling Technique)
- Balanced training datasets
- Threshold tuning strategies

This significantly improved the model’s ability to detect fraudulent transactions without heavily biasing toward legitimate transactions.

---

## 3. Model Development

I trained and evaluated multiple machine learning classification models including:
- Logistic Regression
- Random Forest Classifier
- XGBoost Classifier

Each model was evaluated based on:
- Precision
- Recall
- F1 Score
- ROC-AUC
- False positive reduction

The final optimized model achieved the strongest fraud detection performance using XGBoost.

---

#  Model Performance

| Metric | Result |
|---|---|
| Best Performing Model | XGBoost Classifier |
| Precision | 97% |
| Recall | 95% |
| F1 Score | 96% |
| Problem Type | Binary Classification |
| Deployment | Flask API |

The model achieved high fraud detection accuracy while maintaining strong recall performance, helping minimize undetected fraudulent activity.

---

#  Flask API Deployment

I deployed the fraud detection model using Flask to simulate a real-time transaction scoring system.

The API:
- Accepts transaction inputs
- Processes transaction features
- Applies preprocessing pipelines
- Predicts fraud probability
- Returns transaction risk classifications instantly

This deployment reflects how production fraud detection systems integrate machine learning models into financial applications.

---

#  Business & Real-World Impact

This project demonstrates how machine learning can improve financial transaction security through automated fraud detection systems.

Potential business benefits include:
- Reduced financial losses
- Improved fraud detection speed
- Enhanced customer protection
- Lower operational risk
- Improved transaction monitoring
- Reduced manual fraud review processes

The project also highlights how predictive analytics can support scalable fraud prevention systems in modern banking environments.

---

#  Key Learnings

Through this project, I strengthened my understanding of:
- Machine learning classification systems
- Fraud analytics workflows
- Class imbalance handling techniques
- Feature preprocessing and scaling
- Model evaluation strategies
- Flask API deployment
- End-to-end machine learning pipelines

The project significantly improved my practical experience in developing production-style AI systems for financial analytics.

---

# 📂 Project Structure

```bash
credit-card-fraud-detection/
│
├── app.py
├── model/
├── dataset/
├── notebooks/
├── static/
├── templates/
├── requirements.txt
└── README.md
```

---

#  Installation & Setup

## Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

---

## Create Virtual Environment

```bash
python -m venv venv
```

---

## Activate Environment

### Windows
```bash
venv\Scripts\activate
```

### Mac/Linux
```bash
source venv/bin/activate
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Run Application

```bash
python app.py
```

---

#  Future Improvements

Planned future improvements include:
- Real-time streaming fraud detection
- Cloud deployment
- Deep learning fraud models
- Explainable AI integration
- Advanced anomaly detection systems
- Live transaction dashboards
- Database integration

---

#  Author

Rutendo S  
Data Science | Machine Learning | Financial Analytics

GitHub: :contentReference[oaicite:0]{index=0}

---

#  License

This project was developed for educational, portfolio, and research purposes.
