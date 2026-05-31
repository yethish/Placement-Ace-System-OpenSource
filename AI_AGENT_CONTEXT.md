# 🐬 AI Agent Context: Placement Ace — Complete System Primer

> **Read this file first.** This document is the authoritative, single-source-of-truth context file for any AI agent (Jules, Antigravity, Copilot, etc.) working on Placement Ace. It provides everything needed to understand, extend, and reason about the codebase **without access to the source files themselves**.

---

## 1. What Is Placement Ace?

**Placement Ace** is a production-grade, AI-powered career preparation platform. Its core purpose: given a user's target company (e.g., "Google") and job role (e.g., "SDE"), it automatically:
1. Researches 12+ authoritative sources in parallel.
2. Extracts technical and behavioral preparation topics.
3. Generates a customized week-by-week study plan with curated YouTube videos.
4. Provides an integrated coding practice arena with AI evaluation.
5. Generates MCQ quizzes, resume analysis, and interview experience guides.

It is **live in production** and serves real students preparing for placements and job interviews.

---

## 2. Repository Map

This documentation repo (`Placement-Ace-System-OpenSource`) is the **public-facing architecture reference only**. It does NOT contain source code. The full system has two deployed codebases:

| Service | Technology | Role |
| :--- | :--- | :--- |
| **Placement Ace (Main App)** | Next.js 15 (App Router), TypeScript | User-facing web app, AI orchestration |
| **Placement Ace Faculty Service** | Express.js, TypeScript | REST API microservice for institutional use |

### Main App Source Layout (`src/`)
```
src/
├── ai/
│   ├── genkit.ts              ← Core AI engine: Azure OpenAI + Gemini model wrappers
│   ├── prompts.ts             ← All prompt templates (centralized)
│   └── flows/
│       ├── research-topic.ts           ← Source Discovery + Topic Extraction agents
│       ├── get-preparation-summary.ts  ← Company Info, Interview Questions, Atomic Decomp.
│       ├── generate-preparation-plan.ts← Final plan + YouTube suggestions
│       ├── evaluate-code.ts            ← Code evaluation (Codex model)
│       ├── get-coding-questions.ts     ← CSV fetch + AI fallback for coding questions
│       ├── get-technical-mcqs.ts       ← MCQ generation (Section 1: Technical)
│       ├── get-scenario-mcqs.ts        ← MCQ generation (Section 2: Scenario)
│       ├── get-resume-feedback.ts      ← PDF resume + JD matching
│       ├── get-interview-experiences.ts← STAR-method interview Q&A generation
│       ├── validate-role.ts            ← AI role plausibility check
│       ├── validate-company.ts         ← Company name validation
│       ├── refine-custom-question.ts   ← User-submitted custom question cleanup
│       ├── get-single-coding-question.ts← On-demand single question generation
│       └── extract-text-from-pdf.ts    ← PDF text extraction
├── app/
│   ├── actions.ts             ← ALL server actions (the main backend hub, ~1000 lines)
│   ├── page.tsx               ← Main dashboard page (~1000 lines, orchestrates pipeline)
│   ├── api/
│   │   ├── faculty-chat/route.ts    ← SSE route: Faculty AI chatbot
│   │   └── session-sync/route.ts   ← SSE route: Cross-device auth sync
│   ├── login/, signup/, forgot-password/, finish-login/
│   ├── practice/, mcq-quiz/, resume-feedback/, experiences/
│   ├── faculty/               ← Faculty chat interface
│   └── student/               ← Student academic hub
├── components/
│   ├── practice-arena.tsx         ← Coding IDE with AI evaluation
│   ├── custom-practice-arena.tsx  ← User-defined question IDE
│   ├── preparation-plan.tsx       ← Weekly plan renderer
│   ├── preparation-summary.tsx    ← Dashboard research summary
│   ├── mcq-quiz.tsx               ← MCQ quiz engine
│   └── ui/                        ← Shadcn UI primitives
├── hooks/
│   ├── use-dashboard-store.ts     ← Zustand: main dashboard state
│   ├── use-question-store.ts      ← Zustand: coding question list + solved state
│   └── use-quiz-store.ts          ← Zustand: MCQ session state
└── lib/
    ├── firebase/
    │   ├── client.ts          ← Firebase client SDK (Auth, Firestore)
    │   └── admin-config.ts    ← Firebase Admin SDK initializer (lazy singleton)
    ├── db/
    │   └── company-cache.ts   ← Firestore read/write helpers for CompanyCache & PlanCache
    ├── companies.json         ← Curated list of ~470 supported companies (autocomplete source)
    ├── error-codes.ts         ← ACE error code mapping + getFormattedError()
    └── user-types.ts          ← TypeScript types for UserData Firestore shape
```

