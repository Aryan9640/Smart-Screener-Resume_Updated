# Smart Resume Screener

An AI-powered Resume Screening and Candidate Matching System built with **FastAPI, Python, and Modern JavaScript**.

The platform helps recruiters automate resume screening, manage job postings, analyze candidates, and identify the best applicants using AI-powered matching and skill gap analysis.

---

# Features

## Authentication

- Recruiter Registration
- Secure Login
- Session Management
- Protected Routes

---

## Dashboard

- Modern Dashboard UI
- Recruitment Statistics
- Resume Analytics
- Candidate Overview
- Interactive Charts
- Responsive Layout

---

## Job Management

- Create Job Postings
- View Saved Jobs
- Delete Jobs
- Job Description Management
- Reuse Job Descriptions for Screening

---

## Candidate Management

- Candidate List
- Resume Upload (PDF, DOCX, Images)
- Candidate Details
- AI Match Score
- Skill Analysis
- Talent Pool

---

## AI Resume Screening

- Resume Parsing (PDF, DOCX, Image OCR)
- Skill Extraction
- Resume Ranking
- Job Matching
- Match Percentage
- Missing Skills Detection
- Skill Gap Analysis
- Improvement Guidance
- LLM-Powered Semantic Scoring (OpenAI GPT)
- Shortlisted Candidates with Justification

---

## Resume Builder

- Live Resume Preview
- Download/Print PDF
- Professional Templates
- Real-time Editing

---

## Analytics

- Match Score Trends
- Skill Match Split
- Top Matched Skills
- Bulk Ranking Charts
- Visual Insights

---

## Responsive UI

- Modern Indigo & White Design
- Smooth Animations
- Mobile Responsive
- Dark-Ready Components
- Professional Dashboard

---

# Tech Stack

## Frontend

- HTML5
- CSS3 (Custom Properties, Flexbox, Grid)
- Vanilla JavaScript (ES6+)
- Chart.js
- LocalStorage for Session Management

---

## Backend

- Python 3.10+
- FastAPI
- Uvicorn
- OpenAI API (GPT-3.5-turbo)
- scikit-learn
- NLTK
- pdfplumber / pdf2image / pytesseract
- docx2txt
- ReportLab

---

# Project Structure

```
SmartResumeScreener/
│
├── frontend/
│   ├── index.html
│   ├── styles.css
│   ├── app.js
│   └── uploads/
│
├── backend/
│   ├── main.py
│   ├── analyzer.py
│   ├── skill_gap.py
│   ├── resume_parser.py
│   ├── report_gen.py
│   ├── requirements.txt
│   └── .env.example
│
├── reports/
│   └── *.pdf
│
└── README.md
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/SmartResumeScreener.git
```

```bash
cd SmartResumeScreener
```

---

## Backend Setup

```bash
cd backend
```

Create virtual environment

```bash
python -m venv venv
```

Activate virtual environment

**Windows:**
```bash
venv\Scripts\activate
```

**Mac/Linux:**
```bash
source venv/bin/activate
```

Install packages

```bash
pip install -r requirements.txt
```

Create `.env` file

```env
OPENAI_API_KEY=your_openai_api_key_here
```

Start backend server

```bash
uvicorn main:app --reload
```

Backend runs on

```
http://localhost:8000
```

---

## Frontend Setup

Open `frontend/index.html` directly in a browser, or serve with any static file server:

```bash
cd frontend
python -m http.server 3000
```

Frontend runs on

```
http://localhost:3000
```

---

# API Endpoints

## Health Check

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/health | Health Check |

---

## Resume Analysis

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | /api/upload-single | Upload Single Resume |
| POST | /api/upload-bulk | Upload Multiple Resumes |

---

## Reports

| Method | Endpoint | Description |
|---------|----------|-------------|
| GET | /api/download-report/{filename} | Download PDF Report |

---

# How It Works

1. **Upload Resume** - User uploads resume (PDF, DOCX, or Image)
2. **Job Description** - User enters or selects a saved job description
3. **AI Analysis** - System parses resume and analyzes match using:
   - TF-IDF Semantic Similarity
   - Skill-based Matching
   - LLM-powered Scoring (if OpenAI key is configured)
4. **Results** - Displays:
   - Match Score
   - Matched/Missing Skills
   - Skill Gap Analysis
   - Improvement Guidance
   - Recommended Jobs
   - LLM Justification (if available)
5. **Shortlist** - Candidates with score >= 70% are automatically shortlisted with justification

---

# Future Improvements

- OpenAI Resume Analysis
- Resume PDF Parsing with OCR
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

- CORS Protection
- Input Validation
- Environment Variables for API Keys
- Secure File Upload Handling
- Session Management

---

# Contributors

**Aryan Sutar**

Department of Artificial Intelligence & Data Science

---

# License

This project is licensed under the MIT License.

---

# Star

If you found this project useful, don't forget to star the repository!

