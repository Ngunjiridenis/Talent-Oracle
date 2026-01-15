# Talent-Oracle 🎓🤖

**Talent-Oracle** is an AI-driven assessment and student-support platform designed for universities and colleges.  
It automates assessment generation, grading, feedback, and analytics while keeping **humans in the loop** for academic integrity.

This project is inspired by platforms like Kuze.ai, but tailored for **higher education** needs.

---

## 🚀 Vision

Reduce academic workload for lecturers and administrators while improving:
- Speed and quality of feedback for students
- Insightful analytics for instructors
- Scalable, privacy-aware AI adoption in institutions

---

## 🧩 Core Features (Planned)

### Assessment & Grading
- MCQ generation and deterministic auto-grading
- Short-answer grading using semantic similarity
- Human-in-the-loop review for low-confidence cases
- Essay assistance (feedback & rubric alignment)

### Student Support
- Instant feedback on assessments
- Topic mastery tracking
- Personalized study recommendations

### Instructor & Admin Tools
- Assessment builder and question bank
- Class and course-level analytics
- Grade export (CSV / SIS-ready)
- Audit logs and role-based access

### Integrations
- LMS (Moodle / LTI)
- Student Information Systems (CSV / REST)
- Scanned paper exams (OMR – later phase)

---

## 🏗 Project Structure

talent-oracle/
├── backend/ # FastAPI backend (API, AI, DB)
├── frontend/ # Web UI (Student / Lecturer / Admin)
├── docs/ # Architecture & design docs
├── data/ # Uploads, exports, models (ignored by git)
├── scripts/ # Utility & setup scripts
└── README.md

---

## 🛠 Tech Stack (Initial)

### Backend
- Python 3.11+
- FastAPI
- SQLite (MVP)
- SQLAlchemy
- Sentence Transformers (later phase)

### Frontend
- HTML, CSS, JavaScript (progressively enhanced)
- API-driven UI

### AI
- LLM-based question generation (later)
- Embedding-based semantic grading
- Human-in-the-loop workflows

---

## 📦 Development Status

✅ Project structure created  
✅ GitHub repository linked  
⬜ FastAPI base setup  
⬜ Database models  
⬜ Authentication & roles  
⬜ MVP assessment flow  

---

## 🧪 MVP Goal

A working pilot that supports:
- Course creation
- MCQ-based quizzes
- Automatic grading
- Lecturer dashboard
- CSV grade export

---

## 🧑‍🎓 Intended Users

- **Students** – receive feedback and track progress
- **Lecturers** – generate assessments and view analytics
- **Teaching Assistants** – review flagged grades
- **Administrators** – manage reports and compliance

---

## 🔐 Ethics & Governance

- Human oversight for AI grading
- Explainable grading decisions
- Minimal PII usage in AI prompts
- Designed for institutional compliance

---

## 🗺 Roadmap (High-Level)

1. FastAPI setup & auth
2. Course and assessment models
3. MCQ quizzes + auto-grading
4. Dashboards & reporting
5. Short-answer AI grading
6. Knowledge tracing
7. LMS & SIS integrations

---

## 🤝 Contributing

This project is currently in **early development** and focused on learning, prototyping, and academic pilots.

---

## 📄 License

To be defined (MIT / Apache 2.0 recommended for academic projects).