### Faculty Service Source Layout (`src/`)
```
src/
├── app.ts                 ← Express app setup (CORS, routes, error handler)
├── index.ts               ← Server entry point
├── routes/
│   ├── auth.routes.ts         ← Faculty auth endpoints
│   ├── assessment.routes.ts   ← CRUD for assessments
│   ├── study-plan.routes.ts   ← Study plan generation & assignment
│   └── student.routes.ts      ← Student tracking & progress
├── controllers/           ← Business logic per route
├── services/              ← Firestore access, AI generation calls
├── dtos/                  ← Zod-validated input/output types
├── middlewares/           ← Auth verification, rate limiting
├── config/
│   └── swagger.config.ts  ← Auto-generated API docs at /docs
└── scripts/               ← One-off data migration scripts
```

---

## 3. Tech Stack — Quick Reference

| Layer | Technology | Notes |
| :--- | :--- | :--- |
| Framework | Next.js 15 (App Router) | Uses Server Actions, not API routes for most logic |
| AI Framework | Firebase Genkit | Wraps Azure OpenAI with typed Zod schemas |
| Primary AI | Azure OpenAI | GPT-4 class for plan gen; Nano for extraction; Codex for code eval |
| Secondary AI | Google Gemini | Fallback / used in some specific flows |
| Database | Firebase Firestore | NoSQL, document-based, serverless |
| Auth | Firebase Auth | Email/password + custom token (cross-device) |
| State Mgmt | Zustand | Persistent middleware for dashboard, question, quiz stores |
| Styling | Tailwind CSS + Shadcn UI | Component library built on Radix UI |
| Faculty API | Express.js + TypeScript | Separate deployed microservice |
| Deployment | Netlify (main) / Firebase Hosting | Serverless functions |

---

## 4. Core Architectural Patterns — What Every Agent Must Know

### 4.1 Server Actions Are the Backend
There are NO traditional REST API routes for the core application logic. Everything goes through **Next.js Server Actions** in `src/app/actions.ts`. When you see `fetchCodingQuestions(...)` or `getSummaryAction(...)`, those ARE the "API calls" — they run server-side and are called directly from React components or hooks.

The only true API routes are:
- `POST /api/v1/chat/faculty-chat` — SSE streaming for faculty AI chatbot
- `GET /api/session-sync?sessionId=...` — SSE stream for cross-device login

### 4.2 The Two-Phase Research Pipeline (Critical Pattern)
This is the most important architecture decision in the app. **Never collapse it back into a single server action.**

```
Phase 1 (getSummaryAction) — runs on server, must finish in < 5s
  ↓
  Check CompanyCache in Firestore
  ↓ Cache Hit → return full data immediately (< 1s)
  ↓ Cache Miss → return { pendingResearch: true }

Phase 2 (runPipeline) — orchestrated by the FRONTEND (page.tsx useEffect)
  ↓
  [Parallel]
  discoverSourcesAction()       → finds 12+ URLs (4s)
  ↓
  [Parallel via Promise.all]
  extractTopicsAction()         → 2 batches of 6 URLs each (5-8s)
  getCompanyInfoAction()        → runs SIMULTANEOUSLY with extraction (2-3s)
  ↓
  Merge results → update Zustand store → re-render dashboard
  ↓
  saveCompanyResearchToCacheAction() → persist to Firestore for future users
```

**Why this works**: Serverless functions have a 10-60s execution limit. Phase 2 is client-orchestrated so each individual step is a small, fast server action call. The browser acts as the workflow orchestrator.

