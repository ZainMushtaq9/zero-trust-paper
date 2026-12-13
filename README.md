# Adaptive Explainable Trust Scoring for Zero-Trust Enterprise Networks

Behavioural and flow-level evaluation with robustness against synthetic telemetry.

**Status:** manuscript v2.1 complete (34 pages, 9 tables, 19 figures, 18 references), November 2026. Shared with supervisor Sana Iftikhar for review, 21 Nov 2026. Prepared as the research paper for the author's MS Computer Science application (Fall 2027) and the December follow-up to Dr. Izhar Ahmed Khan (NUAA).

## Contents

| File | What it is |
|---|---|
| `zero-trust-manuscript-v2.1.pdf` | Full manuscript (v2.1) |
| `zero-trust-manuscript-v2.1.docx` | Full manuscript (v2.1), editable |
| `01_preprocessing_cic-ids2017.ipynb` | CIC-IDS2017 preprocessing (executed, 0 errors) |
| `02_preprocessing_rba.ipynb` | RBA preprocessing (executed, 0 errors) |
| `03b_fasttrack_fusion_cv.ipynb` | CIC training, score-level fusion, SHAP, robustness, grouped 2-fold CV (executed; Part IV verification passed) |
| `04_training_rba.ipynb` | RBA training, 150-config grid (executed, verification passed) |

## Headline results (held-out test, grouped split, seed 42)

- CIC-IDS2017: XGBoost #9 binary macro-F1 **0.9977** vs static rules 0.6363 (15-class macro-F1 0.8890 as the multiclass benchmark).
- RBA: 1D-CNN #5 macro-F1 **0.6566** vs static rules 0.5423. The RBA ceiling is set by feature ambiguity (81% of attack rows share their feature vector with a benign row), not by model choice.
- Fusion is a **simulation** (20,000 randomly paired decisions; joint macro-F1 0.8709) — no real paired flow-login dataset exists.
- SHAP latency (71.59 ms per flow explanation; 363.43 ms per login) motivates a **proposed** Dual-Path architecture, not deployed in this study.

## Running the notebooks

Built for Google Colab. The notebooks mount Google Drive and read cleaned data and grouped-split indices from Drive (`Zero-Trust Paper Datasets` / `Zero-Trust Paper Notebooks`); datasets are not included in this repository. Fixed `random_state=42` throughout. Select on macro-F1, never accuracy.

## Honesty notes

- The novelty claim is qualified as "to the best of our knowledge" throughout — never an absolute first-ever claim.
- XGBoost #4 (CIC) has no test row (model file never saved; LightGBM/HistGradientBoosting rows substitute). 1D-CNN #8 (RBA) test values come from a retrain whose validation differed from the grid run (+0.0245).
- The public RBA dataset is the synthesized release from Wiefling et al. (2022), not raw enterprise logs.
- No live deployment; no cross-dataset transfer test yet (UNSW-NB15 is future work).

## Author

Muhammad Zain Mushtaq — BS Information Technology, Bahauddin Zakariya University, Multan. zainmushtaq5439@gmail.com

## Also in this repository

- `gallstone-paper/` — Gallstone Prediction Paper (NHANES final, sent to supervisor Sana Iftikhar 13 Nov 2026): manuscript PDF/DOCX + complete project ZIP.

---

**Author:** Muhammad Zain Mushtaq — AI/ML Engineer & Data Scientist, Multan, Pakistan

**Portfolio:** [zainmushtaq9.github.io](https://zainmushtaq9.github.io/) · **Project page:** [Zero Trust Network Scoring](https://zainmushtaq9.github.io/projects/zero-trust-network-scoring.html) · **LinkedIn:** [Muhammad Zain Mushtaq](https://www.linkedin.com/in/muhammad-zain-mushtaq-ab54871b2)

**Free tools:** [CreatorToolbox](https://zainmushtaq9.github.io/creator-toolbox/) — 60 free online tools for creators, no sign-up
