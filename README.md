# Amazon Fine Food Reviews - Sentiment Polarity Baseline

This repository establishes a lightweight, end-to-end machine learning baseline for binary sentiment classification utilizing the Amazon Fine Food Reviews dataset. The primary objective is to evaluate classic text representation frameworks paired with linear classification models before expanding into automated production pipelines.

## 🔗 Notebook & Data Resources
* **Original Notebook**: https://www.kaggle.com/code/shivamkumarswarnkar/amazon-fine-food-reviews-analysis/
* **Dataset Source**: [Kaggle SNAP Amazon Fine Food Reviews Dataset](https://www.kaggle.com/snap/amazon-fine-food-reviews)

## 📊 Evaluation & Insights
* **Data Imbalance Impact**: The baseline validation run achieved a raw accuracy of **84.37%**[cite: 1]. However, granular evaluation via the classification report highlights a stark data imbalance ($842$ positive samples vs. $156$ negative samples in the evaluation split)[cite: 1]. 
* **Model Limitation**: Due to this skew, the model yielded a macro average recall of **0.50**, failing to correctly classify the minority negative sentiment class ($0.00$ recall)[cite: 1].
* **Next Steps**: Future engineering sprints will implement structural upgrades including data balancing techniques, optimized text tokenization strategies, and a transition to deep sequential architectures (LSTMs/Transformers).

## 🗂️ Project Repository Layout
* `research/` - Contains the primary exploratory data analysis (EDA), duplicate removal logic, text preprocessing routines, and baseline modeling experiments[cite: 1].
* `data/` - Architecture footprint for local data storage (configured to ignore massive raw storage formats while keeping structural setup documentation).
* `.gitignore` - Standard configuration preventing large files (such as `.sqlite` database files) and build caches from being tracked[cite: 1].
* `requirements.txt` - Complete dependency manifest ensuring exact local reproducibility[cite: 1].

## 🚀 Getting Started
1. Clone this repository.
2. Download the `database.sqlite` file from the Kaggle dataset link provided above[cite: 1].
3. Place the database file into the local directory: `data/database.sqlite`
4. Install dependencies: `pip install -r requirements.txt`
5. Execute the development notebook inside `research/`[cite: 1].
