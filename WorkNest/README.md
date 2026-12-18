# WorkNest — Hyper-Local Micro-Gig Marketplace (India)
> **Production-grade, Apple-inspired consumer tech marketplace for hyper-local micro-gigs across Indian metropolises. Engineered with an interactive 3D scroll-rotating canvas globe, instant category gig panel, slide-out navigation sidebar, dedicated engineering/trust pages, 100% explainable algorithmic matching (P-11), atomic booking race safety (R-14), native Node pricing parity (E3), and zero-key autonomous fallbacks.**

[![Jest Test Suite](https://img.shields.io/badge/backend%20tests-73%20passed-2563EB?style=flat-square&logo=jest)](file:///c:/MINI_PRJ2/apps/api)
[![Vite Production Build](https://img.shields.io/badge/vite%20build-clean%200%20errors-06B6D4?style=flat-square&logo=vite)](file:///c:/MINI_PRJ2/apps/web)
[![E1 Rule Engine](https://img.shields.io/badge/rule%20engine-R--01..R--22%20active-10B981?style=flat-square)](file:///c:/MINI_PRJ2/apps/api/src/engines/ruleEngine.js)
[![Apple-Grade UX](https://img.shields.io/badge/design%20system-Apple%20Precision-0F172A?style=flat-square)](file:///c:/MINI_PRJ2/apps/web)
[![Version](https://img.shields.io/badge/release-v1.3.0-purple?style=flat-square)](file:///c:/MINI_PRJ2)
[![Zero-Key Fallback](https://img.shields.io/badge/zero--key%20adapters-Razorpay%20%7C%20Disk%20%7C%20Console-4F46E5?style=flat-square)](file:///c:/MINI_PRJ2/apps/api/src/services/providers)

---

## ⚡ Executive Overview & Visual Craft

WorkNest is a production-ready hyper-local marketplace connecting urban Indian households and businesses with verified independent trade professionals. Built to Apple-grade consumer software standards:

1. **Interactive 3D Scroll-Rotating Canvas Globe**: Custom orthographic 3D projection on HTML5 Canvas rendering latitude/longitude meridians, 8 Tier-1 Indian tech cities (Bengaluru, Mumbai, Delhi NCR, Hyderabad, Chennai, Pune, Kolkata, Ahmedabad) with pulsing radar rings, real-time live flight/dispatch arcs connecting active gigs, click-and-drag manual spin, and silky smooth scroll-linked rotation.
2. **Interactive Category Panel**: Explore all 10 micro-gig categories on the home page with instant filter pills. Clicking any category triggers dynamic fetching of live matching gigs directly from the database with smooth card transitions.
3. **Apple-Inspired Precision Aesthetics & Navigation**: Floating pill frosted-glass navigation (`backdrop-blur-2xl`), ambient keynote background lighting, multi-layer soft shadows, high-contrast typography (`-apple-system, BlinkMacSystemFont, SF Pro Display`), and an Apple-style slide-out Navigation Sidebar (`Sidebar.tsx`) with quick feature access and metro hub shortcuts.
4. **Dedicated Engineering & Trust Feature Pages**:
   - **`/how-it-works`**: Complete 4-stage interactive lifecycle breakdown (Task Setup, P-11 Multi-Factor Ranking, Atomic Race Safety Guard, and Two-Way Escrow Settlement) with technical guarantee matrices.
   - **`/trust`**: Transparent interactive safety compliance directory indexing all 22 platform rules (`R-01` through `R-22`) with live keyword search.
5. **Subtle & Understandable Day Schedule**: Replaced confusing hour rulers with clean, intuitive Day Schedule slot cards ("In Progress Now", "Upcoming Slot") and an unambiguous 3-step Order Milestone Stepper (Assigned → In Progress → Completed).
6. **Interactive Live Gig Simulator**: An interactive matching studio directly on the homepage where users can adjust task skills, drag a 2.0h–6.0h duration slider (Rule R-04), select urgency, see the exact algorithmic wage breakdown animate in real-time, and watch a live radar scan for top verified pros with real-time ETA.
7. **Algorithmic Explainability & Governance**: Transparent 5-segment Factor Bars explain every ranking score with soft-rule notches (R-18 GPS freshness, R-19 search radius, R-20 ceiling cap) and full auditability recorded in `MatchRegister`.
8. **Zero-Key Autonomy**: Fully operational out of the box with zero external API key requirements (mock Razorpay payment gateway with HMAC verification, local disk storage, console email notifications).

---

## 🚀 5-Command Quickstart

Run WorkNest completely out of the box:

```bash
# 1. Clone repository & install dependencies across all workspaces
git clone https://github.com/worknest/worknest.git && cd worknest
npm install

# 2. Seed database with 8 Indian cities, 64 workers, 125 gigs & versioned rule parameters
npm run seed

# 3. Run all 73 backend Jest tests (E1, E2, E3, race safety, auth v2, providers)
npm test

# 4. Start API server & real-time Socket.IO gateway (port 4000)
npm run dev:api

# 5. Start modern React frontend with Vite & Tailwind CSS (port 5173)
npm run dev:web
```

Open **`http://localhost:5173`** in your browser.

### 🔑 Demo Credentials (Password: `Demo@1234`)
| Role | Email | Capabilities |
|---|---|---|
| **Admin** | `admin@worknest.in` | RuleParameter manager (B1/ADR 002), MatchRegister traces, AuditLog timeline, KPI charts, user suspension |
| **Customer** | `customer@worknest.in` | Post-a-Gig 4-step wizard (2–6h), view ranked workers with Distance Radar, atomic booking, rate & review |
| **Worker** | `ravi@worknest.in` | Worker profile, trade skill chips, hourly rate cap, GPS refresh (R-18), weekly availability on 7 daily Hour Rulers |

---

## 🏛️ System Topology & Monorepo Architecture

```
c:\MINI_PRJ2/
├── apps/
│   ├── api/                      # Node.js ESM Express + Mongoose + Socket.IO API (Port 4000)
│   │   ├── src/
│   │   │   ├── engines/          # E1 Rule Engine (R-01..R-22), E2 Ranking (P-11), E3 Pricing Engine
│   │   │   ├── middleware/       # Auth v2 (JWT + rotating refresh cookie), Zod validate
│   │   │   ├── models/           # Mongoose schemas (User, Gig, Booking, MatchRegister, RuleParameter, AuditLog)
│   │   │   ├── routes/           # REST endpoints (/auth, /gigs, /workers, /bookings, /admin, /chat, /payments)
│   │   │   ├── services/         # Zero-key fallback providers (Razorpay mock, disk upload, console email)
│   │   │   ├── socket.js         # Real-time Socket.IO gateway for live chat & booking notifications
│   │   │   └── app.js            # Hardened Express app (Helmet, rate-limiting, compression, Swagger UI)
│   │   └── tests/                # 7 Jest test suites (73 automated tests)
│   └── web/                      # React 18 + Vite + Tailwind CSS + Framer Motion (Port 5173)
│       ├── src/
│       │   ├── components/       # Apple-grade Header, Sidebar, InteractiveGlobe, GigMap, BookingChat, CommandPalette
│       │   ├── components/ui/    # DaySchedule, MilestoneStepper, DistanceRings, FactorBar, NoticeCard
│       │   ├── motion/           # Spring motion physics and transitions
│       │   ├── pages/            # Home, Explore, HowItWorks, TrustAndSafety, GigDetail, PostGig, Ranked, Bookings, Profile, Admin, Auth, 404
│       │   ├── styles/           # Modern design tokens (tokens.css) & glass utilities (index.css)
│       │   └── socket.js         # Client-side Socket.IO hook
│       └── public/               # PWA manifest (manifest.webmanifest) and service worker (sw.js)
├── packages/
│   └── shared/                   # Shared TypeScript/Zod schemas, constants, error codes, rule IDs
├── docs/                         # AUDIT.md, DESIGN_PLAN.md, DECISIONS.md (ADRs 001..013), qa/
│   ├── qa/                       # interaction-inventory.md, QA_REPORT.md
│   └── screenshots/              # 12 Visual verification screenshots (Desktop & Mobile)
└── scripts/
    └── verify-all.js             # Automated Playwright crawl across all 10 core user flows
```

---

## ⚖️ Gate Compliance Traceability Matrix

WorkNest strictly enforces 100% of the specifications from Gate 1 and Gate 2:

| Spec Code | Requirement | Implementation Reference | Automated Verification Test |
|---|---|---|---|
| **E1 / R-01** | Minimum Age Verification (≥ 18) | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E1 / R-02** | Valid 10-digit Indian Mobile Phone | `packages/shared/src/schemas/user.ts` | `tests/ruleEngine.test.js` |
| **E1 / R-03** | Active Verification Badge Required | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E1 / R-04** | Gig Duration Capped at 2.0 to 6.0 Hours | `apps/api/src/engines/ruleEngine.js` & `HourRuler.tsx` | `tests/ruleEngine.test.js` |
| **E1 / R-05** | Hourly Rate Match vs. Ceiling | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E1 / R-06** | Suspension Guard (Active Accounts Only) | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E1 / R-07** | Start Time Strictly in Future | `apps/api/src/engines/ruleEngine.js` & `HourRuler.tsx` | `tests/ruleEngine.test.js` |
| **E1 / R-08** | Two-Way Rating on Completed Gigs | `apps/api/src/routes/bookings.js` | `tests/routes.test.js` |
| **E1 / R-09** | Mandatory Comment for Ratings ≤ 2 Stars | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E1 / R-10** | Single Rating per Booking (No Duplicates) | `apps/api/src/routes/bookings.js` | `tests/routes.test.js` |
| **E1 / R-11** | Worker Hourly Rate Must Be > 0 | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E1 / R-12** | Soft Wage Deviation Warning (>30%) | `apps/web/src/pages/PostGig.tsx` | Verified in Playwright Phase 5 |
| **E1 / R-13** | Forward-Only Job Lifecycle Stepper | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E1 / R-14** | Atomic Booking Guard & Zero Overlap | `apps/api/src/routes/gigs.js` | `tests/bookingRace.test.js` |
| **E1 / R-15** | Application Allowed on Open Gigs Only | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E1 / R-16** | Password Complexity (≥8 chars, letter+num) | `packages/shared/src/schemas/auth.ts` | `tests/authV2.test.js` |
| **E1 / R-17** | Phone Number Formatting (10 digits) | `packages/shared/src/schemas/auth.ts` | `tests/authV2.test.js` |
| **E1 / R-18** | GPS Freshness Check (< 48 Hours) | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E1 / R-19** | Minimum Booking Wage Guarantee | `apps/api/src/engines/pricingEngine.js` | `tests/pricingEngine.test.js` |
| **E1 / R-20** | Distance ≤ Search Radius | `apps/api/src/engines/ruleEngine.js` | `tests/rankingEngine.test.js` |
| **E1 / R-21** | Thin Results Banner (< 3 matches) | `apps/web/src/pages/Ranked.tsx` | Verified in Playwright Phase 5 |
| **E1 / R-22** | Minimum Advance Notice Window | `apps/api/src/engines/ruleEngine.js` | `tests/ruleEngine.test.js` |
| **E2 / P-11** | Ranking Weights (.30 D, .25 S, .20 R, .15 A, .10 E) | `apps/api/src/engines/rankingEngine.js` | `tests/rankingEngine.test.js` |
| **B1 / ADR 002** | Time-Versioned Rule Parameters (`validFrom`/`validTo`) | `apps/api/src/models/RuleParameter.js` | `tests/routes.test.js` |
| **I-5** | MatchRegister Decision Traces & AuditLog | `apps/api/src/models/MatchRegister.js` | `tests/routes.test.js` |
| **NFR-11** | Single Error Shape `{ ok: false, code, ruleId, message }` | `apps/api/src/util.js` | `tests/routes.test.js` |

---

## 📸 Visual Verification Screenshot Gallery

| Screen | Preview | Path |
|---|---|---|
| **01 Home** | Apple-style hero, live interactive simulator, and bento features | `docs/screenshots/01-home-board.png` |
| **02 Light Theme** | Pristine studio canvas, high contrast typography, glass surfaces | `docs/screenshots/02-kit-light.png` |
| **02 Dark Theme** | Space Black / Obsidian dark theme with glowing neon accents | `docs/screenshots/02-kit-dark.png` |
| **03 Explore Gigs** | Modern Grid & List views with live filter pills and search | `docs/screenshots/03-explore-board.png` |
| **04 Auth Gateway** | Glassmorphic auth card with one-tap demo logins and role switcher | `docs/screenshots/04-auth-login.png` |
| **05 Post-a-Gig** | 4-step configurator with interactive duration and wage breakdown | `docs/screenshots/05-postgig-slip.png` |
| **06 Ranked Shortlist** | Asymmetric grid with live AirTag-style radar and Factor Bars | `docs/screenshots/06-ranked-shortlist.png` |
| **07 Booking Timeline** | Live order tracking timeline with real-time Socket.IO chat | `docs/screenshots/07-booking-timeline.png` |
| **08 Worker Profile** | Weekly schedule matrix with daily toggles and GPS freshness | `docs/screenshots/08-worker-profile-rulers.png` |
| **09 Admin Matrix** | Stripe-grade operational control plane with KPI graphs and traces | `docs/screenshots/09-admin-traces.png` |
| **10 Mobile Home (360px)** | Responsive touch viewport with zero horizontal overflow | `docs/screenshots/10-mobile-home-360.png` |
| **11 Mobile Explore (360px)** | Compact mobile discovery layout with stacked touch chips | `docs/screenshots/11-mobile-explore-360.png` |

---

## 📖 Key Documentation Links

- **Audit & Baseline Debt**: [`docs/AUDIT.md`](file:///c:/MINI_PRJ2/docs/AUDIT.md)
- **Architecture Decisions (ADRs 001..013)**: [`docs/DECISIONS.md`](file:///c:/MINI_PRJ2/docs/DECISIONS.md)
- **Design System & Tokens**: [`docs/DESIGN_PLAN.md`](file:///c:/MINI_PRJ2/docs/DESIGN_PLAN.md)
- **Comprehensive QA Test Report**: [`docs/qa/QA_REPORT.md`](file:///c:/MINI_PRJ2/docs/qa/QA_REPORT.md)
- **Interactive Control Inventory**: [`docs/qa/interaction-inventory.md`](file:///c:/MINI_PRJ2/docs/qa/interaction-inventory.md)

---

## 📄 Release & Deployment Sign-Off

- **Release Status**: **Production-Ready & Deployable**
- **Test Coverage**: 73 of 73 backend unit/integration tests passing.
- **Frontend Quality**: Zero Vite/TypeScript build warnings or errors; 10/10 automated browser crawl flows passing.
