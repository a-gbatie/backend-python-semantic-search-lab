# Semantic Search, Embeddings, and Retrieval Workflow

## Overview

This project implements a backend semantic search workflow that retrieves relevant documents based on meaning rather than exact keyword matches.

The workflow uses embeddings and cosine similarity to rank documents and return the most relevant results while preserving source metadata.

## Technologies Used

- Python
- Pytest
- Ollama-compatible embedding interface
- Cosine similarity
- Semantic search
- Git and GitHub

## Implemented Functions

| Function | Description |
| --- | --- |
| `build_search_text()` | Combines title, category, summary, and optional tags into searchable text. |
| `prepare_documents()` | Validates documents, preserves metadata, and adds searchable text. |
| `cosine_similarity()` | Calculates similarity between two vectors. |
| `embed_documents()` | Generates embeddings for prepared documents. |
| `rank_documents()` | Scores and ranks documents by query similarity. |
| `semantic_search()` | Orchestrates the complete retrieval workflow. |

## Retrieval Workflow

1. Receive a user query.
2. Validate and prepare documents.
3. Generate document embeddings.
4. Generate the query embedding.
5. Calculate cosine similarity scores.
6. Sort documents from highest to lowest similarity.
7. Return the top-k results with source metadata.

## Installation

Clone repository:

```bash
git clone git@github.com:a-gbatie/backend-python-semantic-search-lab.git
cd backend-python-semantic-search-lab
```

Install the project dependencies:

```bash
pipenv install
pipenv shell
```

## Testing

Run the test suite:

```bash
pytest -v
```

## Learning Objectives

- Understand the difference between keyword and semantic search.
- Convert searchable text into numerical embeddings.
- Calculate and interpret cosine similarity.
- Implement reusable retrieval functions.
- Preserve metadata for source traceability.
- Build a foundation for Retrieval-Augmented Generation (RAG).
- Validate backend functionality through automated testing.

## Screenshot of Completed Tests

![All 14 Automated Tests Passing](image.png)