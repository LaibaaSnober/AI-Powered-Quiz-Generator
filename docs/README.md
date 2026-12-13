# AI-Powered Quiz Generator

An AI-based application that generates Multiple-Choice Questions (MCQs) from educational PDF documents to help students practice and evaluate their understanding.

## Project Overview

The AI-Powered Quiz Generator is an Artificial Intelligence project developed for the CS-451 Artificial Intelligence course.

The system allows users to upload educational PDF documents and generate MCQs from their content using a pretrained language model. It aims to make quiz preparation easier, faster, and more accessible for students.

The project uses the Qwen3-4B language model with LoRA fine-tuning for AI-based question generation.

## Objectives

- Generate MCQs from educational PDF documents.
- Extract and process text from uploaded PDFs.
- Generate four answer options for each question.
- Identify the correct answer.
- Provide students with an interactive quiz experience.
- Support self-assessment and exam preparation.

## Key Features

- PDF document upload.
- Text extraction using PyMuPDF.
- AI-powered MCQ generation.
- Four-option multiple-choice questions.
- Configurable quiz question count.
- Interactive web-based interface.
- Quiz submission and result viewing, according to the implemented application features.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Qwen3-4B | Pretrained language model |
| LoRA | Parameter-efficient fine-tuning |
| FastAPI | Backend API |
| Gradio | User interface |
| PyMuPDF | PDF text extraction |
| Pandas | Dataset processing |
| NumPy | Data processing |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data analysis |
| Google Colab | Dataset processing and model experiments |
| GitHub | Version control and project management |

## Dataset Information

The project uses two educational datasets:

### 1. SciQ Dataset
- Contains science-related questions.
- Includes supporting context for questions.
- Used for educational question-generation data preparation.

### 2. RACE Dataset
- Contains reading comprehension questions.
- Includes passages and multiple-choice answers.
- Used to provide additional educational text and question examples.

### Dataset Preprocessing

The dataset preparation process included:

1. Dataset collection and inspection.
2. Handling missing and invalid records.
3. Removing duplicate questions and duplicate options.
4. Standardizing dataset structure.
5. Exploratory Data Analysis (EDA).
6. Final dataset verification.

**Final cleaned dataset:**
- Total records: 98,182
- Total columns: 10

### Dataset Structure

The standardized dataset contains:

- `context`
- `question`
- `option_A`
- `option_B`
- `option_C`
- `option_D`
- `correct_answer`
- `explanation`
- `source_dataset`
- `context_length`

## System Workflow

The application follows this general workflow:

1. User uploads an educational PDF.
2. The system extracts text from the PDF.
3. Extracted text is prepared for question generation.
4. The Qwen language model processes the content.
5. The model generates multiple-choice questions.
6. Generated questions are displayed in the application.
7. The user attempts the quiz and views the available results.

**Workflow:**

PDF Upload → Text Extraction → Text Processing → Qwen3-4B Model → MCQ Generation → Quiz Interface

## Model Information

### Qwen3-4B

Qwen3-4B is used as the pretrained language model for generating questions from educational content.

### LoRA Fine-Tuning

LoRA (Low-Rank Adaptation) is used to fine-tune the pretrained model efficiently by training a smaller set of additional parameters instead of updating the entire model.

The model development and fine-tuning work is part of the model implementation phase.

## Application Architecture

The system uses the following components:

- **Frontend:** Gradio
- **Backend:** FastAPI
- **PDF Processing:** PyMuPDF
- **Language Model:** Qwen3-4B
- **Fine-Tuning Method:** LoRA

## Project Structure

The repository contains the project files and resources organized into folders such as:

```text
AI-Powered-Quiz-Generator/
│
├── datasets/
│   └── Dataset files
│
├── notebooks/
│   └── AI Powered Quiz Generator.ipynb
│
├── app/
│   └── Application source code
│
├── results/
│   └── Experimental results and evaluation files
│
├── README.md
└── requirements.txt
```

*Note: Update this structure if your actual GitHub folders or filenames are different.*

## How to Run

### Prerequisites

- Python 3.10 or a compatible version required by the project dependencies.
- Git
- Required Python libraries.
- Access to the model files or model hosting location.

### Step 1: Clone the Repository

```bash
git clone https://github.com/LaibaaSnober/AI-Powered-Quiz-Generator.git
```

### Step 2: Open the Project Folder

```bash
cd AI-Powered-Quiz-Generator
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Application

Run the appropriate application entry-point command provided in the `app/` folder.

*The exact command depends on the final application configuration.*

## Live Application

**Deployed Application:**

[Open AI-Powered Quiz Generator](https://b87d21a20cb1c188a4.gradio.live/)

Note: This is a Gradio temporary sharing URL and may expire. A stable deployment link should be used for final evaluation.

## Team Contributions

### Laiba Snober
- Dataset collection and preparation.
- Data preprocessing and cleaning.
- Exploratory Data Analysis (EDA).
- Final dataset verification.
- Google Drive project organization and file management.
- GitHub repository creation and management.
- User Guide preparation.

### Eman
- Qwen language model setup and experiments.
- LoRA fine-tuning.
- AI-based question generation implementation.
- Application development and backend integration
