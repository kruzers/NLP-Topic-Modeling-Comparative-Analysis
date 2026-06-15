# Comparative Analysis of Topic Modeling Paradigms

**University Coursework Project** **Course:** Natural Language Processing & Big Data Analytics

## Project Overview
This repository contains a comprehensive pipeline for automated topic modeling across different data scales. The project evaluates and compares three distinct algorithmic paradigms for extracting latent semantic structures from unstructured textual data:

1. **Classical Machine Learning:** Latent Dirichlet Allocation (LDA) using `scikit-learn`.
2. **Contextual Neural Embeddings:** `BERTopic` with Transformer models.
3. **Distributed Big Data Processing:** `PySpark MLlib` for massive datasets.

## Repository Structure
* `part1_sklearn_bertopic.ipynb` - Local experimental notebook. Contains data preprocessing, baseline LDA model, hyperparameter tuning (Coherence Score $C_v$), and advanced BERTopic clustering using the 20 Newsgroups dataset.
* `part2_pyspark.ipynb` - Cloud-based Big Data notebook (Google Colab). Contains distributed text preprocessing, parallelized LDA training on 200,000+ articles (HuffPost Dataset), and Temporal Evolution Analysis.
* `Topic_Modeling_Academic_Report.pdf` - The final 15-page academic report discussing the mathematical frameworks, experimental results, and critical data anomalies.

## Technologies Used
* **Languages:** Python, PySpark (SQL/DataFrames)
* **ML/NLP Libraries:** Scikit-Learn, BERTopic, PySpark MLlib, NLTK, Gensim
* **Visualization:** pyLDAvis, Matplotlib, Pandas

*(Note: The datasets `20 Newsgroups` and `HuffPost News Category Dataset` are not included in this repository due to GitHub file size limits, but can be downloaded directly from Scikit-Learn and Kaggle respectively).*
