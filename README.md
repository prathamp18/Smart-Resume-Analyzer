# 🧠 Smart Resume Analyzer  
**Aug 2025 – Present | Work in Progress**

A **full-stack AI-powered web application** built with **FastAPI (Python)** and **React**, designed to automate **resume-to-job description matching** for students and job seekers.  
The system parses resumes, extracts key skills, compares them against job descriptions, and generates a **match score** — helping users identify how well their resumes align with job requirements.

---

## 🚀 Project Overview

The Smart Resume Analyzer leverages **Natural Language Processing (NLP)** to bridge the gap between resumes and job postings.  
By analyzing resume content and job descriptions, it highlights **missing skills**, **keyword relevance**, and provides **data-driven recommendations** for improvement.

---

## ✨ Key Features

- 🧾 **Automated Resume Parsing:** Extracts text and structured data from PDF and DOCX resumes.  
- 🧠 **NLP-Powered Skill Extraction:** Uses **spaCy** and custom pipelines to detect relevant skills, keywords, and experience.  
- ⚙️ **Job Description Matching:** Compares parsed resumes with job descriptions to generate a similarity score.  
- 📊 **Relevance Scoring System:** Calculates how closely a resume matches a given role.  
- 💻 **Full-Stack Web Interface:** Built using **React + TailwindCSS** for a clean, responsive UI.  
- 🔗 **API-Driven Architecture:** Scalable backend using **FastAPI** for handling NLP, file uploads, and scoring endpoints.  

---

## 🧩 Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | React, TailwindCSS |
| **Backend** | FastAPI (Python) |
| **NLP / ML** | spaCy, scikit-learn |
| **File Handling** | PyMuPDF / pdfminer / docx2txt |
| **Database (Planned)** | PostgreSQL / MongoDB |
| **Hosting (Planned)** | Docker + AWS / Render / Vercel |

---

## 🧠 How It Works (Concept)

1. **Upload Resume:**  
   Users upload their resume in PDF or DOCX format.  

2. **Resume Parsing:**  
   The backend parses text using `PyMuPDF` or `pdfminer` and extracts entities (skills, experience, education) with **spaCy**.  

3. **Job Description Input:**  
   The user pastes or uploads a job description.  

4. **Matching Algorithm:**  
   The system computes:
   - Keyword overlap  
   - Skill similarity  
   - Experience and education relevance  

5. **Score & Recommendations:**  
   A match score (0–100%) is generated, along with a breakdown of missing or weak keywords.

---

## 🧱 API Design (Preview)

| Endpoint | Method | Description |
|-----------|--------|-------------|
| `/upload_resume` | `POST` | Upload and parse resume |
| `/analyze` | `POST` | Compare resume with job description |
| `/skills` | `GET` | Fetch extracted skills and score details |
| `/health` | `GET` | API status check |

---

## 🎨 Frontend Overview

- Built using **React + TailwindCSS**  
- Includes:
  - Resume upload form  
  - Job description input field  
  - Dynamic progress bar for match score  
  - Recommendations section  

---

## 🧰 Setup Instructions (Development)

> ⚠️ This project is still in early development — setup steps will evolve as components are finalized.


🧑‍💻 Author
Pratham Patel


