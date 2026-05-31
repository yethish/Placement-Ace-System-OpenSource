# Placement-Ace-System: Architecture & System Designs 🐬

> [!IMPORTANT]
> **AI Agents (Jules, Antigravity, Copilot, etc.):** Start with **[AI_AGENT_CONTEXT.md](./AI_AGENT_CONTEXT.md)** — it is the single-file system primer that maps every file, pattern, data model, and coding convention in the project. Reading it first will save significant research time.

![Placement Ace Dolphin System Design Mascot](./assets/system_design_dolphin.png)

Welcome to the **Placement-Ace-System** repository. This repository contains the system architecture designs, workflow specifications, and infrastructure documentation for **Placement Ace**—an enterprise-grade, AI-powered career preparation platform designed to help students ace their interviews with personalized guidance, mock practice arenas, and real-time AI-driven evaluation.

---

## 📂 Repository Structure

The system is split into two primary backend services and one central documentation hub:

*   **Placement-Ace Main App** (`Placement_Ace/`): Next.js 15 client dashboard and AI-orchestrated serverless actions.
*   **Placement-Ace Faculty Service** (`Placement-Ace Faculty service/`): Express Node.js REST API providing administrative, batch assignment, and analytical tools for institutional faculties.
*   **[System Design Documentation Hub](./)**:
    *   **[Placement-Ace Main App Specs](./Placement-Ace/)**: High-level and detailed specs of the main client application.
    *   **[Placement-Ace Faculty Service Specs](./Placement-Ace%20Faculty%20Service/)**: High-level and detailed specs of the faculty microservice.
    *   **[Community Contributions Guide](./community-contributions/)**: Guidelines for crowdsourcing questions/solutions.

---

## 🛠️ System Architecture Overview

Placement Ace uses a decoupled, serverless-first, AI-driven architecture to keep page responses snappy while processing heavy AI generation tasks in the background.

```mermaid
graph TD
    subgraph Client_Tier [Client - Next.js]
        UI[React UI Dashboard]
        Store[Zustand Client Cache]
    end

    subgraph App_Gateway [App Services Gateway]
        SA[Next.js Server Actions]
        Genkit[Genkit AI Engine]
        Express[Faculty REST API Microservice]
    end

    subgraph Intelligence_Core [Intelligence Core]
        LLM[Azure OpenAI / Gemini Gateway]
        YT[YouTube Search API]
    end

    subgraph Data_Storage [Data & Storage]
        Firestore[Firebase Firestore]
        Cache[Redis / Memory Cache]
    end

    UI -->|1. Triggers Action| SA
    UI -->|2. Queries Cohorts| Express
    SA -->|3. Runs Flow| Genkit
    Genkit -->|4. Structural Prompts| LLM
    Genkit -->|5. Queries Material| YT
    SA -->|6. Writes Progress| Firestore
    Express -->|7. Multi-tenant Query| Firestore
    SA -->|8. Reads Cache| Cache
```

### Key Modules:
1.  **AI Preparation Plan Engine**: Creates customized week-by-week preparation schedules based on company-specific requirements, incorporating YouTube study resources.
2.  **Practice & Evaluation Arena**: Lets users solve coding tasks with a real-time sandbox code checker and detailed AI-based feedback.
3.  **Faculty Portal**: Allows professors and institutions to assign assessments, track student performance, and view predictive cohort-level readiness metrics.

---

## 🏆 Engineering Problems & Solutions

During deployment and scaling, the following complex architectural issues were solved:

### 1. Gateway Timeouts (502 / 504) during AI Generation
*   **Problem**: Generating a complete, week-by-week study plan with curated YouTube resources frequently took over 45 seconds, violating the 10-second serverless execution limits on Netlify/Vercel.
*   **Solution - Phase Shifting**: We split the plan generation. The **Atomic Decomposition** (which breaks study topics into granular sub-units) is pre-processed and cached in Firestore during the initial research stage. When generating the plan, the browser sends the pre-cached `atomic_plan_json` back to the server, keeping the plan generation down to a single rapid LLM call.
*   **Solution - YouTube Race**: We run YouTube resource fetches in a parallel race with a 7-second global timeout. If the YouTube API lags, the system falls back to returning the text-based study plan immediately.

### 2. High Dashboard Latency (500 Server Errors)
*   **Problem**: Researching 12+ online sources to assemble a company profile and role checklist during dashboard updates was taking up to 85 seconds, causing timeouts.
*   **Solution - Two-Phase Async Workflow**: We split dashboard setup into:
    1.  **Phase 1 (Sync Validation)**: Quickly check company/role validity and return immediately.
    2.  **Phase 2 (Async Background Pipeline)**: The client store coordinates a series of independent serverless steps (`discoverSources`, `extractTopics`, `getCompanyInfo`), updating the UI in real-time.
*   **Solution - Map-Reduce Parallel Batching**: Extraction of the 12 sources is split into 3 parallel batches of 4 links, reducing total extraction latency from 54s to under 15s.

---

## 🔒 Security & Deployment Configuration

Because this application is currently in production, **no live endpoints or private environment credentials are exposed**. Below are the mock configuration templates matching our production specifications.

### Main Client Application Setup (`.env.example`)
To configure the main web dashboard locally or in CI/CD, create a `.env` file with these simulated variables:

```env
# AI Intelligence Keys (Simulated)
GEMINI_CORE_API_KEY=AIzaSyYourMockGeminiAPIKeyHere_xxxxxxxxxxxx
AZURE_COGNITIVE_API_KEY=mock_azure_openai_key_xxxxxxxxxxxxxxxxxxxxxxxx
AZURE_COGNITIVE_ENDPOINT=https://mock-cognitive-service.openai.azure.com/
AZURE_DEPLOYMENT_PLAN_GENERATION=gpt-model-v5-chat
AZURE_DEPLOYMENT_CODE_EVALUATOR=gpt-model-v5-codex

# Firebase Administration (Mock service accounts)
FIREBASE_PROJECT_ID=mock-placement-ace
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-mock@mock-project.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nMIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQD2fXPEDf...\n-----END PRIVATE KEY-----"

# API Route Routing
PUBLIC_BASE_URL=https://placement-ace-app.net
PUBLIC_FACULTY_API_GATEWAY=https://api.placement-ace-faculty.net
GITHUB_QUESTIONS_DATABASE_URL=https://raw.githubusercontent.com/mock-org/interview-problems/main
```

### Faculty Service API Setup (`.env.example`)
To configure the Express microservice, use these simulated variables:

```env
PORT=8080

# Cross-Service Firestore Connectivity
PRIMARY_DB_PROJECT_ID=mock-placement-ace
FACULTY_DB_PROJECT_ID=mock-placement-ace-faculty
ASSIGNMENTS_DB_PROJECT_ID=mock-placement-ace-assignments

FIREBASE_SERVICE_ACCOUNT_EMAIL=firebase-adminsdk-mock@mock-project.iam.gserviceaccount.com
FIREBASE_SERVICE_ACCOUNT_KEY="-----BEGIN PRIVATE KEY-----\nMIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQD2fXPEDf...\n-----END PRIVATE KEY-----"
```

---

## 🚀 Community Contributions: Add Questions & Solutions!

We make this repository public so developers and students can upload interview questions and solutions through Pull Requests. 

Please refer to the **[Community Contributions Guide](./community-contributions/)** to learn how to add new questions and write optimal solutions in Python, TypeScript/JavaScript, C++, or Java.

---
*Developed and maintained by the Placement Ace Open-Source Team.*

---

> *Last updated: May 31, 2026 at 01:10 PM  �  Updated by: Yethish PV*