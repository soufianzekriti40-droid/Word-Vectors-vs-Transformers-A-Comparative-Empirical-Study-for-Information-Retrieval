Word Vectors vs Transformers
A Comparative Empirical Study for Information Retrieval
Overview

This project compares traditional word vector embeddings and modern transformer-based embeddings for semantic information retrieval on news articles.

Instead of sentiment analysis or classification, the focus is on semantic search, document representation, and retrieval quality. Two embedding paradigms are implemented, evaluated, and demonstrated through an interactive search system.

Research Question

How well do traditional word vector models capture semantic similarity in news articles compared to transformer-based contextual embeddings?

Dataset

AG News Topic Classification Dataset

Four categories: World, Sports, Business, Sci/Tech

Each document combines title and description text

A balanced subset of the dataset is used for experimentation.

Methods
Word Vectors

spaCy en_core_web_md

300-dimensional token vectors

Document embeddings computed using mean pooling

Transformers

Sentence-Transformers all-MiniLM-L6-v2

384-dimensional contextual embeddings

Full document encoded as a single semantic vector

Semantic Search

For both methods:

Encode the query

Compute cosine similarity with document embeddings

Rank documents by semantic similarity

Retrieve top-k results

Evaluation

Manual precision evaluation using multiple test queries

Visual comparison using t-SNE projections

Transformer embeddings show clearer semantic clustering and higher retrieval precision

Word vectors remain competitive for concrete and lexically focused queries

Demo

An interactive Streamlit web application allows:

Semantic search over the news corpus

Side-by-side comparison of word vectors and transformer results

Technologies

Python, spaCy, Sentence-Transformers, scikit-learn, Streamlit, NumPy, Pandas

Course Context

Master’s-level project in computational linguistics and discourse analysis, emphasizing empirical comparison and interpretability in NLP.

