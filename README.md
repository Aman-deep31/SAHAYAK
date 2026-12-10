# SAHAYAK — Multilingual AI Manual Assistant

> Ask questions about workplace and machine manuals in your preferred language. SAHAYAK retrieves relevant information from the selected manual and uses a locally hosted language model to prepare an answer.

## Overview

SAHAYAK is a software-based multilingual manual assistant designed to make technical instructions easier to access for people who may not be comfortable reading English-language manuals.

Users can upload a supported manual, select it, ask a question by typing or using browser speech input, and request an answer in a supported language. The system is designed to ground answers in the selected manual.

## Features

- Upload PDF, DOC, DOCX and TXT manuals, subject to the required extraction dependencies.
- Select the manual to use for a question.
- Retrieve relevant manual passages using TF-IDF text retrieval.
- Generate answers using a locally hosted Ollama language model.
- Language selection and translation-related support for English, Hindi, Telugu, Tamil, Kannada and Malayalam.
- Browser speech input where supported by the browser.
- User account and conversation-history functionality backed by SQL Server.
- Answer controls in the web interface, including a stop control.

## Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | User interface |
| Backend | Python, FastAPI | API and application logic |
| Database | Microsoft SQL Server | User, manual and conversation records |
| Retrieval | TF-IDF | Finds relevant passages in manuals |
| Language model | Ollama (`llama3.2:1b` in the supplied configuration) | Generates answers from retrieved context |
| Document processing | Python extraction libraries | Reads supported document formats |
| Speech input | Browser speech-recognition support | Converts speech to text |

**Retrieval note:** This distribution uses TF-IDF-based lexical retrieval. It is not an embedding-based vector database system.

## How It Works

1. The user signs in.
2. The user uploads a manual.
3. The backend extracts its text and prepares it for retrieval.
4. The user selects a manual, chooses an answer language and enters or speaks a question.
5. The retrieval service searches the selected manual for relevant passages.
6. The backend sends the question and retrieved context to Ollama.
7. The answer is returned to the interface and the conversation is stored.

```text
User
  |
  v
Web interface
  |
  v
FastAPI backend -------- SQL Server
  |
  v
Document extraction
  |
  v
TF-IDF retrieval
  |
  v
Relevant manual context
  |
  v
Ollama language model
  |
  v
Answer displayed to user
```

## Supported Documents

| Format | Notes |
|---|---|
| PDF | Text PDFs are supported. Scanned/image-only PDFs may need OCR. |
| DOCX | Supported through document-extraction dependencies. |
| DOC | May require LibreOffice (`soffice`) or `antiword`. |
| TXT | Supported as plain text. |

### OCR

Tesseract is optional for scanned or image-only PDFs. It is not normally needed for text-based PDFs, DOCX or TXT files. Additional Tesseract language data may be required to recognize non-English text in scanned documents.

## Requirements

For the Windows development setup:

- Windows 10/11
- Python 3.11
- Microsoft SQL Server or SQL Server Express
- Microsoft ODBC Driver 18 for SQL Server
- Ollama
- A modern web browser

Optional, depending on the documents:

- Tesseract OCR for scanned PDFs
- LibreOffice or `antiword` for legacy DOC files

## Setup and Run — Windows CMD

Run commands from the project root, the folder containing `backend`, `frontend` and `database`.

### 1. Create a virtual environment

```cmd
py -3.11 -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install -r backend\requirements.txt
```

### 2. Configure environment variables

Copy the example configuration and edit it:

```cmd
copy .env.example .env
notepad .env
```

Check the SQL Server instance name and other local settings in `.env`. The supplied configuration is intended for SQL Server Express, but the server/instance name may need to be changed on another computer.

**Do not commit `.env` to GitHub.** Commit `.env.example` only, after checking that it contains no real passwords, tokens or secrets.

### 3. Prepare the database

This distribution includes `setup_database.py`. From the project root, run:

```cmd
python setup_database.py
```

