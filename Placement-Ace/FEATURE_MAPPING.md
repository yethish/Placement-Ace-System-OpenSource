# Feature Mapping: Placement Ace

## Overview
This document maps the major features of Placement Ace to their corresponding code modules, backend services, and database dependencies.

## 1. Personalized Preparation Dashboard
- **Purpose**: Centralized hub for role-specific insights and topic roadmaps.
- **Modules**: `src/app/page.tsx`, `src/components/preparation-summary.tsx`.
- **Services**: `getSummaryAction`, `researchTopicFlow`.
- **Dependencies**: `CompanyCache` (Firestore), Azure OpenAI (GPT-4).
- **Flow**: User inputs target -> AI research pipeline -> Dashboard update.

## 2. Dynamic Preparation Plan
- **Purpose**: Week-by-week daily study schedule with video resources.
- **Modules**: `src/app/actions.ts` (`getPreparationPlan`), `src/components/preparation-plan.tsx`.
- **Services**: `generatePreparationPlanFlow`, YouTube Data API.
- **Dependencies**: `PlanCache` (Firestore), Azure OpenAI.
- **Flow**: Request plan -> AI generates schedule -> YouTube API fetches videos.

## 3. Practice Arena (Coding)
- **Purpose**: Integrated IDE with AI-powered code evaluation.
- **Modules**: `src/components/practice-arena.tsx`, `src/ai/flows/evaluate-code.ts`.
- **Services**: `getCodeFeedback`, `evaluateCodeFlow`.
- **Dependencies**: GitHub CSV Repository (Interview Questions), Azure OpenAI (Codex).
- **Flow**: Load question -> User implementation -> AI logic & syntax review.

## 4. MCQ Quizzes
- **Purpose**: Technical and scenario-based multiple-choice assessments.
- **Modules**: `src/components/mcq-quiz.tsx`, `src/ai/flows/get-mcq-questions.ts`.
- **Services**: `fetchSection1` (Tech), `fetchSection2` (Scenario).
- **Dependencies**: Azure OpenAI (GPT Nano).
- **Flow**: Select topic -> AI generates 10 MCQs -> User attempts quiz.

## 5. Resume Feedback
- **Purpose**: ATS-style analysis and job description matching.
- **Modules**: `src/app/resume-feedback/page.tsx`, `src/ai/flows/get-resume-feedback.ts`.
- **Services**: `getResumeFeedbackAction`, `extractTextFromPdf`.
- **Dependencies**: `pdf-parse`, Azure OpenAI (GPT-4).
- **Flow**: Upload PDF -> Extract text -> AI matching & feedback.

## 6. Interview Experiences
- **Purpose**: STAR-method answering guides for common behavioral questions.
- **Modules**: `src/components/interview-experiences.tsx`, `src/ai/flows/get-interview-experiences.ts`.
- **Services**: `fetchInterviewExperiences`, `getInterviewExperiencesFlow`.
- **Dependencies**: Azure OpenAI (GPT-3.5 Nano).
- **Flow**: Request experiences -> AI analyzes research sources -> STAR guides.

## 7. Faculty Hub & AI Chatbot
- **Purpose**: Tool for faculties to design assessments via natural language.
- **Modules**: `src/app/faculty/page.tsx`, `src/app/api/faculty-chat/route.ts`.
- **Services**: Faculty Chat SSE Route.
- **Dependencies**: Azure OpenAI, `Assessment` collections.
- **Flow**: Faculty chats with agent -> Collects metadata -> AI generates assessment.

## 8. Student Hub (Academic Center)
- **Purpose**: Dashboard for students to access assigned syllabus and tests.
- **Modules**: `src/app/student/page.tsx`.
- **Services**: Faculty API Integration.
- **Dependencies**: `User` collection (`CompletedAssessments`).
- **Flow**: Student logs in -> Fetches assigned tasks -> Tracks completion.

## 9. Session Sync (Remote Auth)
- **Purpose**: Cross-device login authorization.
- **Modules**: `src/app/api/session-sync/route.ts`, `src/app/login/page.tsx`.
- **Services**: SSE Stream, `LoginSessions`.
- **Dependencies**: Firebase Auth (Custom Tokens), Firestore.
- **Flow**: Scan QR -> Authorize on second device -> Primary device signs in.

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*