# Design Rationale

This page summarizes key design choices in the Wikipedia extraction pipeline and provides rationale for decisions relevant to correctness, reproducibility, and dataset quality.

## Deduplication

Wikipedia pages frequently appear in multiple categories (and category hierarchies can overlap). To prevent redundancy:

- Page titles are deduplicated globally before retrieval.
- Redirects are resolved so that alternative titles map to a single canonical article.
- Re-runs skip pages already saved to disk.

This ensures that each article is fetched at most once, even if it is referenced across multiple categories.

## Batch-Based Retrieval

Pages are retrieved in batches to reduce API overhead and improve throughput. This reduces the number of HTTP requests and makes large crawls more stable.

## Why Concurrency Is Not Used Yet

The current implementation intentionally avoids aggressive parallelization. At this stage, priorities include:

- deterministic behavior and reproducibility,
- simpler debugging and validation,
- avoiding race conditions during file writing,
- remaining rate-limit–aware during large-scale retrieval.

Batching already provides substantial speed improvements. Rate-aware concurrency can be added later if needed.