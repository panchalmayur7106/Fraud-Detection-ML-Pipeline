# 🛡️ Financial Fraud Detection ML Pipeline

[![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Dataset-blue?style=for-the-badge&logo=kaggle)](https://www.kaggle.com/datasets/ealaxi/paysim1)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)

## 📝 Project Overview
An end-to-end Machine Learning web application designed to identify fraudulent financial transactions. This project processes a large-scale synthetic dataset of mobile money transactions, handles extreme class imbalance, and utilizes a Scikit-Learn `LogisticRegression` pipeline to predict potential fraud with high accuracy. The user-friendly interface is deployed using Streamlit.

## 📸 Application Preview

| Standard Transaction | Fraud Detected |
| :---: | :---: |
| <img src="app_screenshot_1.jpg" alt="Standard Transaction" width="100%"> | <img src="app_screenshot_2.jpg" alt="Fraud Detection" width="100%"> |

## 📊 Dataset Information
Due to GitHub's file size limits, the 457 MB training dataset (`AIML Dataset.csv`) is not hosted in this repository. The data is sourced from the popular **PaySim Synthetic Financial Dataset** on Kaggle.

**To run this project locally:**
1. Click the Kaggle badge at the top of this README to visit the dataset page.
2. Download the archive and extract the CSV file.
3. Rename the extracted file to `AIML Dataset.csv` and place it directly into the root directory of this project.
4. Run the Jupyter Notebook for data analysis, or launch the Streamlit app.

## 🛠️ Technologies Used
* **Data Processing:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn, Joblib (Pipeline Serialization)
* **Visualization:** Matplotlib, Seaborn
* **Frontend UI:** Streamlit

## 🚀 How to Run the App
Ensure you have Python installed, then set up the environment:

```bash
# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn streamlit joblib

# Run the Streamlit application
streamlit run Fraud_detection.py
