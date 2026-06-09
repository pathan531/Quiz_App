# 🧠 Quiz Web Application — Full Stack MERN Project

> **Built independently from scratch** — Role-based quiz platform with dual authentication, protected routes, and normalized relational database design.

---

## 🎯 What This Project Demonstrates

| Skill Area | What I Built |
|---|---|
| **Backend Architecture** | MVC-structured REST API with Express.js, modular route separation (user routes vs admin routes) |
| **Database Design** | Normalized MySQL schema using Sequelize ORM with `alter:true` auto-sync |
| **Authentication** | JWT (HTTP-only cookies) + OAuth 2.0 Google Login — both implemented and working |
| **Security** | RBAC, protected routes on both frontend and backend, XSS-safe token storage |
| **Frontend** | React.js with React Router, route guards, Axios with `withCredentials` |
| **API Design** | RESTful endpoints for auth, questions, scores, admin operations |

---

## 🏗️ Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│                  React.js Frontend                   │
│   Route Guards → Role-based Dashboards → Axios API  │
└────────────────────────┬────────────────────────────┘
                         │ HTTP (JWT Cookie / Bearer)
┌────────────────────────▼────────────────────────────┐
│              Express.js REST API (Node.js)           │
│                                                      │
│  ┌─────────────────┐     ┌──────────────────────┐   │
│  │   User Routes   │     │    Admin Routes       │   │
│  │  /login         │     │  /all-scores          │   │
│  │  /register      │     │  /add-question        │   │
│  │  /questions     │     └──────────────────────┘   │
│  │  /scores        │                                 │
│  │  /auth-users    │     JWT Middleware (every       │
│  └─────────────────┘     protected route)            │
└────────────────────────┬────────────────────────────┘
                         │ Sequelize ORM
┌────────────────────────▼────────────────────────────┐
│                   MySQL Database                     │
│   Users · Roles · Quizzes · Questions · Scores      │
└─────────────────────────────────────────────────────┘
```

---

## 🔐 Authentication Design — Two Methods

### 1. JWT (Email & Password)
- User logs in → server validates credentials → **JWT issued**
- Token stored in **HTTP-only cookie** — inaccessible to JavaScript, preventing XSS attacks
- Every protected API request passes through **JWT validation middleware**
- Token expiry handled with automatic redirect to login

### 2. OAuth 2.0 — Google Login
- User clicks "Login with Google" → redirected to Google consent screen
- Server exchanges authorization code for tokens
- JWT issued and session established — same flow as email/password from that point on

> **Why both?** — To handle users who prefer social login and those who want traditional login, and to demonstrate understanding of two different auth patterns.

---

## 👥 Role-Based Access Control (RBAC)

Two distinct roles with fully separated dashboards and enforced permissions:

| Feature | Student | Admin/Teacher |
|---|---|---|
| Attempt quizzes | ✅ | — |
| View own scores | ✅ | ✅ |
| View **all** student scores | ❌ | ✅ |
| Add/manage questions | ❌ | ✅ |

> Role is validated **server-side** on every request — not just hidden on the frontend.

---

## 📁 Project Structure

```
Quiz_Application/
├── Backend/
│   ├── server.js                    # App entry point — routes + DB sync
│   ├── Config/
│   │   └── db.js                    # Sequelize MySQL connection
│   ├── Routes/                      # Student-facing routes
│   │   ├── Login.js                 # JWT login & token issuance
│   │   ├── User.js                  # Registration & profile
│   │   ├── AuthUsers.js             # Authenticated user access
│   │   ├── Questions.js             # Fetch quiz questions
│   │   ├── AuthQuestions.js         # Protected question access
│   │   ├── AuthScores.js            # Protected score routes
│   │   ├── DisplayScore.js          # View scores
│   │   ├── DisplayAuthScores.js     # View scores (authenticated)
│   │   └── Addingscore.js           # Submit quiz result
│   └── AdminRoutes/                 # Admin-only routes
│       ├── QuestionsRoute.js        # Add/manage questions
│       └── DisplayAllScore.js       # View all student scores
│
└── quiz/                            # React.js frontend
    └── src/
        ├── pages/                   # Student & Admin dashboards
        ├── components/              # Reusable UI components
        └── App.js                   # Routes + auth guards
