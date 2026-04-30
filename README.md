🔐 Supervised Machine Learning-Based Digital Forensics Framework for Early Ransomware Detection on Endpoint Systems
📌 Overview

This project presents a Supervised Machine Learning-based Digital Forensics Framework designed for early detection of ransomware and network-based cyber threats such as Man-in-the-Middle (MITM) and Distributed Denial-of-Service (DDoS) attacks.

The system integrates advanced machine learning algorithms, feature engineering, and hybrid modeling techniques to deliver high detection accuracy while minimizing false positives and false negatives. It is built to support scalable and real-time endpoint security applications.

🎯 Objectives
Enable early-stage detection of ransomware and cyber threats
Minimize false positives and false negatives
Evaluate and compare multiple machine learning models
Develop a high-performance hybrid detection framework
Ensure scalability for dynamic and evolving attack patterns
📊 Dataset
VirusShare Dataset — 153,890 samples
NSL-KDD Dataset — Refined intrusion detection benchmark
KDD Cup 99 Dataset — Standard dataset with diverse attack scenarios
⚙️ Feature Engineering

The system extracts 13 critical features to enhance detection capability, including:

File metadata
Relative Virtual Address (RVA)
Virtual Address (VA)
Data Execution Prevention (DEP)
Address Space Layout Randomization (ASLR)
Linker information
🔹 Feature Optimization Techniques
Principal Component Analysis (PCA) — Reduces dimensionality while preserving important information
Recursive Feature Elimination (RFE) — Selects the most relevant features
Entropy & Information Gain — Improves feature importance and model performance
🤖 Machine Learning Models
🔹 Traditional Models
Naive Bayes
Support Vector Machine (SVM)
Decision Tree
Random Forest
🔹 Ensemble Methods
Gradient Boosting
XGBoost
🔹 Deep Learning
Deep Neural Networks (DNN)
🔹 Hybrid Model

A combined architecture integrating:
Random Forest + XGBoost + Deep Neural Networks
to achieve superior detection accuracy and robustness.

📈 Performance Evaluation
🔹 Model Comparison
Algorithm	AUC	Accuracy	Precision	Recall	F1 Score	Time
Random Forest	0.96	96%	High	High	High	Moderate
Decision Tree	0.95	95%	Medium	Medium	Medium	Fast
SVM	0.95	95%	High	High	High	Slow
KNN	0.94	94%	Medium	Medium	Medium	Slow
Naive Bayes	0.92	92%	Medium	High	Medium	Fast
Logistic Reg.	0.95	95%	Medium	Medium	Medium	Fast
🔹 Training Accuracy
Random Forest: 98–99%
Decision Tree: 95–97%
SVM: 93–95%
KNN: 95–98%
Naive Bayes: 86–90%
Logistic Regression: 88–92%
🔹 Testing Accuracy
Random Forest: 97–98%
Decision Tree: 94–96%
SVM: 92–94%
KNN: 94–97%
Naive Bayes: 85–88%
Logistic Regression: 88–90%
🔹 Key Results
Peak Accuracy: 97%
False Positive Rate: as low as 2%
Optimized Model Accuracy: up to 98.3%
Strong generalization with minimal overfitting
📉 ROC Curve Analysis

The ROC (Receiver Operating Characteristic) curve demonstrates strong classification performance across all models:

Random Forest achieved the highest AUC (0.96)
Most models exceeded 0.90 AUC, indicating high reliability
Ensemble and hybrid models improved class separation
