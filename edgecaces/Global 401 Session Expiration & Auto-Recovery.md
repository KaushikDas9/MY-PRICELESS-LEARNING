# System Design & Architecture Edge Cases

A production-grade reference guide for edge cases, error handling patterns, and architectural safeguards in Bearing.

---

## 1. Global 401 Session Expiration & Auto-Recovery

### Problem Statement
When a user keeps an application tab open for an extended period (e.g., overnight) and their JWT access token expires, subsequent API fetch requests return:
```json
{
  "statusCode": 401,
  "message": "Unauthorized - Invalid Token"
}
```

### Anti-Pattern to Avoid
- Displaying raw backend JSON responses directly in the UI.
- Allowing components to crash or render broken empty states.
- Requiring the user to manually refresh or navigate away.

### Production Solution
1. **Global Interceptor (`handleGlobal401.ts`)**:
   - Integrated into feature fetchers (`planning.api.ts`, `execution.api.ts`, `auth.api.ts`).
   - On `HTTP 401`, immediately triggers `handleGlobal401()`.
2. **Hero Landing Page Redirection**:
   - Redirects to `window.location.href = '/?login=expired'`.
3. **Modal Auto-Recovery (`ExpiredSessionHandler.tsx`)**:
   - The landing page catches `?login=expired` and automatically opens `<AuthModal />` with a friendly notice: *"Your session has expired. Please log in again to continue."*

---

## 2. Parallel Task Execution in Same Time Slot

### Problem Statement
Users may run concurrent background processes, attend passive meetings while coding, or perform parallel tasks during the same time window.

### Production Solution
- **Go API Backend**: Removed strict `validateNoOverlap` blocking in `SaveSchedule`.
- **PostgreSQL Database**: Persists multiple time blocks sharing the same time slot for a date.
- **UI Banner**: `OverlapAlertBanner.tsx` displays an informative **Parallel Tasks Scheduled** notice rather than blocking schedule submission.

---

## 3. Dual Key JSON Property Parsing (Go ➔ Next.js)

### Problem Statement
Go `ScheduleDto` structs use camelCase tags (`timeBlocks`, `startTime`, `endTime`, `isFixed`, `isRunning`). Client fetchers expecting snake_case (`time_blocks`) fail to parse the array and return `null`.

### Production Solution
- All API fetchers implement dual-key fallback parsing:
```typescript
const rawBlocks = json.data?.timeBlocks || json.data?.time_blocks;
```
