# IMDb Sentiment Analysis

An end-to-end, interpretable sentiment-analysis project for classifying IMDb movie reviews as positive or negative. The project compares classical text representations and linear classifiers, then explains the selected model through coefficients, a confusion matrix, and error analysis.

## Final Result

The best configuration is **Tuned TF-IDF + Bigrams** with **Tuned Logistic Regression**.

| Metric | Value |
|---|---:|
| Accuracy | 0.8981 |
| Precision | 0.8970 |
| Recall | 0.8995 |
| F1-score | **0.8983** |

The final test set contains 25,000 balanced reviews. The model produced 1,291 false positives and 1,256 false negatives.

## Project Workflow

1. Dataset understanding and quality checks
2. Text preprocessing with negation preservation
3. Bag of Words and TF-IDF feature construction
4. Comparison of 20 representation/model combinations
5. Final-model interpretation and error analysis
6. LaTeX report and Beamer presentation

## Repository Structure

```text
notebooks/                 Analysis pipeline from EDA to final reporting
models/                    Best-model metadata (binary model kept local)
reports/                   LaTeX report, presentation, PDFs, and figures
results/                   Model comparison and compact interpretation tables
pyproject.toml             Python dependencies
uv.lock                    Reproducible dependency lockfile
```

Raw IMDb data, processed CSV files, sparse feature matrices, embeddings, serialized model binaries, and large row-level error exports are intentionally excluded from Git.

## Environment

The project requires Python 3.10 or later and uses `uv` for dependency management.

```bash
uv sync
```

NLTK resources used by the preprocessing notebook are downloaded from inside the notebook when required.

## Notebook Execution Order

Run the notebooks from the `notebooks/` directory because their data paths are relative to that location:

1. `01_dataset_understanding.ipynb`
2. `02_text_preprocessing.ipynb`
3. `03_text_representation.ipynb`
4. `04_modeling.ipynb`
5. `05_interpretation_and_visualization.ipynb`
6. `06_architecture_and_final_report.ipynb`

## Reports

- [Project report](reports/sentiment_analysis_report.pdf)
- [Beamer presentation](reports/sentiment_analysis_presentation.pdf)

## Repository

<https://github.com/chihab46/Sentiment-Analysis>
