Consumer Complaints Topic Modeling

This project explores consumer complaint narratives using Natural Language Processing (NLP) techniques. The goal is to extract meaningful topics from text data that can help identify common themes in consumer grievances.

Steps Covered

Load Data – Import the CFPB consumer complaints dataset.

Preprocessing – Clean and prepare text (remove stopwords, punctuation, lowercase).

Vectorization – Represent text using:

Count Vectorization

TF-IDF Vectorization

Topic Extraction – Apply:

Latent Dirichlet Allocation (LDA)

Non-Negative Matrix Factorization (NMF)

Evaluation – Compare models using Coherence Score.

Visualization – Display top words and word importance per topic.

Tools Used

Python (pandas, numpy, matplotlib, seaborn)

scikit-learn (CountVectorizer, TfidfVectorizer, NMF)

gensim (LDA, CoherenceModel)

How to Run

Open the .ipynb notebook.

Run cells step by step (start with preprocessing).

Adjust number of topics as needed.
