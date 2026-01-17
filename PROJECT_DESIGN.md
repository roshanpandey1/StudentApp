# StudentApp — Architecture & Design (HLD & LLD)

This document describes the StudentApp project: high-level architecture, low-level design, data model, API specification, authentication flow, deployment/run steps, troubleshooting, and recommended next steps. Use this as a single reference for developers onboarding to the repo.

---

## Table of contents

- Project summary
- High-level architecture
- Components & responsibilities
- Data model (tables)
- API specification
- Authentication & authorization flow
- Database wrapper details (mssql -> mysql2 compatibility)
- S3 / media handling
- Error handling, logging and observability
- Run & development steps
- Common issues & troubleshooting
- Security considerations
- Suggested improvements & next steps
- Changelog of major fixes

---

## Project summary

StudentApp is a two-tier web application for managing students, sections, and recorded video content. It includes:

- A React frontend (`client/`) used by students and admins.
- An Express backend (`server/`) providing REST APIs.
- A SQL Server database accessed through a compatibility wrapper.
- AWS S3 for video storage and signed playback URLs.

Primary user roles:

- Student: view assigned sections, list and play videos for assigned sections.
- Admin: manage sections, create students and assign sections, upload videos.

---

## High-Level Architecture

- Client (React) <-> Server (Express REST API) <-> Database (SQL Server)
- Server interacts with AWS S3 for video upload and signs S3 URLs for playback
- JWT is used for authentication; frontend stores token in localStorage and sends `Authorization` header.

The server exposes routes grouped by responsibility (auth, admin, students, sections, videos).

---

## Components & responsibilities

- client/

  - React SPA using `AuthContext` for authentication state.
  - Pages include `StudentDashboard`, `Login`, `AdminDashboard` (admin pages not fully listed here).
  - Uses axios; `AuthContext` sets `axios.defaults.headers.common['Authorization']` after login.

- server/
  - `index.js`: app bootstrap, middleware, route mounting, CORS and body parsing.
  - `routes/`: route handlers:
    - `auth.js`: login, /me endpoint
    - `students.js`: student-facing endpoints (requires `authenticate`)
    - `admin.js`: admin operations (requires `authenticate` + `requireAdmin`)
    - `sections.js`: CRUD for sections
  - `middleware/auth.js`: JWT verification and population of `req.user`
  - `config/database.js`: mssql connection pool and mysql2-like query interface (see below)
  - `config/s3.js`: upload helpers and `getSignedUrl`

---

## Data model (tables)

Primary tables (created in `config/database.js` initializer):

- users

  - id (INT, PK, IDENTITY)
  - name NVARCHAR(100)
  - email NVARCHAR(100) UNIQUE
  - password_hash NVARCHAR(255)
  - role NVARCHAR(20) ('admin' | 'student')
  - created_at, updated_at

- sections

  - id (INT, PK, IDENTITY)
  - name NVARCHAR(100) UNIQUE
  - description NVARCHAR(MAX)

- user_sections (many-to-many)

  - id (INT, PK, IDENTITY)
  - user_id INT (FK -> users.id)
  - section_id INT (FK -> sections.id)
  - assigned_at DATETIME
  - unique_user_section constraint on (user_id, section_id)

- videos
  - id (INT, PK, IDENTITY)
  - title NVARCHAR(255)
  - section_id INT (FK -> sections.id)
  - s3_key NVARCHAR(500)
  - s3_url NVARCHAR(MAX)
  - uploaded_by INT (FK -> users.id)
  - created_at, updated_at

---

## API specification (summary)

NOTE: All `server` endpoints are mounted under `/api` in `index.js` (verify the exact prefix in that file).

Authentication

- POST /api/auth/login
  - body: { email, password }
  - returns: { token, user }
- GET /api/auth/me
  - requires Authorization header: `Bearer <token>`
  - returns: { user }

Student-facing (requires auth, student role)

- GET /api/students/sections
  - returns: { sections: [{ id, name, description }] }
- GET /api/students/videos
  - returns list of videos accessible to user across sections with signed video URLs
- GET /api/students/sections/:sectionId/videos
  - resolves sectionId from param/query/body (server accepts all three), validates access, returns videos for that section with signed URLs

Admin-facing (requires admin role)

- POST /api/admin/students
  - body: { name, email, password, sectionIds: [1,2] }
  - Creates user, assigns sections. Returns created user id.
- PUT /api/admin/students/:id/sections
  - body: { sectionIds: [...] }
  - Replace assigned sections for a student
- POST /api/admin/videos
  - multipart upload: video file + fields { title, sectionId }
  - Uploads to S3 and stores metadata (uploaded_by = req.user.id)

CRUD for sections

- GET /api/sections
- POST /api/sections (admin)
- PUT /api/sections/:id (admin)
- DELETE /api/sections/:id (admin)

Refer to route files in `server/routes/` for exact request/response shapes and validations.

---

## Authentication & authorization flow

1. Login -> server issues JWT with payload containing userId (signed with JWT_SECRET).
2. Client stores token in localStorage and sets axios default Authorization header.
3. On protected requests, `middleware/auth.js` extracts token, verifies it, then queries DB for user by decoded.userId and sets `req.user`.
4. Routes rely on `req.user.id` to scope results and on `requireAdmin` to guard admin routes.

