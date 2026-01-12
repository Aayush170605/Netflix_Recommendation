# Netflix Movie & TV Show Recommendation System

This project uses a Netflix dataset to analyze content and provide recommendations based on user queries. It leverages **Pandas** for data handling and **FAISS** (Facebook AI Similarity Search) for fast similarity searching.

## 🚀 Features
* **Data Cleaning:** Processes the `netflix_titles.csv` dataset.
* **Semantic Search:** Uses vector-based similarity to find shows similar to your favorites.
* **Detailed Metadata:** Displays types, directors, cast, and genres for all recommended content.

## 📁 Files in this Repository
* `main.ipynb`: The main Jupyter Notebook containing the Python code and logic.
* `netflix_titles.csv`: The dataset containing information about ~8,800 Netflix titles.

## 🛠️ Requirements
To run this notebook locally, you will need the following libraries:

```bash
pip install pandas numpy faiss-cpu requests