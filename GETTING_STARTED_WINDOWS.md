# Quick Setup — StudentApp (Windows)

Follow these exact steps on a fresh Windows machine to get StudentApp running. These steps assume you have Administrator privileges when required.

> Copy and paste commands into PowerShell (run as Administrator when installing software). Follow the steps in order.

---

## 1) Install prerequisites

1. Install Node.js (LTS)
   - Download: https://nodejs.org/en/download
   - Install the Windows installer (recommended). After install, open a new PowerShell and run:

```powershell
node -v
npm -v
```

2. Install SQL Server Management Studio (SSMS) to manage SQL Server (if you need a GUI)

   - Download/install: https://learn.microsoft.com/en-us/ssms/install/install
   - If you need SQL Server itself (local DB), install SQL Server Developer / Express.

3. Install Git (if not already installed)
   - https://git-scm.com/download/win
   - Verify:

```powershell
git --version
```

4. Install VS Code (optional but recommended)
   - Download: https://code.visualstudio.com/download
   - Open the project in VS Code: from the repo folder run `code .`

---

## 2) Clone the repository

Open PowerShell and run:

```powershell
# choose the folder where you want the project, e.g. C:\src
cd C:\src
git clone https://github.com/roshanpandey1/StudentApp.git
cd StudentApp
```

---

## 3) Prepare environment variables (.env)

The server needs a `.env` file with DB and AWS/S3 credentials.

- Copy the example and edit it:

```powershell
cd server
# If an example file exists (env.example.txt), copy it
copy .\.env.example .\.env 2>$null || copy .\env.example.txt .\.env 2>$null
# If above fails, create .env and fill the variables shown in server/.env
notepad .\.env
```

Fill values for:

- PORT (default 5000)
- JWT_SECRET (choose a secure random string)
- DB_HOST, DB_USER, DB_PASSWORD, DB_NAME, DB_PORT
- AWS_REGION, AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, S3_BUCKET_NAME
- CLIENT_URL (http://localhost:3000)

Important: never commit `.env` to source control. If you accidentally committed secrets, rotate them immediately.

---

## 4) Install dependencies

From repository root:

```powershell
# Install top-level helper and then server & client deps
npm install
cd server
npm install
cd ..\client
npm install
cd ..
```

Or run the helper script (from repo root):

```powershell
npm run install-all
```

---

## 5) Initialize or verify the database

- If you have a SQL Server instance already running (local or remote), ensure the `DB_HOST`, `DB_USER`, `DB_PASSWORD` in `.env` point to it.
- The server contains code to create the database and tables if the DB user has permissions. If not, create the database `learning_portal` manually or adjust config.
- Use SSMS to connect and verify the `learning_portal` database and tables after the server starts.

---

## 6) Run the backend (first)

Open a PowerShell at the repo root and run:

```powershell
# Start backend only
cd server
npm run dev
```

Notes:

- The server runs on port 5000 by default. If you changed PORT in `.env`, use that port.
- Verify the server is up (open in browser or curl):

```powershell
# Try the health endpoint (if present)
Invoke-WebRequest -Uri http://localhost:5000/api/health -UseBasicParsing
# Or test the auth endpoint
Invoke-WebRequest -Uri http://localhost:5000/api/auth/me -UseBasicParsing -Headers @{ Authorization = "Bearer <token>" }
```

If you see errors connecting to the DB, check `.env` DB settings and that SQL Server accepts remote connections and the credentials are valid.

---

## 7) Run the client

Open another PowerShell and run:

```powershell
cd client
npm start
```

- The React app runs on port 3000 by default. Visit: http://localhost:3000/login

---

## 8) Quick verification (happy path)

1. Open the browser and go to `http://localhost:3000/login`.
2. Login with an admin account (default admin is created by initializer if DB permissions allow):
   - Email: admin@learningportal.com
   - Password: Admin@123
3. As admin, create students and assign sections via Admin UI.
4. As student user, visit Student Dashboard and verify sections and videos load.

---

## 9) Common troubleshooting tips

- "Cannot insert the value NULL into column 'user_id'"

  - Ensure the server code uses the correct `insertId` from DB wrapper. (This project has fixes applied for that.)

- 401 Unauthorized when calling protected endpoints

  - Ensure you logged in and the browser has the Authorization token. `AuthContext` sets axios default header after login.
  - Ensure the frontend waits for auth to be ready before calling protected endpoints (StudentDashboard does this).

- DB connection errors

  - Verify `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` and port are correct in `server/.env`.
  - Ensure SQL Server allows TCP connections, and firewall ports are open.

- AWS S3 upload issues
  - Verify `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `S3_BUCKET_NAME` and `AWS_REGION` in `server/.env`.
  - Ensure the S3 bucket exists and permissions allow uploads/signing.

---

## 10) Useful commands (PowerShell)

```powershell
# Start backend only
cd C:\src\StudentApp\server
npm run dev

# Start client only
cd C:\src\StudentApp\client
npm start

# Install dependencies for all
cd C:\src\StudentApp
npm run install-all
```

---

## 11) Where to look for logs

- Backend console (PowerShell where you started `npm run dev`) — shows server logs, SQL errors, and request debug logs.
- Browser DevTools Console — shows client-side logs and axios requests.

---

## 12) Support & next steps

If any step fails, capture the PowerShell output and the browser console logs. Provide the error lines and I can help diagnose further.

Good luck — follow the steps exactly and you should have a working local dev environment for StudentApp.
