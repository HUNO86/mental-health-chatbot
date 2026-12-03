# Safety-First Two-Stage Mental Health Support Chatbot

Code for the paper:

> **A Safety-First Two-Stage Mental Health Support Chatbot: Robust Crisis Routing and Retrieval-Grounded Response Generation from Validated Public Datasets**
> Ho Vinh Hung, Nguyen Phuoc Thinh, Nguyen Phuoc Xiem, Cao Hong Nga (FPT University, Can Tho, Vietnam), Jia-Ching Wang (National Central University, Taiwan)
> *Paper under review.*

> ⚠️ **This is a research prototype, not a medical device.** It does not diagnose, does not replace professional care, and must not be used as the only safety net for people in crisis. If you or someone you know is in danger, contact local emergency services or find a helpline at <https://findahelpline.com>.

## Overview

```
user message
   │
   ▼
Stage 1 — Router (fine-tuned RoBERTa, 4 routes)
   │   crisis │ support │ smalltalk │ out_of_scope
   │
   ├─ crisis ──────────► fixed safety response + helpline (two-level safety layer:
   │                      sentence-level crisis probability + keyword rules)
   ├─ support ─────────► Stage 2 — RAG (bge-m3 retrieval over MentalChat16K, cosine gate ≥ 0.60)
   │                      + Qwen2.5-7B (Ollama) with grounding rules
   ├─ smalltalk ───────► short friendly reply
   └─ out_of_scope ────► polite redirect
```

* **Data:** only validated public datasets; no labels or texts are written by the authors.
* **Splits:** group-based 70/10/20 train/val/test split (one user / one conversation never crosses splits), near-duplicate removal (cosine ≥ 0.85) across all three sets, plus a **held-out external test set** (ESConv, MultiWOZ test, GoEmotions test) and a **perturbed test set**.
* **Ablation R1–R10:** from a flat logistic-regression baseline to the final fine-tuned router (R8), plus two leave-one-dataset-out checks (R9 without MultiWOZ, R10 without GoEmotions).

## Repository layout

```
notebooks/main_pipeline.ipynb   end-to-end pipeline (data → split → R1–R10 → final router → RAG → Stage-2 eval → demo chat)
results/ablation_results.csv    R1–R10 metrics (val / split test / held-out / perturbed)
results/stage2_eval_results.csv Stage-2 replies (S1/S2/S3) with LLM-judge scores
data/README.md                  how to obtain each dataset and where to put it
requirements.txt
```

## Datasets

| Dataset | Role in this work | Source | How it is obtained |
|---|---|---|---|
| C-SSRS Reddit (Gaur et al., 2019) | crisis / supportive posts | <https://zenodo.org/records/4543776> | **manual download** → `cssrs/` |
| MentalChat16K | support route + RAG knowledge base | <https://huggingface.co/datasets/ShenLab/MentalChat16K> | manual → `mentalchat16k/`, or auto from HF |
| CLINC150 (`clinc_oos`, plus) | smalltalk / out-of-scope | <https://huggingface.co/datasets/clinc/clinc_oos> | manual → `clinc_plus/` |
| GoEmotions | figurative "death-word" smalltalk traps | <https://github.com/google-research/google-research/tree/master/goemotions> | auto-download |
| HWU64 | smalltalk / out-of-scope | <https://github.com/xliuhw/NLU-Evaluation-Data> | auto-download |
| MultiWOZ 2.2 | out-of-scope (task dialogue) | <https://github.com/budzianowski/multiwoz> | auto-download |
| ESConv | held-out support test | <https://github.com/thu-coai/Emotional-Support-Conversation> | auto-download |

Raw datasets are **not** redistributed in this repository; please obtain them from the original sources and respect their licenses. See [`data/README.md`](data/README.md).

## How to run (Google Colab, GPU)

1. Put the manually downloaded datasets on Google Drive:
   ```
   MyDrive/TMG301/
   ├── cssrs/            Redditors_and_posts_batch_1..5.xlsx  (or 500_anonymized_Reddit_users_posts_labels.csv)
   ├── mentalchat16k/    Interview_Data_6K.csv, Synthetic_Data_10K.csv
   └── clinc_plus/       train/validation/test-*.parquet + README.md
   ```
   (Change `BASE_DIR` in Cell 1 if you use another folder.)
2. Open `notebooks/main_pipeline.ipynb` in Colab and run all cells in order.
   * Cell 0 installs Ollama and pulls `llama3.2:3b` (used only as a data filter); the chat / Stage-2 model `qwen2.5:7b` is pulled later.
   * Outputs (caches, fine-tuned models, CSVs) are written to `BASE_DIR/outputs/`.
3. Comments and printed messages in the notebook are in Vietnamese.

## Reproducibility note

The numbers in `results/` and in the notebook outputs come from a full re-run of this notebook. Because the LLM-filter cache was rebuilt in that run (328 vs. 321 C-SSRS crisis segments), the Stage-1 router numbers differ slightly from those reported in the paper; Stage-2 numbers are identical.

| Final router (R8) | Paper | This re-run |
|---|---|---|
| Split-test macro-F1 | 0.939 | 0.967 |
| Held-out macro-F1 | 0.849 | 0.867 |
| Crisis threshold τ | 0.30 | 0.38 |
| Crisis items in split test | 70 | 77 |

Expect small variations on re-running (LLM filtering, GPU non-determinism). Fixed seed: `SEED = 123`.

## Citation

If you use this code, please cite the paper (BibTeX will be added after publication).

## License

Code: MIT (see `LICENSE`). Datasets remain under their original licenses.
