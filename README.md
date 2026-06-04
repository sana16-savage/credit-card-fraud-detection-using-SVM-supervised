# credit-card-fraud-detection-using-SVM-supervised
We are using Support vector machine in finance where we can detect the fraud in credit card. The given data set has transaction details (picked from kaggle). SVM is done in linear relationship. We use the real dataset of credit card transaction to train each of these models.
We will model the problem as a binary classification, a transaction belongs to the positive class(1) if it is fraud, otherwise it is negative class (0). There are 492 transactions out of 284,807 are fraudulent (0.172% of transaction positive class)
Each row in dataset represents a credit card transaction. Each row has 31 variables. One variable is called Class and represents the target variable. The original names of most features are anonymized V1,V2....V8. The values of these features are the result PCA transformation and are numerical. The class variable has 2 values: 0(credit card transaction is legitimate) and 1(credit card transaction is fraudulent). At last we use Area Under the Reciver Operating Character Curve(AUC-ROC) score as a metric of model performance. The AUC - ROC score evaluates the model's ability to distinguish positive and negative class
The data is picked from Kaggle Credit Card Transaction


CODING FILE-
[FRAUD DETECTION SVM.ipynb](https://github.com/user-attachments/files/28598213/FRAUD.DETECTION.SVM.ipynb)


OUTCOME - 
<img width="1002" height="836" alt="image" src="https://github.com/user-attachments/assets/a637b194-568c-4a67-8fc6-10e65a3416a4" />
<img width="553" height="41" alt="image" src="https://github.com/user-attachments/assets/7d17154a-e4fb-4a3b-ab17-b812d1f1b760" />
