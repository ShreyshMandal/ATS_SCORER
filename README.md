# ATS Resume Scorer

An AI-powered Applicant Tracking System (ATS) resume analyzer and job description matcher built with **FastAPI**, **Streamlit**, **spaCy**, **SentenceTransformers**, **Groq**, and **Supabase**. Upload a resume in PDF or DOCX format to receive an overall ATS compatibility score, component-level breakdowns, skill validation, semantic job description matching, actionable LLM feedback, and downloadable PDF reports.

---

## Features

- **Multi-Format Resume Parsing:** Extracts structured text and embedded hyperlinks from `.pdf` and `.docx` resumes using `PyPDF2`, `python-docx`, and `pdfplumber`.
- **ATS Compatibility Scoring:** Evaluates resume sections, formatting, skills validation, and content quality to generate a composite ATS score and component breakdown.
- **Job Description (JD) Comparison Mode:** Computes semantic similarity using `all-MiniLM-L6-v2` embeddings alongside keyword match percentage, missing keywords, and skills gap analysis.
- **AI-Powered Actionable Feedback:** Uses Groq LLM inference to generate tailored, section-by-section improvement recommendations.
- **Downloadable PDF Reports:** Converts analysis results into formatted HTML and exports combined multi-page PDF reports.
- **User Authentication & History:** Secures endpoints via Supabase JWT authentication and stores past resume evaluations for signed-in users.

---

## Tech Stack

- **Frontend:** Streamlit
- **Backend:** FastAPI, Uvicorn, Pydantic
- **NLP & Embeddings:** spaCy (`en_core_web_md`), SentenceTransformers (`all-MiniLM-L6-v2`)
- **LLM Inference:** Groq API
- **Database & Auth:** Supabase (PostgreSQL + JWT Auth)
- **Document & PDF Processing:** PyPDF2, python-docx, pdfplumber

---
