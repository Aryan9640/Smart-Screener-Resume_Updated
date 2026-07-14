# 🤖 AI Resume Screener Pro

An AI-powered Resume Screening and Recruitment Management System built with **Next.js, React, Express.js, TypeScript, PostgreSQL, Prisma, and JWT Authentication**.

The platform helps recruiters automate resume screening, manage job postings, analyze candidates, and identify the best applicants using AI-powered matching.

---

# 🚀 Features

## Authentication

- Recruiter Registration
- Secure Login
- JWT Authentication
- Protected Routes
- User Roles

---

## Dashboard

- Modern SaaS Dashboard
- Recruitment Statistics
- Resume Analytics
- Candidate Overview
- Interactive Charts
- Responsive Layout

---

## Job Management

- Create Jobs
- View Jobs
- Update Jobs
- Delete Jobs
- Job Description Management

---

## Candidate Management

- Candidate List
- Resume Upload
- Candidate Details
- AI Match Score
- Skill Analysis

---

## AI Resume Screening

- Resume Parsing
- Skill Extraction
- Resume Ranking
- Job Matching
- Match Percentage
- Missing Skills Detection

---

## Responsive UI

- Modern Glassmorphism Design
- Framer Motion Animations
- Mobile Responsive
- Dark Ready UI
- Professional Dashboard

---

# 🛠 Tech Stack

## Frontend

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS
- shadcn/ui
- Framer Motion
- React Hook Form
- Zod
- Axios
- TanStack React Query
- Recharts
- Lucide React
- Sonner

---

## Backend

- Node.js
- Express.js
- TypeScript
- Prisma ORM
- PostgreSQL
- JWT Authentication
- bcrypt
- Multer
- CORS
- Helmet
- Morgan

---

# 📁 Project Structure

```
AI-Resume-Screener-Pro
│
├── client/
│   ├── app/
│   │   ├── dashboard/
│   │   ├── login/
│   │   ├── jobs/
│   │   ├── candidates/
│   │   └── analysis/
│   │
│   ├── components/
│   │   ├── dashboard/
│   │   ├── charts/
│   │   └── ui/
│   │
│   ├── lib/
│   └── public/
│
├── server/
│   ├── prisma/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── utils/
│   │   ├── app.ts
│   │   └── server.ts
│   │
│   └── package.json
│
└── README.md
```

---

# ⚙ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/AI-Resume-Screener-Pro.git
```

```bash
cd AI-Resume-Screener-Pro
```

---

# Backend Setup

```bash
cd server
```

Install packages

```bash
npm install
```

Create

```
.env
```

Example

```env
DATABASE_URL="postgresql://postgres:password@localhost:5432/resume_screener"

JWT_SECRET=your_secret_key

PORT=5001
```

Run Prisma

```bash
npx prisma migrate dev
```

Generate Prisma Client

```bash
npx prisma generate
```

Start backend

```bash
npm run dev
```

Backend runs on

```
http://localhost:5001
```

---

# Frontend Setup

```bash
cd client
```

Install packages

```bash
npm install
```

Create

```
.env.local
```

```env
NEXT_PUBLIC_API_URL=http://localhost:5001/api
```

Run

```bash
npm run dev
```

Frontend runs on

```
http://localhost:3000
```

---

# API Endpoints

## Authentication

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | /api/auth/register | Register User |
| POST | /api/auth/login | Login User |
| GET | /api/auth/me | Current User |

---

## Jobs

| Method | Endpoint |
|---------|----------|
| GET | /api/jobs |
| POST | /api/jobs |
| PUT | /api/jobs/:id |
| DELETE | /api/jobs/:id |

---

## Candidates

| Method | Endpoint |
|---------|----------|
| GET | /api/candidates |
| POST | /api/candidates |
| GET | /api/candidates/:id |

---

## Dashboard

| Method | Endpoint |
|---------|----------|
| GET | /api/dashboard |

---

# Screens

- Login
- Dashboard
- Jobs
- Candidates
- Resume Upload
- Candidate Analysis

---

# Future Improvements

- OpenAI Resume Analysis
- Resume PDF Parsing
- OCR Support
- Email Notifications
- Interview Scheduling
- Recruiter Analytics
- Admin Dashboard
- Team Collaboration
- Multi-Tenant Support
- Cloud Storage Integration
- Docker Deployment
- CI/CD Pipeline

---

# Security

- JWT Authentication
- Password Hashing using bcrypt
- Helmet Security
- CORS Protection
- Input Validation with Zod
- Environment Variables

---

# Contributors

**Aryan Sutar**

Department of Artificial Intelligence & Data Science

---

# License

This project is licensed under the MIT License.

---

# ⭐ If you found this project useful, don't forget to star the repository!
