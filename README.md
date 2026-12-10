# 🛍️ Customer Segmentation & Behavioral Profiling Engine

**Digital Egypt Pioneers Initiative (DEPI)** — **AI & Data Science Track (Microsoft Machine Learning Engineer)**  
**Group 3 — Capstone Graduation Project**

---

## 📌 Project Overview

An end-to-end Unsupervised Machine Learning & MLOps pipeline that segments **4,338 e-commerce customers** (from **541,909** raw transactions in the UCI Online Retail dataset) into actionable behavioral personas using **RFM + Product Diversity** features, **K-Means Clustering**, **DBSCAN**, **PCA**, **MLflow**, **Microsoft Azure Machine Learning**, and an interactive **Streamlit Web Application**.

### 🔗 Live Deployments
- **Streamlit Community Cloud:** [customer-segmentation-app-project.streamlit.app](https://customer-segmentation-app-project.streamlit.app/)
- **Microsoft Azure App Service:** [customer-segmentation-project.azurewebsites.net](https://customer-segmentation-project-cvb2exc5bkgygnax.uaenorth-01.azurewebsites.net/)
- **Web App Source Repository:** [github.com/mernaabass/customer-segmentation-app](https://github.com/mernaabass/customer-segmentation-app)

---

## 🎯 Business Problem & Solution

- **Problem:** Treating all customers with identical marketing campaigns wastes budget and fails to retain high-value buyers or re-engage churning customers.
- **Solution:** Engineer customer-level behavioral metrics (`Recency`, `Frequency`, `Spending`, `Product_Diversity`), apply `log1p` transformation + `StandardScaler`, evaluate clustering algorithms (`K-Means` vs. `DBSCAN`) tracked via **MLflow** and **Azure ML**, and translate clusters into marketing action plans delivered through a live web dashboard.

### 📊 Key Results ($K=2$ Optimal Model)
| Segment | Customers | Customer Share | Total Revenue | Revenue Share | Avg. Recency | Avg. Frequency | Avg. Spending |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Cluster 1: High-Value Champions & Loyal Buyers** | 1,750 | 40.34% | $7,551,973.85 | **84.98%** | 30.05 days | 8.16 orders | $4,315.41 |
| **Cluster 0: At-Risk / Low-Engagement Customers** | 2,588 | 59.66% | $1,335,235.04 | 15.02% | 134.79 days | 1.64 orders | $515.93 |

- **Model Selection Justification:** $K=2$ achieved the highest **Silhouette Score (`0.4003`)**, lowest **Davies-Bouldin Index (`0.9522`)**, highest **Calinski-Harabasz (`3905.90`)**, and clear Elbow convergence, outperforming $K=3$ (`0.2971`), $K=4$ (`0.2837`), and DBSCAN (`0.1662` with 6.92% noise).

---

## 🛠️ Libraries & Tech Stack

- **Data Processing & Analysis:** `pandas`, `numpy`
- **Machine Learning & Dimensionality Reduction:** `scikit-learn` (`StandardScaler`, `KMeans`, `DBSCAN`, `PCA`, `NearestNeighbors`, `silhouette_score`, `davies_bouldin_score`, `calinski_harabasz_score`)
- **Visualization:** `matplotlib`, `seaborn`, `plotly`
- **MLOps & Experiment Tracking:** `mlflow`, `joblib`, `azure-identity`
- **Cloud & Deployment:** **Microsoft Azure Machine Learning** (Compute Instance, Notebooks, Jobs, Model Registry), **Azure App Service**, **Streamlit Community Cloud**, **GitHub**

---

## 📁 Repository Structure

```text
├── notebooks/
│   ├── 01_data_preprocessing.ipynb                  # Data cleaning & EDA
│   ├── 02-feature-engineering.ipynb                 # RFM + Diversity, log1p & StandardScaler
│   ├── 03_customer_segmentation.ipynb               # K-Means (K=2..10), DBSCAN & MLflow tracking
│   ├── 04_behavioral_profiling.ipynb                # Pareto analysis, Personas & Marketing Action Plan
│   ├── 05_visualization.ipynb                       # 2D/3D PCA, Scree, Radar & Snake plots
│   └── Customer_Segmentation_Master_Pipeline.ipynb  # Unified End-to-End Pipeline
├── Customer_Segmentation_Presentation.pptx          # Final Project Presentation
├── DEPI_Project_Infographic.png                     # Project Roadmap Infographic (16:9)
└── README.md                                        # Project documentation
```

---

## 🚀 How to Run the Project

### 1. Clone the Repository & Install Dependencies
```bash
git clone https://github.com/raneem-idris/DEPI-graduation-project-group-3.git
cd DEPI-graduation-project-group-3
pip install pandas numpy matplotlib seaborn scikit-learn mlflow
```

### 2. Run the ML Pipeline
- **Option A (Unified Pipeline):** Open and run `notebooks/Customer_Segmentation_Master_Pipeline.ipynb` from start to finish (requires `data.csv` in the working directory).
- **Option B (Modular Notebooks):** Run notebooks `01` through `05` in sequential order inside `notebooks/`.
- **Option C (View Local MLflow Experiments):**
  ```bash
  mlflow ui
  ```
  Then open `http://127.0.0.1:5000` in your browser.

### 3. Run the Interactive Streamlit Web App
For the web dashboard source code and local setup instructions, visit the dedicated app repository: [github.com/mernaabass/customer-segmentation-app](https://github.com/mernaabass/customer-segmentation-app) or open the live deployments linked above.

---

## 👥 Team Members & Role Division

| Team Member | Key Responsibilities & Deliverables |
| :--- | :--- |
| **Mariam Mohammed Reda Ashour** | **Data Preprocessing & Exploratory Analysis:** Data inspection, handling missing `CustomerID`s, filtering cancelled/negative transactions (`392,692` clean rows), and comprehensive EDA across time, products, and geography (`01_data_preprocessing.ipynb`). |
| **Raneem Mohammed Idris** | **Machine Learning & MLflow Tracking:** K-Means (`K=2..10`) with Elbow/Silhouette/Davies-Bouldin evaluation, DBSCAN (`k-distance` tuning & noise analysis), model comparison, and MLflow experiment tracking (`03_customer_segmentation.ipynb`, `mlruns/`). |
| **Merna Khaled Mohammed Abass** | **Feature Engineering, Behavioral Profiling, Cloud MLOps & Deployment:** Customer-level RFM + Diversity aggregation, `log1p` & `StandardScaler` (`02-feature-engineering.ipynb`); PCA 2D/3D, Pareto analysis, Radar/Snake plots, Personas & Marketing Action Plan (`04_behavioral_profiling.ipynb`, `05_visualization.ipynb`); unified `Customer_Segmentation_Master_Pipeline.ipynb`; Azure ML Compute, Jobs & Model Registry; interactive Streamlit Web App deployed on Streamlit Cloud & Azure App Service. |
