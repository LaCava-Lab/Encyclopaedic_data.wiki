# Version History (01 → 02 → 02.1)

This page summarizes how the pipeline evolved across notebook versions.

## 01_wiki_extraction.ipynb — Prototype

Purpose:
- Demonstrate extraction of plain text from a single Wikipedia page.
- Validate basic category-member retrieval.
- Establish a minimal end-to-end workflow.

Characteristics:
- More sequential and exploratory.
- Focused on correctness and feasibility.

## 02_wiki_extraction.ipynb — Optimization

Purpose:
- Improve performance and reduce redundant API calls.
- Introduce batch-based page retrieval.

Characteristics:
- More efficient crawling.
- Clearer separation between “collect titles” and “fetch text”.

## 02.1_wiki_extraction.ipynb — Finalized Implementation

Purpose:
- Consolidate all optimizations into a clean, reproducible notebook.
- Improve robustness (restart safety, structured reporting, stable output organization).

Characteristics:
- Final version intended for routine use and extension.
- Includes global deduplication and crawl reporting.