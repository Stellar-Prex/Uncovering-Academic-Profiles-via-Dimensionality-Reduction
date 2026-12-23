<h1 align="center">Team Analytics Avengers</h1>

# Uncovering Academic Profiles via Dimensionality Reduction

**Recommended GitHub Repository Name:** `Dimentionality_Reduction_Academic_Profiles_TMP`

## Brief Problem Statement
Raw academic grade averages mask subtle **inter-disciplinary trade-offs**—such as strong quantitative aptitude in STEM paired with moderate difficulty in humanities, or high engagement in co-curricular electives alongside struggling core academics. This project applies **Z-score standardization (`StandardScaler`)**, **linear dimensionality reduction (PCA)**, and **non-linear manifold learning (t-SNE)** to an 8-subject student performance dataset (`math`, `science`, `cs`, `band`, `english`, `history`, `spanish`, `physed`) for 100 students. By compressing $\mathbb{R}^8 \rightarrow \mathbb{R}^2 / \mathbb{R}^3$ and benchmarking global variance capture against local neighborhood preservation, educators can transition from rigid GPA cutoffs to data-driven academic advising and targeted interventions.

## Summary of Findings
- **Three Distinct Subject Correlation Blocks:**
  - **STEM (`math`, `science`, `cs`)** shows tight intra-correlation ($r = 0.97\text{–}0.98$).
  - **Humanities (`english`, `history`, `spanish`)** shows tight intra-correlation ($r = 0.96\text{–}0.97$), with moderate cross-academic correlation to STEM ($r = 0.74\text{–}0.77$).
  - **Co-Curricular Electives (`band`, `physed`)** correlate strongly with each other ($r = 0.80$) while remaining **virtually orthogonal** ($r = -0.04\text{ to }0.13$) to all six core academic subjects.
- **High Linear Compression Efficiency (PCA):**
  - **2 Principal Components** capture **87.79%** of total variance (within the 85–95% target).
  - **3 Principal Components** capture **96.00%** of total variance.
- **Interpretable Latent Academic Axes:**
  - **PC1 (65.20% variance):** *Overall Core Academic Aptitude* (balanced $+0.41$ loadings across all 6 core subjects; $\approx 0$ on electives).
  - **PC2 (22.59% variance):** *Co-Curricular / Arts & Athletics Engagement* (`band` $+0.706$, `physed` $+0.702$).
  - **PC3 (8.21% variance):** *STEM vs. Humanities Orientation* (positive STEM loadings $+0.38\text{ to }+0.44$ vs. negative Humanities loadings $-0.40\text{ to }-0.41$), surfacing hidden imbalances such as `student_id` 67 (Humanities avg `83.3` vs. STEM avg `50.0`) and `student_id` 11 (STEM avg `46.0` vs. Humanities avg `30.3`).
- **t-SNE Hyperparameter Tuning & Benchmarking:**
  - Sweeping `perplexity` across `[5, 10, 15, 20, 30, 40, 50]` and `learning_rate` across `[10, 50, 100, 200, "auto"]` shows `perplexity = 20` with `init="pca"` provides an optimal balance between local cluster separation and neighborhood trustworthiness ($\text{KL} = 0.2646$).
- **Four Actionable Student Archetypes (K-Means, $K=4$):**
  1. **All-Round High Performers ($n = 9$):** STEM `86.1`, Humanities `90.5`, Electives `68.4` $\rightarrow$ AP/IB acceleration & research capstones.
  2. **Well-Rounded High-Engaged ($n = 22$):** STEM `58.0`, Humanities `73.4`, Electives `76.3` $\rightarrow$ Targeted STEM bridging workshops.
  3. **Humanities-Leaning Core ($n = 25$):** STEM `55.0`, Humanities `74.1`, Electives `63.1` $\rightarrow$ Contextualized quantitative tutoring.
  4. **At-Risk / Targeted Support ($n = 44$):** STEM `42.6`, Humanities `46.7`, Electives `68.4` $\rightarrow$ Differentiated literacy vs. STEM remediation anchored by strong co-curricular engagement.

## Repository Structure
```text
├── student_grades.csv                  # Original 100-student, 8-subject dataset
├── 01_PCA_Academic_Profiles.ipynb      # Executed PCA analysis, loadings, 2D/3D manifolds & advising
├── 02_tSNE_Academic_Profiles.ipynb     # Executed t-SNE tuning, benchmarking vs. PCA & archetypes
└── README.md                           # Project overview and summary of findings
```

## How to Reproduce
1. Install dependencies: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `jupyter`.
2. Open and run `01_PCA_Academic_Profiles.ipynb` and `02_tSNE_Academic_Profiles.ipynb` in Jupyter Notebook or Google Colab.
