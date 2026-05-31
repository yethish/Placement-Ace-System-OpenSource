# Multi-Agent Research & Decoupled Caching Architecture

## Overview
The Placement Ace research pipeline has been optimized to handle high-latency AI operations by splitting them into parallel multi-agent tasks and implementing a decoupled caching strategy. This architecture separates generic company data from role-specific requirements, significantly reducing redundant computations and API costs.

## Decoupled Caching Strategy
The system distinguishes between two types of data stored in Firestore:
1. **Global Company Cache**: Stores static, company-wide information (CEO, Mission, Founded Year, Recent News).
2. **Role-Specific Cache**: Stores data unique to a job role within a company (Technical Topics, Behavioral Topics, Interview Questions, Atomic Study Plans).

### Benefits
- **Cross-Role Sharing**: If one user researches "SDE at Google" and another researches "Data Scientist at Google", the second user benefits from the cached Company Snapshot, skipping the company fact extraction phase.
- **Cache Hit Efficiency**: Complete cache hits (Company + Role) are served instantly without any AI interaction.

## Execution Flow

### Phase 1: Validation & Cache Check (`getSummaryAction`)
1. **Global Check**: Parallel check for both Role-Specific and Company-Specific data.
2. **Complete Cache Hit**: If role data exists, return the full dataset immediately.
3. **Partial Cache Hit**: If only company info exists, pass `preFetchedCompanyInfo` to the frontend to skip extraction in Phase 2.
4. **Validation**: Validate the role/company combination (Standard roles skip AI validation).
5. **Return**: Return `pendingResearch: true` to trigger background Phase 2 in the UI.

### Phase 2: Background Research Pipeline (`runPipeline`)
Triggered by the frontend when research is required.

1. **Stage 1: Discovery**: Search and identify trusted sources for the company/role.
2. **Stage 2: Parallel Extraction**:
   - **Topic Extraction**: 3 parallel agents analyzing 12+ sources for tech/behavioral topics.
   - **Company Info**: **Skips extraction** if `preFetchedCompanyInfo` is available; otherwise, performs parallel extraction from sources.
   - **Interview Questions**: AI generation of role-specific questions.
3. **Stage 3: Synthesis**: Merge results from parallel agents and update the UI.
4. **Stage 4: Atomic Decomposition**: Break down extracted topics into granular study units for the preparation plan.
5. **Final Stage**: Save both Role-Specific and Company-Specific data to the global cache for future users.

## Technical Implementation
- **`src/app/actions.ts`**: Handles server-side orchestration, validation, and cache management.
- **`src/ai/flows/research-topic.ts`**: Implements multi-agent extraction and source discovery logic.
- **`src/ai/flows/get-preparation-summary.ts`**: Handles facts extraction, interview questions, and atomic decomposition.
- **`src/lib/db/company-cache.ts`**: Interface for Firestore-backed global caching.
- **`src/app/page.tsx`**: Manages the frontend research lifecycle, pipeline stage updates, and final data persistence.

---
*Last Updated: May 2026*

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*