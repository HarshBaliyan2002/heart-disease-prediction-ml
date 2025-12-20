# Heart Disease Prediction using Machine Learning: A Comparative Study

[![Python 3.10](https://img.shields.io/badge/python-3.10-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📄 Research Paper

**Title:** Comparative Analysis of Machine Learning Algorithms for Early Heart Disease Prediction: A Performance Evaluation Study

**Authors:**  
- Harsh Baliyan (Corresponding Author) - baliyanh625@gmail.com
- Abhay Bhatia
- Alan Alexander  
- Lokesh Kumar

**Affiliation:** Department of Computer Science and Engineering, Roorkee Institute of Technology, Uttarakhand, India

**Journal:** Journal of Computers, Mechanical and Management (JCMM)

**Status:** Under Review (Revision Submitted: December 2024)

---

## 🎯 Abstract

Cardiovascular diseases remain the leading cause of mortality worldwide, accounting for approximately 17.9 million deaths annually. This study presents a comprehensive comparative analysis of seven machine learning algorithms for heart disease prediction using clinical parameters from the UCI Heart Disease dataset.

**Key Findings:**
- **Best Performer:** K-Nearest Neighbors achieved 88.33% accuracy with 92% precision
- **Strong Alternatives:** XGBoost and Random Forest both achieved 86.67% accuracy
- **Best Discrimination:** SVM achieved highest ROC-AUC score of 0.954
- **Most Important Features:** Chest pain type, thalassemia, and maximum heart rate

---

## 📊 Dataset

**Source:** [UCI Heart Disease Dataset (Cleveland)](https://archive.ics.uci.edu/ml/datasets/heart+disease)

**Dataset Statistics:**
- Total patients: 297 (after removing 6 records with missing values)
- Features: 13 clinical parameters
- Target: Binary classification (disease presence/absence)
- Train-test split: 80-20 (237 training, 60 testing samples)

---

## 🤖 Machine Learning Models

Seven algorithms were evaluated:

1. **Logistic Regression** - Baseline linear model
2. **Decision Tree** - Interpretable tree-based model
3. **Random Forest** ⭐ - Ensemble of decision trees
4. **Support Vector Machine** - Kernel-based classifier
5. **K-Nearest Neighbors** 🏆 - Best performer (88.33% accuracy)
6. **Gradient Boosting** - Sequential ensemble method
7. **XGBoost** ⭐ - Optimized gradient boosting

**All models use `random_state=42` for reproducibility**

---

## 📈 Results

### Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC | Cross-Val |
|-------|----------|-----------|--------|----------|---------|-----------|
| **K-Nearest Neighbors** | **88.33%** | **92.00%** | 82.14% | 86.79% | 0.949 | 79.68% |
| **XGBoost** | **86.67%** | 88.46% | 82.14% | 85.19% | 0.892 | 80.11% |
| **Random Forest** | **86.67%** | 88.46% | 82.14% | 85.19% | 0.941 | 81.81% |
| **SVM** | 85.00% | 88.00% | 78.57% | 83.02% | **0.954** | 81.36% |
| **Logistic Regression** | 83.33% | 84.62% | 78.57% | 81.48% | 0.950 | **82.21%** |
| Gradient Boosting | 76.67% | 76.92% | 71.43% | 74.07% | 0.883 | 77.14% |
| Decision Tree | 68.33% | 68.00% | 60.71% | 64.15% | 0.679 | 73.77% |

---

## 🚀 Quick Start

### Installation
```bash
# Clone repository
git clone https://github.com/HarshBaliyan2002/heart-disease-prediction-ml.git
cd heart-disease-prediction-ml

# Install dependencies
pip install -r requirements.txt
```

### Running the Code

**Option 1: Google Colab** (Easiest - No installation needed!)
1. Open the notebook in Google Colab
2. Run all cells

**Option 2: Local Jupyter**
```bash
jupyter notebook heart_disease_analysis.ipynb
```

---

## 🔬 Reproducibility

All experiments are fully reproducible:

✅ **Fixed random seeds:** `random_state=42` throughout  
✅ **Exact package versions:** See `requirements.txt`  
✅ **Complete code:** All preprocessing and modeling steps included  
✅ **Public data:** UCI dataset publicly available  

### Key Parameters

- **Train-test split:** 80-20 (stratified)
- **Cross-validation:** 5-fold stratified
- **Feature scaling:** StandardScaler (fitted on training data only)
- **KNN neighbors:** k=5
- **Random Forest trees:** 100
- **XGBoost estimators:** 100

---

## 📧 Contact

**Harsh Baliyan** (Corresponding Author)  
Department of Computer Science and Engineering  
Roorkee Institute of Technology, Uttarakhand, India  
📧 Email: baliyanh625@gmail.com

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## ⚠️ Disclaimer

**IMPORTANT:** This software is for research and educational purposes only. It is NOT intended for clinical diagnosis or medical decision-making. Always consult qualified healthcare professionals for medical advice.

---

## 🙏 Acknowledgments

- UCI Machine Learning Repository for the Cleveland Heart Disease dataset
- Roorkee Institute of Technology for computational resources
- Google Colaboratory for cloud computing platform

---

**⭐ Star this repository if you found it helpful!**
