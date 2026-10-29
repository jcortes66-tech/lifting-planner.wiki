# Architecture

Living description of the proposed system, before implementation details are finalized.

## Status

Mobile client (React Native/Expo) communicating with a Node.js backend API (Express). See [[Supporting Technology]].

## Proposed components

| Component | Responsibilities | Technology | Status |
|---|---|---|---|
| Mobile client | Logging UI, progress display | React Native + Expo | Selected |
| Application API | Endpoints for logging, goals, recommendations | Node.js + Express | Selected |
| Business logic | Progressive overload rules | Node.js (JavaScript) | Proposed |
| Data access | Persist logs, goals, progress | TBD — see [[Supporting Technology]] | To be evaluated |

## Data

**`exercises`** (lookup table, keeps exercise names consistent)

| Field | Type | Notes |
|---|---|---|
| `id` | integer, PK | |
| `name` | text, unique |  |
| `muscle_group` | text | |

**`logged_sets`** (a single logged set)

| Field | Type | Notes |
|---|---|---|
| `id` | integer, PK | |
| `user_id` | integer | No auth yet — hardcoded to `1` for now |
| `exercise_id` | integer, FK → `exercises.id` | |
| `weight` | number | |
| `reps` | integer | |
| `rpe` | integer, nullable | 1–10, optional |
| `logged_at` | datetime | defaults to now |

Example `POST /api/logs` body:
```json
{
  "exercise_id": 1,
  "weight": 135,
  "reps": 8,
  "rpe": 7
}
```

## Data flow

Mobile app → backend API → business logic applies overload rules → data layer stores result → response returned to app. Endpoints beyond the current `GET /api/test` aren't defined yet.

## Still to document

- Deployment/hosting, authentication and security
- Target users and realistic phase 1 (logging) vs. phase 2 (recommendations) timeline

## Decisions

| Decision | Status | Rationale |
|---|---|---|
| Node.js + Express for the backend | Selected | Keeps the stack in one language (JS/TS) alongside the mobile app; cheap to switch from the earlier Java prototype before more logic was built on it |
| React Native + Expo for mobile | Selected | Matches scope (mobile app, testable via Expo Go) |
| Database | To be determined | — |