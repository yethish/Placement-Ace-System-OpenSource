# AI Agent Architecture: Placement Ace

## Overview
Placement Ace utilizes a multi-agent orchestration layer powered by **Firebase Genkit**. The architecture is designed for precision, speed, and resilience against AI model variations and API limitations.

## Core AI Engine
The system integrates primarily with **Azure OpenAI** via custom model definitions in `src/ai/genkit.ts`. This bypasses standard plugin limitations and enables:
- **Model Switching**: Dynamic selection between GPT-4, GPT-3.5 (Nano), and Codex deployments.
- **Protocol Adaptation**: Using the `/openai/responses` API for Codex instead of standard `/chat/completions`.
- **Response Scrubbing**: Specialized logic to extract JSON from Markdown-wrapped AI responses.

## Agent Personas
The system defines several specialized agents via prompts:
- **Search Agent**: Optimized for discovering authoritative tech blogs and roadmaps.
- **Research Agent**: Extracts granular technical and behavioral topics from raw text/URLs.
- **Intel Agent**: Gathers corporate facts (CEO, Mission, News) with high density.
- **Syllabus Agent**: Decomposes broad topics into "atomic units" for study plans.
- **Evaluation Agent**: Strict reviewer for code correctness and logical consistency.

## AI Orchestration Lifecycle

### Map-Reduce Pipeline (Research)
To handle large amounts of source material, the system implements a Map-Reduce pattern:
1.  **Map**: The `extractTopicsAction` splits 12+ URLs into batches. Each batch is assigned to an independent **Research Agent** instance.
2.  **Reduce**: The frontend synthesis logic merges these parallel outputs, deduplicates topics, and structures the final dashboard data.

```mermaid
graph TD
    Input[Company/Role] --> Discovery[Discovery Agent]
    Discovery -->|URLs| Splitter[Batch Splitter]
    Splitter --> Batch1[Research Agent 1]
    Splitter --> Batch2[Research Agent 2]
    Splitter --> Batch3[Research Agent 3]
    Batch1 --> Merger[Synthesis Logic]
    Batch2 --> Merger
    Batch3 --> Merger
    Merger --> Output[Structured Dashboard Data]
```

## Prompt Management
Prompts are centralized in `src/ai/prompts.ts` and use:
- **Strict JSON Constraints**: Enforced through system instructions and Genkit output schemas.
- **Zero-Emoji Policy**: To ensure professional, clean UI rendering.
- **Context Injection**: Dynamically including research data, job descriptions, or user implementation in the prompt context.

## Fallback & Reliability Strategies
- **YouTube API Timeout**: Individual video searches are capped at 3s with an overall 7s limit to prevent API latency from hanging the plan generation flow.
- **Coding Question Fallback**: If the CSV-based question repository returns a 404, the system automatically triggers a **Genkit Flow** to generate equivalent questions using AI.
- **Codex Responses**: A robust regex-based extraction logic handles cases where the model returns JSON inside code blocks despite being requested for raw JSON.

## Model Usage Strategy
| Task | Model | Rationale |
| :--- | :--- | :--- |
| Code Evaluation | **GPT Codex** | High precision in syntax and logical reasoning. |
| Topic Extraction | **GPT Nano** | Cost-effective and fast for summarization tasks. |
| Plan Generation | **Azure GPT-4** | Superior creative structuring and long-context handling. |
| Research Discovery | **Azure GPT-4** | Accurate URL and source identification. |

## Memory & Context Propagation
- **Short-term Memory**: Managed via Server Action `validationCache` (in-memory Map) to prevent redundant validations in a single request lifecycle.
- **Long-term Context**: Propagated through Zod-validated objects passed between Genkit flows (e.g., `researchData` being passed into `generatePreparationPlan`).

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*