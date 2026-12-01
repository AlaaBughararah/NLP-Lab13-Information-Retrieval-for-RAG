# NLP Lab 13 — Information Retrieval for RAG

This lab demonstrates the retrieval step of Retrieval-Augmented Generation (RAG). It uses TF-IDF to represent a small collection of NLP notes and cosine similarity to rank them for a given query.

## What the notebook covers

- Retrieving the top `k` documents and displaying their similarity scores.
- Filtering out zero-score results and displaying a message when no documents match.
- Adding a new document and rebuilding the TF-IDF vectors.

## Example results

| Query | Result |
| --- | --- |
| `named entity recognition` | Document 3 ranked first with a score of 0.625. |
| `cosine similarity` | Document 5 ranked first with a score of 0.594. |
| `volcano eruption` | No matching documents found. |

## How to run

1. Install the dependencies with `pip install jupyter scikit-learn`.
2. Open [the Lab 13 notebook](Lab_13_Information_Retrieval_for_RAG.ipynb) in Jupyter.
3. Run the cells from top to bottom.
