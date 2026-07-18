 Credit Card Fraud Detection & Data Poisoning Analysis
📌 Project Overview
This project investigates the resilience of machine learning models against Adversarial Data Poisoning, specifically focusing on Label-Flip Attacks within financial systems. Using the real-world Credit Card Fraud Detection dataset, we simulate a scenario where malicious actors corrupt training data to bypass security measures, and we evaluate the effectiveness of unsupervised Anomaly Detection as a defensive mechanism.

🚀 Key Features
Real-World Data: Analysis of 284,807 transactions with high-dimensional PCA-transformed features.
Attack Simulation: Custom implementation of a 10% Label-Flip poisoning strategy.
Defense Ensemble: Combined detection using Isolation Forest and Local Outlier Factor (LOF).
Interpretability: Feature importance analysis identifying the specific 'attack signatures' in PCA components.
Optimization: Hyperparameter tuning of contamination thresholds to maximize detection precision.
🛠️ Installation & Setup
To run this project, you need Python 3.8+ and the following libraries:

pip install pandas numpy scikit-learn matplotlib seaborn
📂 Dataset
The project uses the Credit Card Fraud Detection dataset (2013 European cardholders).

File Name: creditcard.csv (compressed as .zip)
Features: 30 features (V1-V28 PCA components, Time, and Amount).
Target: Binary (0: Normal, 1: Fraud).
🧪 Methodology
Data Sampling: Initial testing on a 10,000-row stratified sample for performance tuning.
Poisoning: Randomly flipping 10% of labels to simulate malicious data corruption.
Baseline Evaluation: Measuring the accuracy drop in supervised models (Random Forest) due to poisoning.
Unsupervised Detection: Implementing an ensemble of detectors to flag anomalies without relying on labels.
Evaluation: Scaling to the full dataset to measure Precision, Recall, and Confusion Matrices.
📊 Results
Attack Impact: The label-flip attack successfully induced a ~10% drop in classification accuracy.
Optimal Defense: Isolation Forest achieved its highest precision at a 0.01 contamination threshold.
Key Indicators: Features V29, V20, and Amount were identified as the most significant features for detecting poisoned samples.
💡 Conclusion
While unsupervised methods are effective at identifying statistical outliers, adversarial attacks like label-flipping are designed to be subtle. This project highlights the need for denoising techniques and robust training in AI-driven financial security.
