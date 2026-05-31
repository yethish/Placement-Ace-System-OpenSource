# Error Codes Mapping

This document maps user-facing error codes to internal technical meanings for the software development team.

| Code | Type | Meaning | User-Facing Message |
| :--- | :--- | :--- | :--- |
| **ACE-GEN-001** | General | Unexpected system error (null/undefined error catch) | Our servers are briefly busy. Please try again. |
| **ACE-AI-429** | AI/Quota | Rate limit exceeded or Resource Exhausted (429) | Our servers are currently busy. Please wait a moment and try again. |
| **ACE-AI-5XX** | AI/Service | Service Unavailable or Internal Server Error from AI Provider | The system is experiencing high demand. Please try again shortly. |
| **ACE-AI-4XX** | AI/Request | Invalid request or bad input sent to AI provider | We couldn't process this request. Please check your input. |
| **ACE-PDF-001** | Resume | PDF Parsing failure or empty extraction | We're having trouble reading your resume. Please try a different PDF. |
| **ACE-RES-002** | Resume | Resume content too short (under 50 chars) | Your resume seems a bit too short for analysis. |
| **ACE-AUTH-001** | Auth | Firebase Authentication failure | There was a problem with your session. Please log in again. |
| **ACE-DB-001** | Database | Firestore update/fetch failure | We couldn't save your progress. Please try again. |
| **ACE-ENV-001** | Config | Missing Environment Variables (Azure OpenAI) | A configuration error occurred. Please contact support. |

**Developer Usage**: When a user reports an error, ask for the code appearing in the notification (e.g., `ACE-AI-429`).

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*