```

---

## ⚙️ Backend Entry Point — server.js

```javascript
const express = require('express')
const cors = require('cors')
const app = express()
const sequelize = require("./Config/db")

// Student Routes
const AuthQuestionsRoute = require("./Routes/AuthQuestions");
const AuthScoresRoute    = require("./Routes/AuthScores");
const AuthUsersRoute     = require("./Routes/AuthUsers");
const DisplayAuthScoresRoute = require("./Routes/DisplayAuthScores");
const DisplayScoreRoute  = require("./Routes/DisplayScore");
const LoginRoute         = require("./Routes/Login");
const QuestionsRoute     = require("./Routes/Questions");
const UserRoute          = require("./Routes/User");
const AddNormalScore     = require("./Routes/Addingscore");

// Admin Routes
const DisplayAllScoreRoute = require("./AdminRoutes/DisplayAllSCore");
const AddQuestion          = require("./AdminRoutes/QuestionsRoute");

app.use(cors())
app.use(express.json())

// Mount all routes under /api
app.use("/api", AuthQuestionsRoute);
app.use("/api", AuthScoresRoute);
app.use("/api", AuthUsersRoute);
app.use("/api", DisplayAllScoreRoute);
app.use("/api", DisplayAuthScoresRoute);
app.use("/api", DisplayScoreRoute);
app.use("/api", LoginRoute);
app.use("/api", QuestionsRoute);
app.use("/api", UserRoute);
app.use("/api", AddNormalScore);
app.use("/api", AddQuestion);

// Auto-sync DB schema on startup
sequelize.sync({ alter: true })
  .then(() => console.log("DB sync successful"))
  .catch((err) => console.log("DB sync failed", err));

app.listen(5000, () => console.log(`Server running on http://localhost:5000`))
```

> **`sequelize.sync({ alter: true })`** — Automatically aligns the database tables with model definitions on every server start. No manual migrations needed during development.

---

## 🗄️ Database Schema (MySQL + Sequelize ORM)

Normalized relational schema with proper foreign key constraints:

```
Users ──────────────┐
  id, name, email,  │
  password_hash,    │
  role_id ──────────▼
                  Roles
                  id, role_name (student / admin)

Quizzes ────────────────────────────────────────┐
  id, title, timer_seconds,                      │
  is_published, created_by                       │
                                                 ▼
Questions ─────────────────────────────── Attempts
  id, quiz_id, question_text        id, student_id, quiz_id

Options                                    Scores
  id, question_id,                   id, attempt_id,
  option_text, is_correct            total_correct, total_questions
```

---

## 🚀 Local Setup

### Prerequisites
- Node.js v18+
- MySQL 8+

### 1. Clone & Install

```bash
git clone https://github.com/pathan531/Quiz_Application.git
cd Quiz_Application

# Backend
cd Backend
npm install

# Frontend
cd ../quiz
npm install
```

### 2. Configure Environment

Create `Backend/.env`:

```env
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=quiz_db

JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

PORT=5000
CLIENT_URL=http://localhost:3000
```

### 3. Run

```bash
# Terminal 1 — Backend
cd Backend
node server.js
# → Server running on http://localhost:5000
# → DB sync successful

# Terminal 2 — Frontend
cd quiz
npm start
# → App running on http://localhost:3000
```

---

## 🛠️ Tech Stack

| Layer | Technology | Why |
|---|---|---|
| Frontend | React.js, React Router, Axios | Component-based UI, client-side routing, HTTP calls |
| Backend | Node.js, Express.js | Fast, lightweight REST API server |
| Database | MySQL + Sequelize ORM | Relational data (users, scores, questions) with structured relationships |
| Auth | JWT + OAuth 2.0 | Industry-standard auth — stateless tokens + social login |
| Security | HTTP-only Cookies, RBAC | XSS protection, role enforcement at API layer |
| Dev Tools | Postman, VS Code, Git | API testing, version control |

---

## 👤 Author

**Pathan Firdouse Khan** — Full Stack Developer (MERN Stack)
📧 pathanfirdousekhan7726@gmail.com
🔗 [GitHub](https://github.com/pathan531) | [LinkedIn](https://linkedin.com/in/pathan-firdouse-khan-5816002a1)