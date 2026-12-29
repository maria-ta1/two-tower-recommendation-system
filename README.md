# Amazon Beauty Product Recommendation System

A university machine-learning project exploring neural recommendation with a Two-Tower architecture and a text-enhanced hybrid experiment using the Amazon Beauty dataset.

## Project overview

The project studies user--product recommendation from Amazon Beauty review interactions and product metadata. It contains a baseline Two-Tower experiment, a separate text-enhanced experiment, evaluation against a popularity baseline, and recommendation demonstrations.

The experiments are research prototypes implemented in Jupyter notebooks. This repository does not claim to provide a deployed or real-time recommendation service.

## Dataset

The experiments use two Amazon Beauty data sources:

- **Interactions:** `All_Beauty.jsonl.gz`
- **Product metadata:** `meta_All_Beauty.jsonl.gz`

Place these files in `data/raw/` before running notebooks that load the raw dataset. The raw compressed files are not included in this repository. Obtain them from the Amazon Reviews dataset source used in the project and retain the original filenames.

The repository also contains processed files in `data/processed/`. Check each notebook's data-loading and split logic before reusing processed artifacts: the baseline and text-enhanced experiments use different data mappings and evaluation populations, so their artifacts must not be mixed.

## Repository structure

```text
.
├── data/
│   ├── raw/                 # Place the two source .jsonl.gz files here
│   └── processed/           # Processed interactions, splits and ID mappings
├── models/
│   └── improvement/         # Selected Rich-Text Hybrid checkpoint and artifacts
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preparation.ipynb
│   ├── 03_model_training.ipynb
│   ├── 04_model_improvement.ipynb
│   ├── 05_recommendation_demo_two_tower.ipynb
│   └── 06_recommendation_demo_hybrid.ipynb
└── README.md
```

## Notebook guide

Run the notebooks in the following order where their inputs are available:

1. **`01_data_exploration.ipynb`** — inspects the interaction data and product metadata, including dataset structure and data-quality characteristics.
2. **`02_data_preparation.ipynb`** — prepares interaction data and the processed files used by the baseline workflow.
3. **`03_model_training.ipynb`** — trains and evaluates the rebuilt baseline Two-Tower model, including comparison with a popularity-based baseline.
4. **`04_model_improvement.ipynb`** — conducts a separate text-enhanced Two-Tower experiment, evaluates title-only and rich-text variants, and saves the selected model and experiment artifacts.
5. **`05_recommendation_demo_two_tower.ipynb`** — demonstrates recommendations from the baseline Two-Tower model.
6. **`06_recommendation_demo_hybrid.ipynb`** — demonstrates the selected Rich-Text Hybrid model and reports its evaluation alongside the popularity baseline.

The two recommendation notebooks are intentionally separate: they load different model artifacts and should not be treated as interchangeable.

## Model artifacts

The text-enhanced experiment's saved artifacts are stored in `models/improvement/`:

- `best_rich_hybrid.pt` — selected Rich-Text Hybrid checkpoint.
- `improvement_mappings.json` — mappings and configuration required to reconstruct the experiment.
- `improvement_results.json` — recorded experiment results.

The baseline demonstration expects its baseline checkpoint, `two_tower_rebuilt_checkpoint.pt`. Confirm that this file is available at the path configured in notebook 05 before running that demonstration. It is not currently stored in the repository's `models/` directory.

## Evaluation and interpretation

The experiments report ranking metrics at multiple cutoff values, including Precision@K, Recall@K and NDCG@K; MRR@K is also reported in the hybrid evaluation. The popularity-based recommender is used as a non-neural baseline.

The recorded results do not show that the neural models outperform popularity on the reported evaluation metrics. In particular, the selected Rich-Text Hybrid model has zero Recall@10, Precision@10 and NDCG@10 on its reported test evaluation, while the popularity baseline has non-zero values. These results are retained and should be interpreted rather than hidden. The baseline and hybrid experiments use different data mappings and evaluation populations, so their metrics should not be compared as if they came from one controlled, identical test protocol.

## Environment

The notebooks use Python and common data-science / machine-learning packages, including PyTorch, pandas, NumPy and plotting tools. Install the packages imported by the notebook you intend to run. Record the exact environment versions used for a reproducible rerun.

The observed experiment environment used PyTorch 2.15.0 on CPU. Hardware and package versions may differ on another machine.

## Important implementation boundaries

- FAISS retrieval is not presented as an implemented component in this repository.
- No production API, cloud deployment or real-time serving layer is claimed.
- The baseline and text-enhanced experiments have separate checkpoints, mappings and evaluation workflows.
- Do not mix the baseline processed mappings with the improvement mappings.

## Authors

TAIAR MARIA and CHAKRI MARIA

SETIF 1 UNIVERSITY – FERHAT ABBAS  
Faculty of Science — Engineering Programme  
Academic year 2026–2027
