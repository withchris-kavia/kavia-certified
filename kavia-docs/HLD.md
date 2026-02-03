<!--
MongoDB Document Metadata:
- Original File Path: docs/architecture/HLD.md
- Operation: write
- Timestamp: 2026-02-02T15:32:59.681235+00:00
- Restored At: 2026-02-03T06:39:30.238317+00:00
- Task ID: cmb7136238
-->

# LMS Project High-Level Design (HLD)

## Overview

This document describes the High-Level Design (HLD) for the Kavia Certified Engineer Learning Management System (LMS). The LMS is intended to mimic the structure and experience of learn.deeplearning.ai style courses, including a course overview, ordered modules, ordered lessons within modules, assessment content, and learner progress tracking.

The target architecture has three containers:

1. **lms_frontend**: Next.js web application (port **3000**).
2. **lms_backend**: FastAPI service providing REST APIs (port **3001**).
3. **lms_database**: PostgreSQL database (port **5001** per the request; note that the current database scripts use **5000**).

The codebase currently contains a well-defined PostgreSQL schema (and seed scripts) for course structure, assessments, and progress tracking. The backend and frontend containers are present as directories but do not currently include application source files in this repository snapshot; this HLD therefore specifies the intended design and contracts that align with the existing database schema and the work item requirements.

## Architecture Diagram

At a high level, the system is composed of three runtime containers:

- The **lms_frontend** (Next.js) serves the learner UI, renders pages, and calls backend APIs.
- The **lms_backend** (FastAPI) exposes REST endpoints for authentication, course browsing/enrollment, lesson access, progress recording, and quiz submission. It is responsible for authorization checks and translating requests into database queries/transactions.
- The **lms_database** (PostgreSQL) is the system of record for users, roles, course/module/lesson content, enrollments, per-lesson progress, assessments, responses, and supporting content (key terms and resources).

The architecture can be described as a classic three-tier web application:

- **Presentation tier**: Next.js UI (header/sidebar/main/footer layout; light theme).
- **Application tier**: FastAPI service with domain modules and API routers.
- **Data tier**: PostgreSQL schema described in `lms_database/DATABASE_README.md`.

## Core Components

### lms_frontend (Next.js, port 3000)

The frontend is responsible for rendering the learner experience, providing navigation through courses/modules/lessons, and collecting user interactions (progress updates, quiz submissions). The visual style should follow the provided style guide: a light theme, modern minimalistic UI, with a header, left sidebar for course navigation, main content area, and footer for resources.

Key frontend components and pages (intended):

1. **Authentication pages**
   - Login page: collects email/password, obtains an access token.
   - Registration page (optional for initial release): creates a user account.

2. **Course catalog and course detail**
   - Course list page: lists available courses.
   - Course detail page: shows course overview, modules list, and enrollment action.

3. **Learning experience**
   - Module list in sidebar: ordered modules for enrolled course.
   - Lesson view page: shows lesson title, summary, video player (using lesson `video_url`), and related key terms/resources.
   - Quiz/assessment view: renders module assessments and collects responses.

4. **Progress views**
   - Progress dashboard: shows completion status by module/lesson, and course completion summary.

5. **Frontend services/utilities**
   - API client module for calling backend endpoints.
   - Auth state management (token storage, refresh strategy if added).
   - Route guards for authenticated areas.
   - Error and loading state patterns.

### lms_backend (FastAPI, port 3001)

The backend provides REST APIs and contains the business logic for the LMS. It mediates access to the database and enforces authentication and authorization rules.

Key backend components (intended):

1. **API routers / controllers**
   - Auth router: login/logout, register (optional), token verification.
   - Courses router: list courses, get course detail, list modules and lessons for a course.
   - Enrollment router: enroll/unenroll (if supported), get enrollment status.
   - Lessons router: get lesson detail/content.
   - Progress router: get progress summary, update progress for a lesson.
   - Assessments router: list assessments for a module, submit assessment responses, return results.

