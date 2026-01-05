# 📦 Inventory Backorders Prediction using ANN (Supply Chain Optimization)

End-to-end machine learning pipeline to predict **inventory backorders** using **Artificial Neural Networks (ANN)** on highly imbalanced supply chain data.

## 📄 Paper
The research paper is included here:
`docs/Inventory_Backorders_Prediction_Using_DNN.pdf`

## 🧭 Project Pipeline
1. **Data Analysis & Preprocessing**
2. **Random Under Sampling (RUS)**
3. **Grid Search (Hyperparameter Tuning)**
4. **Model Building & Training**
5. **Evaluation & Results**

> Note: Deployment was implemented locally (Django), but is not published in this public repository.

## 🧠 Method Summary
- Dataset: Kaggle "Can You Predict Product Backorders?"
- Class imbalance handled using sampling strategies (RUS / ROS / ROS-RUS)
- Hyperparameter tuning via grid search
- Evaluation using ROC AUC and confusion matrices

## 📂 Repository Structure
- `1_Data_Analysis_And_Preprocessing/` — EDA + preprocessing
- `2_Random_Under_Sampling/` — RUS dataset creation
- `3_Grid_Search/` — tuning hidden layers, activation, optimizer, batch/epochs
- `4_Model_Building_And_Training/` — final ANN training
- `5_Evaluation_And_Results/` — evaluation notebooks and results
- `docs/` — paper
- `data/` — placeholder (dataset not committed)

## ▶ How to Run

### 1) Setup (Python + Jupyter)
Recommended: Python 3.10+

```bash
# Create a virtual environment
python -m venv .venv

# Activate it (Windows)
.venv\Scripts\activate

# Activate it (Mac/Linux)
source .venv/bin/activate

# Install dependencies (includes Jupyter)
pip install -r requirements.txt
