# LLM4PPI — Wikipedia Extraction Pipeline (Wiki)

This wiki provides extended documentation for the Wikipedia-based biological text extraction pipeline developed for the **LLM4PPI** project. The repository README provides a concise overview; this wiki contains the user-facing protocol and supporting rationale.

## Pages

- **[[Protocol: Wikipedia-Based Biological Text Extraction Pipeline]]**  
  Methods-style protocol describing inputs, processing steps, outputs, and reproducibility.

- **[[Design Rationale]]**  
  Key implementation choices (deduplication strategy, batching, and why concurrency is intentionally avoided at this stage).

- **[[Version History (01 → 02 → 02.1)]]**  
  Summary of the development progression and the main differences between notebooks.

## Scope

The pipeline is designed to extract **plain-text Wikipedia articles** relevant to biological domains such as biochemistry, proteins, and protein complexes. Output is organized by category to support downstream biological knowledge exploration and AI-based modeling.