2. **Domain services**
   - Authentication service: password verification, token issuance (e.g., JWT), user lookup.
   - Course service: course/module/lesson retrieval, ordering logic.
   - Enrollment service: create and manage enrollments and status transitions.
   - Progress service: idempotent update of lesson progress, tracking last accessed/completed timestamps.
   - Assessment service: retrieve questions, score responses, store responses.

3. **Data access layer**
   - Database session/connection management.
   - Repository layer mapping tables to domain entities (ORM or query builder).

4. **Cross-cutting concerns**
   - Input validation and structured error responses.
   - Authorization checks (learner vs admin).
   - Observability: request logging, error logging, and metrics (planned).

### lms_database (PostgreSQL)

The database schema currently exists and is documented in `kavia-certified-engineer-learning-platform-313217/lms_database/DATABASE_README.md`. The schema models the core LMS domain.

Key entities (as implemented today):

1. **roles**
   - Stores role definitions such as learner and admin.

2. **users**
   - Stores authentication and profile data, including password hash and role association.

3. **courses**
   - Stores course-level metadata (id, title, overview, total duration).

4. **modules**
   - Stores modules belonging to a course, ordered by `display_order`.
   - Stores prerequisites as a `TEXT[]` array of prerequisite module titles.

5. **lessons**
   - Stores ordered lessons within modules, including a per-lesson `video_url`.

6. **enrollments**
   - Tracks user enrollment to courses with a unique constraint `(user_id, course_id)` and status.

7. **progress**
   - Tracks per-user per-lesson completion with a unique constraint `(user_id, lesson_id)`.

8. **assessments**
   - Stores module-level assessment questions, supporting short-answer and multiple-choice.

9. **assessment_responses**
   - Stores learner submissions to assessments and whether they were correct.

10. **module_key_terms**
    - Stores key vocabulary terms per module.

11. **module_resources**
    - Stores resource links per module.

## Data Flow

The system’s data movement follows a standard pattern:

1. The frontend initiates an action (e.g., login, enroll, view lesson).
2. The frontend calls the backend REST API over HTTP.
3. The backend authenticates and authorizes the request.
4. The backend reads/writes data in PostgreSQL using transactional operations when needed.
5. The backend returns JSON responses to the frontend.
6. The frontend updates UI state based on the response.

Key data flows include:

- **Content retrieval**: courses → modules → lessons, always in display order.
- **Enrollment management**: create/update enrollment rows and status.
- **Progress tracking**: create or update `progress` rows, set timestamps.
- **Assessments**: retrieve questions from `assessments`, store `assessment_responses`, compute results.

## Integration Points

### Internal integrations

1. **Frontend → Backend (HTTP REST)**
   - The frontend is a pure client of the backend APIs. It should not access the database directly.

2. **Backend → PostgreSQL**
   - The backend is the only service that should have database credentials.

### External dependencies

The repository currently includes a separate **database visualizer** tool under `lms_database/db_visualizer` (Node/Express) which can connect to Postgres and browse tables. This is not part of the core LMS runtime, but it is a useful operational/debugging tool.

No other external service dependencies are present in this repository snapshot.

## Technology Stack

### Frontend (planned)
- **Next.js** (React framework) for SSR/CSR hybrid web app.
- Light theme and modern minimalistic UI aligned with the provided style guide.

### Backend (planned)
- **FastAPI** for REST APIs.
- JWT-based authentication (recommended for stateless sessions).
- PostgreSQL driver / ORM (implementation choice to be made in backend container).

### Database (implemented)
- **PostgreSQL** as system-of-record.
- Database setup scripts in `lms_database/startup.sh` and schema described in `lms_database/DATABASE_README.md`.
- Seed scripts in `lms_database/seed_remaining_data.sql` and `lms_database/seed_assessments.sql`.

## Key Design Decisions

1. **Three-container separation**
   - Separating UI, API, and data layers reduces coupling and allows independent scaling and deployment.

2. **Relational modeling of course structure**
   - Courses, modules, lessons, and related content are modeled relationally with ordering fields (`display_order`) to support stable navigation.

3. **Idempotent progress tracking**
   - `progress` is keyed uniquely by `(user_id, lesson_id)` so that updates can be retried safely and progress is easy to query per user.

