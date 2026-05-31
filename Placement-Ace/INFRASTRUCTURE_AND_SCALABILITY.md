# Infrastructure and Scalability: Placement Ace ðŸ¬

![Placement Ace Dolphin System Design Mascot](../assets/system_design_dolphin.png)

## Overview
Placement Ace is designed to be highly scalable and cost-efficient by leveraging serverless infrastructure and aggressive caching. The system minimizes high-cost AI operations while maintaining a responsive user experience.

## Hosting & Environment
- **Platform**: Firebase (Hosting, Functions, Auth, Firestore).
- **Runtime**: Node.js 20+ (Serverless).
- **Constraints**:
    - **60s Timeout**: Standard for most serverless environments (e.g., Vercel, Firebase).
    - **Memory Limits**: Optimized for 512MB-1GB instances.

## Scalability Observations

### 1. AI Latency & Throughput
The primary bottleneck is the latency of Large Language Models (LLMs). Placement Ace addresses this through:
- **Phase Decoupling**: Offloading research to a background frontend-orchestrated pipeline to avoid blocking the main Server Action.
- **Parallel Batching**: Using Promise-based concurrency to process multiple AI extractions simultaneously, reducing total research time from ~120s to ~30s.

### 2. Caching Strategy Effectiveness
The **Decoupled Global Cache** significantly reduces scaling costs:
- **Hit Ratio**: Common companies (e.g., Google, Amazon) see high cache hit ratios, eliminating AI token costs for subsequent users.
- **Granularity**: Storing `CompanyInfo` separately from `RoleInfo` allows the system to scale even when users target different roles within the same company.

### 3. Database Scaling
Firestore automatically scales horizontally to handle high concurrent reads/writes.
- **Hotspots**: Minimized by using random UUIDs for session IDs and timestamp-based TTLs for caches.
- **Query Performance**: Heavy use of document-ID-based lookups (`company:role`) ensures O(1) retrieval speed regardless of collection size.

## Resource Optimization Patterns
- **Small Model Bias**: Using **GPT Nano** for data extraction and summarization reduces token costs by ~90% compared to GPT-4.
- **Abort Signals**: Implementing `AbortController` for external API calls (like YouTube) ensures that slow external services don't consume serverless execution time unnecessarily.
- **Atomic Operations**: Using Firestore `FieldValue` increments and array unions prevents race conditions without needing complex transaction logic.

## Performance Bottlenecks & Recommendations

| Bottleneck | Current Mitigation | Recommended Optimization |
| :--- | :--- | :--- |
| AI Extraction Time | Parallel Multi-Agent Batches | Implement a persistent Vector DB (e.g., Pinecone) for faster semantic retrieval. |
| YouTube API Quota | 3s timeout per request | Implement a centralized YouTube results cache to reduce API calls. |
| Cold Starts | Lightweight Server Actions | Use Regional Cloud Functions (V2) with minimum instances for critical paths. |
| Token Usage | Nano models for extraction | Implement prompt caching (supported by some Azure regions) for repeated prompts. |

## Cost Analysis (High-Cost Operations)
1.  **AI Research**: High token usage during initial company discovery/extraction.
2.  **Resume Parsing**: PDF parsing + LLM analysis is a high-token operation.
3.  **Code Evaluation**: Codex models are typically priced higher due to specialized reasoning capabilities.

*Strategically, the system prioritizes caching these three areas to maintain long-term sustainability.*

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*