If the script reports a connection problem, verify that SQL Server is running, the ODBC Driver 18 is installed, and the connection settings in `.env` match your machine.

### 4. Install the Ollama model

```cmd
ollama pull llama3.2:1b
ollama list
```

Ollama normally runs as a background service on Windows. If it is already running, do not start a second server process.

Make sure the model configured in `.env` matches a model shown by `ollama list`.

### 5. Start the backend

With the virtual environment activated, run:

```cmd
python -m uvicorn backend.app.main:app --reload
```

The backend development server is expected at:

```text
http://localhost:8000
```

If this build exposes the health endpoint, check:

```text
http://localhost:8000/api/health
```

### 6. Open the frontend

If you are using the separate frontend server workflow, open a **second CMD window**:

```cmd
cd frontend
py -3.11 -m http.server 3000
```

Then open:

```text
http://localhost:3000/login.html
```

If the running backend serves the frontend directly, use the frontend route provided by that running build instead.

## Answer-Length Configuration

The detailed-answer build may include these settings in `.env.example`:

```env
SAHAYAK_MAX_ANSWER_TOKENS=700
SAHAYAK_CONTEXT_TOKENS=8192
```

- `SAHAYAK_MAX_ANSWER_TOKENS` sets the maximum generation-token budget. It is a ceiling, not a guarantee that every answer will use the full amount.
- `SAHAYAK_CONTEXT_TOKENS` configures the context window requested from Ollama, subject to the installed model's capabilities and available memory.

Use the actual variable names and defaults in the `.env.example` supplied with your copy if they differ.

## Project Structure

The main folders and files in this distribution include:

```text
SAHAYAK/
├── backend/
│   ├── app/
│   │   └── services/
│   └── requirements.txt
├── data/
├── database/
├── frontend/
├── .env.example
├── .gitignore
├── README.md
├── TEST_REPORT.md
└── setup_database.py
```

Refer to the actual repository tree for the exact files included in your copy.

## Testing

This distribution includes `TEST_REPORT.md`. Review it for the checks recorded for this build.

Before demonstrating the application on another computer, test the complete workflow:

1. Confirm SQL Server is running and the application can connect.
2. Confirm Ollama is running and the configured model is installed.
3. Start the backend and check its health endpoint, if available.
4. Create an account and sign in.
5. Upload a PDF, DOC/DOCX or TXT manual.
6. Select that manual and ask a question whose answer is present in it.
7. Switch to another manual and verify that the answer uses the newly selected manual.
8. Test the available answer languages and browser speech input.

A syntax check or successful Git commit alone does not prove that the complete application works end to end.

## Known Limitations

- Retrieval quality depends on extracted document text and TF-IDF matching.
- TF-IDF is lexical retrieval and may miss relevant passages when a question uses very different wording.
- Scanned PDFs need OCR; recognition quality depends on scan quality and installed language data.
- Legacy DOC extraction may require an additional system utility.
- Browser speech recognition varies by browser and operating system.
- Answer quality, detail, speed and language quality depend on the configured Ollama model and available computer resources.
- Translation quality depends on the translation implementation and the availability of its required service or model.

## GitHub Publishing and Security

Before pushing this project:

- Include `.env.example`, not your real `.env`.
- Never commit passwords, API keys, access tokens or personal data.
- Keep `.venv/`, Python cache files, local databases, logs and generated uploads out of Git unless there is a specific reason to publish them.
- Add `*.bat` to `.gitignore` if you want all Windows batch files excluded from the repository.
- Review staged files before committing:

```cmd
git status
git add .
git status
git commit -m "Describe the change"
git push
```

## Future Improvements

Potential future work includes semantic retrieval, more robust multilingual document extraction, improved OCR workflows, automated evaluation of answer grounding, persistent session management and deployment monitoring.

---

**SAHAYAK — Multilingual AI Manual Assistant**  
A software project focused on making technical and workplace manual information easier to access through text and voice-based interaction.
