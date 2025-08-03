# Fraud Detection System

A machine learning-powered web application that analyzes financial transactions to identify potentially fraudulent activities. The system uses a trained logistic regression model with preprocessing pipeline to evaluate transaction features and provides real-time fraud predictions through an interactive Streamlit interface.

## 🎯 Project Overview

This fraud detection system achieves **95% accuracy** in distinguishing between legitimate and fraudulent transactions. It processes transaction data including transaction type, amounts, and account balances to provide instant fraud risk assessment.

## ✨ Key Features

- **Real-time Fraud Detection**: Instant analysis of transaction data
- **Interactive Web Interface**: User-friendly Streamlit dashboard
- **High Accuracy**: 95% accuracy rate with balanced precision and recall
- **Multiple Transaction Types**: Supports PAYMENT, TRANSFER, CASH_OUT, and DEPOSIT transactions
- **Comprehensive Analysis**: Evaluates transaction amounts and account balance changes
- **Pre-trained Model**: Ready-to-use machine learning pipeline

## 🛠️ Technology Stack

- **Python 3.x**
- **Streamlit** - Web application framework
- **Scikit-learn** - Machine learning library
- **Pandas** - Data manipulation and analysis
- **Joblib** - Model serialization
- **NumPy** - Numerical computing
- **Matplotlib & Seaborn** - Data visualization (for analysis)

## 📋 Requirements

```
streamlit
pandas
scikit-learn
joblib
numpy
matplotlib
seaborn
```

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd fraud-detection
   ```

2. **Install required packages**
   ```bash
   pip install streamlit pandas scikit-learn joblib numpy matplotlib seaborn
   ```

3. **Verify files are present**
   - `fraud_detection.py` - Main Streamlit application
   - `fraud_detection_pipeline.pkl` - Pre-trained ML model
   - `analysis_model.ipynb` - Model development notebook

4. **Dataset Requirements**
   - The training dataset (`AIML Dataset.csv`) is not included in the repository due to size constraints (470MB)
   - You can obtain a similar fraud detection dataset from sources like Kaggle or generate synthetic data
   - The model is already trained and ready to use without the original dataset

## 💻 Usage

### Running the Web Application

1. **Start the Streamlit app**
   ```bash
   streamlit run fraud_detection.py
   ```

2. **Access the application**
   - Open your web browser and navigate to `http://localhost:8501`

3. **Using the Interface**
   - Select transaction type from dropdown (PAYMENT, TRANSFER, CASH_OUT, DEPOSIT)
   - Enter transaction amount
   - Input sender's old and new balance
   - Input receiver's old and new balance
   - Click "Predict" to get fraud assessment

### Example Usage

```python
# Example transaction data
Transaction Type: TRANSFER
Amount: 50000.0
Old Balance (Sender): 100000.0
New Balance (Sender): 50000.0
Old Balance (Receiver): 0.0
New Balance (Receiver): 50000.0

# Result: "This transaction is likely fraudulent" or "This transaction is likely legitimate"
```

## 🧠 Model Information

### Algorithm
- **Primary Model**: Logistic Regression with balanced class weights
- **Preprocessing**: StandardScaler for numerical features, OneHotEncoder for categorical features
- **Pipeline**: Integrated preprocessing and prediction pipeline

### Performance Metrics
- **Accuracy**: 95%
- **Precision**: High precision for legitimate transactions
- **Recall**: 94% recall for fraud detection
- **Features Used**:
  - Transaction type (categorical)
  - Transaction amount
  - Sender's old balance
  - Sender's new balance
  - Receiver's old balance
  - Receiver's new balance

### Model Training
The model was trained on a comprehensive dataset of financial transactions with the following preprocessing steps:
1. Removal of irrelevant features (nameOrig, nameDest, isFlaggedFraud)
2. Feature scaling for numerical variables
3. One-hot encoding for categorical variables
4. Train-test split with stratification (70-30 split)

## 📁 Project Structure

```
fraud-detection/
├── fraud_detection.py          # Main Streamlit application
├── fraud_detection_pipeline.pkl # Trained ML model
├── analysis_model.ipynb        # Model development and analysis
├── .gitignore                 # Git ignore file
└── README.md                  # Project documentation
```

**Note**: The training dataset (`AIML Dataset.csv`) is excluded from the repository due to GitHub's file size limitations.

## 🔍 Model Development

The model development process is documented in `analysis_model.ipynb` and includes:

1. **Data Exploration**: Analysis of transaction patterns and fraud indicators
2. **Data Preprocessing**: Feature engineering and data cleaning
3. **Model Training**: Logistic regression with hyperparameter tuning
4. **Model Evaluation**: Performance metrics and validation
5. **Model Serialization**: Saving the trained pipeline for deployment

## 🚨 Important Notes

- The model is trained on historical transaction data and may need retraining with new data
- High-value transactions and certain transaction types (TRANSFER, CASH_OUT) have higher fraud risk
- The system provides probability-based predictions, not definitive fraud determination
- Regular model updates are recommended to maintain accuracy

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For questions or support, please open an issue in the repository or contact the development team.

---

**Note**: This system is designed for educational and demonstration purposes. For production use in financial institutions, additional security measures, compliance checks, and regulatory approvals may be required.
