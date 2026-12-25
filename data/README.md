The dataset files are not committed to this repository.

1. Download `annotated_bicodemix_publicsa_v2.csv` from Zenodo: https://doi.org/10.5281/zenodo.11642494
2. Run `notebooks/00_data_preparation.ipynb` to create:
   - `test_300.csv`: 300 test posts, 100 per sentiment class
   - `fewshot_pool.csv`: 30 posts for few-shot examples, no overlap with the test set
   - `cleaned_full.csv`: all 9,435 posts after cleaning

Columns: `id`, `text`, `label` (positive / negative / neutral), `sarcasm` (sarc / notsarc), `lang` (my / en / cm).
