# Code-Mixed English–Malay Sentiment Analysis with LLMs

KD04403 Natural Language Processing, Group Project, Semester 1 2026/2027
Faculty of Computing and Informatics, Universiti Malaysia Sabah

## Overview
This project classifies the sentiment of code-mixed English–Malay social media posts as **positive**, **negative** or **neutral**. It compares two pre-trained instruction-tuned LLMs under zero-shot and few-shot prompting.

| Model | Parameters | Notes |
|---|---|---|
| Qwen2.5-1.5B-Instruct | ~1.5B | General multilingual model |
| Sailor2-1B-Chat | ~1B | Built for Southeast Asian languages |

## Dataset
Md Suhaimin, M. S., Ahmad Hijazi, M. H., et al. *Annotated Dataset for Bilingual Code-Mixed English-Malay Sentiment Analysis and Sarcasm Detection in Public Security Domain* (v2). Zenodo. https://doi.org/10.5281/zenodo.11642494. Licence: CC BY 4.0.

The notebook downloads the dataset automatically, so the raw data is not stored in this repo.

## Repository structure
```
├── notebooks/
│   └── 01_zero_shot_baseline.ipynb   # data loading, prompting, inference, quick check
├── data/                              # local copies of train/test splits (not committed)
├── outputs/                           # prediction CSVs and result summaries
├── requirements.txt
└── README.md
```

## How to run (Google Colab)
1. Open `notebooks/01_zero_shot_baseline.ipynb` in Google Colab.
2. Go to **Runtime → Change runtime type → T4 GPU**.
3. Run all cells. When asked, allow access to Google Drive (outputs are saved to `MyDrive/KD04403_NLP_Project/outputs`).
4. Check the printed text and label columns in Section 2.1 and change them if the guess is wrong.

## How to run (local)
```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_zero_shot_baseline.ipynb
```
A CUDA GPU with at least 6 GB of memory is recommended. In the Drive cell, set `USE_DRIVE = False`.

## Outputs
- `preds_<model>_<setting>.csv`: one row per post with the text, gold label, raw model output and parsed prediction
- `summary_zero_shot.csv`: accuracy, macro-F1, unparsed rate, inference time and peak GPU memory for each model

## Team
| Member | Role |
|---|---|
| Yani | Data & documentation |
| Member 2 | Model selection |
| Member 3 | Development |
| Member 4 | Evaluation |

## AI usage declaration
AI tools used in this project are disclosed in Section 7 of the technical report.