### 4.3 Cache-First, Always
Every expensive AI operation checks a cache before running:
- `CompanyCache` (Firestore): keyed by `company:role` — stores topics, sources, company info
- `PlanCache` (Firestore): keyed by `company:role:weeks` — stores the final Markdown plan
- `validationCache` (in-memory Map): keyed by `company:role` — prevents duplicate role validations in one request

Cache TTL is 7 days. The system also stores a `company:company` document for company-wide facts (CEO, HQ), enabling partial cache hits when a different role for the same company is requested.

### 4.4 Genkit Flows Are Typed AI Functions
Every AI capability is wrapped in a `ai.defineFlow(...)` call with explicit Zod input/output schemas. This guarantees:
- Type-safe responses parsed from LLM output
- Automatic JSON extraction from Markdown-wrapped responses
- Consistent error propagation

Example mental model:
```typescript
// This is the pattern across ALL ai/flows/*.ts files:
const myFlow = ai.defineFlow({ inputSchema: ..., outputSchema: ... }, async (input) => {
  const { output } = await ai.generate({ model: azureOpenAIModel, prompt: ..., output: { schema: ... } });
  return output;
});
```

### 4.5 Model Selection Strategy
Do NOT use the wrong model for a task — it's both expensive and incorrect:

| Task | Use | Reason |
| :--- | :--- | :--- |
| Preparation plan generation | `azureOpenAIModel` (GPT-4 class) | Long context, creative structuring |
| Source discovery + topic extraction | `azureOpenAIModel` (GPT Nano class) | Fast + cheap for summarization |
| Code evaluation | `gptCodexModel` (Codex) | Specialized for code syntax/logic |
| Resume analysis | Nano model | Fast PDF text matching |
| MCQ generation | Nano model | Structured JSON, small output |
| Role validation | Any fast model | Single boolean + suggestions |

### 4.6 Error Handling: ACE Code System
All user-visible errors go through `getFormattedError()` in `src/lib/error-codes.ts`. This function:
1. Inspects the thrown error type/status code.
2. Returns a user-friendly string + an `ACE-XXX-000` code.
3. **Never exposes internal stack traces or API messages to the UI.**

| Code | Meaning |
| :--- | :--- |
| `ACE-AI-429` | Rate limit / resource exhausted |
| `ACE-AI-5XX` | AI provider server error |
| `ACE-PDF-001` | PDF parsing failure |
| `ACE-AUTH-001` | Firebase auth failure |
| `ACE-DB-001` | Firestore read/write failure |
| `ACE-ENV-001` | Missing environment variable |

---

## 5. Data Models — Firestore Schema

### `User` (Collection, doc ID = user email)
```typescript
{
  Name: string,
  Email: string,
  Login: string[],              // Array of "YYYY-MM-DD" login dates
  companyName: string,          // Current target company
  jobrole: string,              // Current target role
  ProblemType: { Easy: number, Medium: number, Hard: number },
  TopicStatus: Record<string, number>,  // e.g., { "ARRAYS": 3 }
  ProblemsSolved: string[],     // Problem titles
  SavedProblems: string[],      // Bookmarked problem titles
  CompletedAssessments: string[]
}
```

### `CompanyCache` (Collection, doc ID = `"company:role"` lowercase)
```typescript
{
  companyName: string,
  jobrole: string,
  companyInfo: { ceo: string, hq: string, mission: string, news: string[] },
  researchTopics: {
    technical_topics: Array<{ topic: string, description: string }>,
    behavioral_topics: Array<{ topic: string, description: string }>
  },
  sources: string[],            // URLs used for research
  interviewQuestions: any[],
  atomicPlan: any[],            // Pre-decomposed study units
  expiresAt: Timestamp          // TTL: 7 days from creation
}
```

### `PlanCache` (Collection, doc ID = `"company:role:Nw"`)
```typescript
{
  preparationPlan: string,       // Full Markdown study plan
  youtubeSuggestions: Array<{ topic: string, title: string, channel: string, videoId: string }>,
  expiresAt: Timestamp
}
```

### `LoginSessions` (Collection, doc ID = UUID)
```typescript
{
  email: string,
  status: "pending" | "completed" | "rejected",
  customToken: string | null,    // Populated when status = "completed"
  expiresAt: Timestamp
}
```

---

## 6. Key Server Actions Reference

All in `src/app/actions.ts`:

