# Law Chatbot with Retrieval-Augmented Generation

Course assignment (LLM): a question answering system for Vietnamese legal documents, built with RAG and compared against the teacher's baseline. The language model stays under 4B parameters. All results are measured on a fixed evaluation set of 150 questions (seed 42).

The full report is in `report/llm_rag_report.pdf`.

## Final configuration

- Chunking: one chunk per article (Điều), with the document number added to each chunk
- Embedding: BAAI/bge-m3, FAISS flat index, top-k 5
- Generator: Qwen2.5-3B-Instruct with a one-shot citation prompt, greedy decoding, max_new_tokens 1024, repetition_penalty 1.1
- Cosine similarity for evaluation is always computed with vietnamese-sbert

## Main results

Token Overlap and BLEU follow the formulas in the assignment PDF. Hit@5 is measured on a separate retrieval set of 105 questions.

| Configuration | Hit@5 | Cosine | Jaccard | Token Overlap | BLEU | ROUGE-L |
|---|---|---|---|---|---|---|
| Baseline (teacher) | 0.1524 | 0.6767 | 0.1825 | 0.7621 | 0.1976 | 0.0808 |
| Final (bge-m3) | 0.5810 | 0.7336 | 0.2956 | 0.4373 | 0.3049 | 0.2220 |

The baseline Token Overlap is inflated because every baseline answer repeats the whole prompt. The full ablation tables are in `outputs/ablation_end_to_end.csv` and `outputs/ablation_retrieval.csv`, and the chart is in `outputs/figures/ablation_results.png`.

## Repository layout

- `notebooks/` all notebooks, one notebook per technique or run
- `outputs/` run logs (`runs.csv`, `retrieval_runs.csv`), per-question details, metric files and figures
- `data/` evaluation sets
- `report/` final report (PDF)

The corpus, the full RES file and the FAISS indexes are not in this repository because of their size. They are kept in the project folder on Google Drive:
https://drive.google.com/drive/folders/1AC_Zz5NcwZLxm5BZgofZthHbTfaxkObW

## How to run

All notebooks run on Google Colab with the Drive folder above mounted as `ROOT` (`MyDrive/RAG Assignment`). Each notebook installs its own packages in its first section. For notebooks with a language model: run the environment section, restart the session, then run from the data section to the end.

| Order | Notebook | Purpose | Runtime |
|---|---|---|---|
| 1 | `DHY_llm_rag_eda.ipynb` | Corpus and RES exploration | local CPU |
| 2 | `Teacher_Baseline_DHY.ipynb` | Reproduce the teacher baseline (30 questions) | L4 |
| 3 | `Teacher_Baseline_DHY_150_run.ipynb` | Baseline on 150 questions | L4, 30 min |
| 4 | `DHY_AnswerOnlyDecoding_150_run.ipynb` | Answer-only decoding | L4, 33 min |
| 5 | `DHY_Qwen25Instruct_150_run.ipynb` | Qwen2.5-3B-Instruct | L4, 14 min |
| 6 | `DHY_CitationPrompt_150_run.ipynb` | Citation prompt | L4, 44 min |
| 7 | `DHY_ArticleChunking_build_index.ipynb` | Article chunking index | L4, 28 min |
| 8 | `DHY_ArticleChunking_150_run.ipynb` | Article chunking on 150 questions | L4, 44 min |
| 9 | `DHY_BGEM3_build_index.ipynb` | bge-m3 index | L4, 83 min |
| 10 | `DHY_BGEM3_150_run.ipynb` | Final configuration on 150 questions | T4, 86 min |
| 11 | `DHY_llm_rag_retrieval_evaluation.ipynb` | Hit@k and MRR on the retrieval set | CPU |
| 12 | `DHY_HybridBM25_retrieval.ipynb` | BM25 and hybrid retrieval (not kept) | CPU, 3 min |
| 13 | `DHY_Reranker_retrieval.ipynb` | Reranker (not kept) | T4, 2 min |
| 14 | `DHY_llm_rag_assignment_metrics.ipynb` | Score every run with the assignment formulas | CPU, 1 min |
| 15 | `DHY_Improved.ipynb` | Ablation tables and chart from the run logs | CPU, under 1 min |
| 16 | `DHY_RAG_Demo.ipynb` | Demo with five selected questions and free questions | T4 |

Index-building notebooks only need to run once. After any new run on the evaluation set, run notebook 14 and then notebook 15 again.