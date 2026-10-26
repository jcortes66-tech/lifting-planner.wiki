# Architecture

Living description of the proposed system, before implementation details are finalized.

## Status

Mobile client (React Native/Expo) communicating with a Java backend API (Javalin). See [[Supporting Technology]].

## Proposed components

| Component | Responsibilities | Technology | Status |
|---|---|---|---|
| Mobile client | Logging UI, progress display | React Native + Expo | Selected |
| Application API | Endpoints for logging, goals, recommendations | Javalin (Java) | Selected |
| Business logic | Progressive overload rules | Java | Proposed |
| Data access | Persist logs, goals, progress | TBD — see [[Supporting Technology]] | To be evaluated |

## Data flow

Mobile app → backend API → business logic applies overload rules → data layer stores result → response returned to app. Endpoints beyond the current `GET /api/test` aren't defined yet.

## Still to document

- Data model, deployment/hosting, authentication and security
- Target users and realistic phase 1 (logging) vs. phase 2 (recommendations) timeline

## Decisions

| Decision | Status | Rationale |
|---|---|---|
| Javalin for the backend | Selected | Lightweight, minimal boilerplate |
| React Native + Expo for mobile | Selected | Matches scope (mobile app, testable via Expo Go) |
| Database | To be determined | — |