# M4.2 — Implement APIs and External Service Integrations

**Project:** VolunteerMatch AI  
**Milestone:** M4. Application Integration & Feature Enhancement  
**Live API Catalog:** https://volunteer-match-ai-hazel.vercel.app/api/docs  
**API Spec File:** `docs/api-documentation.md`  

---

## 1. Objective
Expose a structured, documented REST API across all domain modules and integrate external/internal services (Python FastAPI matching microservice, Google Gemini / OpenAI LLMs, and MongoDB Atlas) securely behind environment variables.

## 2. REST API Modules (14 Route Groups, Verified Live at `/api/docs`)
| Prefix | Key Endpoints |
|---|---|
| `/api/auth` | `POST /register`, `POST /login`, `GET /me` |
| `/api/volunteers` | `GET /me`, `PUT /me`, `POST /enhance-bio`, `GET /dashboard-stats` |
| `/api/organizations` | `GET /`, `GET /:id`, `GET /me`, `PUT /me`, `GET /dashboard-stats` |
| `/api/opportunities` | `GET /`, `GET /:id`, `POST /`, `PUT /:id`, `DELETE /:id`, `GET /my-opportunities` |
| `/api/applications` | `POST /`, `GET /my-applications`, `GET /organization`, `PUT /:id/status` |
| `/api/matches` | `GET /recommendations/opportunities`, `GET /recommendations/volunteers/:opportunityId`, `POST /calculate` |
| `/api/match-intelligence` | `GET /overview`, `GET /analytics`, `POST /compare`, `POST /feedback` |
| `/api/schedules` | `GET /volunteer`, `GET /organization`, `POST /` (conflict detection), `PUT /:id/status` |
| `/api/tasks` | `GET /volunteer`, `GET /opportunity/:opportunityId`, `POST /`, `PUT /:id/status` |
| `/api/participation` | `POST /`, `GET /my-history` |
| `/api/feedback` | `POST /`, `GET /opportunity/:opportunityId` |
| `/api/notifications` | `GET /`, `PUT /:id/read`, `PUT /read-all` |
| `/api/admin` | `GET /stats`, `GET /users`, `PUT /users/:id/status`, `GET /ngos`, `PUT /ngos/:id/verify`, `GET /audit-logs` |
| `/api/ai` | `GET /status`, `POST /chat`, `POST /draft-opportunity` |

Health & metadata endpoints: `GET /api/health`, `GET /api/matching-health`, `GET /api/docs`.

## 3. Internal Microservice Integration: Python FastAPI (`ai-service/`)
- **Endpoints (`ai-service/app/api/matching_router.py`):**
  - `GET /health`
  - `POST /matching/calculate`
  - `POST /matching/recommend/opportunities`
  - `POST /matching/recommend/volunteers`
  - `GET /matching/weights/default`
  - `GET /matching/explain/{match_id}`
- **Node.js Client (`server/services/pythonMatchingClient.js`):**
  - Reads `process.env.PYTHON_SERVICE_URL` lazily at request time so Vercel's runtime service binding URL is always used.
  - Formats Mongoose documents into Pydantic-compatible payloads and handles microservice timeouts with a deterministic fallback.
- **Interactive OpenAPI/Swagger UI (local):** `http://localhost:8000/docs`, `/redoc`, `/openapi.json`.

## 4. Generative AI Provider Integration (`server/services/aiService.js`)
- Modular cascade controlled by environment variables (`AI_PROVIDER`, `AI_MODEL`, `GEMINI_API_KEY`, `OPENAI_API_KEY`):
  1. **Primary:** Google Gemini REST API (`generativelanguage.googleapis.com/v1beta/models/${model}:generateContent`).
  2. **Secondary:** OpenAI Chat Completions API (`api.openai.com/v1/chat/completions`, default `gpt-4o-mini`).
  3. **Fallback:** Explainable local heuristic/rule-based NLP responder when no API key is configured or an external call fails.
- Every prompt/response pair, provider name, and latency is recorded in `AIInteractionLog`.
- Verified live on Vercel: `aiLiveLLMConfigured: true`.
- API keys are never exposed in `client/` code.

## 5. External Database Integration: MongoDB Atlas
- Connected over `mongodb+srv://` via `MONGODB_URI` stored in Vercel Environment Variables.
- Resolved Atlas IP-whitelist connectivity for serverless dynamic IPs via Network Access rule `0.0.0.0/0` (verified live with `200 OK` on `/api/opportunities`).
