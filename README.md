# Quiz App API

A REST API for a quiz application. It provides account and session management, email verification, quiz and category administration, quiz attempts and results, and file uploads. The service is built with NestJS and TypeScript, stores application data in PostgreSQL through Prisma, and uses Redis for sessions and one-time passwords.

## Contents

- [Project overview](#project-overview)
- [Technology](#technology)
- [Features](#features)
- [Architecture and data model](#architecture-and-data-model)
- [API reference](#api-reference)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Local development](#local-development)
- [Database commands](#database-commands)
- [Docker](#docker)
- [Tests](#tests)
- [Operational notes](#operational-notes)

## Project overview

This repository contains the backend API only; it does not include a web or mobile client. The application listens on port `8080` by default and prefixes application routes with `/api`. The root controller returns `Hello World!`.

Swagger UI is served at `/api`, and its generated OpenAPI JSON is available at `/api/swagger/json`.

## Technology

- Node.js 22 and TypeScript
- NestJS 11 (Express platform)
- PostgreSQL with Prisma 7
- Redis for express-session storage and OTP state
- SMTP email delivery with EJS templates
- Cloudinary file storage
- Swagger / OpenAPI
- Docker

## Features

- **Accounts and authentication:** Registration, login, logout, current-user lookup, profile updates, and password changes. Passwords are hashed with bcrypt. Authentication uses a server-side session stored in Redis and an HTTP-only `session-id` cookie; it does not use bearer-token/JWT authentication.
- **Email verification and password recovery:** Registration sends a one-time verification code. Codes expire after five minutes. Password reset is a separate send, verify, and reset flow.
- **Roles and administration:** `USER` and `ADMIN` roles. Admin endpoints can list users and update roles; quiz and category management is admin-only.
- **Categories:** Browse, search, sort, paginate, and retrieve categories; administrators can create, edit, and delete them.
- **Quizzes:** Browse and filter by category or difficulty, search and sort, and retrieve a quiz with its questions and answers. Administrators can manage quizzes, questions, and answer choices, including bulk creation.
- **Quiz attempts:** Authenticated users can create and retrieve an attempt, submit answers, and restart an attempt. Results track score, progress, completion, and submitted answers.
- **Uploads:** Authenticated uploads to Cloudinary with role-based access to upload folders. The API accepts JPEG, PNG, GIF, WebP, and PDF files up to 5 MiB.
- **Request handling:** DTO validation rejects unknown fields, Helmet security headers, response compression, CORS, and a global rate limit of 10 requests per minute (with selected read routes exempted).

## Architecture and data model

The application is organized into NestJS feature modules:

| Area | Responsibility |
| --- | --- |
| `src/auth` | Registration, session authentication, roles, user management, OTP workflows |
| `src/categories` | Category listing and administration |
| `src/quizzes` | Quiz, question, and answer management |
| `src/quiz-result` | Authenticated quiz attempts and answer submission |
| `src/uploads` | Upload and delete files through Cloudinary |
| `src/mail` | SMTP mailer and verification/reset email templates |
| `src/prisma` | Prisma client and PostgreSQL access |
| `src/lib` | Shared Redis client |
| `prisma` | Data model and database migrations |

The Prisma schema defines:

- `User`: identity, email verification status, password hash, role, optional profile image, and ban fields.
- `Category`: title, optional description/image, and related quizzes.
- `Quiz`: title, description, optional image, difficulty (`EASY`, `MEDIUM`, `HARD`), category, and questions.
- `Question`: question text, optional image and explanation, type (`SINGLE_CHOICE` or `MULTIPLE_CHOICE`), and answer choices.
- `Answer`: answer text and correctness flag.
- `QuizResult`: user and quiz references, score, total question count, progress, completion state, and JSON answer history.

Foreign-key relations cascade deletes from categories to quizzes, quizzes to questions, questions to answers, and users/quizzes to their results.

## API reference

All paths below are relative to `/api`. Protected routes require the session cookie created by `POST /api/auth/login`. Routes marked **Admin** additionally require the `ADMIN` role.

### Authentication and users

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/auth/register` | Public | Create an account and send an email-verification OTP |
| `POST` | `/auth/login` | Public | Authenticate and create a session |
| `POST` | `/auth/logout` | Session | Destroy the current session |
| `GET` | `/auth/current-user` | Public | Return the current user, or `null` |
| `GET` | `/auth/session/:sessionId` | Public | Look up session data by session ID |
| `POST` | `/auth/send-email-verification` | Public | Send another verification OTP |
| `POST` | `/auth/verify-email` | Public | Verify an email using its OTP |
| `POST` | `/auth/send-password-reset` | Public | Send a password-reset OTP |
| `POST` | `/auth/verify-password-reset` | Public | Verify the password-reset OTP |
| `POST` | `/auth/reset-password` | Public | Set a new password after OTP verification |
| `PATCH` | `/auth/update-user` | Session | Update the current user's profile |
| `PATCH` | `/auth/change-password` | Session | Change the current user's password; may revoke other sessions |
| `GET` | `/auth/admin/list-users` | **Admin** | Search, filter, sort, and paginate users |
| `POST` | `/auth/admin/set-role` | **Admin** | Update a user's role |

### Categories

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/categories` | Public | List categories; supports search, sorting, and pagination |
| `GET` | `/categories/:categoryId` | Public | Get a category |
| `POST` | `/categories` | **Admin** | Create a category |
| `PATCH` | `/categories/:categoryId` | **Admin** | Update a category |
| `DELETE` | `/categories/:categoryId` | **Admin** | Delete a category |

### Quizzes, questions, and answers

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/quizzes` | Public | List quizzes; supports search, category/difficulty filters, sorting, and pagination |
| `GET` | `/quizzes/:quizId` | Public | Get a quiz with its questions and answers |
| `POST` | `/quizzes` | **Admin** | Create a quiz |
| `PATCH` | `/quizzes/:quizId` | **Admin** | Update a quiz |
| `DELETE` | `/quizzes/:quizId` | **Admin** | Delete a quiz |
| `POST` | `/quizzes/:quizId/question` | **Admin** | Add one question to a quiz |
| `POST` | `/quizzes/:quizId/questions` | **Admin** | Add multiple questions to a quiz |
| `PATCH` | `/questions/:questionId` | **Admin** | Update a question |
| `DELETE` | `/questions/:questionId` | **Admin** | Delete a question |
| `POST` | `/questions/:questionId/answer` | **Admin** | Add one answer choice |
| `POST` | `/questions/:questionId/answers` | **Admin** | Add multiple answer choices |
| `PATCH` | `/answers/:answerId` | **Admin** | Update an answer choice |
| `DELETE` | `/answers/:answerId` | **Admin** | Delete an answer choice |

### Quiz attempts and uploads

| Method | Path | Access | Purpose |
| --- | --- | --- | --- |
| `POST` | `/quiz-result` | Session | Start an attempt for a quiz |
| `GET` | `/quiz-result?quizId=:quizId` | Session | Get the current user's result for a quiz |
| `PATCH` | `/quiz-result/:quizResultId/answer` | Session | Submit an answer |
| `PATCH` | `/quiz-result/:quizResultId/restart` | Session | Restart an attempt |
| `POST` | `/uploads/:path` | Session | Upload a multipart `file` to an allowed Cloudinary folder |
| `DELETE` | `/uploads` | Session | Delete a Cloudinary file using its `publicId` |

The upload path must start with `users`, `categories`, or `quizzes`. Uploading to `categories` and `quizzes` is restricted to administrators.

## Requirements

- Node.js 22 or compatible
- npm (the repository includes `package-lock.json`)
- A PostgreSQL database
- A Redis instance
- SMTP credentials for verification and password-reset emails
- Cloudinary credentials for upload functionality

## Configuration

Copy the example environment file and replace its placeholder values:

```bash
cp .env.example .env
```

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection URL |
| `REDIS_URL` | Redis connection URL |
| `SESSION_SECRET` | Secret used to sign session cookies |
| `SMTP_HOST` | SMTP server hostname |
| `SMTP_PORT` | SMTP server port |
| `SMTP_USERNAME` | SMTP username |
| `SMTP_PASSWORD` | SMTP password |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |
| `NODE_ENV` | Runtime environment |
| `PORT` | HTTP port (defaults to `8080`) |
| `BASE_URL` | Public base URL used in generated Swagger metadata |

Do not use the example credentials in a real environment. The current CORS origin is configured in `src/main.ts` as `http://localhost:3000`; change it in the application configuration when deploying a client at another origin.

## Local development

1. Install packages:

   ```bash
   npm ci
   ```

2. Configure `.env` with valid PostgreSQL, Redis, SMTP, and Cloudinary settings.

3. Generate the Prisma client and apply migrations to the development database:

   ```bash
   npm run db:generate
   npm run db:migrate
   ```

4. Start the API in watch mode:

   ```bash
   npm run start:dev
   ```

The API listens on `http://localhost:8080` by default. Browse the Swagger UI at `http://localhost:8080/api`.

## Database commands

| Command | Description |
| --- | --- |
| `npm run db:generate` | Generate the Prisma client |
| `npm run db:migrate` | Create/apply development migrations |
| `npm run db:migrate:deploy` | Apply committed migrations in a deployment |
| `npm run db:push` | Synchronize the schema without creating migrations |
| `npm run db:studio` | Open Prisma Studio |
| `npm run db:reset` | Reset the development database and reapply migrations |

Migration history is in `prisma/migrations`. No database seed command is currently defined.

## Docker

The provided Docker Compose configuration builds and runs the API container:

```bash
cp .env.example .env
# Edit .env with your service credentials
docker compose up --build
```

The container exposes port `8080`. Compose does not start PostgreSQL, Redis, SMTP, or Cloudinary services; configure reachable external instances in `.env`. The Docker image generates the Prisma client and builds the NestJS application.

## Tests

```bash
npm test
npm run test:e2e
npm run test:cov
```

The tracked tests currently cover the basic root `Hello World!` response; they do not represent comprehensive coverage of authentication, quiz workflows, or integrations.

## Operational notes

- Set a unique, strong `SESSION_SECRET` before deployment. The application currently falls back to the literal value `secret` if the variable is missing.
- The session cookie is HTTP-only, but the current configuration sets `secure: false`. Use HTTPS-aware cookie settings in production.
- The current Swagger metadata derives URLs from `BASE_URL`, so set that value to the deployed service URL.
- Redis, PostgreSQL, SMTP, and Cloudinary are external dependencies; local startup and the Compose file do not provision them.
- The Redis client is created in `src/lib/redis.ts`, but the repository does not explicitly call its `connect()` method. Confirm Redis connection initialization before relying on sessions or OTP workflows.
- The Swagger description mentions achievements, but there is no corresponding achievement model or API module in the current repository.