| Function | Purpose | Notes |
| :--- | :--- | :--- |
| `getSummaryAction(formData)` | Phase 1: validate + cache check | Returns `pendingResearch: true` on miss |
| `discoverSourcesAction(company, role)` | Find 12+ URLs for a company/role | Called by Phase 2 pipeline |
| `extractTopicsAction(company, role, sources, email)` | Parallel batch topic extraction | Splits sources into 2 batches |
| `getCompanyInfoAction(company, role, sources)` | Extract company facts | Runs parallel to extraction |
| `saveCompanyResearchToCacheAction(...)` | Persist research to Firestore | Called at end of Phase 2 |
| `getPreparationPlan(formData)` | Generate weekly Markdown plan | Checks PlanCache first |
| `fetchCodingQuestions(company, role, offset, limit)` | Load questions from CSV or AI | GitHub CSV with AI fallback |
| `getCodeFeedback(formData)` | Evaluate submitted code | Uses Codex model |
| `getResumeFeedbackAction(formData)` | PDF resume + JD analysis | Extracts PDF text first |
| `fetchSection1(company, role, topic)` | Technical MCQs | Section 1 of quiz |
| `fetchSection2(company, role, topic)` | Scenario-based MCQs | Section 2 of quiz |
| `fetchInterviewExperiences(company, role, topics)` | STAR-method Q&A | Uses research sources |
| `signUpWithPassword(formData)` | Create Firebase Auth user + Firestore doc | Sets initial User document |
| `resetPassword(formData)` | Send password reset email | Client-side Firebase SDK |
| `updateUserSolvedStats(email, title, category, topics)` | Record solved problem | Uses FieldValue.increment |
| `updateSavedProblems(email, title, action)` | Bookmark/unbookmark problem | Uses arrayUnion/arrayRemove |
| `fetchFunctionSignature(question, lang)` | Generate code template | Called when user selects language |
| `fetchRefinedCustomQuestion(question, input, output)` | Clean up user-submitted questions | Used in custom practice arena |
| `fetchSingleCodingQuestion(title)` | Get full question detail on demand | AI generates if not in CSV |

---

## 7. Environment Variables (Mock Reference)

The following variable **names** describe the category of secrets needed. The actual values are deployment secrets and are never committed.

```env
# AI Services
GEMINI_CORE_API_KEY=           # Google Gemini API key
AZURE_COGNITIVE_API_KEY=       # Azure OpenAI API key
AZURE_COGNITIVE_ENDPOINT=      # Azure cognitive services endpoint URL
AZURE_DEPLOYMENT_PLAN_GENERATION=  # Deployment name for plan/research model (GPT-4 class)
AZURE_DEPLOYMENT_CODE_EVALUATOR=   # Deployment name for Codex model
AZURE_DEPLOYMENT_NANO=         # Deployment name for lightweight extraction model
AZURE_API_VERSION=             # e.g., "2025-01-01-preview"
CODEX_API_VERSION=             # Separate API version for Codex responses endpoint

# YouTube
YOUTUBE_DATA_API_KEY=          # Google YouTube Data API v3 key

# Firebase Admin (Server-side)
FIREBASE_PROJECT_ID=
FIREBASE_CLIENT_EMAIL=         # Service account email
FIREBASE_PRIVATE_KEY=          # Service account RSA private key (multi-line)

# Firebase Client (Public, NEXT_PUBLIC_ prefix)
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=

# Routing
NEXT_PUBLIC_BASE_URL=                 # e.g., https://placementace.app
NEXT_PUBLIC_FACULTY_API_GATEWAY=      # URL of the Faculty REST API microservice

# External Data
GITHUB_QUESTIONS_DATABASE_URL=        # Base URL of the CSV question repository

# Feature Config
QUIZ_API_LIMIT=20             # Number of MCQs to generate per quiz session
CACHE_TTL_DAYS=7              # Default cache expiry in days
```

---

## 8. Common Patterns & Gotchas for AI Agents

### ✅ DO: Use `Promise.all` for independent AI calls
The entire system is built around this pattern. Never await sequential calls that can run in parallel.
```typescript
// Correct
const [companyInfo, questions] = await Promise.all([
  getCompanyInfoAction(company, role, sources),
  fetchInterviewExperiences(company, role, topics)
]);
```

