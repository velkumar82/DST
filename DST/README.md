# DSET – Deep Semantic Evolution Transformer for citation recommendation

Code, data and results for the manuscript *"Precision Gains and Popularity Bias in Hybrid Citation Recommendation: A Leakage-Controlled Evaluation of the Deep Semantic Evolution Transformer (DSET)"*.

## Contents

| File | Description |
|---|---|
| `dset-pipeline.zip` | Complete pipeline (data collection from OpenAlex, corpus filtering F1–F5, BM25 candidate generation, DSET model, baselines, evaluation, statistics, report). See `README.md` inside. |
| `notebooka4b6efc11f.ipynb` | Kaggle run 1: corpus construction, baselines, DSET-A (SciBERT) and modality ablations |
| `notebook188c5f2739.ipynb` | Kaggle run 2: final DSET (SPECTER2 backbone, modality dropout), SPECTER2-FT, remaining ablations, model selection on validation |
| `DSET_kaggle_ablation_report.ipynb` | Regenerates the ablation table (Table 11) from saved runs |
| `DSET_kaggle_package_data.ipynb` | Packages the processed corpus and per-query results |
| `dset_data_results.zip` | Processed corpus (`papers.json`, `citations.json`, `prep.pkl`, `stats.json`, checksums, venue list) and per-query test/validation results, training curves, attention weights and logs of every run (model checkpoints excluded) |
| `dset_report.zip` | Report of run 1 (configuration A) |
| `dset_report (1).zip` | Report of run 2 (final configuration; source of Tables 5–10, 12, 13) |
| `dset_report_ablation.zip` | Ablation report (Table 11) |
| `download.txt` | Log of run 2 |

## Reproducing the results

1. Unzip `dset-pipeline.zip`, install `requirements.txt`, set `OPENALEX_API_KEY` (free key from openalex.org).
2. Run the Kaggle notebooks in order (GPU T4; about 11 h and 10 h), or `bash run_all.sh config_fast.yaml`.
3. To verify the reported numbers without retraining, unzip `dset_data_results.zip` into `dset-pipeline/` and run
   `python -m dset.report --config config_fast.yaml`.

## Data licence

Bibliographic data come from OpenAlex and are released under CC0. Code: MIT licence.
