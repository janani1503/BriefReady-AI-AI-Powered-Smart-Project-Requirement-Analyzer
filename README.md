# BriefReady AI — Project Clarity Workspace

BriefReady AI turns an unstructured client request into a structured requirements view: confirmed details, unclear wording, missing information, client questions, an editable project brief and a deliverables checklist.

## What is included

- Requirement analysis with AI when `OPENAI_API_KEY` is configured; otherwise a local rule-based fallback is used.
- Confirmed, unclear and missing requirement classification.
- Generated clarification questions and proposed deliverables.
- Editable Markdown brief and checklist with backend save support.
- Recent analysis history (SQLite).
- Requirement readiness indicator, calculated as `confirmed / (confirmed + unclear + missing) × 100`. This is a simple coverage indicator, not a guarantee of project quality.
- Guided improvement workshop with six interactive steps: outcomes, users, workflows, scope boundaries, constraints and acceptance criteria.
- Project-domain selector and print-to-PDF workflow.
- API health indicator and clearer failure messages.

## Architecture

- **Frontend:** React 18 + Vite + lucide-react.
- **Backend:** Python FastAPI + Pydantic.
- **Persistence:** SQLite (`BRIEFREADY_DB` can point to a persistent disk path).
- **AI integration:** OpenAI-compatible Chat Completions endpoint using `OPENAI_BASE_URL`, `OPENAI_MODEL` and `OPENAI_API_KEY`.

## Run locally (Windows / macOS / Linux)

### 1. Backend

```bash
cd backend
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # Windows: copy .env.example .env
uvicorn main:app --reload --port 8000
```

The API health endpoint is `http://localhost:8000/api/health`.

### 2. Frontend (new terminal)

```bash
cd frontend
npm install
```

Create `frontend/.env` with:

```env
VITE_API_URL=http://localhost:8000
```

Then run:

```bash
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Environment variables

Backend (`backend/.env`):

```env
OPENAI_API_KEY=
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o-mini
BRIEFREADY_DB=./briefready.db
```

Frontend (`frontend/.env`):

```env
VITE_API_URL=http://localhost:8000
```

Never commit `.env` files or API keys. `VITE_API_URL` is public frontend configuration and must contain only the API base URL, never secrets.

## Deployment notes

- **Render backend:** set the start command to `uvicorn main:app --host 0.0.0.0 --port $PORT` with `backend` as the root directory (or adjust paths if deploying from repository root). Add `OPENAI_API_KEY` only if using the hosted AI provider. For persistent history, attach a Render persistent disk and set `BRIEFREADY_DB` to a database file path on that disk, for example `/var/data/briefready.db`.
- **Vercel frontend:** set `VITE_API_URL` to the deployed backend URL, e.g. `https://briefready-ai-backend.onrender.com`, then redeploy. Vite environment variables are read at build time.
- Configure CORS to the exact production frontend origin before production hardening if the app is opened to untrusted origins. Current API CORS is permissive for this student demo.

## Reliability / manual test checklist

1. Empty or fewer-than-10-character request is rejected by the frontend/backend validation.
2. A normal request returns a result and populates all analysis sections.
3. A vague request generates unclear items and clarification questions.
4. Missing backend displays an API-offline state and an actionable analysis error.
5. Repeated analyses can be opened from recent history.
6. Edit the brief, save, refresh and reopen the analysis to verify persistence on the configured database.
7. Tick checklist items, save and reopen to verify progress.
8. Use the guided workshop, add prompts, incorporate actual client answers, and analyse again.
9. Use the browser print dialog to save the current brief view as PDF.
10. Check the layout at desktop and mobile widths.

## Important limitations

- Local fallback analysis is heuristic, not a trained domain-specific model.
- Domain selection currently guides the interactive workshop; it does not claim a separate trained model for each industry.
- Browser PDF export uses the browser's print-to-PDF feature.
- SQLite persistence on Render requires a persistent disk; without one, ephemeral instance storage may be lost.
- The readiness score is a transparent count ratio, not an externally validated quality metric.

## API endpoints

- `GET /api/health`
- `POST /api/analyze`
- `GET /api/history`
- `GET /api/history/{analysis_id}`
- `PUT /api/history/{analysis_id}`
- `DELETE /api/history/{analysis_id}`
