# Rate Limiter Design: Placement Ace ðŸ¬

![Placement Ace Dolphin System Design Mascot](../assets/system_design_dolphin.png)

> **Note for AI Agents:** This document describes the rate limiting architecture used in production. It is included here for contributors to understand the existing protection layers when building new endpoints or server actions. Do not add new AI-facing routes without hooking into the rate limiter middleware.

## 1. Justification: Why is a Rate Limiter Needed?

Implementing a rate limiter is critical for the sustainability and security of Placement Ace for the following reasons:

- **AI Cost Management:** The application heavily relies on Azure OpenAI and Gemini models. Without rate limiting, a single user or a malicious bot could generate thousands of requests, leading to significant financial costs.
- **Abuse Prevention:** Protects against Denial of Service (DoS) attacks and prevents automated scraping of AI-generated study plans and interview questions.
- **Fair Resource Allocation:** Ensures that AI model quotas (tokens per minute) are distributed fairly among all users, preventing a small number of users from exhausting the limits.
- **Authentication Security:** Mitigates brute-force attacks on sign-up and password reset flows by limiting the number of attempts from a single IP address.
- **Backend Stability:** Prevents Firestore and other backend services from being overwhelmed by burst traffic.
- **Monetization Support:** Provides a foundation for subscription-based tiers by enforcing different usage limits for free vs. paid users.

---

## 2. Identified Targets for Rate Limiting

The following areas are priority targets for implementation:

### AI Generation Flows (High Priority)
- `POST /api/faculty-chat`: AI-driven assessment and study plan generation.
- `getPreparationPlan`: Server Action for deep AI research and plan creation.
- `getCodeFeedback`: Server Action for AI-based code evaluation.
- `getResumeFeedbackAction`: Server Action for AI-based PDF resume analysis.
- `fetchSingleCodingQuestion`: On-demand AI question generation.

### Authentication & User Flows (Medium Priority)
- `signUpWithPassword`: Prevents automated account creation.
- `resetPassword`: Prevents email spamming.

---

## 3. Proposed Implementation Plans

### Plan A: Edge-Ready (Recommended for Scalability)
**Technology:** Upstash Redis + `@upstash/ratelimit` + Next.js Middleware.

- **Implementation Details:**
  1. Set up an Upstash Redis instance (Serverless).
  2. Create a `src/lib/rate-limit.ts` utility using `Ratclimit` from `@upstash/ratelimit`.
  3. Create/Update `src/middleware.ts` to intercept requests to `/api/*` and sensitive page routes.
  4. Use the IP address or User ID as the identifier.
- **Example Logic:**
  ```typescript
  const ratelimit = new Ratelimit({
    redis: Redis.fromEnv(),
    limiter: Ratelimit.slidingWindow(10, "10 s"), // 10 requests per 10 seconds
  });
  ```
- **Pros:** Extremely fast (Edge-compatible), shared state across all serverless instances, robust dashboard for monitoring.
- **Cons:** Requires an external service (Upstash) and a small additional monthly cost if traffic is high.

### Plan B: Infrastructure-Native (No New Dependencies)
**Technology:** Google Cloud Firestore (using existing Firebase setup).

- **Implementation Details:**
  1. Create a `RateLimits` collection in Firestore.
  2. Documents would be keyed by `identifier_action` (e.g., `192.168.1.1_faculty-chat`).
  3. Create a utility `checkRateLimit(id, limit, window)` that increments a counter and checks the timestamp.
  4. Call this utility at the start of Server Actions and API routes.
- **Pros:** Zero additional cost (uses existing credits/infrastructure), no new dependencies to manage.
- **Cons:** Higher latency (Firestore RTT is slower than Redis), contributes to Firestore read/write quotas.

### Plan C: Lightweight (Simple & Fast)
**Technology:** `lru-cache` (In-memory).

- **Implementation Details:**
  1. Install `lru-cache`.
  2. Initialize a global cache object in a shared utility file.
  3. Before executing an action, check if the identifier (IP/UID) exists in the cache and increment its count.
- **Pros:** Simplest to implement, zero external latency, zero cost.
- **Cons:** **Non-persistent:** Data is lost on server restart or serverless cold starts. **Not distributed:** If the app runs on multiple instances, they won't share the rate-limit state, potentially allowing users to bypass limits by hitting different instances.

### Plan D: Subscription-Based Tiered Limiting (Commercial Grade)
**Technology:** Stripe (Subscription management) + Upstash Redis (Dynamic Quotas) + Firestore (User Tier Storage).

- **Implementation Details:**
  1. **Tier Definition:** Define quotas for Free, Pro, and Enterprise tiers.
  2. **User Profile Update:** Extend the Firestore `User` document to include a `subscriptionTier` field (updated via Stripe webhooks).
  3. **Dynamic Limiter Utility:**
     ```typescript
     async function getRateLimitForUser(userId: string) {
       const userDoc = await getFirestore().collection('User').doc(userId).get();
       const tier = userDoc.data()?.subscriptionTier || 'FREE';

       const limits = {
         'FREE': {
           resumeAnalysis: { count: 3, window: '7 d' },  // 3 per week
           codeReview:     { count: 3, window: '1 m' },  // 3 per min
           studyPlan:      { count: 3, window: '24 h' }  // 3 per day
         },
         'PRO': {
           resumeAnalysis: { count: 50,  window: '7 d' },
           codeReview:     { count: 100, window: '1 m' },
           studyPlan:      { count: 20,  window: '24 h' }
         },
         'ENTERPRISE': { count: 1000, window: '24 h' }
       };

       return limits[tier];
     }
     ```
  4. **Enforcement:** Call `getRateLimitForUser` inside Server Actions or Middleware before invoking any AI generation flow.
- **Pros:** Directly supports business goals, incentivizes upgrades, provides granular per-feature control over high-cost AI operations.
- **Cons:** More complex setup (requires Stripe integration and webhook handling).

---

## 4. Comparison Table

| Feature | Plan A (Upstash) | Plan B (Firestore) | Plan C (LRU Cache) | Plan D (Subscription) |
| :--- | :--- | :--- | :--- | :--- |
| **Performance** | Excellent (Edge) | Moderate (Cloud) | Fastest (In-memory) | Excellent (Edge) |
| **Consistency** | Global | Global | Local | Global |
| **Cost Control** | Fixed Limits | Fixed Limits | Fixed Limits | **Tiered/Revenue-Aligned** |
| **Monetization** | No | No | No | **Yes (Built-in)** |
| **Setup Effort** | Medium | Low | Very Low | High |
| **Cost** | Low (Freemium) | Included in Firebase | Zero | Upstash + Stripe |
| **Suitability** | Production baseline | Low-mid scale | MVP/Prototyping | Commercial launch |

---

## 5. Next Steps

1. **Select Plan:** Choose Plan D if monetization is a priority, or Plan A/B for a standard security baseline.
2. **Implement Free Quotas:**
   - **Resume Analysis:** 3 requests per week.
   - **Code Review:** 3 requests per minute.
   - **Study Plans:** 3 requests per day.
3. **Stripe Integration:** Set up Stripe products and webhooks to manage `subscriptionTier` in the Firestore `User` document.
4. **UI Feedback:** Show "Upgrade to Pro" prompts when Free users hit their rate limit.

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*