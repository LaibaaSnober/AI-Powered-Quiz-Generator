# Dataset Information

## Project
AI-Powered Quiz Generator

## Dataset Sources
This project uses two educational MCQ datasets:
- **SciQ** — science-related multiple-choice questions.
- **RACE** — reading-comprehension questions.

A separate manually prepared custom quiz dataset is also included.

## Files in This Folder
- `custom_quiz_dataset.csv`
- `race_test.csv`
- `race_validation.csv`
- `sciq_test.csv`
- `sciq_validation.csv`

The training dataset used for model fine-tuning should be documented separately with its exact filename and source location if it is not stored in this repository.

## Preprocessing
The dataset preparation workflow included:
- Inspecting records and handling missing or invalid values.
- Removing duplicate questions/options and invalid answer choices.
- Standardizing the dataset schema.
- Checking answer-option validity.
- Exploratory Data Analysis (EDA).

## Dataset Structure
The standardized training dataset schema contains 10 fields:
`context`, `question`, `option_A`, `option_B`, `option_C`, `option_D`, `correct_answer`, `explanation`, `source_dataset`, and `context_length`.

## Dataset Counts
The project documentation previously recorded 98,182 cleaned training records. Confirm the final canonical training CSV and its row count before using this number in the final report; do not assume this figure describes the validation/test files in this folder.

## Validation and Test Data
Validation and test CSVs are kept separate from training data. The test split must not be used for model fitting or repeated tuning.

## Licensing and Redistribution
Check and record the original SciQ and RACE dataset source URLs and licences before redistribution. Do not claim that all files are unrestricted for redistribution without verifying their licences.

## Reproducibility
Record the exact preprocessing notebook, random seed, source dataset versions, and final output filenames used to produce the training, validation, and test splits.
