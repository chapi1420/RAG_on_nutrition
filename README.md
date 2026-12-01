# RAG on a Nutrition Textbook

Building a retrieval-augmented generation (RAG) pipeline from scratch over a 1,200-page open textbook, *Human Nutrition* (University of Hawai'i, open educational resource). The goal is to ask questions in plain English and get answers grounded in the book, with page references.

> **Status:** work in progress. Steps 1–3 are done.

## Pipeline

- [x] **1. Get the document:** download the PDF if it isn't already there
- [x] **2. Read and clean it:** extract the text page by page with PyMuPDF and record character and word counts per page
- [x] **3. Split into sentences** with spaCy's sentencizer
- [ ] **4. Chunk** sentences into groups that fit the embedding model
- [ ] **5. Embed** the chunks with a sentence-transformers model
- [ ] **6. Retrieve** the most similar chunks for a question
- [ ] **7. Generate** an answer with an LLM, using the retrieved chunks as context

## Run it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/00_build.ipynb
```

## Tech

Python · PyMuPDF · spaCy · pandas · Jupyter

## Author

Nahom Temesgen Nadew · [GitHub](https://github.com/chapi1420) · [LinkedIn](https://www.linkedin.com/in/nahom-temesgen-nadew-8b504534b)
