# The Impact of Retrieval Granularity on Biomedical RAG

This repository hosts the full manuscript (`Thesis.pdf`) and LaTeX source files for my Master's thesis in Computer Engineering (AI & Robotics) at the University of Padua.

## Research Focus

The study investigates how the structural granularity of retrieved context influences Retrieval-Augmented Generation (RAG) performance in biomedical Question Answering over gene–disease associations:

* **Granularity Comparison:** Evaluates *No-Context*, *Sentence-level RAG*, and *Factoid-level RAG* across subject-, relation-, and object-centric queries.
* **Semantic Evaluation:** Analyzes model outputs beyond exact string matching by introducing synonym-expanded semantic similarity metrics (HGNC/MeSH).
* **Error & Qualitative Analysis:** Examines failure modes, hallucination patterns, and context sensitivity in local open-weight LLMs.

The complete experimental framework, retrieval pipeline, dataset generation process, and evaluation code are available in the companion repository: **[Lav-11/Granularity_RERAG](https://github.com/Lav-11/Granularity_RERAG)**.
