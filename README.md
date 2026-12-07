# Know It All AI Query — LLM Question Answering

A question-answering application with a command-line interface and a Flask web API powered by Google's Gemini model.

## Features
- Ask questions in a CLI or HTML/JavaScript web form
- Preprocess text by lowercasing and removing punctuation
- Send prompts to Gemini using the `google-genai` SDK
- Display processed questions and generated answers
- Handle missing API keys, empty inputs and API errors
- Expose a JSON `POST /ask-ai` route

## Stack
Python, Flask, google-genai, python-dotenv, HTML, CSS and JavaScript. The code requests `gemini-2.5-flash`; account access and API limits depend on Google.

## Installation

```bash
git clone https://github.com/Dayomikun1/LLM_QA_Project.git
cd LLM_QA_Project
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

Set `GEMINI_API_KEY` as an environment variable or create a **local, untracked** `.env`:

```text
GEMINI_API_KEY=your_api_key_here
```

Never commit an API key.

### Command-line interface

```bash
python LLM_QA_CLI.py
```

Enter a question or `exit`.

### Web interface

**Known layout fix:** `app.py` calls `render_template('index.html')`, but this repository currently stores `index.html` in its root. Move or copy that file to `templates/index.html` before running the web app.

```bash
python app.py
```

Open `http://127.0.0.1:5000/`. The web interface sends a POST request to `/ask-ai` and displays the `processed_q` and `reply` values.

## Files
- `LLM_QA_CLI.py` — terminal application
- `app.py` — Flask routes and Gemini API integration
- `index.html` — browser interface; requires `templates/` placement
- `requirements.txt` — dependencies

**Demo:** [LLM Q&A hosted app](https://nlp-question-and-answering-system-using-fdnj.onrender.com) (listed in repository; availability not independently tested).

## Limitations and security
LLM answers may be incorrect or incomplete. Stripping punctuation can alter meaning. Prompts are sent to an external API, so do not submit confidential information. Disable Flask debug mode before production deployment and protect API credentials.
