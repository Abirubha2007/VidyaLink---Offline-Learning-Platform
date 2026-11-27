# VidyaLink / CampusLink – Offline-First Learning & Talent Ecosystem

![VidyaLink Banner](https://images.unsplash.com/photo-1523050854058-8df90110c9f1?auto=format&fit=crop&q=80&w=1200&h=400)

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![SQLite](https://img.shields.io/badge/SQLite-better--sqlite3-003B57?logo=sqlite&logoColor=white)](https://github.com/WiseLibs/better-sqlite3)
[![Socket.io](https://img.shields.io/badge/Socket.io-4-010101?logo=socket.io&logoColor=white)](https://socket.io/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)

---

## Table of Contents

- [Project Overview](#-project-overview)
- [User Roles & Permissions](#-user-roles--permissions)
- [Core Modules (The 6 Pillars)](#-core-modules-the-6-pillars)
- [AI & Automated Communication System](#-ai--automated-communication-system)
- [Offline-First & Automatic Sync](#-offline-first--automatic-sync-capabilities)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Database Schema Overview](#-database-schema-overview)
- [API Endpoints Summary](#-api-endpoints-summary)
- [Setup & Installation](#-setup--installation-instructions)
- [Demo Accounts](#-demo-accounts)
- [Developed By](#-developed-by)

---

## 📖 Project Overview

**VidyaLink / CampusLink** is a full-stack, offline-capable academic learning and student talent ecosystem built for educational institutions. It brings together self-paced digital lessons, interactive assessments, AI-powered tutoring and recommendations, peer-to-peer tutoring, portfolio showcasing, and campus project recruitment in a single platform.

Students can browse lessons, take quizzes (even offline with automatic background sync), ask questions to the AI Tutor via text or voice, request help from peers, showcase verified skills and projects, and apply to campus project teams. Teachers and admins get analytics dashboards, lesson/quiz creation tools, peer-request moderation, and project hiring approval workflows.

---

## 👥 User Roles & Permissions

The platform enforces role-based routing (`ProtectedRoute` for `"student"` and `"teacher"` roles) across the frontend and API:

### 1. Student
* **Dashboard (`/student-dashboard`)**: Personalized learning statistics, recent lessons, AI-driven topic recommendations, and quick navigation to all modules.
* **Capabilities**: Study lessons in **VideoLearner**, take assessments in **TestArena**, ask the **AI Tutor** questions (with speech-to-text input), post or accept **BuddyUp** peer tutoring requests, manage skills/projects in **SkillSync**, monitor accuracy in **LearnTracker**, and create or apply to **Project Hiring Board** listings.
* **Profile Attributes**: Full Name, Email, Department, Year Level, Parent Phone Number.

### 2. Teacher / Admin
* **Dashboard (`/teacher-dashboard`)**: Student directory, aggregate lesson/quiz analytics, performance charts, and weak-topic monitoring.
* **Capabilities**: Publish new lessons with quizzes (broadcasting email alerts to students), track student progress by topic/department, and review/approve/reject **Project Hiring Board** posts before campus-wide publication.
* **Profile Attributes**: Full Name, Email, Department, Subjects Teaching, Years of Experience.

---

## 🧩 Core Modules (The 6 Pillars)

### 1. VideoLearner (`/lessons`, `/lessons/:id`) 📚
* Video-on-demand and text-based learning catalog.
* Browse topics, view lesson content and associated video links, and launch the linked quiz directly from any lesson.
* Automatically caches fetched lessons in `localStorage` (`cachedLessons`) for offline access.

### 2. TestArena (`/test-arena`, `/quiz/:id`) 🎯
* Interactive assessment center linked to lessons.
* Instant answer checking, score tracking, retake support, and quick escalation to the AI Tutor for explanations.
* Caches quizzes locally (`cachedQuizzes_${id}`) and triggers automated parent SMS alerts via Twilio upon quiz submission.

### 3. BuddyUp (`/buddy-up`) 🤝
* Peer-to-peer tutoring and collaborative Q&A board.
* Students post help requests for challenging topics; peers or tutors can accept requests, mark them complete, and collaborate in threaded comment discussions.

### 4. SkillSync (`/skill-sync`) 💼
* Internal campus talent directory and student portfolio showcase.
* Students list technical skills with proficiency levels and attach showcase projects with descriptions and external links.

### 5. LearnTracker (`/learn-tracker`) 📈
* Real-time student performance analytics powered by Recharts.
* Visualizes topic-by-topic accuracy, overall progress, and highlights areas needing review.

### 6. Project Hiring Board (`/hiring-board`) 🚀
* Campus project and hackathon team recruitment board.
* Students post openings specifying required skills, project type, team size, and deadlines, and track applicant statuses.
* **Moderation Pipeline**: Teacher approval is required before posts become publicly visible. Approving a post or updating an application status dispatches real-time Socket.io notifications and emails.

---

## 🧠 AI & Automated Communication System

* **AI Tutor & Recommendations (`src/ai.ts`, `/ai-tutor`)**:
  * **AI Tutor Chat (`AITutorChat`)**: Conversational Q&A powered by `google/gemini-2.5-flash` via the OpenRouter Chat Completions API (`VITE_OPENROUTER_API_KEY` or `GEMINI_API_KEY`), with browser Web Speech API voice input support.
  * **AI Recommendation Engine (`/api/ai/recommendations/:studentId`)**: Reads quiz performance history from SQLite and generates personalized study topic recommendations and practice questions.
* **Real-Time Notifications (`server.ts`, Socket.io)**:
  * Per-user Socket.io rooms (`user_${userId}`) emit live notifications for hiring post approvals, application updates, and updates in the navbar.
* **Email Service (`src/email.ts`, Nodemailer)**:
  * Sends 6-digit OTP codes during student/teacher registration and password reset flows.
  * Sends bulk BCC emails to enrolled students when new lessons are posted or project hiring posts are approved.
* **Parent SMS Alerts (`src/twilio.ts`, Twilio)**:
  * Sends SMS updates to `parent_phone` when students submit quiz results (falls back gracefully to console mock logging if Twilio credentials are not configured).

---

## 📴 Offline-First & Automatic Sync Capabilities

* **Offline Content Caching**: `Lessons.tsx` and `QuizPage.tsx` cache lesson lists (`cachedLessons`) and quiz questions (`cachedQuizzes_${id}`) in browser `localStorage`.
* **Offline Quiz Queue (`src/lib/offlineSync.ts`)**: Failed quiz submissions due to network unavailability are queued locally via `saveOfflineResult()` under `offlineResults`.
* **Background Auto-Sync**: Registers a browser `online` event listener and a 60-second interval (`syncOfflineData()`). When connectivity returns, queued attempts are sent to `POST /api/sync`, persisted in SQLite inside an atomic transaction, and logged in `sync_logs`.

---

## 💻 Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript 5.8, Vite 6, Tailwind CSS v4, React Router 7, Lucide React, Motion, Recharts 3 |
| **Backend** | Node.js, Express 4, Socket.io 4, `tsx`, `dotenv` |
| **Database** | SQLite via `better-sqlite3` (`campuslink.db`) |
| **External Services** | OpenRouter API (`google/gemini-2.5-flash`), Nodemailer 8 (Gmail SMTP), Twilio 5 SMS |

---

## 📁 Project Structure

```text
VidyaLink---Offline-Learning-Platform/
├── server.ts                  # Express + Vite middleware + Socket.io HTTP server (port 3000)
├── fixdb.ts                   # Standalone SQLite table helper script
├── run.bat                    # Windows one-click install & dev startup script
├── package.json               # Scripts & dependencies
├── vite.config.ts             # Vite & Tailwind CSS v4 configuration
├── tsconfig.json              # TypeScript configuration
├── .env.example               # Sample environment configuration
└── src/
    ├── App.tsx                # Application routes & role-based ProtectedRoute
    ├── main.tsx               # React entry point
    ├── index.css              # Global Tailwind CSS v4 entry
    ├── ai.ts                  # OpenRouter AI Tutor & recommendation helpers
    ├── api.ts                 # Express REST API router (/api/*)
    ├── db.ts                  # SQLite schema initialization & demo seed data
    ├── email.ts               # Nodemailer Gmail SMTP OTP & bulk email helpers
    ├── twilio.ts              # Twilio SMS helper with local mock fallback
    ├── components/
    │   ├── Navbar.tsx         # Navigation bar with live Socket.io notifications
    │   └── Footer.tsx         # Application footer
    ├── lib/
    │   ├── AuthContext.tsx    # Client authentication state provider
    │   └── offlineSync.ts     # Offline quiz queue & background sync engine
    └── pages/
        ├── Landing.tsx        # Public landing page
        ├── Login.tsx          # Login & forgot-password OTP reset
        ├── StudentSignup.tsx  # Student registration with OTP verification
        ├── TeacherSignup.tsx  # Teacher registration with OTP verification
        ├── StudentDashboard.tsx
        ├── TeacherDashboard.tsx
        ├── Lessons.tsx        # VideoLearner catalog
        ├── LessonViewer.tsx   # Lesson detail & video view
        ├── QuizPage.tsx       # Interactive lesson quiz with offline fallback
        ├── TestArena.tsx      # Assessment hub
        ├── AITutorChat.tsx    # AI Tutor chat with voice input
        ├── BuddyUp.tsx        # Peer tutoring requests & comment threads
        ├── SkillSync.tsx      # Skills & project portfolio showcase
        ├── LearnTracker.tsx   # Student Recharts analytics dashboard
        ├── ProjectHiringBoard.tsx # Project recruitment & application management
        └── Settings.tsx       # User profile & account settings
```

---

## 🗄️ Database Schema Overview

The SQLite database (`campuslink.db`) is initialized automatically in `src/db.ts` with 12 relational tables:

* `users`: Student & teacher account profiles, credentials, department, year level, teaching info, and parent phone.
* `lessons`: Lesson title, content, video URL, topic, and `teacher_id`.
* `quizzes` & `quiz_results`: Lesson quiz questions, JSON-encoded options, correct answers, and student attempt history.
* `sync_logs`: Audit trail for offline-to-online synchronization events.
* `skills` & `projects`: Student portfolio items for **SkillSync**.
* `peer_requests` & `peer_request_comments`: **BuddyUp** help requests, tutor assignments, statuses, and discussion threads.
* `hiring_posts` & `hiring_applications`: **Project Hiring Board** listings, moderation status (`pending`/`approved`/`rejected`), and applicant decisions.
* `notifications`: Per-user real-time notification history and read state (`is_read`).

---

## 🔌 API Endpoints Summary

All backend endpoints are mounted under `/api` in `server.ts` via `src/api.ts`:

* **Auth & Users**: `POST /api/send-otp`, `POST /api/signup/student`, `POST /api/signup/teacher`, `POST /api/login`, `POST /api/forgot-password/send-otp`, `POST /api/forgot-password/reset`, `GET /api/users/:id`, `PUT /api/users/:id`, `GET /api/teacher/students`
* **Lessons, Quizzes & Sync**: `GET /api/lessons`, `POST /api/lessons`, `GET /api/quizzes/:lessonId`, `POST /api/quiz-results`, `POST /api/sync`
* **AI & Analytics**: `POST /api/ai/ask`, `GET /api/ai/recommendations/:studentId`, `GET /api/teacher/dashboard-stats`, `GET /api/analytics`, `GET /api/analytics/:studentId`
* **SkillSync & BuddyUp**: `GET /api/skills/:studentId`, `POST /api/skills`, `GET /api/projects/:studentId`, `POST /api/projects`, `GET /api/peer-requests`, `POST /api/peer-requests`, `PUT /api/peer-requests/:id/accept`, `PUT /api/peer-requests/:id/complete`, `GET /api/peer-requests/:id/comments`, `POST /api/peer-requests/:id/comments`
* **Project Hiring & Notifications**: `GET /api/hiring-posts`, `GET /api/hiring-posts/all`, `POST /api/hiring-posts`, `PUT /api/hiring-posts/:id/approve`, `PUT /api/hiring-posts/:id/reject`, `GET /api/hiring-posts/my-posts/:studentId`, `GET /api/hiring-posts/:postId/applicants`, `POST /api/hiring-posts/:postId/apply`, `PUT /api/hiring-posts/applications/:id/update`, `GET /api/notifications/:userId`, `PUT /api/notifications/:id/read`

---

## 🚀 Setup & Installation Instructions

### 1. Prerequisites
* **Node.js**: v18.0.0 or higher
* **npm**: v9.0.0 or higher

### 2. Clone & Install Dependencies
```bash
git clone https://github.com/Abirubha2007/VidyaLink---Offline-Learning-Platform.git
cd VidyaLink---Offline-Learning-Platform
npm install
```

### 3. Environment Configuration
Create a `.env` file in the project root (you can use `.env.example` as a starting template):
```env
# AI Keys (OpenRouter or Gemini API Key)
VITE_OPENROUTER_API_KEY=your_openrouter_api_key
GEMINI_API_KEY=your_gemini_api_key

# Email Settings (Nodemailer Gmail SMTP App Password)
SMTP_PASS=your_gmail_app_password

# Twilio SMS Credentials (Optional - falls back to mock console logging if omitted)
TWILIO_ACCOUNT_SID=ACXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_PHONE_NUMBER=+1234567890

# App Config
APP_URL=http://localhost:3000
```

### 4. Running the Application
Start the full-stack development server (Express API + Socket.io + Vite middleware):
```bash
npm run dev
```
Or on Windows, double-click `run.bat` to install missing packages and start the server automatically.

Once running, open **`http://localhost:3000`** in your browser.

### Available Scripts
| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts `server.ts` via `tsx` on port `3000` |
| `npm run build` | Builds the frontend production bundle with Vite (`dist/`) |
| `npm run preview` | Previews the production Vite build |
| `npm run lint` | Runs TypeScript type checking (`tsc --noEmit`) |
| `npm run clean` | Removes the `dist` build directory |

---

## 🔑 Demo Accounts

The SQLite database (`campuslink.db`) automatically seeds sample data on first launch:
* **Student**: `student@campuslink.com` / `password`
* **Teacher**: `teacher@campuslink.com` / `password`

---

## Developed By

**Abirubha P**

---
