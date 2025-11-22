# Campus Coding Platform

A responsive full-stack coding platform for students, similar to LeetCode, WorkAtTech, GeeksforGeeks, and Programiz.

## Features

1. **Coding Practice Module**
   - Students solve curated coding problems
   - Monaco Editor for code input
   - Judge0 API to execute code
   - Test case validation (against backend DB)
   - Results stored in MySQL

2. **Online Compiler Module**
   - Separate page where users can write/run any code
   - No test case validation, just Monaco + Judge0
   - For quick, personal coding practice

3. **MCQ Quiz Module**
   - Aptitude or theory-based quizzes (MCQ)
   - Admin can add quizzes and questions
   - Students can take quizzes with a timer
   - Auto score submission

4. **Admin Panel**
   - Upload coding problems, test cases, quizzes
   - View all student activity, submissions, and progress

5. **Student Dashboard**
   - See practice history
   - View quiz results
   - Track progress via charts
   - Show leaderboard by performance

## Tech Stack

**Frontend:**
- React.js
- Tailwind CSS
- React Router
- Monaco Editor (`@monaco-editor/react`)

**Backend:**
- Node.js
- Express.js
- Firebase Authentication (email/password, verification)
- bcrypt for legacy password hashes (legacy JWT endpoints now deprecated)

**Database:**
- MySQL 8.0

**Code Execution:**
- Judge0 API: `https://ce.judge0.com`

## Project Setup

### Prerequisites
- Node.js (v14 or higher)
- MySQL 8.0
- npm or yarn

### Installation

1. Clone the repository

2. Install dependencies for both client and server:
   ```bash
   # Install client dependencies
   cd client
   npm install

   # Install server dependencies
   cd ../server
   npm install
   ```

3. Set up the database:
   - Create a MySQL database named `campus_platform`
   - Run the SQL script in `/database/init.sql`

4. Configure environment variables:
   - Create a `.env` file in the server directory based on the provided configuration

5. Start the development servers:
   ```bash
   # Start the client (in the client directory)
   npm start

   # Start the server (in the server directory)
   npm run dev
   ```

## Folder Structure

```
/client (React)
├── src/
│ ├── pages/
│ │ ├── Home.jsx
│ │ ├── Practice.jsx
│ │ ├── Compiler.jsx
│ │ ├── Quiz.jsx
│ │ ├── Dashboard.jsx
│ │ └── AdminPanel.jsx
│ ├── components/
│ ├── services/
│ ├── hooks/
│ └── App.js

/server (Express)
├── controllers/
├── routes/
├── models/
├── middlewares/
├── utils/
│ └── judge0.js ← handles Judge0 code execution
└── index.js

/database
└── init.sql
```

## Responsive Design

The platform is built with a mobile-first approach using Tailwind CSS breakpoints. Features include:
- Hamburger menu on mobile
- Scrollable tables and dashboards
- Monaco Editor that resizes based on screen
- Smooth responsive layout for coding, quizzes, and dashboard

## Authentication (Firebase + MySQL)
The platform uses Firebase for identity and MySQL for user profile / roles.

Flow:
1. Client signs up or logs in via Firebase SDK.
2. Obtains ID token and calls `POST /api/auth/sync` (Authorization header only; body empty).
3. Server verifies token (firebase-admin) and creates/updates MySQL user row.
4. Client fetches profile with `GET /api/auth/me`.

Email verification required for full access. Unverified users see resend option on login.

Admin promotion: run `node server/make-admin.js user@example.com` or call `POST /api/admin/promote` (admin only) to set Firebase custom claim + MySQL role.

Deprecated endpoints (`/api/auth/register`, `/api/auth/login`, `/api/auth/profile`, `/api/auth/update-profile`) now return HTTP 410.

Key Files:
- `client/src/config/firebase.js`
- `client/src/contexts/AuthContext.js`
- `server/middlewares/authFirebase.js`
- `server/routes/auth.js`
- `server/routes/admin.js`
- `server/make-admin.js`

## Environment Variables (Client)
`REACT_APP_FIREBASE_API_KEY`, `REACT_APP_FIREBASE_AUTH_DOMAIN`, `REACT_APP_FIREBASE_PROJECT_ID`, `REACT_APP_FIREBASE_STORAGE_BUCKET`, `REACT_APP_FIREBASE_MESSAGING_SENDER_ID`, `REACT_APP_FIREBASE_APP_ID`, `REACT_APP_API_URL`.

## Environment Variables (Server)
Database credentials, `CLIENT_URL`, optional `PORT`.

## Token Refresh
AuthContext refreshes token every ~50 minutes and retries once on `401 TOKEN_EXPIRED`.

## Testing Scripts
`node server/test-firebase-auth.js` and `node server/test-auth-flow.js` (requires `TEST_USER_ID_TOKEN`).

See `FIREBASE_SETUP_GUIDE.md` for detailed instructions.