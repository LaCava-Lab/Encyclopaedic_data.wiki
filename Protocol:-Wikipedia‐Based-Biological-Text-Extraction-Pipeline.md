# Protocol: Wikipedia-Based Biological Text Extraction Pipeline

## Purpose

This protocol describes the use of a Wikipedia extraction pipeline designed to retrieve, curate, and store biological text data for downstream analysis or AI-based modeling. The workflow is developed from the perspective of a biologist seeking to obtain structured, high-quality textual information on biological topics (for example, biochemistry, proteins, and protein complexes) without requiring advanced programming expertise.

The output of this pipeline is a curated corpus of plain-text Wikipedia articles, organized by biological category. This corpus can be used for biological knowledge exploration, feature augmentation, or training and fine-tuning language models.

---

## 1. Required Input from the User (Biologist Perspective)

To use the pipeline, the user must define several biologically motivated inputs.

### 1.1 Biological Scope

The user specifies the biological domains of interest by selecting relevant Wikipedia categories. Examples include:

- Biochemistry  
- Protein complexes  
- Molecular biology  
- Protein structure  
- Gene expression  

These categories define the conceptual scope of the crawl and determine which biological topics will be included in the final dataset.

### 1.2 Category Configuration

For each selected biological category, the user provides:

- The category name (exact Wikipedia category title)
- An optional maximum number of pages to retrieve (useful for testing or controlled pilot runs)

This configuration enables small-scale validation runs before initiating full-scale data collection.

### 1.3 Crawl Depth

The user specifies how deeply the crawler should traverse the Wikipedia category hierarchy:

- Depth 1: Retrieves only pages directly assigned to the specified category
- Depth 2: Retrieves pages from the category and its immediate subcategories

Shallow traversal depth is recommended during initial experiments to reduce noise and avoid overly broad semantic expansion.

---

## 2. Data Retrieval Process

### 2.1 Category Traversal

The pipeline queries the Wikipedia API to retrieve page titles associated with the specified biological categories. When traversal depth greater than one is selected, the crawler additionally explores subcategories up to the defined depth.

### 2.2 Global Deduplication

Before any page content is retrieved, the pipeline performs global deduplication of page titles. This ensures that:

- Each Wikipedia page is processed only once
- Pages that appear in multiple biological categories are not duplicated in the final dataset

This step is essential for maintaining dataset integrity and preventing redundant biological information.

### 2.3 Batch Processing

To improve performance and maintain API stability, page titles are processed in batches. Each batch retrieves multiple pages using a single API request. This approach reduces:

- The total number of HTTP requests
- Overall runtime
- The risk of triggering API throttling

Batch size is configurable and can be adjusted based on system resources and crawl duration.

---

## 3. Text Extraction

### 3.1 Page Content Retrieval

For each unique Wikipedia page title, the pipeline retrieves:

- The full article text in plain-text format
- Automatically resolves redirects (for example, alternative spellings or naming conventions)

This ensures that biologically relevant content is consistently retrieved under a single canonical title.

### 3.2 Error Handling

If a page fails to retrieve due to network issues, malformed entries, or API errors, the failure is logged and the pipeline continues execution. This design allows large-scale crawls to complete without interruption.

---

## 4. Data Storage and Output

### 4.1 File Organization

Extracted text is stored locally as individual plain-text files. Files are organized into directory structures corresponding to their biological categories. This organization enables:

- Easy navigation by biological topic
- Selective reuse of specific subsets of the corpus

### 4.2 Crawl Report

Upon completion of the crawl, a summary report is generated containing:

- The total number of unique pages identified
- The number of pages successfully retrieved
- The number of pages skipped due to duplication
- The number of failed retrievals

This report allows the user to assess data coverage, completeness, and overall quality.

---

## 5. Handling of Duplications

Duplicate handling is implemented at multiple stages of the pipeline:

- Page titles are globally deduplicated prior to text retrieval
- Existing files are detected and skipped during re-runs
- Redirected pages are resolved to a single canonical entry

As a result, each biological concept appears only once in the final dataset, even if it is referenced across multiple categories.

---

## 6. Concurrency and Performance Considerations

The current implementation prioritizes correctness, reproducibility, and compliance with Wikipedia API usage policies over maximum throughput. While batch-based retrieval improves efficiency, explicit parallelization or aggressive concurrency is intentionally avoided.

The rationale for this design choice includes:

- Respecting Wikipedia API rate limits
- Ensuring deterministic and reproducible execution
- Facilitating debugging and validation during development
- Reducing the risk of partial or inconsistent data retrieval

The pipeline architecture is designed to support future extension with rate-aware concurrency if large-scale production crawling becomes necessary.

---

## 7. Expected Outputs

After completion, the user obtains:

- A structured corpus of biological Wikipedia text
- Category-organized plain-text files
- A crawl report documenting dataset composition

These outputs can be used for:

- Biological knowledge exploration
- Dataset construction for LLM or NLP models
- Feature augmentation in multimodal learning pipelines
- Downstream annotation or filtering workflows

---

## 8. Reproducibility and Extensibility

All parameters governing category selection, traversal depth, batch size, and output structure are explicitly configurable. This design enables:

- Reproducible re-runs with identical biological scope
- Incremental expansion to additional biological categories
- Extension to alternative data sources beyond Wikipedia

The pipeline is therefore suitable for both exploratory biological research and integration into larger AI-driven biological workflows.