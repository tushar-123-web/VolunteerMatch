# M3.4 — Implement Core Application Features and Functionalities

**Project:** VolunteerMatch AI  
**Milestone:** M3. Vibe Coding & AI-Assisted Application Development  
**Live App:** https://volunteer-match-ai-hazel.vercel.app  

---

## 1. Objective
Implement the core end-to-end functional capabilities for Volunteers, NGOs, and Platform Administrators, backed by real MongoDB persistence and deterministic Python matching.

## 2. Role-Based Feature Implementation

### A. Authentication & Role-Based Access (`authController.js`, `AuthContext.jsx`, `App.jsx`)
- Registration and login with bcrypt password hashing and 7-day signed JWT tokens.
- Persistent authentication via `GET /api/auth/me` and Axios request interceptor attaching `Authorization: Bearer <token>`.
- `ProtectedRoute` wrapper enforcing role boundaries (`['volunteer', 'admin']`, `['ngo', 'admin']`, `['admin']`).
- One-click demo accounts on the Login page for rapid evaluation.

### B. Volunteer Core Workflows
- **Profile & Skills Management:** Update bio, skills with proficiency levels (`beginner`, `intermediate`, `advanced`), interests, availability slots, location, and preferred working modes (`on-site`, `remote`, `hybrid`).
- **AI Bio Enhancement:** `POST /api/volunteers/enhance-bio` transforms basic notes into a polished volunteer bio.
- **Opportunity Discovery & Match Scores:** `GET /api/matches/recommendations/opportunities` ranks active opportunities using the Python engine with full 7-parameter score breakdown and skill gap lists.
- **Applications:** Apply to opportunities (`POST /api/applications`) and track status transitions (`pending`, `shortlisted`, `approved`, `rejected`).
- **Schedules & Tasks:** View assigned shifts, track tasks, update completion status, and record civic participation history.

### C. NGO / Organization Core Workflows
- **Organization Profile & Opportunity CRUD:** Create, update, list, and delete volunteering opportunities (`opportunityRoutes.js`) with required/optional skills, capacity, working mode, and schedule slots.
- **AI Candidate Finder:** `GET /api/matches/recommendations/volunteers/:opportunityId` ranks volunteers against a specific opportunity.
- **Applicant Review:** Approve, shortlist, or reject applications (`PUT /api/applications/:id/status`), automatically syncing enrollment counts and triggering notifications.
- **AI Opportunity Drafting:** `POST /api/ai/draft-opportunity` drafts professional campaign descriptions.

### D. Deterministic Python Matching Engine (`ai-service/app/algorithms/matching_engine.py`)
Calculates a transparent `0–100` compatibility score without allowing the LLM to invent numbers:
| Parameter | Default Weight | Logic |
|---|---|---|
| Skills compatibility | 30% | Normalized set intersection, fuzzy partial matches, proficiency multipliers (`0.8 / 1.0 / 1.2`) |
| Interest compatibility | 20% | Domain category matching & keyword alignment |
| Availability compatibility | 15% | Day-of-week and time-slot overlap ratio |
| Experience compatibility | 10% | Years served vs required experience tier |
| Location compatibility | 10% | Remote = 100%, same city = 100%, same state = partial |
| Working mode compatibility | 10% | Preferred mode containment |
| Preferences compatibility | 5% | Profile completeness alignment |

Also returns **separate recommendation confidence**, **matched / partially matched / missing mandatory skills**, and a **structured explanation**.

## 3. Verification
- All 4 Python unit tests pass via `pytest` (`test_perfect_match`, `test_missing_mandatory_skills`, `test_remote_location_scoring`, `test_ranking_opportunities`).
- Seeded live database verified on Vercel (`GET /api/opportunities` returns 5 active opportunities across 3 NGOs).