### ✅ DO: Validate with Zod before any Server Action logic
Every Server Action parses its `formData` through a Zod schema using `.safeParse()`. If validation fails, return `{ error: "..." }` immediately.

### ✅ DO: Use `initAdminApp()` before any Firebase Admin call
The Admin SDK uses a lazy-initialized singleton. Always `await initAdminApp()` at the start of server-side Firestore/Auth operations.

### ❌ DON'T: Expose raw API error messages to the UI
Always route errors through `handleApiError(e)` which calls `getFormattedError()`. Raw Azure/Firebase error messages contain internal details.

### ❌ DON'T: Run long AI chains in a single Server Action
The 10-60s serverless timeout is a hard limit. Any chain exceeding ~8s should be split into multiple small actions orchestrated by the frontend.

### ❌ DON'T: Use the Codex model for non-code tasks
`gptCodexModel` uses the `/openai/responses` endpoint (not `/chat/completions`). It's only suitable for code generation and evaluation. Using it for text tasks will produce incorrect results or errors.

### ❌ DON'T: Write directly to CompanyCache without checking TTL
Always respect the 7-day TTL. The cache system uses `expiresAt` Timestamp field. Old records should be invalidated, not silently overwritten with stale data.

### ✅ DO: Add `isCached: true` flag to cached responses
When returning from cache, include `isCached: true` in the response object. The frontend uses this to display a "Cached results" indicator and skip redundant re-fetches.

---

## 9. Faculty Service — API Surface Summary

The Faculty Service is a standalone Express.js API deployed separately. The main app communicates with it via `NEXT_PUBLIC_FACULTY_API_GATEWAY`.

### Authentication Pattern
- Faculty authenticate via `/api/v1/auth/faculty/login` → receives a JWT
- JWT is sent as `Authorization: Bearer <token>` on all subsequent requests
- The service verifies the JWT using Firebase Admin SDK (validates against Firebase Auth)

### Core Route Groups
```
POST /api/v1/auth/faculty/login           → Authenticate faculty
POST /api/v1/auth/faculty/register        → Register new faculty

POST /api/v1/faculty/assessments/create   → Create AI or manual assessment
GET  /api/v1/faculty/assessments/:id      → Get assessment + submissions
POST /api/v1/faculty/assessments/:id/grade → Trigger grading

POST /api/v1/faculty/study-plans/generate → AI-generate a study plan
POST /api/v1/faculty/study-plans/assign   → Push plan to cohort

GET  /api/v1/faculty/cohorts/:id/analytics     → Aggregate performance data
GET  /api/v1/faculty/students/:email/progress  → Individual student progress

GET  /api/health                          → Health check
GET  /docs                                → Swagger UI (auto-generated)
```

