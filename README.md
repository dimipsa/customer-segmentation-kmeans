# Customer Segmentation Using K-Means Clustering

## Project Overview

This project applies unsupervised machine learning techniques
to segment supermarket customers based on their annual income,
spending score and age.

The main objective is to identify high-spending customer
segments and provide insights for targeted marketing strategies.

## Dataset

The dataset contains 200 customers and 5 features.

| Feature | Description |
|---------|-------------|
| CustomerID | Unique customer identifier |
| Gender | Customer gender |
| Age | Customer age in years |
| Annual Income (k$) | Annual income in thousands of dollars |
| Spending Score (1-100) | Customer spending score |

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Visual Studio Code

## Methodology

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Outlier Detection using the IQR Method
4. Correlation Analysis and Feature Selection
5. Feature Scaling using StandardScaler
6. K-Means Clustering
7. Elbow Method and Silhouette Analysis
8. Hyperparameter Tuning
9. Cluster Profiling and 3D Visualization

## Model Configuration

| Hyperparameter | Selected Value |
|----------------|----------------|
| n_clusters | 6 |
| init | k-means++ |
| n_init | 10 |
| max_iter | 100 |
| random_state | 42 |

## Key Findings

The final model identified six customer segments and
achieved a Silhouette Score of 0.4284.

Two primary high-spending customer segments were identified.

| Cluster | Average Annual Income | Average Spending Score | Average Age |
|---------|-----------------------|------------------------|-------------|
| 3 | $86,540 | 82.13 | 32.69 |
| 4 | $25,260 | 77.61 | 25.00 |

The results indicate that high spending scores can occur
across different income levels, highlighting the importance
of customer segmentation.

## Project Structure

- `data/` — Original dataset
- `notebooks/` — Jupyter Notebook containing the analysis
- `requirements/` — Project dependencies
- `.gitignore` — Files excluded from version control
- `README.md` — Project documentation

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/dimipsa/customer-segmentation-kmeans.git
cd customer-segmentation-kmeans
```

### 2. Create and activate a virtual environment (macOS/Linux)

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements/requirements.txt
```

### 4. Run the notebook

Open the notebook in Visual Studio Code with the Python
and Jupyter extensions installed.

Select the virtual environment as the kernel and run all cells.

## Project Notebook

[View the complete analysis and visualizations](notebooks/customer_segmentation.ipynb)
