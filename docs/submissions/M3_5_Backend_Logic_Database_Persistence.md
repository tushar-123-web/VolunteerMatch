# M3.5 — Develop Backend Logic, Database Connectivity and Data Persistence

**Project:** VolunteerMatch AI  
**Milestone:** M3. Vibe Coding & AI-Assisted Application Development  
**Backend Entry:** `server/server.js` (local) & `server/index.js` (Vercel serverless)  

---

## 1. Objective
Build the Express.js REST API gateway, Mongoose ODM schemas, MongoDB Atlas connectivity with connection caching, and automated seed pipeline for persistent multi-role data.

## 2. Database Connectivity (`server/config/db.js`)
- Supports **MongoDB Atlas** via `process.env.MONGODB_URI` with cached Mongoose connection (`readyState === 1` and shared `connectionPromise`) to avoid reconnecting on warm serverless invocations.
- Sets `bufferCommands: false` and `serverSelectionTimeoutMS: 8000` for fast, explicit failure reporting in serverless environments.
- Falls back to embedded **`mongodb-memory-server`** exclusively during local development (skipped on Vercel where `process.env.VERCEL` is set, and moved to `devDependencies` in `server/package.json` so production installs stay lean).

## 3. Persistent MongoDB Collections (13 Mongoose Models in `server/models/`)
| # | Model File | Purpose |
|---|---|---|
| 1 | `User.js` | Auth accounts (`name`, `email` unique, hashed `password`, `role`, `status`) |
| 2 | `VolunteerProfile.js` | Skills, interests, experience, availability slots, location, preferred modes, bio |
| 3 | `Organization.js` | NGO profile, category, verification flag (`isVerified`, `verifiedAt`), owner ref |
| 4 | `Opportunity.js` | Campaign details, required/optional skills, schedule slots, capacity, enrolled count |
| 5 | `Application.js` | Volunteer applications linked to opportunity & user, status workflow |
| 6 | `Match.js` | Cached compatibility scores, 7-factor breakdown, skill gaps, recommendation feedback |
| 7 | `Schedule.js` | Assigned shifts with date, `startTime`, `endTime`, conflict flags |
| 8 | `Task.js` | Opportunity tasks assigned to volunteers with status & priority |
| 9 | `ParticipationRecord.js` | Completed volunteering records and verified hours |
| 10 | `Feedback.js` | Ratings, comments, sentiment classification, extracted keywords |
| 11 | `Notification.js` | User notifications with read/unread state |
| 12 | `AIInteractionLog.js` | Logs of AI prompts, responses, providers, and latencies |
| 13 | `RecommendationAuditLog.js` | Fairness & transparency audit trail (weights, scores, engine version, bias check) |

## 4. Security & Password Persistence (`server/models/User.js`)
- `password` uses `select: false` so queries never leak password hashes by default.
- Pre-save Mongoose hook hashes passwords with `bcryptjs` (`genSalt(10)`).
- Instance method `comparePassword()` validates credentials during login.

## 5. Modular Express API Architecture (14 Route/Controller Pairs)
Mounted in `server/server.js`:
`/api/auth`, `/api/volunteers`, `/api/organizations`, `/api/opportunities`, `/api/applications`, `/api/matches`, `/api/match-intelligence`, `/api/schedules`, `/api/tasks`, `/api/participation`, `/api/feedback`, `/api/notifications`, `/api/admin`, and `/api/ai`.

## 6. Automated Seeding (`server/scripts/seed.js`)
- On startup (locally in `server/server.js` and on first cold request in `server/index.js`), if `User.countDocuments() === 0`, the seeder populates realistic demo accounts (Admin, 3 NGOs, Volunteers), 5 active opportunities, sample applications, feedback, and recommendation audit logs.
- **Live Verification:** Confirmed on production MongoDB Atlas via `GET https://volunteer-match-ai-hazel.vercel.app/api/opportunities` returning `200 OK` with all 5 seeded opportunities.