4. **Assessments stored at module scope**
   - `assessments` are linked to `modules`, reflecting a typical course structure where quizzes are module-based rather than lesson-based.

5. **Per-lesson video URL in database**
   - `lessons.video_url` supports lesson-specific content sources, matching the course JSON concept (`videoUrl`) used in the course content definition.

6. **Role-based access modeling**
   - The presence of `roles` and `users.role_id` indicates the system is intended to support role-based access control (RBAC), at minimum learner/admin.

## Scalability & Performance

The initial scale target is typical of a small-to-medium LMS deployment. The main performance drivers are read-heavy content delivery and frequent progress writes.

Key scalability and performance considerations:

1. **Backend API scaling**
   - The FastAPI container can be horizontally scaled behind a load balancer because session state should be stateless (JWT).

2. **Database indexing**
   - Ensure indexes exist (or are added later) for:
     - `enrollments(user_id, course_id)` (already enforced unique).
     - `progress(user_id, lesson_id)` (already enforced unique).
     - Foreign keys in read paths: `modules(course_id)`, `lessons(module_id)`, `assessments(module_id)`.

3. **Read path optimization**
   - Common queries include listing modules/lessons in order for a course and retrieving progress for a user. These should be optimized by ordering on `display_order` and using joins similar to the examples in `DATABASE_README.md`.

4. **Caching (future)**
   - Course/module/lesson metadata is relatively static and can be cached at the API layer or via CDN at the frontend layer when appropriate.

5. **Pagination**
   - Course list and potentially admin views should use pagination to avoid loading too much data at once.

## Security Considerations

1. **Authentication**
   - Users authenticate via email/password stored as a hash (`users.password_hash`). The backend must never return password hashes.
   - Use access tokens (e.g., JWT) to authenticate API calls.

2. **Authorization**
   - Role-based authorization using `roles` and `users.role_id`.
   - Learners should only be able to read course content and manage their own enrollments/progress/responses.
   - Admin-only endpoints (future) for content management and user management.

3. **Transport security**
   - Use HTTPS in any production deployment (TLS termination at gateway/load balancer).

4. **Input validation**
   - Enforce strong validation on request bodies (especially assessment submission payloads).
   - Sanitize and validate any identifier values (course_id, module_id, lesson_id).

5. **Database security**
   - Restrict DB credentials to backend only.
   - Use least-privilege DB role for the backend.

6. **Secrets management**
   - The repository note indicates `.env` is currently empty. In a real deployment, secrets (DB password, JWT signing key) must be supplied via environment variables or a secret manager and never committed.

## API Design

The following REST API endpoints represent the key API surface needed to support authentication, course discovery, enrollment, lesson viewing, progress tracking, and quiz submission. Exact payload shapes are a contract to be finalized during backend implementation, but they should align with the existing database fields.

### Authentication

- `POST /api/auth/login`
  - Request: `{ "email": "...", "password": "..." }`
  - Response: `{ "access_token": "...", "token_type": "bearer", "user": { ... } }`

- `POST /api/auth/register` (optional initial version)
  - Request: `{ "email": "...", "password": "...", "first_name": "...", "last_name": "..." }`
  - Response: `{ "user": { ... } }`

- `GET /api/auth/me`
  - Headers: `Authorization: Bearer <token>`
  - Response: `{ "id": ..., "email": "...", "role": "...", ... }`

### Courses, modules, lessons

- `GET /api/courses`
  - Response: list of courses from `courses`

- `GET /api/courses/{course_id}`
  - Response: course detail from `courses`

- `GET /api/courses/{course_id}/modules`
  - Response: ordered modules from `modules` for the course

- `GET /api/modules/{module_id}/lessons`
  - Response: ordered lessons from `lessons` for the module

- `GET /api/lessons/{lesson_id}`
  - Response: lesson detail including `video_url`, `summary`, and ordering

### Enrollment

- `POST /api/courses/{course_id}/enroll`
  - Creates or updates `enrollments` for the authenticated user.
  - Response: enrollment status

