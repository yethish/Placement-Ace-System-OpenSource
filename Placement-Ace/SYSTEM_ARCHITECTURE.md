# System Architecture: Placement Ace ðŸ¬

![Placement Ace Dolphin System Design Mascot](../assets/system_design_dolphin.png)

## Overview
Placement Ace is a cloud-native, AI-first career preparation platform. It leverages a modern serverless stack to provide personalized, data-driven interview guidance. The architecture is designed to handle high-latency AI operations through asynchronous orchestration and multi-layered caching.

## High-Level Architecture
The system follows a decoupled frontend-backend architecture using the Next.js App Router, where heavy lifting is offloaded to serverless functions (Server Actions) and a specialized AI orchestration layer.

```mermaid
graph TD
    subgraph Client_Layer [Frontend - Next.js]
        UI[React UI Components]
        Store[Zustand State Management]
        Auth_Client[Firebase Auth Client]
    end

    subgraph Service_Layer [Backend - Next.js Server Actions]
        SA[Server Actions]
        AI_Orch[Genkit AI Orchestration]
        Admin[Firebase Admin SDK]
    end

    subgraph AI_Engine [AI & Intelligence]
        Azure[Azure OpenAI - GPT-4/Codex]
        YT[YouTube Data API]
    end

    subgraph Persistence_Layer [Data & Storage]
        Firestore[Firebase Firestore]
        Cache[Global Company/Plan Cache]
    end

    UI --> SA
    SA --> AI_Orch
    AI_Orch --> Azure
    AI_Orch --> YT
    SA --> Admin
    Admin --> Firestore
    Admin --> Cache
    Store --> UI
```

## Frontend Architecture
- **Framework**: Next.js 15 (App Router).
- **State Management**: Zustand with persistent middleware for dashboard data and user progress.
- **Styling**: Tailwind CSS with Shadcn UI components.
- **Real-time**: Firebase SDK for real-time document snapshots (used in Student Hub and Auth).

## Backend Architecture
- **Serverless**: Next.js Server Actions handle the majority of business logic, ensuring secure communication with the Firebase Admin SDK.
- **AI Orchestration**: Firebase Genkit is used to define structured AI flows, ensuring type-safe inputs/outputs via Zod.
- **API Routes**: Standardized REST/SSE routes for long-running processes like Faculty Chat and Session Sync.

## AI Orchestration Layer
The AI layer is the core differentiator of the system. It uses a **custom model implementation** for Azure OpenAI to bypass SDK limitations and provide fine-grained control over model behavior (e.g., GPT-4 vs. Codex for specialized tasks).

### Multi-Agent Pipeline
To mitigate 10-60s latency from AI models, the system employs a "Map-Reduce" style research pipeline:
1. **Discovery Agent**: Identifies authoritative sources.
2. **Extraction Agents**: Parallel instances analyze batches of sources.
3. **Synthesis Agent**: Merges results into a coherent preparation summary.

## Authentication Flow
The system supports dual-mode authentication:
1. **Standard**: Email/Password via Firebase Auth.
2. **Remote Session Sync**: A unique SSE-based flow allowing users to authorize logins across devices via `LoginSessions`.

## Cache Architecture
Placement Ace implements a **Cache-First Strategy** to minimize AI token costs and improve performance:
- **L1 (Client)**: Zustand stores for immediate UI responsiveness.
- **L2 (Global)**: Firestore `CompanyCache` and `PlanCache` collections.
- **Decoupled Logic**: Company-wide facts (CEO, HQ) are cached separately from role-specific requirements (SDE vs. Data Scientist), allowing for partial cache hits across different roles within the same company.

## Request Lifecycle (Research Pipeline)
```mermaid
sequenceDiagram
    participant User
    participant UI as Frontend (Zustand)
    participant SA as Server Action (Phase 1)
    participant Pipe as Background Pipeline (Phase 2)
    participant AI as AI Agents
    participant DB as Firestore Cache

    User->>UI: Submit Target (Company/Role)
    UI->>SA: getSummaryAction()
    SA->>DB: Check Cache
    alt Cache Hit
        DB-->>SA: Return Data
        SA-->>UI: Immediate Dashboard Update
    else Cache Miss
        SA-->>UI: Return pendingResearch: true
        UI->>User: Show Loading / Stage Updates
        UI->>Pipe: Trigger runPipeline()
        Pipe->>AI: Parallel Extraction Batches
        AI-->>Pipe: Results
        Pipe->>DB: Save to Global Cache
        Pipe-->>UI: Final Update
    end
```

## Scalability & Performance
- **Asynchronous Decoupling**: By splitting research into two phases, the system prevents 504 Gateway Timeouts on Vercel/Firebase Hosting.
- **Token Optimization**: Small models (GPT-3.5/Nano) are used for extraction, while larger models (GPT-4) are reserved for final synthesis and evaluation.
- **Serverless Scaling**: Stateless Server Actions scale horizontally automatically with traffic.

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*