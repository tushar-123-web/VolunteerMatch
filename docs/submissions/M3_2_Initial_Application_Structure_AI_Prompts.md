# M3.2 — Generate Initial Application Structure Using AI Prompts

**Project:** VolunteerMatch AI  
**Milestone:** M3. Vibe Coding & AI-Assisted Application Development  
**Repository:** https://github.com/guptadhruv1901/VolunteerMatchAI  

---

## 1. Objective
Use structured, specification-driven AI prompts to generate a clean, modular monorepo separating the React frontend, Express REST API gateway, Python FastAPI matching microservice, and academic/technical documentation.

## 2. Prompt-Driven Architecture Generation Strategy
Rather than generating monolithic single-file code, prompts were decomposed into explicit architectural constraints:
1. **Master Specification Prompt:** Defined 3 user roles (Volunteer, NGO, Admin), 13 MongoDB collections, explainable 7-factor weighted matching weights (`30/20/15/10/10/10/5`), AI Match Intelligence Dashboard requirements, and Bloom's Taxonomy objectives.
2. **Service Separation Constraint:** Enforced that deterministic compatibility scores are calculated strictly in Python (`ai-service/`) rather than invented by an LLM, while Node.js (`server/`) orchestrates persistence, authentication, and LLM explanations.
3. **Incremental Module Prompts:** Scaffolded module-by-module (`ai-service` → `server` → `client` → `docs` → `deployment`), reviewing and committing each verified milestone.

## 3. Generated Monorepo Structure
```text
volunteer-match-ai/
├── ai-service/                        # Python FastAPI Matching Microservice
│   ├── app/
│   │   ├── main.py                    # FastAPI app & /health endpoint
│   │   ├── api/matching_router.py     # /matching/* endpoints
│   │   ├── algorithms/matching_engine.py  # Deterministic weighted scorer
│   │   └── schemas/matching_schemas.py    # Pydantic request/response models
│   ├── tests/test_matching.py         # Pytest unit tests
│   ├── Dockerfile
│   ├── requirements.txt               # Runtime dependencies
│   └── requirements-ml.txt            # Optional ML/test dependencies
├── server/                            # Node.js / Express REST API Gateway
│   ├── config/db.js                   # Mongoose + local memory fallback
│   ├── controllers/                   # 14 domain controllers
│   ├── middleware/                    # auth.js (JWT + RBAC), errorHandler.js
│   ├── models/                        # 13 Mongoose schemas
│   ├── routes/                        # 14 modular Express routers
│   ├── scripts/seed.js                # Realistic demo data seeder
│   ├── services/                      # aiService, pythonMatchingClient, conflictDetectionService
│   ├── index.js                       # Vercel serverless entrypoint
│   └── server.js                      # Local HTTP server entrypoint
├── client/                            # React 19 + Vite SPA
│   ├── src/
│   │   ├── components/                # Navbar, Sidebar, Footer, MatchDetailModal
│   │   ├── context/AuthContext.jsx    # Persistent auth state & role helpers
│   │   ├── layouts/                   # RootLayout, DashboardLayout
│   │   ├── pages/                     # Public, Volunteer, NGO, Admin & Match Intelligence pages
│   │   ├── services/api.js            # Axios instance with JWT interceptors
│   │   ├── App.jsx                    # Role-protected React Router routes
│   │   └── index.css                  # Design system CSS variables & utilities
│   └── vite.config.js                 # Dev proxy (/api -> localhost:5000)
├── docs/                              # Requirements, Architecture, DB, API, AI, Testing, Deployment
├── vercel.json                        # Vercel Services config (Vite + Express + FastAPI)
└── docker-compose.yml                 # Local multi-container orchestration
```

## 4. Commit History Reflecting Structured Scaffolding
| Commit | Milestone Output |
|---|---|
| `88528b5` | `feat(ai-service): implement deterministic weighted Python matching engine and architecture documentation` |
| `0b0774d` | `feat(server): build complete Express REST API, Mongoose schemas, match intelligence, and seed pipelines` |
| `773f961` | `feat(client): complete responsive React 19 frontend with Match Intelligence Dashboard and role portals` |
| `457120f` | `docs: add comprehensive academic documentation, Bloom's taxonomy mapping, Docker configs, and demonstration guide` |
| `1444529` | `fix(admin): implement missing pages and routes for NGO Verification Queue, User Management, and AI Fairness Audit Logs` |
| `964575b` | `chore(deploy): configure Vercel Services (Vite, Express, FastAPI binding)` |

## 5. Outcome
The generated structure cleanly isolates responsibilities across three deployable services, making each layer independently testable, readable, and maintainable.
