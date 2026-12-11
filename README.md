# Hi, I’m Elena

I’m a student interested in data mining, information retrieval, and AI applications. I use this space to share coursework, research experiments, and what I learn while building projects.

## Featured project

### [MemoryAgentBench · Recency Retrieval](https://github.com/yanyuelena11/MemoryAgentBench-RecencyRetrieval)

**How can an AI memory system answer correctly when stored facts conflict?**

I explored retrieval, reranking, and fact consolidation using MemoryAgentBench. The final method identifies facts about the same entity and relation, then keeps the newest version before answer generation.

- **Result:** 93% exact match versus 71% for the matched full-passage control on 100 single-hop SH 64K questions.
- **Analysis:** investigated retrieval misses, facts split across chunks, parser coverage, and inconsistent reference answers.
- **Reproducibility:** includes code, archived results, a Colab notebook, and a research report. The default notebook checks saved results without paid API calls.

These results apply to this benchmark setting; the method uses benchmark-specific templates.

[Read the report](https://github.com/yanyuelena11/MemoryAgentBench-RecencyRetrieval/blob/main/Final_Project/report/Final_Report.pdf) · [Explore the code](https://github.com/yanyuelena11/MemoryAgentBench-RecencyRetrieval/tree/main/Final_Project) · [Open in Colab](https://colab.research.google.com/github/yanyuelena11/MemoryAgentBench-RecencyRetrieval/blob/main/Final_Project/notebooks/Reproduce_Results.ipynb)

## Tools I’ve worked with

Python · Jupyter / Google Colab · Git / GitHub · Hugging Face · FAISS · LaTeX

## What I’m learning

- Designing controlled experiments and interpreting results
- Retrieval-augmented generation and memory for AI systems
- Writing reproducible code and communicating research clearly