Important: If the client calls protected endpoints before `AuthContext` completes fetching the current user or setting axios defaults, server will see no token and return 401. StudentDashboard was updated to wait for `loading` from `AuthContext` before calling protected endpoints.

---

## Database wrapper details (important low-level note)

`server/config/database.js` provides a `getPool()` and `createQueryInterface(pool)` exposing `pool.query(sql, params)`.

Key behaviors:

- Replaces `?` placeholders with `@p0`, `@p1`, ... and binds parameters using `request.input(paramName, sqlType, value)`.
- For `INSERT` queries the wrapper rewrites the query to include `OUTPUT INSERTED.id`, executes, and returns a structure compatible with mysql2-style code: `[rows, { insertId }]` — i.e. the insertId is returned in the second element (meta). Many existing route handlers assumed `result.insertId` from the first element and caused `undefined` user ids; we updated the handlers to destructure `[rows, meta]` and use `meta.insertId`.
- Converts `GROUP_CONCAT(...)` references to `STRING_AGG(...)` for SQL Server compatibility.

When adding new INSERT code, follow the pattern:

```js
const [rows, meta] = await pool.query("INSERT ...", params);
const id = meta.insertId;
```

---

## S3 / media handling

- Uploads are handled by an upload middleware configured in `server/config/s3.js` (multer S3 or equivalent). The admin video upload route stores the returned S3 key and location in the `videos` table.
- For playback, student routes call `getSignedUrl(keyOrUrl)` to produce a time-limited URL which the frontend passes to `ReactPlayer`.
- Server logs intentionally mask the full secret; only a token preview is logged.

---

## Error handling, logging & observability

- Routes use try/catch and return 500 with a generic message on unhandled errors.
- For development we use `console.log` extensively. We added a `debugRequest(req)` helper to print method, path, user (id, email, role), params, query, body, auth presence and a masked token preview.
- Recommended: replace console logging with a structured logger (pino/winston) and add log levels and centralized error reporting.

---

## Run & development steps

1. Copy `.env` template to `server/.env` and fill values (DB, JWT_SECRET, S3 keys).

   - NOTE: DO NOT commit `.env` to version control. Rotate any secrets accidentally committed.

2. Install and run backend

```powershell
cd C:\src\server
npm install
npm run dev   # starts nodemon or node server (verify script in package.json)
```

3. Install and run frontend

```powershell
cd C:\src\client
npm install
npm start
```

4. Use the React UI or Postman to test endpoints. Login first to get a JWT.

---

## Common issues & troubleshooting

- Error: "Cannot insert the value NULL into column 'user_id'" during section assignment

  - Cause: code used the wrong `insertId` location from the DB wrapper (was reading result.insertId when wrapper returned insertId in second return element).
  - Fix: destructure `[rows, meta]` and use `meta.insertId` for new-insert ids. This fix was applied to `server/routes/admin.js` and `server/routes/sections.js`.

- 401 responses when calling protected endpoints from the client

  - Cause: client made requests before `AuthContext` set axios Authorization header.
  - Fix: `StudentDashboard` now waits for `AuthContext.loading` to be false before calling protected endpoints.

- No videos visible / params missing

  - Check the client console logs (we added `Section clicked` + `Fetching section videos` logs) and server structured logs (`Request:`) to confirm the `sectionId` was sent in path, query, or body and how server resolved it.

- INSERTs and `insertId` handling
  - Always inspect return value from `pool.query` in this codebase: the wrapper returns `[rows, meta]` where meta.insertId holds the inserted id.

---

## Security considerations

- JWT_SECRET must be set to a random strong value in production.
- `.env` currently contains secrets in the repo — rotate AWS keys and DB passwords if those are real. Add `.env` to `.gitignore`.
- Use HTTPS+secure cookies or sameSite settings for production; localStorage has XSS risks.
- Validate uploaded files (size, type) to avoid hosting arbitrary content.
- Restrict S3 bucket permissions; keep short expiry on signed URLs.

---

## Suggested improvements & next steps

- Replace `console.log` with a structured logger (winston/pino) and environment-controlled log levels.
- Add automated tests (unit + integration) for critical flows: auth, student listing, admin create+assign sections.
- Add more robust response error messages (avoid generic 500 for user-facing flows).
- Harden file upload validation and add virus scanning if needed.
- Add pagination for video listing, and caching for frequently used queries.

---

## Changelog — major fixes applied during triage

- Fixed student routes to use parameter placeholders (previously used `WHERE us.user_id > 1`) and now pass `[req.user.id]`.
- Added request-level structured logging using `debugRequest(req)` in `server/routes/students.js` to show method, path, user, params, query and a masked token preview.
- Updated StudentDashboard to wait for `AuthContext.loading` before calling protected endpoints and renamed local `loading` state to `videosLoading` to avoid collisions.
- Made section video route resolve `sectionId` from params, query, or body and validate the value before queries.
- Fixed multiple INSERT handlers (`admin.js`, `sections.js`) to use `[rows, meta] = await pool.query(...)` and read `meta.insertId`.

---

## Contact & follow-up

If you want, I can:

- Add a small script to scan for other places assuming `result.insertId` and update them automatically.
- Replace console logs with a logger and add a sample logging configuration.
- Add a short test script (node or mocha) that performs a smoke test: create student + assign sections + fetch sections.

---

End of document.
