# 🎓 AI-Powered Candidate Profile & Transcript System - Showcase

> **🔒 Proprietary Code Notice:** This platform was designed for Mindworx Academy. The source code remains strictly private to protect proprietary AI prompts and sensitive student data (POPIA compliant). This repository serves as a technical case study of the system's architecture, business requirements, and UI.

## 📌 Executive Summary
Mindworx Academy previously relied on a manual, inconsistent process to generate student profiles for job placements and internships. This AI-powered platform automates the entire process, pulling data from multiple sources (academic records, CVs, assessments) to generate professional, standardized, and tailored candidate profiles.

## 🎯 The Business Objective (From BRD)
- **Automate Profile Creation:** Replace manual formatting with an AI-powered system.
- **Improve Standardization:** Ensure all profiles highlight academic performance, skills, and experience in a uniform format.
- **Data-Driven Placements:** Empower internal stakeholders and employer partners with accurate, searchable profiles.
- **POPIA/GDPR Compliance:** Ensure strict data protection, encryption, and role-based access control.

## 🏗️ System Architecture & Features
- **Data Aggregation:** The system pulls data from academic databases, CV repositories, and assessment tools via API integrations.
- **AI Generation:** Utilizes AI models (e.g., OpenAI API) to summarize data and generate professional narratives.
- **Human-in-the-Loop (HITL):** A built-in review workflow allows Career Advisors to edit, approve, or reject AI-generated profiles before publishing.
- **Role-Based Access Control (RBAC):** 
  - *Students:* Can view and request edits to their profiles.
  - *Talent Acquisition (TAS):* Review, approve, and manage profiles.
  - *Sales/Employers:* Search and filter approved profiles.

## 💻 Tech Stack
- **Backend:** Python, Flask, REST APIs
- **Frontend:** HTML, CSS, JavaScript (Jinja2)
- **Database:** SQL (Relational mapping for student data)
- **AI Integration:** OpenAI API (Natural Language Processing for profile generation)
- **Security:** Role-based authentication, encrypted data transit.

## 🧠 My Role & Technical Decisions
- **Business Analysis:** Authored the official Business Requirements Document (BRD), Use Case Diagrams, and User Personas.
- **Full-Stack Development:** Built the Flask backend logic that aggregates data and handles API requests to the AI model.
- **Security First:** Designed the system with strict Non-Functional Requirements (NFRs), ensuring 99.9% uptime and encrypted data at rest and in transit.

## 📸 System Interface (Anonymized)
*(Drag and drop 3 screenshots of the UI here. One of the Dashboard, one of the AI generation process, and one of the final Profile)*
