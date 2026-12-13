# AI-Powered Quiz Generator

An AI project for generating multiple-choice questions (MCQs) from educational PDF material.

## Course and Team
- Course: CS-451 Artificial Intelligence
- Track: Track B — Product Development
- Team lead: Laiba Snober
- Team member: Eman Mudassar

## Project Goal
The system is intended to help students practice by extracting text from educational PDFs and generating context-based MCQs with four options, a correct answer, and an explanation.

## Main Technologies
- Python
- Qwen3-4B language model (verify exact model revision against the final training configuration)
- LoRA fine-tuning
- PyMuPDF for PDF text extraction
- Gradio for the deployed demo (temporary share links can expire)
- Streamlit prototype retained separately in `app/streamlit_prototype.py`

## Repository Structure
```text
AI-Powered-Quiz-Generator/
├── app/
│   ├── README.md
│   └── streamlit_prototype.py
├── data/
│   ├── README.md
│   ├── custom_quiz_dataset.csv
│   ├── race_test.csv
│   ├── race_validation.csv
│   ├── sciq_test.csv
│   └── sciq_validation.csv
├── docs/
│   ├── AI Project Proposal.docx
│   ├── AI project dataset prepration and technical handover.docx
│   ├── AI project user guide.docx
│   ├── AI_Quiz_Generator_Presentation.pptx
│   ├── Appendix B Weekly progress log.docx
│   ├── D8 documents
│   ├── Eman model handover.docx
│   └── Project Links document.docx
├── models/
│   ├── README.md
│   └── adapter_config.json
├── notebooks/
│   └── preprocessing and project notebooks
├── prompts/
│   └── quiz_generation_prompt.txt
├── reports/
│   ├── README.md
│   └── live_app_url.txt
├── src/
│   └── README.md
├── .gitignore
├── README.md
└── requirements.txt
```

## Data
The project prepared SciQ and RACE data and a small custom MCQ dataset. See [data/README.md](data/README.md) for file descriptions. Confirm the canonical final training CSV and its exact row count from the final notebook before quoting dataset statistics in the final report.

## Model Artifacts
The `models/` folder currently contains the LoRA adapter configuration only. The trained adapter weight files are not present in the repository at this time. A model download location or reproducible download procedure is required before a fresh clone can load the fine-tuned model.

## Setup
1. Clone this repository:
   ```bash
   git clone https://github.com/LaibaaSnober/AI-Powered-Quiz-Generator.git
   cd AI-Powered-Quiz-Generator
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

The deployed Gradio application source file and its exact launch command still need to be added/confirmed. The tracked `app/streamlit_prototype.py` is a Streamlit prototype and uses a Colab-specific adapter path; it is not represented as the deployed Gradio entry point.

## Live Demo
The currently recorded Gradio share URL is stored in [reports/live_app_url.txt](reports/live_app_url.txt). Verify that it is active before presenting; temporary Gradio links can expire.

## Team Contributions
### Laiba Snober
- SciQ and RACE dataset preparation, cleaning, standardization, and EDA.
- Dataset quality checks and documentation.
- Proposal, project documentation, and repository organization.

### Eman Mudassar
- Qwen model setup and LoRA fine-tuning.
- Quiz-generation workflow and application implementation/integration.
- Model and application testing and troubleshooting.

## Responsible Use and Limitations
Generated questions, answer keys, explanations, and source references may be incorrect or incomplete. Users should verify generated content against the original study material. The project is for educational practice, not professional advice.

## Remaining Repository Completion Items
- Add the actual deployed Gradio source code and exact run command.
- Add a reproducible trained-adapter download link or script.
- Verify dataset licences and document original source URLs.
- Add final PDF deliverables and actual evaluation evidence under `reports/`.
- Add prompt version history and measured latency/failure results.
- Ensure notebooks run top-to-bottom with fixed random seeds.