- `GET /api/courses/{course_id}/enrollment`
  - Returns enrollment status for authenticated user.

### Progress tracking

- `GET /api/courses/{course_id}/progress`
  - Returns progress by lesson for the authenticated user (join across modules/lessons/progress).

- `PUT /api/lessons/{lesson_id}/progress`
  - Request: `{ "completed": true/false }` (and optionally `last_accessed_at`)
  - Writes to `progress` table (upsert behavior based on unique `(user_id, lesson_id)`).

### Assessments / quizzes

- `GET /api/modules/{module_id}/assessments`
  - Returns ordered questions from `assessments` for the module.

- `POST /api/assessments/{assessment_id}/responses`
  - Request: `{ "response": "..." }`
  - Backend scores and stores a row in `assessment_responses`.
  - Response: `{ "is_correct": true/false, "correct_answer": "..." }` (whether to return correct answer may depend on product policy).

- `POST /api/modules/{module_id}/assessment-submissions` (optional batch submission)
  - Request: `{ "responses": [{ "assessment_id": 1, "response": "..." }, ...] }`
  - Response: per-question results and module score summary.

## Data Model (ERD Description)

The existing schema supports the following relationships:

- **roles (1) → users (many)**
  - `users.role_id` references `roles.id`.

- **courses (1) → modules (many)**
  - `modules.course_id` references `courses.id`.

- **modules (1) → lessons (many)**
  - `lessons.module_id` references `modules.id`.

- **users (many) ↔ courses (many) via enrollments**
  - `enrollments.user_id` references `users.id`.
  - `enrollments.course_id` references `courses.id`.
  - Unique constraint on `(user_id, course_id)`.

- **users (many) ↔ lessons (many) via progress**
  - `progress.user_id` references `users.id`.
  - `progress.lesson_id` references `lessons.id`.
  - Unique constraint on `(user_id, lesson_id)`.

- **modules (1) → assessments (many)**
  - `assessments.module_id` references `modules.id`.

- **users (1) → assessment_responses (many)**
  - `assessment_responses.user_id` references `users.id`.

- **assessments (1) → assessment_responses (many)**
  - `assessment_responses.assessment_id` references `assessments.id`.

- **modules (1) → module_key_terms (many)**

- **modules (1) → module_resources (many)**

This structure is sufficient to represent a typical course with ordered modules and lessons, and to track enrollment and progress per user, plus assessments and assessment submissions.

## Data Flow and Sequence Scenarios

### Scenario 1: Login

1. User opens frontend login page.
2. Frontend posts credentials to `POST /api/auth/login`.
3. Backend verifies credentials against `users.email` and `users.password_hash`.
4. Backend issues an access token and returns user profile.
5. Frontend stores token (e.g., HTTP-only cookie or in-memory + refresh strategy; to be decided) and transitions to course catalog.

### Scenario 2: Enroll in course

1. Authenticated user selects a course and clicks “Enroll”.
2. Frontend calls `POST /api/courses/{course_id}/enroll` with bearer token.
3. Backend validates user is allowed to enroll and creates a row in `enrollments` (or sets status to active if re-enrolling).
4. Backend returns enrollment status.
5. Frontend updates UI to show module navigation enabled.

### Scenario 3: View lesson

1. User navigates to module/lesson via sidebar.
2. Frontend calls `GET /api/lessons/{lesson_id}`.
3. Backend returns lesson metadata including `video_url`.
4. Frontend renders the lesson page with video player and summary.

Optionally, on lesson open:
5. Frontend calls `PUT /api/lessons/{lesson_id}/progress` to set `last_accessed_at` and ensure a `progress` row exists.

### Scenario 4: Record progress (lesson completion)

1. User marks lesson as completed (or completion is detected at end of video).
2. Frontend calls `PUT /api/lessons/{lesson_id}/progress` with `{ "completed": true }`.
3. Backend upserts into `progress`:
   - If row exists, set `completed=true`, set `completed_at=now()`.
   - If not, create row, set `completed=true`, set timestamps.
