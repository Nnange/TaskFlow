# TaskFlow

A full-stack task management application with JWT authentication, email verification, and a clean todo interface.

## Tech Stack

**Frontend**
- React 19 + TypeScript, Vite
- Redux Toolkit (auth state)
- Tailwind CSS, React Router v7
- Axios, Vitest (unit tests)

**Backend**
- Spring Boot 4, Java 25
- Spring Security + JWT (jjwt)
- Spring Data JPA + PostgreSQL
- Spring Mail (Gmail SMTP)

**DevOps**
- Docker + Docker Compose
- Jenkins CI/CD pipeline

## Features

- User registration with **email verification** (24-hour token)
- JWT-based login with automatic session expiration
- **Forgot / reset password** via email (10-minute token)
- Per-user todo list: create, edit, toggle complete, delete
- Soft-delete (hide) and bulk clear completed tasks
- Protected routes — unauthenticated users redirected to `/login`

## Project Structure

```
TaskFlow/
├── todo-frontend/      # React + TypeScript SPA
├── todo-backend/       # Spring Boot REST API
├── docker-compose.yml
└── Jenkinsfile
```

## Running Tests

```bash
cd todo-frontend
npm run test          # run tests
npm run coverage      # coverage report
```

## CI/CD

The Jenkins pipeline (`Jenkinsfile`) supports `local`, `dev`, and `prod` profiles. On each run it:

1. Checks out `main`
2. Installs dependencies, runs frontend tests, builds the React app
3. Packages the Spring Boot JAR (secrets injected via Jenkins credentials)
4. Builds and tags Docker images (`<version>-<build-number>`)
5. Deploys via `docker compose up -d`


## Environment Variables

**Frontend** (`.env.*`)

| Variable | Description |
|----------|-------------|
| `VITE_API_BASE_URL` | Backend base URL |

**Backend** (`application-<profile>.properties` + `secrets.properties`)

| Variable | Description |
|----------|-------------|
| `spring.datasource.password` | PostgreSQL password |
| `spring.gmail.password` | Gmail app password for SMTP |
| `SECRET_KEY` | JWT signing secret |
