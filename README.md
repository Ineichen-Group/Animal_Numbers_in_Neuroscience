# The published footprint of animal use in neuroscience

This repository contains the analysis workflow and supporting files used to analyze reported animal numbers from neuroscience publications using a ready-made dataset.

In this repository, only the downstream analysis of the processed dataset is performed. The main processed output is available at data/publication_level_animal_numbers.csv.

## Data requirement

> The folders 03_, 04_, and 08_ must be downloaded from Zenodo before running the analysis workflow:
>
> https://zenodo.org/records/19390481

These folders contain the data and model outputs required by the notebook and analysis scripts. Without them, the repository will not reproduce the full results.

### Data generation background

The model training and inference over the underlying dataset were carried out in a separate project, available here:

- https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/

The annotated data for model training can be found in the zenodo records in:
- 03_IE_ner/data/finetuning_ner/animals_nr/k_fold_splits

The main script to train the models:
- https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/03_IE_ner/1_run_k_fold_parallel_experiment.sh

The scipt to evaluate the models:
- https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/03_IE_ner/Eval_Models_NER.ipynb

The scipts for inference:
- https://github.com/Ineichen-Group/Preclinical_DrugDisease_Translation_Pipeline/blob/main/03_IE_ner/2_run_ner_inference_animal.sh

## Repository structure

- data/ — processed analysis outputs, including the main publication-level animal counts used by the notebook.
- figures/ — generated plots and figures for the analysis.
- 03_IE_ner/ — provides the animal-study metadata file used in the notebook to obtain study-level PMID/year information.
- 04_normalization/ — provides the mapped preclinical drug/disease records used to filter the study set to the retained publications.
- 08_IE_full_text/ — provides the full-text extraction outputs used by the notebook to load animal-number predictions and associated metadata such as species, year, and country.


## Reproducing the analysis

1. Download the required data folders from the Zenodo record linked above.
2. Place the downloaded folders in the repository root so that they appear as:
   - 03_IE_ner/
   - 04_normalization/
   - 08_IE_full_text/
3. Open and run Number_of_Animals_Analysis.ipynb in Jupyter.

## Outputs

The notebook generates:

- publication-level animal number summaries in data/publication_level_animal_numbers.csv
- figures in the figures/ directory
- related intermediate tables and metadata derived from the extraction and normalization steps

## License

This repository is provided for research and reproducibility purposes. Please refer to any original dataset or upstream resource licenses where applicable.
