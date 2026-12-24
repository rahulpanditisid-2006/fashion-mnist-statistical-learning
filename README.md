# Fashion-MNIST Statistical Learning & Manifold Analysis

An end-to-end statistical learning study on **Fashion-MNIST** (70,000 grayscale images across 10 clothing categories), investigating **PCA dimensionality reduction**, **2D manifold geometry**, **non-linear kernel vs. tree-ensemble decision surfaces**, **bias–variance tradeoffs**, and **per-class error diagnostics**.

---

## Repository Structure

```text
fashion-mnist-statistical-learning/
├── notebooks/
│   └── Fashion_MNIST_Statistical_Learning_Project.ipynb
├── presentation/
│   ├── presentation_slides.pdf
│   └── presentation_slides.tex
├── figures/
│   ├── fashion_mnist_sample_grid.png
│   ├── fashion_mnist_scree_plot.png
│   ├── fashion_mnist_eigen_clothing.png
│   ├── fashion_mnist_pca_2d_clusters.png
│   ├── comparison_2d_decision_boundaries.png
│   ├── model_benchmark_bar_chart.png
│   ├── rbf_confusion_matrix.png
│   └── bias_variance_gamma_and_c.png
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Key Highlights & Results

### 1. Dimensionality Reduction (PCA)
- Compressed raw $28 \times 28 = 784$ pixel vectors down to **$k = 84$ Principal Components** (**89.3% compression**) while retaining **~90% cumulative variance**.
- Visualized **Eigen-clothing** basis vectors (PC1: upper-body vs. footwear; PC2: aspect ratio; PC3: sleeve density) and 2D cluster centroids.

![PCA 2D Clusters](figures/fashion_mnist_pca_2d_clusters.png)

### 2. Model Benchmark (60,000 Train / 10,000 Test on 84 PCs)

| Rank | Model Architecture | Test Accuracy | Fit Time (s) |
| :---: | :--- | :---: | :---: |
| **1** | **RBF Kernel SVM** ($C=10$, $\gamma=\text{scale}$) | **90.53%** | 91.07s |
| **2** | **Polynomial Kernel SVM** ($\text{deg}=3$) | **90.09%** | 93.25s |
| **3** | **XGBoost** (300 trees) | **88.97%** | 67.96s |
| **4** | **Random Forest** (100 trees) | **86.78%** | 33.78s |
| **5** | **Logistic Regression** (Softmax) | **85.17%** | 11.15s |
| **6** | **Linear SVM** (`LinearSVC`) | **84.34%** | 21.91s |

![Model Benchmark](figures/model_benchmark_bar_chart.png)

### 3. Error Diagnostics & Bottleneck Analysis
- **Strongest classes:** Trouser (**98.1%**), Bag (**98.1%**), Sneaker (**96.4%**), Ankle boot (**96.4%**).
- **Primary bottleneck:** **Class 6 (Shirt)** at **73.1% recall** (F1 = 0.75), primarily confused with T-shirt/top (**12.6%**), Pullover (**6.2%**), and Coat (**5.5%**) because PCA filters out 1–2 pixel high-frequency details (buttons, collars).

![RBF Confusion Matrix](figures/rbf_confusion_matrix.png)

---

## How to Run Locally

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Download the dataset:**
   Place `fashion-mnist_train.csv` and `fashion-mnist_test.csv` (from Kaggle Fashion-MNIST) in your working directory or update the file path in the notebook.
3. **Launch Jupyter:**
   ```bash
   jupyter notebook notebooks/Fashion_MNIST_Statistical_Learning_Project.ipynb
   ```
