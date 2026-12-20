# M3.3 — Develop Frontend Components and User Interface

**Project:** VolunteerMatch AI  
**Milestone:** M3. Vibe Coding & AI-Assisted Application Development  
**Live Frontend:** https://volunteer-match-ai-hazel.vercel.app  
**Source Directory:** `client/src/`  

---

## 1. Objective
Design and build a cohesive, responsive, SaaS-style React 19 user interface with reusable components, role-aware layouts, data visualizations, and accessible blue-and-white visual hierarchy.

## 2. Design System & Styling (`client/src/index.css`)
- **Typography:** Plus Jakarta Sans (headings) and Inter (body) loaded from Google Fonts.
- **Palette & Tokens:** CSS custom properties for primary blue accents, neutral light-gray surfaces, semantic status badges (`badge-blue`, `badge-green`, `badge-yellow`, `badge-red`, `badge-purple`), rounded cards, and subtle elevation shadows.
- **Reusable Primitives:** `.card`, `.btn`, `.btn-primary`, `.btn-secondary`, `.btn-sm`, `.input`, `.badge`, and responsive CSS grids.

## 3. Shared Layouts & Reusable Components
| Component / Layout | File | Responsibility |
|---|---|---|
| Public Shell | `client/src/layouts/RootLayout.jsx` | Public navbar + outlet + footer |
| Dashboard Shell | `client/src/layouts/DashboardLayout.jsx` | Top bar + role-aware collapsible sidebar + main view |
| Top Navigation | `client/src/components/Navbar.jsx` | Brand, navigation links, auth actions |
| Role Sidebar | `client/src/components/Sidebar.jsx` | Dynamic links for `volunteer`, `ngo`, and `admin` roles |
| Footer | `client/src/components/Footer.jsx` | Platform links and attribution |
| Match Report Modal | `client/src/components/MatchDetailModal.jsx` | Detailed 7-factor score breakdown, skill gap lists, confidence, and AI explanation |

## 4. Complete Page Inventory (26 Pages)
### Public Pages (8)
- `LandingPage.jsx`, `AboutPage.jsx`, `HowItWorksPage.jsx`, `BrowseOpportunitiesPage.jsx`, `NgoDirectoryPage.jsx`, `LoginPage.jsx`, `RegisterPage.jsx`, `MatchIntelligenceDashboard.jsx` (`/match-intelligence`)

### Volunteer Portal (8)
- `VolunteerDashboard.jsx`, `VolunteerOpportunities.jsx`, `VolunteerApplications.jsx`, `VolunteerSchedules.jsx`, `VolunteerTasks.jsx`, `VolunteerHistory.jsx`, `VolunteerProfile.jsx`, `VolunteerAssistant.jsx`

### NGO Portal (6)
- `NgoDashboard.jsx`, `NgoOpportunities.jsx`, `NgoApplications.jsx`, `NgoCandidates.jsx`, `NgoSchedulesTasks.jsx`, `NgoAssistant.jsx`

### Admin Portal (4)
- `AdminDashboard.jsx`, `AdminNgos.jsx`, `AdminUsers.jsx`, `AdminAuditLogs.jsx`

## 5. Interactive Visualizations
- Built with **Recharts** (`ResponsiveContainer`, bar charts, radar charts, and distribution views) and **Lucide React** icons.
- **Match Intelligence Dashboard** visualizes compatibility score distributions, category-wise matching performance, parameter breakdowns, and multi-volunteer comparisons directly from live API data.

## 6. Build Verification
`npm run build` inside `client/` (Vite v6.4.6):
- **2,109 modules transformed** with **0 errors**
- `dist/index.html` (`0.97 kB` | gzip `0.55 kB`)
- `dist/assets/index-BAHmT6Hw.css` (`5.26 kB` | gzip `1.65 kB`)
- `dist/assets/index-DVLIVufQ.js` (`959.14 kB` | gzip `260.01 kB`)
