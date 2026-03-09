# Desktop Search Engine using Inverted Index

## Overview

This project implements a desktop keyword search engine capable of
indexing more than 50,000 text documents and retrieving relevant
documents using an inverted index and TF‑IDF vector space model.

The system supports document indexing, query processing, and ranking
using similarity measures such as Dot Product and Cosine Similarity.

## Features

* Recursive discovery of text files
* Text preprocessing (lowercasing, tokenization, punctuation removal)
* Inverted index construction
* TF‑IDF vector representation
* Similarity ranking using:

  * Dot Product
  * Cosine Similarity

* Top‑k document retrieval

## Dataset

dataset link: https://archive.org/download/fanfictiondotnet\_repack

Fanfiction dataset containing more than 50,000+ text files organized in
hierarchical directories.

Example structure:

Fanfiction/ Movie1/ Completed/ In-Progress/

## How to Run

1. Install dependencies:

pip install numpy

2. Open Jupyter Notebook:

jupyter notebook

3. Run the notebook:

search\_engine.ipynb

4. Enter search query when prompted.

Example query:

alien spaceship

The system will return the top ranked documents.

## Index Files

The system generates the following files after indexing:

* inverted\_index.pkl
* tfidf\_index.pkl
* doc\_norms.pkl
* doc\_map.pkl

These allow the search engine to reload the index without rebuilding it.

## Author

Hassan Ali  


