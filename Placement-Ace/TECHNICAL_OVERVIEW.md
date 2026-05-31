# Placement Ace: Technical Overview & Workflow ðŸ¬

![Placement Ace Dolphin System Design Mascot](../assets/system_design_dolphin.png)

This document provides a comprehensive explanation of the project's architecture, agentic workflows, and internal logic.

## 1. System Architecture

Placement Ace is built as a modern AI-powered web application using **Next.js**, **Genkit**, and **Firebase**.

```mermaid
graph TD
    subgraph Client [Frontend - Next.js]
        UI[Dashboard / Onboarding UI]
        State[Zustand Store]
        Hook[useDashboardStore]
    end

    subgraph Server [Backend - Next.js Server Actions]
        ActionSummary[getPreparationSummary]
        ActionPlan[getPreparationPlan]
        ActionMCQ[getTechnicalMcqs]
    end

    subgraph AI [AI Logic - Genkit & Azure OpenAI]
        FlowResearch[Research Topic Flow]
        FlowDecompose[Atomic Decomposition]
        FlowGenerate[Preparation Plan Flow]
    end

    subgraph Services [External APIs & Data]
        LLM[Azure OpenAI / Gemini]
        Youtube[YouTube Data API]
        Firestore[Firebase Firestore]
    end

    %% Client to Server
    UI -->|1. Submit Target| ActionSummary
    UI -->|3. Trigger Generation| ActionPlan
    
    %% Server to AI flows
    ActionSummary --> FlowResearch
    ActionSummary --> FlowDecompose
    ActionPlan --> FlowGenerate
    
    %% AI to Services
    FlowResearch --> LLM
    FlowDecompose --> LLM
    FlowGenerate --> LLM
    FlowGenerate --> Youtube
    
    %% Persistence
    ActionSummary --> Firestore
    ActionPlan --> Firestore
```

---

## 2. The Agentic Research Pipeline

The core intelligence of Placement Ace lies in its "Research-Based Thinking Model". Instead of generating a plan based on generic knowledge, it follows a multi-stage agentic pipeline.

### Stage 1: Research & Discovery
When a user updates their dream company and role:
1.  **Source Discovery Agent**: Searches for and **ranks** authoritative sources specific to the target company.
2.  **Parallel Topic Extraction**: Analyzes up to 12 sources using a **Map-Reduce** pattern (3 parallel batches of 4 links each) to extract technical and behavioral topics.
3.  **Parallel Atomic Decomposition**: Simultaneously breaks down all extracted topics into study units by processing them in parallel chunks.

### Stage 2: Parallel Enrichment
While the topic research is working, the system concurrently fetches:
- **Corporate Snapshot**: Key facts about the company (CEO, mission, recent news). This runs in parallel with the Extraction stage.
- **Likely Questions**: AI-predicted interview questions based on the role and company.

---

## 3. Preparation Plan Generation (Optimized)

The final study plan is generated using a "Phase Shifting" architecture to ensure deployment stability.

```mermaid
sequenceDiagram
    participant User
    participant Action as Server Action
    participant AI as Generation Flow
    participant YT as YouTube API

    User->>Action: Clicks "Generate Plan"
    Note over Action: Receives cached Atomic Units
    Action->>AI: Trigger Plan Creation
    AI->>AI: Synthesize units into Weekly Schedule
    
    par Parallel YouTube Fetch
        AI->>YT: Search for Topic 1
        AI->>YT: Search for Topic 2
        AI->>AI: 7s Global Timeout Race
    end

    AI-->>Action: Returns Markdown Plan + Videos
    Action-->>User: Renders personalized dashboard
```

### Why "Phase Shifting"?
To stay under the **10-second serverless timeout** on platforms like Netlify/Vercel:
1.  **Thinking Ahead**: We "pre-decompose" the topics during the research phase.
2.  **Two-Phase Dashboard Update**: We split the dashboard research into a synchronous validation phase and an asynchronous background pipeline. This prevents "500 Internal Server Error" during complex company analysis.
3.  **The Race**: YouTube fetches are "raced" against a global 7-second timer. If the API is slow, the plan is returned immediately without videos to prevent a crash.

---

## 4. Key Technologies

-   **Frontend**: Next.js 15 (App Router), Tailwind CSS, Lucide Icons.
-   **State Management**: Zustand (for persistence and local caching).
-   **AI Framework**: Genkit AI (Firebase) for structured flows and prompt management.
-   **Models**: Azure OpenAI (GPT-4o) / Google Gemini 1.5.
-   **Database**: Firebase Firestore for user settings and history.
-   **Media**: YouTube Data API v3 for resource recommendations.

---

## 5. Directory Structure

-   `/src/app`: Next.js pages and Server Actions.
-   `/src/ai/flows`: The core AI "brains" (research, decomposition, generation).
-   `/src/components`: UI components (Dashboard, Carousel, MCQ Quiz).
-   `/src/hooks`: Custom hooks for data fetching and state management.
-   `/src/lib`: Configuration (Firebase, Genkit, common utilities).
-   `/docs`: Technical deep-dives and resolution reports.

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*