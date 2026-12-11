# 🛍️ Customer Segmentation & AI Behavioral Profiling Engine

**Digital Egypt Pioneers Initiative (DEPI)** — **AI & Data Science Track (Microsoft Machine Learning Engineer)**  
**Group 3 — Capstone Graduation Project**

---

## 📌 Project Overview

An end-to-end Unsupervised Machine Learning, MLOps & Generative AI CRM system that segments **4,338 e-commerce customers** (from **541,909** raw transactions in the UCI Online Retail dataset) into **2 optimal Macro clusters ($K=2$)** refined via **Hierarchical Sub-Clustering ($2 \times 2 = 4$ actionable Business Personas)**. Built with **RFM + Product Diversity** features, **K-Means**, **DBSCAN**, **PCA (95.62% 3D variance)**, **MLflow**, **Microsoft Azure Machine Learning**, **Google Gemini AI**, and a bilingual **Streamlit Web Application**.

### 🔗 Live Deployments
- **Streamlit Community Cloud:** [customer-segmentation-app-project.streamlit.app](https://customer-segmentation-app-project.streamlit.app/)
- **Microsoft Azure App Service:** [customer-segmentation-project.azurewebsites.net](https://customer-segmentation-project-cvb2exc5bkgygnax.uaenorth-01.azurewebsites.net/)
- **Web App Source Repository:** [github.com/mernaabass/customer-segmentation-app](https://github.com/mernaabass/customer-segmentation-app)

---

## 🎯 Business Problem & Solution

- **Problem:** Uniform marketing blasts waste ad budget, ignore silent customer churn, and expect store owners to manually compute RFM formulas before predicting customer segments.
- **Solution (v2 Two-Stage Architecture):**
  1. Engineer 4 behavioral signals (`Recency`, `Frequency`, `Spending`, `Product_Diversity`), fix extreme skewness with `log1p`, and normalize via `StandardScaler`.
  2. Evaluate K-Means ($K=2..10$) vs. DBSCAN across **87 MLflow runs** and **Azure ML**, selecting optimal **$K=2$** ($\text{Silhouette} = 0.4003$).
  3. Apply **Level-2 Hierarchical Sub-Clustering ($2 \times 2 = 4$ Personas)** inside both macro clusters to deliver granular marketing targeting without sacrificing Level-1 cluster geometry.
  4. Integrate **Google Gemini AI (`gemini-3.6-flash`) + Local Offline Fallback** to parse Arabic/English customer descriptions or receipt images and generate dynamic Email & WhatsApp campaigns inside a Cosmic Dark Bilingual (`EN` / `AR RTL`) dashboard.

---

## 📊 Key Segmentation Results

### Level 1 — Optimal Macro Clusters ($K=2$)
| Segment | Customers | Customer Share | Total Revenue | Revenue Share | Avg. Recency | Avg. Frequency | Avg. Spending |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Cluster 1: High-Value Champions & Loyal Buyers** | 1,750 | 40.34% | $7,551,973.85 | **84.98%** | 30.05 days | 8.16 orders | $4,315.41 |
| **Cluster 0: At-Risk / Low-Engagement Customers** | 2,588 | 59.66% | $1,335,235.04 | 15.02% | 134.79 days | 1.64 orders | $515.93 |

- **Model Selection Justification:** $K=2$ achieved the highest **Silhouette Score (`0.4003`)**, lowest **Davies-Bouldin Index (`0.9522`)**, highest **Calinski-Harabasz (`3,905.90`)**, and clear Elbow convergence, outperforming $K=3$ (`0.2971`), $K=4$ (`0.2837`), and DBSCAN (`0.1662` with `6.92%` noise).

### Level 2 (v2) — Hierarchical $2 \times 2 = 4$ Micro Personas
| Micro Persona | Macro Parent | Customers | Customer Share | Total Revenue | Revenue Share | Avg. Recency | Avg. Frequency | Avg. Spending |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **VIP Champions** | C1 | 512 | 11.80% | $5,250,579.96 | **59.08%** | 11.82 d | 16.52 | $10,255.04 |
| **Loyal Core Buyers** | C1 | 1,238 | 28.54% | $2,301,393.89 | 25.90% | 37.59 d | 4.70 | $1,858.96 |
| **At-Risk / Slipping Away** | C0 | 1,483 | 34.19% | $1,059,078.32 | 11.92% | 100.66 d | 1.93 | $714.15 |
| **Dormant / Lost Buyers** | C0 | 1,105 | 25.47% | $276,156.72 | 3.11% | 180.59 d | 1.26 | $249.92 |

---

## 🛠️ Libraries & Tech Stack

- **Data Processing & Analysis:** `pandas`, `numpy`
- **Machine Learning & Dimensionality Reduction:** `scikit-learn` (`StandardScaler`, `KMeans`, `DBSCAN`, `PCA` — `95.62%` 3D variance preserved)
- **Generative AI & Vision:** `google-genai` (`gemini-3.6-flash` + bilingual regex & multi-variant fallback), `pillow`
- **Visualization:** `matplotlib`, `seaborn`, `plotly`
- **MLOps, Tracking & Web App:** `mlflow`, `joblib`, `azure-identity`, `streamlit`, **Azure ML**, **Azure App Service**, **Streamlit Cloud**

---

## 📁 Repository Structure

```text
├── 01_data_preprocessing.ipynb                                 # Data cleaning & EDA
├── 02-feature-engineering.ipynb                                # RFM + Diversity, log1p & StandardScaler
├── 03_customer_segmentation.ipynb                              # K-Means (K=2..10), DBSCAN & MLflow (87 runs)
├── 04_behavioral_profiling_v2_4segments.ipynb                  # Macro K=2 + Level-2 Hierarchical 4 Personas
├── 05_visualization.ipynb                                      # PCA 2D/3D, Scree, Radar & Snake plots
├── Customer_Segmentation_Master_Pipeline_v2_4Segments.ipynb    # Unified End-to-End Pipeline (Stages 1–6)
├── Web_App_Deploy/                                             # Clean standalone folder ready for App deployment
│   ├── app.py                                                  # Bilingual (EN/AR RTL) Cosmic Dark Streamlit CRM
│   ├── requirements.txt                                        # Lowercase dependencies for Cloud/Docker
│   ├── Dockerfile & Procfile                                   # Container & Azure App Service entrypoints
│   ├── *.pkl & *.csv                                           # Level-1, Level-2 subclusters, scaler, PCA & profiles
│   └── .streamlit/config.toml & secrets.toml.example           # Dark UI theme & secret key template
├── figures_v2/                                                 # Updated 4-persona Pareto, PCA & Snake visuals
├── Customer_Segmentation_Presentation_v2.pptx                  # Updated Capstone Presentation (13 slides)
├── DEPI_Project_Infographic_v2.png                             # Updated 16:9 Project Roadmap Infographic
└── README_v2.md                                                # Project documentation
```

---

## 🚀 How to Run the Project

### 1. Run the ML Pipeline
```bash
pip install pandas numpy matplotlib seaborn scikit-learn mlflow joblib
```
Run `Customer_Segmentation_Master_Pipeline_v2_4Segments.ipynb` sequentially (`data.csv` required) or inspect MLflow runs via `mlflow ui`.

### 2. Run the Interactive Streamlit Web App
```bash
cd Web_App_Deploy
pip install -r requirements.txt
streamlit run app.py
```
- Optional AI features: set `GEMINI_API_KEY` in `.streamlit/secrets.toml` (never commit real keys) or paste it inside the sidebar; without a key, the local text parser and multi-variant campaign engine remain fully operational.

---

## 👥 Team Members & Role Division

| Team Member | Key Responsibilities & Deliverables |
| :--- | :--- |
| **Mariam Mohammed Reda Ashour** | **Data Preprocessing & Exploratory Analysis:** Missing `CustomerID` cleanup, filtering cancelled/negative transactions (`392,692` clean rows), and time/product/country EDA (`01_data_preprocessing.ipynb`). |
| **Raneem Mohammed Idris** | **Machine Learning & MLflow Tracking:** K-Means (`K=2..10`) evaluation, DBSCAN (`k-distance` tuning & noise detection), model comparison, and `87` MLflow runs (`03_customer_segmentation.ipynb`, `mlruns/`). |
| **Merna Khaled Mohammed Abass** | **Feature Engineering, Hierarchical Profiling, Cloud MLOps & AI Web App:** RFM + Diversity features, `log1p` & `StandardScaler` (`02`), `2×2` Hierarchical 4-Persona sub-clustering (`04_v2`), 2D/3D PCA (`95.62%` variance), Unified Master Pipeline, Azure ML Jobs & Model Registry, and the Bilingual Gemini AI Streamlit CRM (`Web_App_Deploy/app.py`, Streamlit Cloud & Azure App Service). |
