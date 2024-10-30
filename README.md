# HypKG

This is the code repo for the paper "HypKG: Hypergraph-based Knowledge Graph Contextualization for Precision Healthcare". It aims to preprocess and generate embeddings, run baseline experiments, and test contextualization methods to improve KG-based insights.

## Directory Structure

- **KGEmbedding**: Contains scripts for generating KG embeddings.
  - **gen_embedding**: Includes embedding generation scripts (e.g., `TransE.py`, `complEx.py`, `compGCN.py`).
  - **preprocess**: Preprocessing scripts for data preparation.
  - **read_results**: Scripts to read and format embedding results.

- **Baselines**: Contains code and data for baseline experiments.
  - **data**: Datasets used in the baseline experiments.
  - **src**: Source code for dataset conversion, preprocessing, and model training.
  - **scripts**: Shell scripts to facilitate experiments (e.g., `mimic.sh`).

- **Contextualization**: Contains data and source code for contextualization experiments.
  - **data**: Data used specifically in contextualization experiments.
  - **src**: Code to preprocess data, define models, and execute training.
  - **scripts**: Scripts for running specific contextualization tasks (e.g., `mimic_run.sh`, `promote.sh`).

- **Docs**: Documentation files for detailed project explanations and usage guides.

## Usage

1. **Setup**:
   - Clone the repository.
   - Navigate to the `src` folders within each directory for specific tasks.

2. **Running Experiments**:
   - For KG embedding generation, navigate to `KGEmbedding/gen_embedding` and execute the desired embedding script (e.g., `python TransE.py`).
   - To run baseline experiments, navigate to `Baselines/src` and execute the training script.
   - For contextualization experiments, use `Contextualization/src/train.py`.

3. **Preprocessing**:
   - Preprocessing scripts are located in `KGEmbedding/preprocess` and `Contextualization/src`.
   - Run these scripts before training to prepare your datasets.

## Requirements

- Python 3.x
- Required libraries listed in `requirements.txt` (if available).