### Multi-Tenant Data Model
The service manages **three separate Firestore databases** (projects):
- `PRIMARY_DB_PROJECT_ID` → Main user data (mirrors the main app's Firestore)
- `FACULTY_DB_PROJECT_ID` → Faculty-specific data (assessments, study plans)
- `ASSIGNMENTS_DB_PROJECT_ID` → Assignment hub data

Data is partitioned by `institutionID → departmentID → cohortID` hierarchy.

---

## 10. Local Development Setup

For agents generating code or contributors setting up the project locally:

### Main App (`Placement_Ace/`)
```bash
# Requires Node.js 20+
npm install
npm run dev        # Starts Next.js dev server on http://localhost:3000
npm run build      # Production build
npm run lint       # ESLint check
```
Create a `.env.local` file at the project root using the variable names in Section 7 above.

### Faculty Service (`Placement-Ace Faculty service/`)
```bash
npm install
npm run dev        # Starts Express server on http://localhost:8080
npm run build      # Compiles TypeScript to dist/
```

### TypeScript & Code Conventions
- **Path alias**: `@/` maps to `src/` in both projects — always use `@/` for imports, never relative `../../`.
- **Strict mode**: `tsconfig.json` uses `strict: true` — no implicit `any`, no unchecked nulls.
- **Linting**: ESLint with Next.js recommended rules. Run `npm run lint` before submitting changes.
- **Formatting**: Prettier with default settings (2-space indent, single quotes).
- **Zod**: All Server Action inputs must be validated with `.safeParse()` — never trust raw `formData` directly.

---

## 11. What This Repo Does NOT Contain

To keep production credentials and proprietary logic safe, the following are **intentionally excluded** from this documentation repo:

- ❌ Actual source code files (`.ts`, `.tsx`, `.js`)
- ❌ Real API keys, Firebase service account JSON, or private keys
- ❌ Exact production deployment URLs or hostnames
- ❌ Internal prompt engineering templates (in `src/ai/prompts.ts`)
- ❌ Database Firestore Security Rules
- ❌ CI/CD pipeline configuration
- ❌ Proprietary question bank CSVs

If you are an AI agent contributing to this project, work from the architectural patterns described above and use mock/placeholder values for any environment-specific configuration.

---

## 12. Document Index

| Document | What It Covers |
| :--- | :--- |
| [README.md](./README.md) | Entry point: system overview, mock env, engineering problems solved |
| [AI_AGENT_CONTEXT.md](./AI_AGENT_CONTEXT.md) | **This file** — complete system primer for AI agents |
| [SYSTEM_ARCHITECTURE.md](./Placement-Ace/SYSTEM_ARCHITECTURE.md) | High-level architecture diagrams + cache strategy + request lifecycle |
| [TECHNICAL_OVERVIEW.md](./Placement-Ace/TECHNICAL_OVERVIEW.md) | Agentic pipeline stages, phase-shifting, key technologies |
| [ARCHITECTURE.md](./Placement-Ace/ARCHITECTURE.md) | Workflow graph: UI → Server Actions → AI agents (with Mermaid) |
| [AI_AGENT_ARCHITECTURE.md](./Placement-Ace/AI_AGENT_ARCHITECTURE.md) | Agent personas, model strategy, fallbacks, memory propagation |
| [CODE_WORKFLOW.md](./Placement-Ace/CODE_WORKFLOW.md) | Sequence diagrams for auth, research pipeline, plan gen, code eval |
| [FEATURE_MAPPING.md](./Placement-Ace/FEATURE_MAPPING.md) | Feature → file → service → DB dependency map |
| [CACHING_AND_RESEARCH_FLOW.md](./Placement-Ace/CACHING_AND_RESEARCH_FLOW.md) | Detailed two-phase cache + execution flow |
| [PIPELINE_OPTIMIZATION.md](./Placement-Ace/PIPELINE_OPTIMIZATION.md) | Before/after perf numbers, SAP case study, parallelism solutions |
| [DATABASE_SCHEMA.md](./Placement-Ace/DATABASE_SCHEMA.md) | Firestore collection schemas + ER diagram |
| [ERROR_MAPPING.md](./Placement-Ace/ERROR_MAPPING.md) | ACE error code table (ACE-AI-429, ACE-DB-001, etc.) |
| [RATE_LIMITER_PLANS.md](./Placement-Ace/RATE_LIMITER_PLANS.md) | Rate limiting architecture (strategy, targets, implementation) |
| [INFRASTRUCTURE_AND_SCALABILITY.md](./Placement-Ace/INFRASTRUCTURE_AND_SCALABILITY.md) | Hosting constraints, scaling observations, cost analysis |
| [SUBSCRIPTION_STRATEGY.md](./Placement-Ace/SUBSCRIPTION_STRATEGY.md) | Monetization tiers, feature gating, future premium ideas |
| [password_less_auth.md](./Placement-Ace/password_less_auth.md) | Cross-device SSE login flow — custom token + Firestore sync |
| [FACULTY_SERVICES_DESIGN.md](./Placement-Ace%20Faculty%20Service/FACULTY_SERVICES_DESIGN.md) | Faculty service architecture, subscriptions, multi-tenant model, mock APIs |
| [community-contributions/README.md](./community-contributions/README.md) | How to submit questions via PR |
| [community-contributions/template_question.md](./community-contributions/template_question.md) | Template for question + solution submissions |

---

*This file is maintained by the Placement Ace open-source maintainers. If you update an architectural pattern, update this file too.*

---

> *Last updated: May 31, 2026 at 01:10 PM  �  Updated by: Yethish PV*