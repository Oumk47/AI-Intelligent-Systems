# M115 Lab 3 — Network Intrusion Detection

### A Focused Replication Inspired by CyberShield Analytics: KNN, SVM, and MLP

**ENSIASD Taroudant – Ibn Zohr University**  
**Master’s in Intelligent Systems and Cyber Defense**  
**Academic Year:** 2026–2027  
**Module:** M115 – AI & Intelligent Systems  
**Instructor:** Prof. Sara EL-ATEIF

---

## 1. Project Overview

This project focuses on binary network intrusion detection using machine learning techniques, inspired by the research paper *“CyberShield Analytics: SHAP-Guided Stacking Ensembles for Organizational Risk Resilience”* (Chowdhury & Imtihan, 2026).

The objective is to implement and compare three machine learning approaches on the UNSW-NB15 dataset:

- **K-Nearest Neighbors (KNN):** An instance-based learning algorithm that classifies network traffic according to the nearest observations.
- **Support Vector Machine (SVM):** A margin-based learning algorithm that identifies decision boundaries separating normal and malicious traffic.
- **Multilayer Perceptron (MLP):** A neural network capable of learning nonlinear relationships between network traffic features.

The experiment follows a consistent evaluation protocol, including leakage-free preprocessing, hyperparameter tuning, stratified cross-validation, and independent test-set evaluation.

This is a focused replication inspired by the CyberShield study, not a reproduction of its complete nine-model stacking ensemble.

## 2. Project Objectives

The main objectives are to:

- Explore and analyze the UNSW-NB15 network traffic dataset.
- Understand the characteristics and distribution of normal and malicious traffic.
- Build a leakage-free preprocessing pipeline using Scikit-learn.
- Engineer additional network traffic features.
- Implement and optimize KNN, SVM, and MLP classifiers.
- Compare model performance using multiple classification metrics.
- Evaluate generalization using cross-validation and a held-out test set.
- Examine computational costs and the trade-offs between model families.
- Perform statistical comparisons and critically interpret the results.
- Optionally implement a stacking ensemble using out-of-fold predictions.

## 3. Dataset Description

**Dataset:** UNSW-NB15  
**Source:** Australian Centre for Cyber Security (ACCS)  
**Task:** Binary network intrusion detection.

The experiment uses a Kaggle-distributed UNSW-NB15 training-set Parquet file.

Dataset characteristics for the version used:

| Property | Description |
|---|---|
| Number of records | 175,341 |
| Number of original columns | 36 |
| Target column | `label` |
| Normal traffic | 0 |
| Attack traffic | 1 |
| Attack proportion | Approximately 68.06% |
| Normal proportion | Approximately 31.94% |

The target variable represents two classes:

- **0 — Normal:** Legitimate network traffic.
- **1 — Attack:** Malicious or intrusive network traffic.

The `attack_cat` column and other target-related or identifier fields are excluded from the predictors to prevent information leakage.

The dataset is used for educational experimentation and does not represent live network traffic.

## 4. Exploratory Data Analysis (EDA)

The exploratory analysis examines the dataset's structure, feature distributions, and class balance.

The analysis includes:

- Dataset dimensions and data types.
- Missing-value inspection.
- Duplicate-record analysis.
- Target class distribution.
- Statistical summaries of numerical features.
- Histograms of selected network traffic features.
- Correlation analysis.
- Skewness and feature-distribution analysis.

Particular attention is given to network traffic characteristics such as:

- `dur` — Connection duration.
- `sbytes` — Source-to-destination bytes.
- `dbytes` — Destination-to-source bytes.
- `rate` — Connection rate.
- `swin` — Source TCP window size.

The dataset version used does not contain the `sttl` feature, so `swin` is used as an alternative feature for relevant exploratory analysis.

## 5. Data Preprocessing and Feature Engineering

A leakage-free preprocessing pipeline is implemented using Scikit-learn.

The preprocessing workflow includes:

- Removing identifiers and target-related columns.
- Splitting the data into training and testing sets using stratification.
- Encoding categorical features using One-Hot Encoding.
- Applying logarithmic transformations to selected skewed numerical features.
- Standardizing numerical features where appropriate.
- Engineering additional network traffic features.
- Integrating preprocessing and classification into machine learning pipelines.

The feature engineering process creates additional variables, including:

- `log_dbytes`
- `mean_diff`
- `bytes_per_source_packet`
- `bytes_per_destination_packet`
- `pkt_ratio_s_to_d`

These features aim to capture traffic volume, packet behavior, and differences between incoming and outgoing network traffic.

All learned preprocessing operations are fitted within the training process to prevent information from the test set or validation folds from influencing model training.

## 6. Machine Learning Models

Three principal model families are implemented and compared.

### 6.1 K-Nearest Neighbors (KNN)

KNN is an instance-based algorithm that predicts the class of a network connection based on its nearest observations.

Hyperparameter tuning considers:

