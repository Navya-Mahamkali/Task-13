# Task-13
# Dimensionality Reduction using PCA on Handwritten Digits Dataset

## 📌 Project Overview
This project applies Principal Component Analysis (PCA) to reduce the dimensionality of handwritten digit images and evaluates its impact on classification performance using Logistic Regression.

---

## 📊 Dataset
- Source: Sklearn Digits Dataset (`load_digits()`)
- Total Samples: 1797
- Features: 64 (8×8 pixel images)
- Classes: 10 (digits 0–9)

---

## 🛠 Tools & Technologies
- Python
- Scikit-learn
- NumPy
- Matplotlib

---

## ⚙️ Steps Performed

1. Loaded digits dataset
2. Flattened images into feature vectors (already done in dataset)
3. Applied StandardScaler for normalization
4. Applied PCA with different components (2, 10, 30, 50)
5. Calculated explained variance ratio
6. Plotted cumulative variance curve
7. Reduced dataset using optimal components (~30)
8. Trained Logistic Regression on:
   - Original dataset
   - PCA-reduced dataset
9. Compared accuracy
10. Visualized data in 2D using PCA

---

## 📈 Results

| Model Type            | Accuracy |
|---------------------|---------|
| Original Data        | ~97–99% |
| PCA Reduced (30 PCs) | ~95–98% |

- PCA reduced dimensionality from **64 → 30 features**
- Minimal accuracy loss with faster computation

---

## 🔍 Key Insights
- PCA captures maximum variance with fewer components
- First few components hold most information
- Dimensionality reduction improves efficiency
- Slight trade-off between accuracy and speed

---

## 📊 Outputs
- Explained Variance Values
- Cumulative Variance Plot
- Accuracy Comparison
- PCA 2D Scatter Plot

---

## 🚀 How to Run

1. Install dependencies:
   pip install numpy matplotlib scikit-learn

2. Run Jupyter Notebook:
   jupyter notebook

---

## 📌 Future Improvements
- Use MNIST dataset for higher resolution
- Apply Kernel PCA for non-linear reduction
- Combine PCA with deep learning models

---

## 👨‍💻 Author
Navya Mahamkali
