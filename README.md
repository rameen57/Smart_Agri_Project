# Smart Agri Project

Flask web application for agriculture-focused assistance. It combines a chatbot, a retrieval knowledge base, entity extraction, a machine-learning crop-crisis risk model, a multi-agent risk simulation, and optional Gemini-generated answers.

## Repository contents

```
app.py                       # Flask app: dashboard (/), POST /chatbot, GET/POST /mas
smart_assistant.py           # Main assistant logic used by /chatbot
multi_agent_system.py        # Multi-agent risk workflow used by /mas
llm_agri_api.py              # Optional Gemini client (GEMINI_API_KEY)
rag_engine.py                # Retrieval over agri_knowledge.txt
agri_knowledge.txt           # Agriculture knowledge text
ner_engine.py                # Agriculture entity extraction
sql_analytics.py             # Analytics queries over the included CSV files
train_agri_crisis_model.py   # Trains and saves the crisis risk model
*.pkl                        # Trained model and encoder artifacts
*.csv, *.json, *.jsonl       # Sample data, analytics tables and reports
requirements.txt             # Python dependencies
Procfile                     # Gunicorn entry point for deployment (web: gunicorn app:app)
```

## Requirements

- Python 3.10 or newer
- Visual Studio Code (Python extension recommended)
- A Gemini API key for the LLM-powered answers (`GEMINI_API_KEY`)

## How to run in VS Code

1. Clone and open the project:

   ```bash
   git clone https://github.com/rameen57/Smart_Agri_Project.git
   cd Smart_Agri_Project
   code .
   ```

2. Open the integrated terminal (**Terminal > New Terminal**) and run:

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .\.venv\Scripts\Activate.ps1
   # macOS/Linux:
   # source .venv/bin/activate
   python -m pip install -r requirements.txt
   ```

   If PowerShell blocks the activation script, run `.venv\Scripts\activate` in Command Prompt instead, or run the commands with `.venv\Scripts\python.exe` directly.

3. Set the Gemini API key in the **same terminal** before starting the app:

   ```powershell
   # Windows PowerShell
   $env:GEMINI_API_KEY="your_key_here"
   ```

   ```bash
   # macOS/Linux
   export GEMINI_API_KEY="your_key_here"
   ```

4. Start the app:

   ```bash
   python app.py
   ```

5. Open <http://127.0.0.1:5000> in your browser.

## Notes

- The app reads the key from the `GEMINI_API_KEY` environment variable. It does not load a `.env` file automatically, so set the variable in the terminal (or in the VS Code launch environment) before running `app.py`.
- Without `GEMINI_API_KEY`, the app still starts, but LLM answers return: `Gemini API key not found. Please set GEMINI_API_KEY first.`
- `app.py` uses `app.run(debug=True)`, which serves on port `5000` by default. If port `5000` is already in use, change the port in the last line of `app.py`.
- The LLM model is set to `gemini-2.5-flash` in `llm_agri_api.py`.
- `Procfile` deployment uses `gunicorn app:app`; `gunicorn` is already listed in `requirements.txt`.
