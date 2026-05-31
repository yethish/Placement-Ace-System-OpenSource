# Passwordless Remote Sync Walkthrough

This document summarizes the changes made to implement a robust, cross-device authentication flow using Firebase Email Links and Server-Sent Events (SSE).

## Objective
Enable a "Laptop -> Phone -> Laptop" authentication flow where a user initiates a sign-in on their laptop, completes it via a magic link on their phone, and is automatically logged into their laptop session without manual intervention.

## Key Implementation Details

### 1. Robust Custom Token Generation (`src/app/actions.ts`)
The `completeRemoteLoginAction` resolves the authenticated user record from Firebase Auth using `adminAuth.getUserByEmail(email)` to retrieve the correct `uid` before calling `createCustomToken(uid)`.
- **New User Support**: `updateLoginHistory` uses `set({ ... }, { merge: true })`. This ensures that users signing in via Magic Link for the very first time have their Firestore `User` profile automatically initialized with default values (Easy/Medium/Hard counts, problem lists, etc.), preventing dashboard crashes.

### 2. Server-Sent Events (SSE) Sync System (`src/app/api/session-sync/route.ts`)
To overcome Firestore security rule limitations for unauthenticated laptop sessions, I implemented a server-side notification channel.
- **API Route**: A new Next.js API route that establishes a `text/event-stream` connection.
- **Bypassing Rules**: The route uses the Firebase Admin SDK to listen for changes to the `LoginSessions` collection. Since it runs on the server, it can safely stream the "completed" status and Custom Token back to the unauthenticated laptop browser.
- **Automatic Cleanup**: The stream includes a keep-alive heartbeat and automatically unsubscribes from Firestore if the client disconnects.

### 3. Frontend State Management (`src/app/login/page.tsx`)
- **SSE Integration**: The login page now uses the standard `EventSource` API to listen for the "completed" signal from the server.
- **Session Persistence**: Added a branch to the magic link detection logic to restore the "Waiting for phone..." UI if a user refreshes their laptop browser while a remote session is still active.
- **Data Integrity**: When a phone approves a remote login, it now clears its local Zustand stores before redirecting to the dashboard. This prevents stale data from previous sessions from leaking into the new authenticated view.

## Verification

### Automated Test Script
I created a comprehensive test script in `scratch/test-remote-login.mjs` that:
1. Simulates a laptop opening a new session.
2. Connects to the real SSE endpoint.
3. Simulates a phone approving the login in the background.
4. Verifies that the laptop receives the Custom Token via the SSE stream.

**Test Run Result:**
```
[1] Laptop generates Session ID: ...
[2] Session written to Firestore as 'pending'
[3] Laptop connecting to SSE...
[4] SSE Connected!
[5] Simulating Phone approving...
>>> [6] RECEIVED SSE EVENT FROM SERVER! <<<
SUCCESS! Laptop received custom token.
[7] Test complete. Passed!
```

## How to Test Manually
1. Open the login page on your laptop.
2. Select "Sign In with Magic Link" and enter your email.
3. Your laptop will show "Waiting for phone...".
4. Open the email on your mobile device and click the link.
5. Once your phone confirms "Phone Verified!", your laptop will automatically log in and redirect to the dashboard.

---

> *Last updated: May 31, 2026 at 01:10 PM  ·  Updated by: Yethish PV*