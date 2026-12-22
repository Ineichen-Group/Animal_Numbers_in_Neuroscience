# The published footprint of animal use in neuroscience

This repository contains the analysis workflow and supporting files used to
investigate reported animal numbers in neuroscience publications.

The analyses are performed using a previously generated dataset of animal
number predictions and associated publication-level metadata. The main
processed dataset is available in `data/publication_level_animal_numbers.csv`.

The trained animal number extraction model and its associated post-processing
pipeline are also publicly available to facilitate independent reuse.

## Data availability

The following folders must be downloaded from [[Zenodo](https://zenodo.org/records/19390481)](https://zenodo.org/records/25532017)
before running the analysis workflow:

- `03_IE_ner/`
- `04_normalization/`
- `08_IE_full_text/`

These folders contain the data and model outputs required to reproduce
the analyses presented in this repository.

## Model availability and reuse

The fine-tuned BioLinkBERT model for animal number extraction is available
on [Zenodo](INSERT_ZENODO_LINK).

The model identifies mentions of animal numbers in scientific publications
using named entity recognition (NER). A subsequent post-processing pipeline
filters predictions based on animal-related contextual information and
converts textual number expressions into numeric values.

The downloadable archive (`animal_number_ner.zip`) includes:

- Fine-tuned model weights and configuration files.
- Tokenizer and vocabulary files.
- Scripts for model inference.
- Scripts for prediction cleaning, contextual validation and numeric conversion.
- Software dependencies and installation instructions.
- An interactive Jupyter notebook (`Animal_Number_Demo.ipynb`) demonstrating
  the complete extraction and post-processing workflow on example sentences.

Users interested in applying the model to their own texts can download
the archive and follow the instructions in the accompanying README.

Downloading the model is optional for reproducing the analyses in this
repository, as the precomputed predictions are provided separately.

## Data generation and model development

Model training, evaluation and large-scale inference were performed as part
of the [Preclinical Drug–Disease Translation Pipeline](https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/).

### Training data

The manually annotated data used for model training are available in the
[Zenodo record](https://zenodo.org/records/19390481) under:

`03_IE_ner/data/finetuning_ner/animals_nr/k_fold_splits/`

### Model training and evaluation

- [Model training and cross-validation](https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/03_IE_ner/1_run_k_fold_parallel_experiment.sh)
- [Model evaluation](https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/03_IE_ner/Eval_Models_NER.ipynb)

### Model inference and post-processing

- [NER inference](https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/03_IE_ner/2_run_ner_inference_animal.sh)
- [Full-text NER inference](https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/08_IE_full_text/run_bert_ner_annotations.py)
- [NER prediction cleaning](https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/08_IE_full_text/clean_ner_predictions.py)
- [Animal number contextual validation](https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/08_IE_full_text/clean_animal_nr.py)
- [Conversion to numeric values](https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/08_IE_full_text/convert_animal_nr_to_numeric.py)

## Repository structure

- `data/` — Processed analysis outputs, including publication-level animal counts.
- `figures/` — Generated plots and figures.
- `03_IE_ner/` — Animal study metadata, including PMID and publication year.
- `04_normalization/` — Normalized preclinical drug and disease records used
  to identify the publications retained for analysis.
- `08_IE_full_text/` — Animal number predictions and associated metadata,
  including species, publication year and country.

## Reproducing the analysis

1. Download the required data folders from Zenodo.
2. Place the downloaded folders in the repository root.
3. Open and run `Number_of_Animals_Analysis.ipynb` in Jupyter.

The analysis uses precomputed model predictions and does not require
retraining the model or repeating the extraction pipeline.

## Outputs

The notebook generates the following outputs:

- Publication-level animal number summaries in
  `data/publication_level_animal_numbers.csv`.
- Figures in the `figures/` directory.
- Intermediate tables and publication-level metadata derived from the
  extraction and normalization steps.
