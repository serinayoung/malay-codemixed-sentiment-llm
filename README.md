# Sentiment Analysis of Malay and Code-Mixed Social Media Text Using LLMs

KD04403 Natural Language Processing, Group Project (Semester 1 2026/2027), Universiti Malaysia Sabah.

This project classifies Malay, English and code-mixed (Malay-English) social media posts as **positive**, **negative** or **neutral** using two small pre-trained Large Language Models (LLMs). Each model is tested with **zero-shot** and **few-shot** prompting, and the four setups are compared on accuracy, macro F1-score, inference time and GPU memory. A Gradio app lets users type a post and see its predicted sentiment.

## Models

| Role | Model | Parameters | Why |
|---|---|---|---|
| Model A | [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) | 1.5B | General multilingual model |
| Model B | [sail/Sailor2-1B-Chat](https://huggingface.co/sail/Sailor2-1B-Chat) | 1B | Built for Southeast Asian languages, including Malay |

Both models are used as released, with no fine-tuning. They run in float16 on a free Google Colab T4 GPU, with greedy decoding.

## Dataset

We use the annotated bilingual code-mixed English-Malay public security dataset from Universiti Malaysia Sabah: 10,000 TikTok comments and tweets, each labeled for sentiment and sarcasm by three annotators (majority vote), with a language tag (`my`, `en`, `cm`).

- Data: https://doi.org/10.5281/zenodo.11642494
- Paper: https://doi.org/10.1016/j.dib.2024.110663

The CSV files are **not** stored in this repository. To get them:

1. Download `annotated_bicodemix_publicsa_v2.csv` from Zenodo, or let `00_data_preparation.ipynb` download it.
2. Run `00_data_preparation.ipynb` to create `test_300.csv`, `fewshot_pool.csv` and `cleaned_full.csv`.

| Step | Posts remaining |
|---|---|
| Original dataset | 10,000 |
| No majority label removed | 9,838 |
| Fewer than 3 words removed | 9,443 |
| Duplicates removed | 9,435 |

The test set has 300 posts (100 per class: 193 Malay, 83 code-mixed, 24 English). The few-shot examples come from a separate pool of 30 posts, so no test post appears in a prompt.

## Repository structure

```
notebooks/
  00_data_preparation.ipynb    Clean the data, create test set and few-shot pool (Member 1)
  01_zero_shot_baseline.ipynb  First zero-shot baseline (Member 3)
  02_few_shot_sailor.ipynb     Zero-shot and few-shot on test_300, Sailor2 (Member 2)
  02_few_shot_qwen.ipynb       Zero-shot and few-shot on test_300, Qwen2.5 (Member 1)
  03_gradio_app.ipynb          Gradio demo app (Member 3)
outputs/                       Prediction CSVs and result summaries
data/                          Place the dataset CSVs here (not committed)
requirements.txt
```

> `01_zero_shot_baseline.ipynb` was run on a different random sample of 300 posts, so its scores are not compared with the `_test300` results.

## How to run

All notebooks run on [Google Colab](https://colab.research.google.com/). No Hugging Face token is needed.

1. Open a notebook in Colab: **File > Open notebook > GitHub**, then paste this repository's URL.
2. For notebooks 02 and 03, choose **Runtime > Change runtime type > T4 GPU**. Notebook 00 needs no GPU.
3. Run the cells from top to bottom.

| Notebook | Needs | Produces |
|---|---|---|
| 00 | Dataset CSV in Google Drive | `test_300.csv`, `fewshot_pool.csv`, `cleaned_full.csv` |
| 02 | Upload `test_300.csv` and `fewshot_pool.csv` when asked | `preds_<model>_<setting>_test300.csv`, `summary_<model>_test300.csv` |
| 03 | `fewshot_pool.csv` in the Drive folder `NLP_Project` | A temporary public Gradio link |

To run the experiments for the other model, change `RUNS` in notebook 02, for example `RUNS = [("qwen", "zero_shot"), ("qwen", "few_shot")]`.

To run locally instead (a GPU is recommended):

```bash
pip install -r requirements.txt
jupyter notebook
```

Then replace the Google Drive and `files.upload()` cells with local file paths.

## Results

Results on `test_300.csv` (300 posts). Full evaluation is in `outputs/` and in the report.

| Model | Setting | Accuracy | Macro F1 | Time per post (s) | Peak GPU memory (GB) |
|---|---|---|---|---|---|
| Sailor2-1B | Zero-shot | 0.560 | 0.556 | 0.058 | 2.16 |
| Sailor2-1B | Few-shot (6 examples) | 0.577 | 0.564 | 0.034 | 2.36 |
| Qwen2.5-1.5B | Zero-shot | 0.550 | 0.516 | 0.020 | 3.37 |
| Qwen2.5-1.5B | Few-shot (6 examples) | 0.553 | 0.552 | 0.051 | 3.68 |

## Team

| Member | Role |
|---|---|
| Nurshurayani binti Samsudin | Data and documentation |
| Esther Christine Jude Valentine | Models |
| Yusrina binti Mohammad Yuseri | Development |
| Nurnisriza binti De Afendi | Evaluation |

## AI usage

AI tools were used to help write parts of the code and documentation. All results come from our own runs, and every AI-assisted part was checked by the team. Details and prompts are in the AI Usage Declaration of the report.

## Citation

Md Suhaimin, M. S., Ahmad Hijazi, M. H., & Moung, E. G. (2024). Annotated dataset for sentiment analysis and sarcasm detection: Bilingual code-mixed English-Malay social media data in the public security domain. *Data in Brief, 55*, 110663. https://doi.org/10.1016/j.dib.2024.110663
