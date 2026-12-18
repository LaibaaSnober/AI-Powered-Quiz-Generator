<div align="center">

# 🧠 AI-Powered Quiz Generator

### Source-grounded multiple-choice question generation from educational PDF material

<br/>

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Gradio](https://img.shields.io/badge/Gradio-UI-FF7C00?style=for-the-badge&logo=gradio&logoColor=white)](https://www.gradio.app/)
[![Qwen](https://img.shields.io/badge/Qwen3-4B-6E56CF?style=for-the-badge)](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507)
[![LoRA](https://img.shields.io/badge/LoRA-PEFT-0A7B54?style=for-the-badge)](https://huggingface.co/docs/peft)

<br/>

*A student uploads a study PDF, selects the pages to practise, and generates a short MCQ quiz with four options, an answer key, an explanation and a source-page reference. The generated content is for revision and should be checked against the original material.*

<br/>

**CS-451 Artificial Intelligence · Final Semester Project · Track B (Product Development)**  
Faculty of Computing & Information Technology · International Islamic University Islamabad  
Supervisor: Dr. Ahmed Mustafa

<br/>

---

</div>

## 🎯 Problem and Project Goal

Students often prepare for exams using lecture notes, textbooks and PDF handouts. Writing practice questions manually takes time, especially when students want questions from selected pages.

The goal of this project is to provide a PDF-to-quiz workflow that helps students practise from their own study material. The application is designed to:

- Accept a text-based educational PDF and a selected page range.
- Extract readable text from those pages.
- Generate five or ten multiple-choice questions (MCQs).
- Provide four answer options, an answer key, an explanation and source-page information.
- Let the student attempt the quiz and review the displayed result.

**Intended user:** university students preparing from their own course material. Teachers may use the tool to draft practice questions, but should review all generated content before sharing it.

## ✨ Main Features

- Upload a PDF and select the pages to use.
- Choose a quiz length of five or ten questions.
- Generate MCQs from extracted document text.
- Display four options for each question.
- Submit answers and view the score and explanations.
- Show source-page information in the quiz results.
- Use a warning that AI-generated questions and answers may contain errors.

> **Important:** The current PDF extraction workflow supports text-based PDFs. Scanned or image-only PDFs may not produce usable text because OCR is not included.

## 🧠 How It Works

```text
Study PDF
   │
   ▼
Page selection in Gradio
   │
   ▼
PyMuPDF text extraction
   │
   ▼
FastAPI generation endpoint
   │
   ▼
Qwen3-4B-Instruct-2507 + LoRA adapter
   │
   ▼
MCQ generation and validation
   │
   ▼
Four-option quiz + answer key + explanation
   │
   ▼
Student submits answers and reviews results
```

The application combines a pretrained instruction-following language model with a saved LoRA adapter. Validation functions are used to check output structure and attempt to verify support from the source text. These checks do not guarantee that every generated answer is correct.

## 🛠️ Tech Stack

| Technology | Purpose |
|:--|:--|
| Python | Main implementation language |
| Qwen3-4B-Instruct-2507 | Generates candidate MCQs |
| LoRA / PEFT | Parameter-efficient model adaptation and adapter loading |
| PyMuPDF | Extracts text from selected PDF pages |
| FastAPI | Backend endpoints, including `/health` and `/generate-quiz` |
| Gradio | User-facing quiz interface |
| Google Colab + Tesla T4 | Reported model-loading and notebook test environment |
| 4-bit quantization | Reduces GPU memory requirements during model loading |

## 📂 Repository Structure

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
│   ├── proposal and handover documents
│   ├── user guide and presentation source
│   ├── weekly progress log
│   └── individual contribution statements
├── models/
│   ├── README.md
│   └── adapter_config.json
├── notebooks/
│   └── project and preprocessing notebooks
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

The structure above describes the currently documented repository layout. Some folders contain documentation only. In particular, the deployed Gradio entry-point source, reusable source modules and notebook files need to be added or linked in the repository before a fresh clone can reproduce the complete application.

## ⚙️ Setup

**Prerequisites:** Python 3.10 or newer. Model inference also requires compatible PyTorch/CUDA hardware and access to the model and adapter files.

```bash
# 1. Clone the repository
git clone https://github.com/LaibaaSnober/AI-Powered-Quiz-Generator.git
cd AI-Powered-Quiz-Generator

# 2. Create a virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

### Current reproducibility status

The repository currently tracks a Streamlit prototype at `app/streamlit_prototype.py`, while the project demo was developed with Gradio. The tracked prototype is not the deployed Gradio application entry point.

The `models/` directory currently contains the LoRA adapter configuration, but not the adapter weight file. The actual Gradio source and a verified adapter download procedure must be added before the full application can be launched from a clean clone. Do not treat successful dependency installation as proof that the application is fully reproducible.

## 🗄️ Data

The project records three data sources:

| Dataset | Role in the project |
|:--|:--|
| SciQ | Science-related multiple-choice question data |
| RACE | Reading-comprehension passages and multiple-choice questions |
| Custom quiz set | 30 manually prepared MCQs with explanations and page references |

Reported dataset stages:

| Stage | Records |
|:--|--:|
| Combined prepared dataset | 98,196 |
| Modelling dataset after selection/cleaning | 82,759 |
| Training subset | 74,483 |
| Validation subset | 8,276 |
| Custom quiz set | 30 |

RACE represents the larger share of the reported training-data composition. The final canonical training file, missing-value handling and exact row counts should be verified against the final preprocessing notebook before these figures are treated as definitive.

Dataset source descriptions, file notes and licence checks are documented in [data/README.md](data/README.md). Verify the original dataset licences before redistributing source data.

## 🔬 Model Configuration

| Setting | Recorded configuration |
|:--|:--|
| Base model | `Qwen/Qwen3-4B-Instruct-2507` |
| Adapter method | LoRA |
| Rank (`r`) | 8 |
| Alpha | 16 |
| Target modules | `up_proj`, `down_proj`, `k_proj`, `v_proj`, `gate_proj`, `o_proj`, `q_proj` |
| Task type | `CAUSAL_LM` |
| Reported runtime GPU | Tesla T4 |
| Model loading | 4-bit quantized |

The repository contains the adapter configuration, not the trained adapter weights. Training hyperparameters not present in the saved configuration should be taken from the original training notebook rather than guessed.

## 📊 Evaluation and Observations

The available project evidence supports the following implementation checks:

| Check | Observed result |
|:--|:--|
| CUDA / GPU detection | Tesla T4 detected in the notebook |
| Base model, tokenizer and adapter loading | Successful in recorded notebook checks |
| Backend health endpoint | HTTP 200 in recorded checks |
| Initial generation test | Three MCQs generated with options, keys and explanations |
| External user sessions | Three external users attempted quizzes |

### External user testing

| Tester | Quiz length | Score displayed | Feedback / issue |
|:--|--:|:--:|:--|
| Tester 1 | 5 MCQs | 5/5 | Smooth workflow; image-containing PDFs were not processed correctly |
| Tester 2 | 5 MCQs | 3/5 | Easy-to-use interface; large PDFs took longer |
| Tester 3 | 10 MCQs | Not visible | Interface described as simple and understandable |

These displayed scores compare user selections with the application's answer keys. They are **not verified model-accuracy scores**, because every generated key was not independently checked.

### Quality issues found

Manual inspection identified examples of:
- Weak or easily eliminated distractors.
- Fill-in-the-blank stems instead of clearly phrased questions.
- Explanations that repeat the question without adding reasoning.
- Duplicated wording and inconsistent option formatting.
- At least one factual/key error in a photosynthesis question.
- An early output that did not follow the required four-option format.

### Evaluation still requiring numerical evidence

The project documentation describes a fixed 20-item evaluation and a base-model-versus-LoRA comparison, but the recorded aggregate scores and item-level results are not included in the currently verified repository documentation. No numerical accuracy improvement is claimed here.

Likewise, a configured 180-second request timeout is not a latency measurement. Mean/median response time, model-loading time and monetary compute cost should only be reported after repeatable measurements have been recorded.

## ⚠️ Limitations

- Scanned and image-only PDFs are not supported without OCR.
- Large PDFs can take longer to process.
- Generated questions, distractors, keys and explanations may be weak or incorrect.
- The current validation process has not been shown to guarantee factual correctness.
- The available project evidence does not establish a numerical model-accuracy result.
- The temporary notebook/runtime-based demo link may expire.
- The repository does not yet contain all files needed to reproduce the deployed Gradio application from a clean clone.

## 🛡️ Responsible AI

- **Human review:** Treat generated quizzes as revision material, not as authoritative assessment content.
- **Accuracy:** Verify questions, keys and explanations against the original PDF.
- **Privacy:** Do not upload confidential or sensitive documents unless the application's file handling and retention behaviour are understood.
- **Dataset representation:** The reported training mixture is dominated by RACE, so the model may reflect reading-comprehension patterns more strongly than other subject areas.
- **Transparency:** The application warns users that AI-generated content may contain errors.

## 🚀 Future Improvements

- Add OCR support for scanned PDFs.
- Improve distractor quality and question-stem validation.
- Strengthen source-grounding and answer verification.
- Publish the fixed test-set scoring guide and measured results.
- Complete and document the base-model versus LoRA comparison.
- Record repeatable latency and compute-cost measurements.
- Add the verified Gradio application source and model-adapter retrieval instructions.
- Add automated tests for PDF extraction, MCQ schema validation and invalid input handling.

## 🤖 AI-Use Disclosure

ChatGPT was used to help understand technical errors, suggest debugging approaches, organise project documentation and improve report/README wording. AI-assisted suggestions were reviewed against the available project materials and application behaviour. The team is responsible for verifying the code, data, results and final submitted content. Any other AI tools used by team members should also be disclosed in the final submission.

## 👩‍💻 Team

| Member | Student ID | Main contributions |
|:--|:--|:--|
| Laiba Snober | 4621-FOC/BSSE/F23-C | Dataset collection, preprocessing, cleaning, EDA, training-data preparation, evaluation support and documentation |
| Eman Mudassar | 4685-FOC/BSSE/F23-C | Qwen3 experiments, LoRA integration, quiz-generation workflow, backend integration and application testing |

**BS Software Engineering · F23 · Section C**  
International Islamic University Islamabad

## 🔗 Project Links

- **GitHub repository:** https://github.com/LaibaaSnober/AI-Powered-Quiz-Generator
- **Demo URL:** See [reports/live_app_url.txt](reports/live_app_url.txt). This is a temporary Gradio share URL and must be checked before use; it may no longer be active.
- **Dataset notes:** [data/README.md](data/README.md)
- **Model notes:** [models/README.md](models/README.md)
- **Application notes:** [app/README.md](app/README.md)
- **Report and evaluation notes:** [reports/README.md](reports/README.md)