4. Backend returns updated progress state.
5. Frontend updates sidebar checkmarks and progress dashboard.

### Scenario 5: Quiz submission

1. User opens module assessment view.
2. Frontend calls `GET /api/modules/{module_id}/assessments`.
3. Backend returns questions from `assessments`, ordered by `display_order`.
4. User submits responses.
5. Frontend posts each response to `POST /api/assessments/{assessment_id}/responses` (or uses a batch endpoint).
6. Backend scores response, stores `assessment_responses` row, and returns per-question result.
7. Frontend renders results and updates progress dashboard (optionally).

## Deployment / Runtime Overview

The work item expects the following ports:

- **lms_frontend**: port **3000**
- **lms_backend**: port **3001**
- **lms_database**: port **5001**

However, the current database scripts and documentation in the repository use port **5000**:

- `lms_database/DATABASE_README.md` and `lms_database/db_connection.txt` specify `localhost:5000`.
- `lms_database/startup.sh` sets `DB_PORT="5000"` and writes a connection string using port 5000.

This means the current repository state is aligned to a Postgres runtime at **5000**, not 5001. If the preview system mandates **5001**, the database startup configuration would need to be adjusted (outside the scope of this documentation-only task). Until then, the HLD should treat **5000** as the “implemented” port and **5001** as the “target preview” port.

Runtime interactions:

- Browser → Next.js (3000)
- Next.js → FastAPI (3001) via HTTP
- FastAPI → Postgres (5000 today; 5001 target) via PostgreSQL protocol

## Configuration / Environment Considerations

- The request notes that `.env` is currently empty. In a production-grade setup, the following environment variables would typically be required:
  - Backend:
    - Database connection string (host, port, db, user, password)
    - JWT signing key / token configuration
    - CORS allowed origins (for frontend URL)
  - Frontend:
    - Backend API base URL (e.g., `http://localhost:3001`)
- The database container already maintains connection information in:
  - `lms_database/db_connection.txt` (connection command)
  - `lms_database/db_visualizer/postgres.env` (environment variables for the DB visualizer)
- For consistency and operational clarity, a future enhancement should establish a single “source of truth” for ports and connection strings (for example, a root `.env` file or per-container env files committed as templates).

## Risks and Assumptions

1. **Backend and frontend implementation is not present in this snapshot**
   - This HLD describes intended containers and interfaces, but the Next.js/FastAPI code is not available in the repository structure shown. Implementation should validate and refine this document.

2. **Port mismatch risk (5000 vs 5001)**
   - Current database scripts use port 5000. The work item requests port 5001. This mismatch can cause runtime integration failures unless aligned.

3. **Authentication details are not yet implemented**
   - The schema includes `password_hash`, but password hashing algorithm, token strategy, and session management are not defined in code here. A secure baseline (bcrypt/argon2 + JWT) is assumed.

4. **Assessment scoring policy**
   - The schema supports correct answers and correctness flags. Whether to reveal the correct answer immediately is a product decision and has implications for integrity.

5. **Course content source**
   - There is course JSON content under `kavia-docs/kavia_certified_engineer_foundations.json`, while the database stores normalized rows. It is assumed that a content ingestion process exists or will be built to populate the database from the JSON source-of-truth.

## Future Enhancements

1. **Admin content management**
   - Admin UI and APIs for creating/editing courses, modules, lessons, and assessments.

2. **Better progress analytics**
   - Module-level and course-level aggregate progress, time spent, and completion analytics.

3. **Richer lesson content**
   - Support for interactive code editors, embedded exercises, and lesson assets beyond video.

4. **Scoring and certification**
   - Aggregate assessment results and generate completion/certification artifacts.

5. **Notifications**
   - Email or in-app notifications for course milestones or reminders.

6. **Caching and CDN**
   - Cache immutable content responses and serve static assets via CDN for improved performance.

7. **Operational hardening**
   - Centralized structured logging, distributed tracing, dashboards, and alerting.

8. **Configuration standardization**
   - Provide example env templates, unify port configuration, and formalize local vs preview vs production configuration profiles.
