# M3.1 — Set Up Development Environment and AI Coding Tools

**Project:** VolunteerMatch AI  
**Milestone:** M3. Vibe Coding & AI-Assisted Application Development  
**Repository:** https://github.com/guptadhruv1901/VolunteerMatchAI  
**Live App:** https://volunteer-match-ai-hazel.vercel.app  

---

## 1. Objective
Configure a reproducible, multi-runtime development environment (Node.js/Express, React/Vite, Python/FastAPI, MongoDB) along with version control, containerization configs, and AI-assisted development tools ("Vibe Coding").

## 2. Runtimes & Core Tooling Configured
| Layer | Tool / Runtime | Configuration File |
|---|---|---|
| Frontend | React 19 + Vite 6 + Axios + Recharts + Framer Motion + Lucide React | `client/package.json`, `client/vite.config.js` |
| Backend API | Node.js (v24.x local) + Express 4 + Mongoose 8 + JWT + bcryptjs + Socket.io | `server/package.json`, `server/server.js` |
| AI Matching Service | Python 3 + FastAPI + Uvicorn + Pydantic 2 + Requests | `ai-service/requirements.txt`, `ai-service/requirements-ml.txt` |
| Database | MongoDB Atlas (production) + `mongodb-memory-server` (zero-config local fallback) | `server/config/db.js` |
| Version Control | Git + GitHub (`origin` & `skillwallet` remotes, `.gitignore`) | `.gitignore` |
| Containerization | Docker Compose + per-service Dockerfiles | `docker-compose.yml`, `ai-service/Dockerfile` |
| Cloud Deployment | Vercel Services (`frontend`, `api`, `matching`) via Vercel CLI & MCP | `vercel.json`, `.vercelignore` |

## 3. AI Coding & Review Tools Used
- **Google Antigravity (Agentic Coding IDE):** Used for requirements synthesis, modular scaffolding, multi-service architecture generation, debugging, Vercel deployment setup, and automated verification.
- **CodeRabbit Plugin:** Integrated for structured code review workflows prior to commits.
- **Google Gemini API (`gemini-1.5-flash`):** Integrated as the runtime Generative AI provider via `GEMINI_API_KEY` (with OpenAI fallback and deterministic local heuristic fallback).

## 4. Environment Configuration & Secrets Hygiene
- Secrets are stored exclusively in environment variables (never hardcoded in frontend code or committed to Git):
  - `PORT`, `NODE_ENV`, `JWT_SECRET`, `MONGODB_URI`, `PYTHON_SERVICE_URL`, `AI_PROVIDER`, `AI_MODEL`, `GEMINI_API_KEY`, `OPENAI_API_KEY`
- `.gitignore` excludes `node_modules/`, `.env`, `.env.*`, `__pycache__/`, `.pytest_cache/`, `client/dist/`, and `.vercel/`.
- Verified via `git ls-files` that zero `.env` or `.vercel/` files are tracked in Git.

## 5. Local Startup Commands
```powershell
# Terminal 1 — Python FastAPI Matching Engine (Port 8000)
cd ai-service
pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

# Terminal 2 — Node.js Express Backend (Port 5000)
cd server
npm install
node server.js

# Terminal 3 — React + Vite Frontend (Port 3000)
cd client
npm install
npm run dev
```

Or using Docker Compose:
```bash
docker-compose up --build
```

## 6. Verification Evidence
- All three services start cleanly locally and are deployed live on Vercel (`dpl_3H3esgjuvVkaMEAwm7mAg9YEXziz`, state: `READY`).
- Client production build succeeds with zero errors (`vite v6.4.6`, 2,109 modules transformed).
- Python unit tests pass 4/4 via `pytest`.