- Number of neighbors (`n_neighbors`).
- Voting weights (`uniform`, `distance`).
- Distance metric (`euclidean`, `manhattan`).

The experiment examines the effect of neighborhood size and feature standardization on classification performance.

### 6.2 Support Vector Machine (SVM)

SVM is evaluated using two approaches:

- **Linear SVM:** Uses a linear decision boundary to separate normal and attack traffic.
- **RBF SVM:** Uses a Radial Basis Function kernel to model nonlinear decision boundaries.

The experiment investigates the influence of regularization parameter `C` and the RBF kernel parameter `gamma`.

The RBF model is trained using a stratified subset of the training data to keep computational requirements manageable.

### 6.3 Multilayer Perceptron (MLP)

MLP is a feedforward neural network trained using backpropagation.

Hyperparameter tuning investigates:

- Hidden-layer architectures.
- Activation functions (`relu`, `tanh`).
- Regularization parameter (`alpha`).
- Initial learning rate.
- Early stopping.

The training loss curve is examined to understand the model's learning behavior.

## 7. Model Evaluation and Comparison

The models are evaluated using stratified five-fold cross-validation on the training data.

After hyperparameter selection, each selected pipeline is refitted on the complete training set and evaluated on the independent held-out test set.

The evaluation metrics include:

| Metric | Purpose |
|---|---|
| Accuracy | Overall classification correctness |
| Precision | Proportion of predicted attacks that are actual attacks |
| Recall | Proportion of actual attacks detected |
| F1-score | Balance between precision and recall |
| ROC-AUC | Ability to distinguish between the two classes |
| Log-Loss | Quality of predicted probabilities |
| MAE | Mean absolute error using predicted probabilities |
| RMSE | Root mean squared error using predicted probabilities |

Additional evaluation includes:

- Confusion matrices.
- ROC curves.
- Hyperparameter comparison.
- Training and validation performance.
- Computational considerations.
- Exploratory paired statistical comparisons between models.

## 8. Experimental Results

The following are the observed held-out test results from the experiment.

| Model | F1-score | ROC-AUC | Log-Loss |
|---|---:|---:|---:|
| KNN | 0.9554 | 0.9833 | 0.2378 |
| Linear SVM | 0.9453 | — | — |
| RBF SVM | 0.9553 | 0.9652 | — |
| MLP | **0.9581** | **0.9878** | **0.1194** |

The MLP achieved the strongest F1-score and ROC-AUC among the reported results. KNN and RBF SVM achieved very similar F1-scores, while the linear SVM obtained a slightly lower F1-score.

These results illustrate the importance of comparing different learning paradigms rather than relying on a single evaluation metric.

## 9. Discussion and Reflection

The final analysis considers:

- Differences in predictive performance between instance-based, margin-based, and neural learning.
- The effect of feature scaling on KNN and SVM.
- The influence of model complexity and regularization.
- Computational costs during training and inference.
- The relationship between cross-validation results and held-out test performance.
- The limitations of statistical comparisons based on only five folds.
- The potential benefits and costs of adding other model families.
- The suitability of each model for practical intrusion detection systems.

The discussion also considers the difference between the three-model experiment and the larger ensemble described in the reference paper.

## 10. Technologies and Libraries

The project uses the following tools and libraries:

- **Python** — Main programming language.
- **Jupyter Notebook** — Experimental environment.
- **Pandas** — Data manipulation and analysis.
- **NumPy** — Numerical computation.
- **Matplotlib** and **Seaborn** — Data visualization.
- **Scikit-learn** — Preprocessing, pipelines, machine learning models, hyperparameter tuning, and evaluation.
- **SciPy** — Statistical analysis.

## 11. How to Run

1. Clone the repository:

```bash
git clone https://github.com/Oumk47/AI-Intelligent-Systems.git
```

2. Navigate to the Lab 3 directory:

```bash
cd AI-Intelligent-Systems/Lab3-Network-Intrusion-Detection
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter pyarrow
```

4. Download the UNSW-NB15 dataset from the official source or the dataset provider specified for the assignment.

5. Update the dataset path in the notebook.

6. Launch Jupyter Notebook:

```bash
jupyter notebook
```

7. Open `M115_Lab3_Network_Intrusion_Detection.ipynb` and execute the cells in order.

**Note:** The notebook uses `random_state = 42` for reproducibility. Some model configurations, particularly RBF SVM and MLP, may require additional execution time.

## 12. Conclusion

This project provides a comparative study of three machine learning approaches for network intrusion detection using the UNSW-NB15 dataset.

Through leakage-free preprocessing, feature engineering, hyperparameter optimization, cross-validation, and independent test evaluation, the experiment examines the strengths and limitations of KNN, SVM, and MLP.

The results demonstrate how different learning paradigms can achieve competitive intrusion detection performance while presenting different computational and modeling trade-offs.

The project provides practical experience in developing and evaluating machine learning-based network security solutions.
