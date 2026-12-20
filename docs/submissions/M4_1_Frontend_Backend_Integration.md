# M4.1 — Integrate Frontend, Backend and Application Components

**Project:** VolunteerMatch AI  
**Milestone:** M4. Application Integration & Feature Enhancement  
**Live Deployment:** https://volunteer-match-ai-hazel.vercel.app  

---

## 1. Objective
Connect the React 19 frontend, Express.js REST API gateway, MongoDB Atlas database, and Python FastAPI matching engine into a single unified, end-to-end working deployment locally and in production.

## 2. Integration Architecture
```text
Browser (React 19 SPA)
   │  relative HTTP (/api/*) + JWT Bearer token
   ▼
Vercel Top-Level Route Table (vercel.json)
   ├── /api/(.*) ──► Express API Service (server/index.js)
   │                     ├──► MongoDB Atlas (Mongoose ODM, cached connection)
   │                     ├──► Private Python FastAPI Service (service binding: PYTHON_SERVICE_URL)
   │                     └──► Google Gemini / OpenAI API (env-configured, with heuristic fallback)
   └── /(.*)    ──► Vite Static Frontend Service (client/dist + SPA /index.html catch-all)
```

## 3. Local Development Integration
- `client/vite.config.js` proxies `/api` requests to `http://localhost:5000`.
- `client/src/services/api.js` uses relative `baseURL: '/api'`, so the exact same frontend code works locally (via Vite proxy) and on Vercel (via top-level rewrites) with zero hardcoded hostnames.
- Axios request interceptor attaches `localStorage.getItem('vmai_token')` as `Authorization: Bearer <token>`.
- Axios response interceptor clears stale credentials on `401` and redirects to `/login` when not already on `/login` or `/register`.

## 4. Production Integration via Vercel Services (`vercel.json`)
- **`frontend` (`client/`):** Built with Vite, includes service-scoped rewrite `/(.*) -> /index.html` so deep links (e.g. `/admin/audit-logs`, `/match-intelligence`) resolve cleanly instead of returning 404.
- **`api` (`server/`):** CommonJS Express serverless wrapper (`server/index.js`) with `installCommand: "npm install --omit=dev"`, bound privately to `matching` via `PYTHON_SERVICE_URL`.
- **`matching` (`ai-service/`):** FastAPI ASGI app (`app.main:app`) with **no public top-level rewrite** — reachable privately only from `api` through the service binding.

## 5. Integration Defect Fixed During QA
- **Admin Sidebar Route Redirection Bug (Commit `1444529`):**
  - *Symptom:* Clicking **NGO Verification Queue**, **User Management**, and **AI Fairness Audit Logs** redirected to `/`.
  - *Root cause:* `client/src/App.jsx` only registered `/admin/dashboard` inside the `/admin` `<ProtectedRoute>`, so `/admin/ngos`, `/admin/users`, and `/admin/audit-logs` fell through to `<Route path="*" element={<Navigate to="/" replace />} />`.
  - *Fix:* Implemented `AdminNgos.jsx`, `AdminUsers.jsx`, and `AdminAuditLogs.jsx`, added `PUT /api/admin/users/:id/status` in `adminController.js` & `adminRoutes.js`, and registered all three child routes under `/admin`.

## 6. Live Production Verification Evidence
| URL | HTTP Status | Observed Response |
|---|---|---|
| `/` | `200 OK` | Vite React SPA loaded cleanly |
| `/admin/audit-logs` | `200 OK` | Deep-link SPA rewrite verified |
| `/api/health` | `200 OK` | `{"status":"healthy","database":"configured","pythonMatchingConfigured":true,"aiLiveLLMConfigured":true}` |
| `/api/matching-health` | `200 OK` | `{"online":true,"data":{"status":"healthy","engine":"Python Deterministic Weighted Scorer"}}` |
| `/api/opportunities` | `200 OK` | Returns 5 seeded opportunities directly from MongoDB Atlas |
