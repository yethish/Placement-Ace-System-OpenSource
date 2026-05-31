# Database Schema: Placement Ace

## Overview
Placement Ace utilizes Google Firestore, a NoSQL document database, for data persistence. The schema is designed for rapid retrieval, with a heavy emphasis on caching and user-specific progress tracking.

## Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ COMPANY_CACHE : "consults"
    USER ||--o{ PLAN_CACHE : "references"
    USER ||--o{ LOGIN_SESSIONS : "authorizes"

    USER {
        string Email PK
        string Name
        string companyName
        string jobrole
        array Login "History of login dates"
        map ProblemType "Easy/Medium/Hard counts"
        map TopicStatus "Category-wise proficiency"
        array ProblemsSolved "List of problem titles"
        array SavedProblems
        array CompletedAssessments
    }

    COMPANY_CACHE {
        string cacheId PK "format: company:role"
        string companyName
        string jobrole
        map companyInfo "CEO, HQ, Mission, News"
        map researchTopics "Tech/Behavioral"
        array sources
        timestamp expiresAt
    }

    PLAN_CACHE {
        string cacheId PK "format: company:role:weeks"
        string preparationPlan "Markdown content"
        array youtubeSuggestions
        timestamp expiresAt
    }

    LOGIN_SESSIONS {
        string sessionId PK
        string email
        string status "pending/completed/rejected"
        string customToken
        timestamp expiresAt
    }
```

## Collections Detail

### 1. `User` (Root Collection)
**Purpose**: Stores user profile, onboarding state, and comprehensive progress tracking.
- **Document ID**: User Email.
- **Read/Write Patterns**:
    - Read on every session load via `onSnapshot`.
    - Frequent updates when problems are solved or assessments are completed.
- **Security**: Restricted to authenticated users; users can only read/write their own document.

### 2. `CompanyCache` (Root Collection)
**Purpose**: Stores multi-agent research results to avoid redundant AI calls.
- **Document ID**: `company:role` (lowercase, slugified).
- **TTL**: Configurable (default 7 days).
- **Read/Write Patterns**:
    - Checked during `getSummaryAction`.
    - Written once by the background pipeline after synthesis.
- **Special Handling**: Company-wide info is often duplicated into a `company:company` document to allow for "Company-only" cache hits.

### 3. `PlanCache` (Root Collection)
**Purpose**: Stores generated markdown preparation plans.
- **Document ID**: `company:role:weeks` (e.g., `google:sde:4w`).
- **TTL**: 7 days.
- **Fields**:
    - `preparationPlan`: Full Markdown string.
    - `youtubeSuggestions`: Array of video metadata (title, ID, channel).

### 4. `LoginSessions` (Root Collection)
**Purpose**: Orchestrates remote login authorization across devices.
- **Document ID**: Unique UUID.
- **Behavior**:
    - Created by the initiating device (`pending`).
    - Updated by the authorizing device (`completed` + `customToken`).
    - Consumed by the initiating device via SSE stream.

## Read/Write Optimization
1. **Fire-and-forget Updates**: Non-critical updates (like `updateLoginHistory`) are executed without awaiting the promise on the client side to keep the UI snappy.
2. **Incremental Counters**: Uses Firestore `FieldValue.increment()` for `ProblemType` stats to avoid race conditions.
3. **Array Unions**: Uses `FieldValue.arrayUnion()` for `ProblemsSolved` and `CompletedAssessments` to ensure idempotency.

## Security Considerations
- **Rules**: Firestore Security Rules ensure that sensitive data like `LoginSessions` and `User` profiles are only accessible to the relevant UID/Email.
- **Admin SDK**: High-privilege operations (like updating global caches or creating custom tokens) are strictly performed within Server Actions using the Firebase Admin SDK.

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*