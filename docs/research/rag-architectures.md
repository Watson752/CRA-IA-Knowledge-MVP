# RAG architectures (research context)

This document situates the CRA IA Knowledge MVP’s retrieval stack among common
RAG paradigms. It is **repo documentation only** — not Obsidian vault content,
not a CRA public source, and not used as doctrine evidence by `rag.cli ask`.

PDFs are stored locally for offline reading. Prefer the arXiv links for citation
and license terms.

## Papers in this folder

| Local PDF | Citation | arXiv |
|---|---|---|
| [lewis-2020-rag.pdf](lewis-2020-rag.pdf) | Lewis et al. (2020). *Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.* | https://arxiv.org/abs/2005.11401 |
| [chen-2026-is-graphrag-needed.pdf](chen-2026-is-graphrag-needed.pdf) | Chen et al. (2026). *Is GraphRAG Needed? From Basic RAG to Graph-/Agentic Solutions with Context Optimization.* | https://arxiv.org/abs/2606.25656 |

## Architecture map

| Paradigm | Idea | This repository |
|---|---|---|
| Basic / dense RAG (Lewis) | Embed query + passages; retrieve top-k; generate | Phase 1 semantic path (`Qwen/Qwen3-Embedding-0.6B`) + Phase 2 `python -m rag.cli ask` |
| Sparse retrieval | Lexical matching (e.g. BM25) | `rag/lexical.py` fused in hybrid scoring |
| Hybrid text RAG | Dense + sparse (+ optional rerank) | Default hybrid pipeline; CE rerank is optional bench-only |
| Light graph-enhanced RAG | Expand via relations / links | Wikilink graph expansion (`rag/graph.py`, `rag/retrieve.py`) |
| Full GraphRAG | LLM-built or predefined KG, path/community retrieval | **Not implemented** |
| Agentic RAG | Multi-step tool use / planning loops | **Not implemented** (single-shot retrieve → generate) |

## Takeaways for this MVP

1. **Lewis (2020)** defines the retrieve-then-generate pattern we follow for Phase 2 answers.
2. **Chen et al. (2026)** asks when GraphRAG/Agentic RAG beat simpler baselines on
   semi-structured knowledge. Their answer is context-dependent: graph and agentic
   methods can help complex relational queries, but well-tuned simpler RAG can remain
   competitive with lower cost.
3. Chen et al. also highlight a **retrieval–generation gap**: better Hit@k / MRR does
   not always yield better answers. That matches our practice of separating retrieval
   benches (`bench/`) from structural answer checks (`eval/answer_eval.py`).
4. This MVP’s “graph” is a **vault wikilink graph**, not Microsoft-style GraphRAG
   community summaries or a domain KG like STaRK-Prime.

## Out of scope here

- Committing these papers into `00-Start/` … `16-Testing/` or `99-Sources/`
- Treating research PDFs as CRA evidence in grounded answers
- Implementing full GraphRAG or agentic multi-tool orchestration
