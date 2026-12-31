# Browser‑Job‑Agent – Setup Guide

## 1. Clone the repository
```bash
git clone https://github.com/Koushikkookatla/browser-job-agent.git
cd browser-job-agent
```

## 2. Create a virtual environment (recommended)
```bash
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install --upgrade pip
```

## 3. Install Python dependencies
```bash
pip install -r requirements.txt
```
*For now you can install the basics:*
```bash
pip install fastapi uvicorn python-dotenv sqlalchemy
playwright install
```

## 4. Download the offline LLM model
The agent uses a GGUF model that runs completely locally.

1. **Create the `models/` folder** (if it doesn’t exist).  
2. **Download a model** (example: Llama 2 7B‑Chat GGUF).  
   - Visit the [GGUF model repo](https://huggingface.co/tomorrowio/Llama-2-7B-Chat-GGUF) and download `llama-2-7b-chat.Q4_K_M.gguf`.  
   - Place it inside `models/`.  
3. **Verify the checksum** (optional but recommended).  
   ```bash
   sha256sum models/llama-2-7b-chat.Q4_K_M.gguf
   ```

## 5. Environment configuration
Copy the example env file and fill in your values:
```bash
cp .env.example .env
```
Edit `.env`:
```text
# .env example
OPENAI_API_KEY=               # leave blank if you only use the local model
LOCAL_MODEL_PATH=models/llama-2-7b-chat.Q4_K_M.gguf
SQLITE_DB_PATH=data/jobs.db
```

## 6. Initialise the SQLite database
```bash
mkdir -p data
python - <<'PY'
from src.backend.app import create_app
app = create_app()
# The FastAPI start‑up will create the DB if it does not exist.
PY
```
(Or simply run the app once; the first request will trigger `create_all()` in the SQLAlchemy model.)

## 7. Run the backend
```bash
uvicorn src.backend.app:app --reload
```
The API will be available at **http://127.0.0.1:8000**.

## 8. Start the front‑end
```bash
cd src/frontend
npm install          # or yarn install
npm run dev          # Vite dev server, usually http://localhost:5173
```

## 9. First‑run flow
1. Open the app in your browser.  
2. You’ll see a **professional modal** prompting you to:
   - **Enter an API key** (if you plan to use an online LLM), **or**
   - **Select “Local model”** and point to the GGUF file you downloaded.  
3. Choose a **resume folder** (the UI will let you pick a directory on your system).  
4. Click **“Init DB”** – the app creates `data/jobs.db` if it isn’t there.  
5. You’re now ready to search jobs, upload a resume, and view matches.

## 10. Optional: Customise & Extend
- Add more job boards in `src/backend/scrapers/`.  
- Adjust the colour palette in `src/frontend/tailwind.config.js` (cyan/magenta gradients, sparkle accent).  
- Extend the matching prompt in `src/backend/prompt.py` for finer control over the offline LLM.

---

**That’s it!** You now have a fully runnable local job‑search agent with an iOS‑style UI, offline LLM matching, and a SQLite database that stays entirely on your machine.
