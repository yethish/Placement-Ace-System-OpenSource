# Faculty Services Module: Architecture & Subscription Strategy ðŸ¬

![Placement Ace Dolphin System Design Mascot](../assets/system_design_dolphin.png)

## 1. Faculty Module Architecture

The Faculty Services Module is designed as an enterprise-grade extension to the Placement-Ace ecosystem. It transitions the platform from an individual-centric learning tool to a collaborative institutional ecosystem.

### Core Workflows

#### A. Assessment Management Lifecycle
1.  **Creation**: Faculties can initiate assessment creation through three paths:
    *   **Manual**: Direct entry of MCQs and Coding questions.
    *   **AI-Generated**: Inputting parameters (Topic, Difficulty, Company Target, Role) to trigger LLM-based question generation.
    *   **Template-Based**: Selection from a library of pre-verified company-specific assessments.
2.  **Deployment**: Assessments are tagged with metadata (Time limit, Subject, Department) and published to the student portal.
3.  **Evaluation**:
    *   **MCQs**: Auto-graded upon submission.
    *   **Coding**: Executed against test cases in a sandboxed environment.
    *   **AI-Assisted**: Subjective or case-study answers are summarized and initial grading suggestions are provided by AI for faculty review.

#### B. AI Interaction Lifecycle (Generation Pipeline)
1.  **Prompt Engineering**: The system uses structured templates based on faculty input (e.g., "Generate 5 Hard MCQs for 'React.js' targeting 'Amazon' SDE-1 role").
2.  **LLM Processing**: Integration with OpenAI/Anthropic/Gemini to generate structured JSON output containing questions, options, correct answers, and detailed explanations.
3.  **Verification**: Faculty review interface to "Regenerate", "Edit", or "Approve" AI content before it goes live.

#### C. Study Plan Lifecycle
1.  **Requirement Mapping**: Faculty defines the end-goal (e.g., "12-week Campus Placement Readiness").
2.  **AI Orchestration**: AI generates a week-by-week breakdown including:
    *   Core topics to cover.
    *   Suggested practice problems from the platform's repository.
    *   Curated external resources (YouTube, technical blogs).
3.  **Synchronization**: The plan is pushed to the tracked students' dashboards, allowing faculties to monitor completion rates.

### User Roles
*   **Individual Faculty**: Manages own classes, creates assessments, and tracks assigned students.
*   **Department Admin**: Can view aggregate data for all faculty within a department, manage shared question banks.
*   **Institution Admin**: Oversees multiple departments, manages billing, and accesses high-level placement readiness reports.

---

## 2. Subscription Tier Table

| Feature | Free Faculty Tier | Professional Faculty Tier | Institution / Enterprise Tier |
| :--- | :--- | :--- | :--- |
| **Price (Est.)** | $0 / month | $29 / faculty / month | Custom / Department-wide |
| **Student Capacity** | Up to 30 students | Up to 300 students | Unlimited |
| **AI Assessment Gen** | 3 / month (Basic depth) | 50 / month (Advanced depth) | Unlimited |
| **AI Study Plans** | 1 / month | 10 / month | Unlimited |
| **Question Bank** | Private only | Shared Dept. Library | Shared Institutional Library |
| **Analytics** | Basic Performance | Weak-Topic & Engagement | Predictive & Comparative |
| **Support** | Community | Priority Email | Dedicated Account Manager |
| **Export Formats** | Web view only | PDF, CSV, LMS (LTI) | Full API & Bulk Export |

---

## 3. Revenue Strategy

### Why Institutions/Faculties Would Pay
1.  **Efficiency Gains**: AI generation reduces the time spent creating quality assessments by ~80%, allowing faculty to focus on teaching.
2.  **Data-Driven Placement**: Institutions can identify "at-risk" students early and provide targeted support, improving their official placement statistics.
3.  **Standardization**: Enterprise tiers ensure all students across different sections receive the same quality of prep material and assessment rigor.
4.  **Brand Value**: Offering a high-tech, AI-powered prep ecosystem attracts better students and corporate recruiters.

### High-Value Premium Features
*   **White-labeling**: Hosting the module under the institution's own domain/branding.
*   **LMS Integration**: Seamless sync with Canvas, Moodle, or Blackboard.
*   **Company-Specific Simulation**: Access to proprietary "Mirror Tests" that mimic specific hiring patterns of top-tier firms.

---

## 4. Infrastructure Considerations

### Multi-tenant Architecture
*   **Data Isolation**: Current `college:dept` partitioning in Firestore will be extended to include `institutionID`.
*   **Service Level Indicators (SLIs)**: Implementation of rate-limiting per tier to ensure "noisy neighbors" don't consume all AI tokens or background processing capacity.

### AI Token & Storage Management
*   **Token Optimization**: Implementation of semantic caching (e.g., using Redis) to store frequently generated questions for common topics like "Linked Lists" or "Java Basics" to reduce LLM costs.
*   **Storage**: Reference materials (PDFs/Images) will be stored in Firebase Storage with lifecycle policies to manage costs.

### Background Processing
*   **Asynchronous Generation**: Large assessment/study plan generation tasks will move to background workers (e.g., Google Cloud Tasks or BullMQ) to prevent UI timeouts.
*   **Analytics Aggregation**: Nightly cron jobs to aggregate student performance data into the `InstitutionDashboard` collection to ensure fast read-times for admins.

---

## 5. Mock API Endpoints Guide

To protect live credentials and deployment endpoints, all API endpoints are masked with simulated REST route patterns:

### Authentication & Authorization
- `POST /api/v1/auth/faculty/login`: Authenticate faculty members and fetch department permission scopes.
- `POST /api/v1/auth/faculty/register`: Register new faculty profiles linked to institutional domains.

### Assessment Operations
- `POST /api/v1/faculty/assessments/create`: Create manual or AI-generated MCQs and coding exercises.
- `GET /api/v1/faculty/assessments/{assessmentId}`: Retrieve specific assessment details and student submissions.
- `POST /api/v1/faculty/assessments/{assessmentId}/grade`: Trigger manual overrides or AI suggested evaluations.

### Cohort Study Plans
- `POST /api/v1/faculty/study-plans/generate`: Request AI-driven week-by-week plans for specific roles (e.g. SDE at Microsoft).
- `POST /api/v1/faculty/study-plans/assign`: Deploy selected plans to tracked student cohorts.

### Student Tracking & Analytics
- `GET /api/v1/faculty/cohorts/{cohortId}/analytics`: Read aggregate performance graphs, solved ratios, and weak-topic distributions.
- `GET /api/v1/faculty/students/{studentEmail}/progress`: Retrieve individual study plan completion steps and certificate achievements.

---

## 6. Future Expansion Ideas

1.  **AI Invigilation**: Browser-based proctoring using computer vision to detect multiple faces, unauthorized tabs, or mobile phone usage during high-stakes exams.
2.  **Automated Subjective Evaluation**: Using LLMs to grade long-form answers and coding style/efficiency, providing students with immediate feedback.
3.  **Campus Placement Tracking**: A workflow where students can report interview results, which the AI then analyzes to update the "Company Prep" tracks for future cohorts.
4.  **Cross-College Benchmarking**: Anonymous aggregate data sharing that allows institutions to see how their students perform against regional or national averages.
5.  **AI-Powered Mentorship**: A 24/7 AI tutor for students that is "context-aware" of the specific study plan and assessments assigned by their faculty.

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*