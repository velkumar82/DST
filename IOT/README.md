# XAI-LiteIDS: code and results

Code, trained models and per-run results for the manuscript *XAI-LiteIDS: Explanation-Consistent Knowledge Distillation for Lightweight and Interpretable Intrusion Detection on Edge IoT Gateways*.

| File | Contents | Manuscript |
| --- | --- | --- |
| `XAI-LiteIDS-code-v9.zip` | Final code, with its own README. Earlier versions are kept for history only. | Sections 3 and 4 |
| `results_package (1).zip` | CICIoT2023: prepared data, models, per-run results | Tables 5, 7 and 10, Fig. 2a |
| `ciciot2023_INT8_final.zip` | CICIoT2023: final INT8 models and results. **Supersedes the INT8 files in `results_package (1).zip`.** | Table 5 (INT8 rows) |
| `results_packagefinal.zip` | RT-IoT2022: prepared data, models, per-run results | Tables 6, 8 and 10, Fig. 2b |
| `results_package (2).zip` | Edge-IIoTset: early runs, excluded from the paper for the reasons given in Section 4.1 | None |
| `rt-iot2022.zip` | Copy of the RT-IoT2022 dataset (UCI Machine Learning Repository) | Section 4.1 |

To re-create the INT8 results from the shipped models, unpack `results_package (1).zip` into the code folder and run:

```bash
python requantize.py --dataset ciciot2023 --task multi
```
