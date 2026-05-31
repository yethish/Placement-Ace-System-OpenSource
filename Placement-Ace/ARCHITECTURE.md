# Project Architecture ðŸ¬

![Placement Ace Dolphin System Design Mascot](../assets/system_design_dolphin.png)

This document provides a high-level overview of the **Placement Ace** architecture, focusing on the preparation plan generation flow.

## High-Level Workflow

```mermaid
graph TD
    subgraph Frontend [Next.js Client]
        UI[Dashboard / Onboarding]
        Store[Zustand Store / Browser State]
    end

    subgraph Phase_1 [Sync Validation]
        VAL[getSummaryAction]
        S_VAL[Company & Role Check]
    end

    subgraph Phase_2 [Async Research Pipeline]
        DISC[discoverSourcesAction]
        
        subgraph Parallel_Extraction [Batch Processing]
            B1[Batch 1: AI Extract]
            B2[Batch 2: AI Extract]
            B3[Batch 3: AI Extract]
        end
        
        INFO[getCompanyInfoAction]
        
        subgraph Parallel_Decomposition [Topic Chunking]
            D1[Batch 1: Decompose]
            D2[Batch 2: Decompose]
        end
    end

    subgraph Data [External]
        Gemini[Azure OpenAI / Gemini]
        Firestore[Firebase Firestore]
    end

    %% Phase 1
    UI -->|1. Submit| VAL
    VAL -->|2. Validate| S_VAL
    S_VAL -->|3. Return Status| UI
    
    %% Phase 2
    UI -->|4. Trigger Pipeline| DISC
    DISC -->|5. Sources| Parallel_Extraction
    DISC -->|5. Sources| INFO
    Parallel_Extraction -->|6. Topics| Parallel_Decomposition
    
    %% AI Usage
    S_VAL --- Gemini
    Parallel_Extraction --- Gemini
    Parallel_Decomposition --- Gemini
    INFO --- Gemini

    %% Storage
    VAL --> Firestore
    Parallel_Decomposition --> Store
```

## Key Components

### 1. Two-Phase Dashboard Update
To prevent server timeouts (500 errors), the dashboard update is split:
- **Phase 1 (Sync)**: Rapidly validates the company and role to provide immediate UI feedback.
- **Phase 2 (Async)**: The frontend orchestrates a background pipeline of 3+ AI agents to perform deep research without blocking the main request.

### 2. Multi-Agent Batching (Map-Reduce)
We use parallel batching to handle large amounts of data efficiently:
- **Extraction**: Research links are split into 3 parallel batches (4 links each) to triple the extraction speed.
- **Decomposition**: Technical and behavioral topics are chunked into groups of 3 and processed in parallel to generate study units 70% faster.

### 3. State Management (Zustand)
The UI handles the "gluing" of these parallel results. As each batch completes, the Zustand store is updated, and the UI re-renders with the latest insights.

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*