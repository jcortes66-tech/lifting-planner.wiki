# Supporting Technology

Selected = already in the codebase. Proposed/To be evaluated = still open.

## Stack overview

| Area | Technology | Status |
|---|---|---|
| Backend | Java 21, Maven, Javalin | Selected |
| Mobile | React Native, Expo, expo-router, TypeScript | Selected |
| Database | To be evaluated |
| Testing / CI | Not yet set up | To be evaluated |
| Version control | Git / GitHub | Selected |

## Structure

Mobile app (React Native/Expo) talks to a Java backend (Javalin) over a JSON REST API, currently running on port 8080. Only endpoint so far: `GET /api/test`.

## Open decisions

- Database 
- Authentication approach, if any
- Backend hosting
- Testing setup for backend and mobile