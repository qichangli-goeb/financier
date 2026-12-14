# financier

A personal finance manager for recording and editing transactions.

## Stack

- **Backend:** Java 21, Spring Boot, Flyway, PostgreSQL (`backend/`)
- **Frontend:** React, TypeScript, Vite (`frontend/`)

## Running locally

The backend needs a PostgreSQL database; connection settings are in
`backend/src/main/resources/application.properties`.

```bash
cd backend && ./gradlew bootRun
```

```bash
cd frontend && npm install && npm run dev
```
