# Code Workflow: Placement Ace

## Overview
This document outlines the core execution flows of the Placement Ace platform, from authentication to AI-driven preparation workflows.

## 1. Authentication & Session Sync
Placement Ace uses a unique decoupled authentication flow that allows users to authorize a session from one device (e.g., mobile) to another (e.g., desktop/kiosk).

```mermaid
sequenceDiagram
    participant Kiosk as Initiating Device
    participant SSE as Next.js SSE Route
    participant DB as Firestore
    participant User as Authorizing Device (User)
    participant Auth as Firebase Auth Admin

    Kiosk->>SA: createLoginSessionAction(sessionId, email)
    SA->>DB: Set status: 'pending' in LoginSessions
    Kiosk->>SSE: GET /api/session-sync?sessionId=...
    User->>SA: completeRemoteLoginAction(sessionId, email)
    SA->>Auth: Verify User & Generate Custom Token
    SA->>DB: Update status: 'completed', token: [token]
    DB-->>SSE: onSnapshot Trigger
    SSE-->>Kiosk: Push data: { status: 'completed', token: ... }
    Kiosk->>Kiosk: signInWithCustomToken(token)
```

## 2. Asynchronous Research Pipeline
The dashboard research process is split into two phases to handle long AI latencies without timing out the server.

### Phase 1: Initiation
- **Trigger**: User updates target company/role.
- **Action**: `getSummaryAction` checks the `CompanyCache`.
- **Result**: If miss, returns `pendingResearch: true` to the frontend.

### Phase 2: Background Execution
- **Trigger**: Frontend `useEffect` detects `pendingResearch`.
- **Flow**:
    1.  **Source Discovery**: `discoverSourcesAction` calls AI to find relevant URLs.
    2.  **Parallel Extraction**: `extractTopicsAction` splits URLs into batches and processes them concurrently.
    3.  **Synthesis**: Data is merged, user onboarding info is updated in Firestore.
    4.  **Final Persistence**: `saveCompanyResearchToCacheAction` updates the global cache.

## 3. Preparation Plan Generation
Generates a 1-12 week study schedule with integrated YouTube resources.

```mermaid
sequenceDiagram
    participant User
    participant SA as Server Action
    participant Genkit as Genkit Flow
    participant AI as Azure OpenAI
    participant YT as YouTube API

    User->>SA: getPreparationPlan(weeks, topics)
    SA->>SA: Check PlanCache
    alt Cache Hit
        SA-->>User: Return Cached Plan
    else Cache Miss
        SA->>Genkit: generatePreparationPlanFlow
        Genkit->>AI: Generate Markdown Plan & Search Queries
        AI-->>Genkit: { preparationPlan, youtubeSearchQueries }
        loop For Each Query
            Genkit->>YT: Fetch Video Metadata (3s timeout)
        end
        Genkit-->>SA: Final Plan + Suggestions
        SA->>DB: setPlanCache()
        SA-->>User: Return Generated Plan
    end
```

## 4. Coding Practice & Evaluation
The "Practice Arena" provides real-time feedback on user implementation.

1.  **Question Loading**: `fetchCodingQuestions` retrieves problems from a GITHUB-hosted CSV repository (with AI fallback).
2.  **Template Generation**: `fetchFunctionSignature` uses AI to create language-specific boilerplate.
3.  **Evaluation**:
    - User submits code via `getCodeFeedback`.
    - `evaluateCodeFlow` uses the **GPT Codex** model for strict syntax and logic analysis.
    - Result includes `isCorrect` status, feedback, and complexity analysis.

## 5. Assessment Flow (Faculty Chat)
Faculties can interact with an AI chatbot to generate structured assessments.

- **Conversation**: `POST /api/faculty-chat` manages a multi-step conversation to collect assessment metadata (subject, difficulty, counts).
- **Generation**: AI generates a JSON array of MCQs and Coding questions based on the collected parameters.
- **Delivery**: The assessment is saved to the faculty's subject-specific collection for student access.

## Error Handling Flow
The system uses a centralized error mapping system (`ACE-system`).
- **Internal**: Real errors are logged to the console/debug logs.
- **External**: `getFormattedError` masks internal details, providing a user-friendly message and a reference code (e.g., `ACE-AI-429`) for troubleshooting.

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*