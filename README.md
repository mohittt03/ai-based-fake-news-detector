# AI Fake News Detector — React + FastAPI + ML + MongoDB

## Project structure
- `frontend/`: React + Vite user interface
- `backend/`: FastAPI, TF-IDF + Logistic Regression model, URL extraction, optional MongoDB statistics
- `backend/data/news.csv`: tiny starter dataset (for demo only)

## Run on Windows
### 1. Start backend
Open VS Code terminal:
```powershell
cd backend
py -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
uvicorn app.main:app --reload
```
If PowerShell blocks activation, run:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\venv\Scripts\Activate.ps1
```
Keep this terminal open. API docs: http://127.0.0.1:8000/docs

### 2. Start frontend (open a SECOND terminal)
```powershell
cd frontend
npm install
npm run dev
```
Open the localhost URL Vite prints (normally http://localhost:5173).

### 3. Optional MongoDB
Install and start MongoDB Community Server locally, or create an Atlas database.
Copy `backend/.env.example` to `backend/.env` and set `MONGO_URI`.
Restart backend. Admin Dashboard then displays stored prediction totals.

## Train with a real dataset
Replace `backend/data/news.csv` with a labelled CSV containing exactly these columns:
- `text`: news article text
- `label`: `REAL` or `FAKE`

Use a sufficiently large, balanced, representative dataset with permission to use it. Then call POST `http://127.0.0.1:8000/admin/retrain` using Swagger docs. Evaluate on a separate held-out test set before trusting results.

## Important limitations
The included 12-row dataset is a wiring/demo dataset, not an accurate fact-checker. Hindi/Mixed selection is currently recorded as language metadata; the starter model is trained on English samples. To support Hindi properly, train/test on labelled Hindi and code-mixed data or add a multilingual transformer. URL extraction may fail on paywalled, JavaScript-rendered, or blocked pages. Model confidence is not the probability that a claim is true.
