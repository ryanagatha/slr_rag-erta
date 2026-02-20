# RAG Chunking Strategies for Financial Document Analysis: A Systematic Literature Review

## Overview

| Field | Detail |
|-------|--------|
| **Authors** | Ryan Agatha, Matthew Martianus Henry, Alyssa Imani, Bens Pardamean |
| **Institution** | Bioinformatics and Data Science Research Center, Bina Nusantara University |
| **Published at** | 30th International Conference on Information Technology (IT), Žabljak, 24–28 February 2026, IEEE |
| **ISBN** | 979-8-3315-9817-4 |
| **Methodology** | PRISMA 2020 |
| **Search Period** | January 2020 – December 2025 |
| **Final Studies** | 16 |

## Abstract

Retrieval-Augmented Generation (RAG) is an important architecture for generative AI. In particular, the subtle processing of financial reports — which constitutes a key area of regulatory scrutiny for tax authorities and financial bank sectors — has been automated. The performance of any RAG, however, is ultimately determined by its document splitting policy. When traditional fixed-size text chunking approaches are applied to financial statements, which are semi-structured, mixed data type documents, they cause context fragmentation and semantic incoherence, resulting in major degradation in subsequent retrieval and generation.

This review of the literature is a systematic investigation of the emergent importance of chunking strategies within the financial context. In line with PRISMA 2020, a total of **16 recent studies** were integrated in this review to unravel the effects of different chunking approaches, ranging from naive text splitting to more complex, layout-aware parsing. Our analysis shows that naive fixed-size chunking is the most common strategy, whereas structure-aware and semantic chunking approaches enhance precision up to **33.42%**.

**Keywords:** Chunking, Text Segmentation, Retrieval-Augmented Generation, Large Language Models, Financial Report Analysis, Semantic Chunking, Systematic Literature Review

---

## Search Strategy

**Databases searched:** Scopus, IEEE Xplore, Arxiv, SpringerLink, ICCL

**Query string:**
```
('Retrieval Augmented Generation' OR 'RAG') AND ('chunking' OR 'text segmentation') AND ('financial report' OR 'finance' OR 'annual report')
```

## PRISMA Flow

| Stage | Count |
|-------|-------|
| Initial records retrieved | 67 |
| Removed (closed access) | 35 |
| Screened (title/abstract) | 32 |
| Excluded (title not relevant) | 7 |
| Assessed for eligibility | 25 |
| Excluded (insufficient detail) | 9 |
| **Final included studies** | **16** |

---

## Included Studies (16 Papers)

| # | Authors | Year | Title | Source | Chunking Strategy |
|---|---------|------|-------|--------|-------------------|
| 1 | Hui et al. | 2024 | UDA: A Benchmark Suite for Retrieval Augmented Generation in Real-world Document Analysis | arXiv | Recursive (paragraph-aware) |
| 2 | Iaroshev et al. | 2024 | Evaluating Retrieval-Augmented Generation Models for Financial Report Question and Answering | arXiv | Fixed-size (100 tokens) |
| 3 | Jadon et al. | 2025 | Enhancing Domain Specific RAG: Synthetic Data Generation and Evaluation | IEEE ICSC 2025 | Variable / domain-specific |
| 4 | Lin & Jang | 2025 | Concept-Based RAG Models: A High-Accuracy Fact Retrieval Approach | IEEE COINS 2025 | Concept-based chunking |
| 5 | Gijre & Laddha | 2024 | Enhancing Question-Answering with Knowledge Graph Retrieval and Generation using LLMs | IEEE SysSmart 2024 | Fixed-size (1000 chars) |
| 6 | Islam et al. | 2023 | FINANCEBENCH: A New Benchmark for Financial Question Answering | arXiv | Implicit / benchmark-driven |
| 7 | Mehul K et al. | 2025 | Gen AI driven FAQ chatbot using Advanced RAG Architecture for Querying Annual reports | IEEE IDCIoT 2025 | Recursive (paragraph-aware) |
| 8 | Bronzini et al. | 2024 | Glitter or Gold? Deriving Structured Insights from Sustainability Reports | ACL FinNLP 2024 | Sentence-based splitting |
| 9 | Malandri et al. | 2025 | RE-FIN: Retrieval-based Enrichment for Financial Data | Information Processing & Management | Sentence-based splitting |
| 10 | Yang et al. | 2024 | FinRAG: A Unified Framework for Financial Retrieval-Augmented Generation | arXiv | Structure-aware (semantic blocks) |
| 11 | Sarthi et al. | 2024 | RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval | ICLR 2024 | Recursive tree-based indexing |
| 12 | Stäbler et al. | 2025 | The Impact of Chunking Strategies on Domain-Specific Information Retrieval in RAG Systems | arXiv | Multiple strategies compared |
| 13 | Zhao et al. | 2022 | MultiHiertt: Numerical Reasoning over Multi Hierarchical Tabular and Textual Data | ACL 2022 | Hierarchical table-aware |
| 14 | Xie et al. | 2024 | FinBen: An Holistic Financial Benchmark for Large Language Models | arXiv | Benchmark-based evaluation |
| 15 | Zhang & Zhang | 2025 | Research on Financial Statement Checking Relationship Recognition System Based on LLMs | IEEE CSAI 2025 | Structure-aware parsing |
| 16 | Chen & Lee | 2023 | A Survey on Retrieval-Augmented Generation for Medicine | arXiv | Cross-domain comparison |

---

## Key Findings

### RQ1: Chunking Strategies and Precision-Recall

- **Fixed-size chunking** (e.g., 100 tokens, 1000 chars) is the most common but causes context fragmentation
- **Recursive splitting** attempts to preserve local context via paragraph separators but fails for hierarchical tables
- **Sentence-based splitting** increases accuracy ~4% by preserving propositional logic
- **Structure-aware chunking** achieved **73% accuracy** vs. **42% for naive** on QA tasks (Yang et al.)
- Smaller chunks (<10 tokens) → higher precision (31–42%); larger chunks → higher recall (+18%)
- Structure-aware strategies outperform size-based optimization for semi-structured financial documents

### RQ2: Architectural Patterns for Indexing

1. **Vector Databases** — dominant pattern using embeddings (Weaviate, FAISS)
2. **Knowledge Graph Integration** — hybrid approach for multi-hop reasoning
3. **Hierarchical/Tree Indexing** — RAPTOR-style for preserving document hierarchy

### RQ3: Overall Performance Impact

- Naive chunking is the baseline but consistently underperforms
- Semantic/structure-aware chunking improves precision up to **33.42%**
- Chunking is a **core architectural decision**, not just preprocessing — errors here propagate through the entire RAG pipeline

---

## BibTeX Citation

```bibtex
@inproceedings{agatha2026rag,
  author    = {Ryan Agatha and Matthew Martianus Henry and Alyssa Imani and Bens Pardamean},
  title     = {Retrieval Augmented Generation Chunking Strategies for Financial Document Analysis: A Systematic Literature Review},
  booktitle = {30th International Conference on Information Technology (IT)},
  year      = {2026},
  month     = {February},
  address   = {Žabljak, Montenegro},
  publisher = {IEEE},
  isbn      = {979-8-3315-9817-4}
}
```

---

> Full reference list with BibTeX entries available in [`references.bib`](./references.bib)
