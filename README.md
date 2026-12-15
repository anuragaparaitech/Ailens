<div align="center">

# 📷 AI Lens

### AI-Powered Academic Scanner & Question Paper Generator

*Photograph any page. Get editable notes, question banks, exam papers, worksheets and answer keys in minutes.*

</div>

---

## 📑 Table of Contents

1. [About the Project](#-about-the-project)
2. [The Problem](#-the-problem)
3. [Who It Is For](#-who-it-is-for)
4. [Key Features](#-key-features)
5. [How It Works](#-how-it-works)
6. [System Architecture](#-system-architecture)
7. [Tech Stack](#-tech-stack)
8. [Module Breakdown](#-module-breakdown)
9. [Quality & Accuracy Requirements](#-quality--accuracy-requirements)
10. [Security & Privacy](#-security--privacy)
11. [Database Design](#-database-design-planned)
12. [API Overview](#-api-overview-planned)
13. [Project Structure](#-project-structure-planned)
14. [Getting Started](#-getting-started)
15. [Testing & Evaluation](#-testing--evaluation)
16. [Development Roadmap](#-development-roadmap)
17. [Deliverables](#-deliverables)
18. [Future Scope](#-future-scope)

---

## 📖 About the Project

**AI Lens** is an Android application that transforms **handwritten notes, textbook pages, printed documents and mathematical equations** into **structured, editable educational content**.

A teacher simply photographs a page. AI Lens cleans the image, reads the text (handwritten or printed, in **English, Hindi and Marathi**), recognizes mathematical equations, understands the content with AI, and then helps the teacher generate:

- ✏️ Editable text
- ➗ Mathematical equations
- 🗒️ Structured notes and summaries
- 🧠 Question banks
- 📝 Examination papers
- 📄 Worksheets
- ✅ Answer keys and marking schemes
- 📦 Ready-to-share **PDF** and **Word (DOCX)** documents

The final goal is a **reliable AI academic assistant** that reduces the manual work teachers spend on scanning, preparing, organizing and generating examination material.

---

## ❗ The Problem

Preparing study and exam material is slow and repetitive:

- Teachers retype handwritten notes and textbook content by hand.
- Mathematical equations and symbols are painful to reproduce in Word.
- Setting a balanced question paper with correct marks distribution takes hours.
- Answer keys and marking schemes are written separately, often under time pressure.
- Question banks are scattered across notebooks, files and phones.
- Existing OCR tools often break on equations, tables, diagrams and Indian-language scripts.

**AI Lens** brings all of these steps into a single mobile-first workflow, with the teacher always in control of the final output.

---

## 🎯 Who It Is For

| Audience | How they benefit |
|---|---|
| **School teachers** | Convert textbook chapters into unit tests, worksheets and notes quickly |
| **College professors** | Digitize lecture notes and generate internal exam papers |
| **Coaching institutes** | Build large question banks and practice papers from study material |
| **Educational organizations** | Standardize, store and reuse academic content securely |

---

## ✨ Key Features

- **Smart scanning**: camera capture with automatic document edge detection, perspective correction and enhancement.
- **Handwriting + printed OCR**: reads both handwritten notes and printed pages.
- **Equation recognition**: preserves mathematical symbols and outputs equations in an editable format.
- **Diagram and table preservation**: keeps visual content in the generated documents instead of dropping it.
- **Multilingual**: recognizes and translates **Marathi, Hindi and English**.
- **Uncertainty detection**: flags low-confidence OCR results so the teacher can correct them.
- **AI question paper generator**: creates papers from the uploaded content, in a chosen pattern, with marks distribution.
- **Content-grounded generation**: questions are generated only from the uploaded material, avoiding unrelated questions.
- **Marks validation**: the total marks of a paper are checked automatically.
- **Worksheets, answer keys and marking schemes**: generated alongside the paper.
- **Notes and summary generator**: condenses scanned chapters into revision notes.
- **Question bank management**: store, tag, search and reuse questions.
- **Previous year paper analysis**: find frequent topics, question types and marks patterns.
- **Built-in document editor**: review and edit everything before export.
- **Teacher approval gate**: nothing is exported until the teacher approves it.
- **PDF and DOCX export**: share or print professional-looking documents.
- **Multi-page and large document support**: scan whole chapters or books page by page.

---

## 🔄 How It Works

```
┌──────────┐   ┌────────────┐   ┌─────┐   ┌──────────┐   ┌───────────┐
│  Camera  │ → │   Image    │ → │ OCR │ → │ Equation │ → │  Content  │
│ Capture  │   │ Processing │   │     │   │Recognition│   │Structuring│
└──────────┘   └────────────┘   └─────┘   └──────────┘   └───────────┘
                                                                │
┌──────────┐   ┌────────────┐   ┌──────────┐   ┌──────────────┐ │
│ PDF/DOCX │ ← │ Document   │ ← │ Teacher  │ ← │ AI Analysis  │ ←┘
│  Export  │   │ Generation │   │  Review  │   │              │
└──────────┘   └────────────┘   └──────────┘   └──────────────┘
```

**Step by step**

1. **Camera capture**: the teacher photographs a page, or imports an existing image or PDF.
2. **Image processing**: the page is detected, cropped, de-skewed, de-noised and contrast-enhanced.
3. **OCR**: printed text and handwriting are converted to text, with a confidence score per region.
4. **Equation recognition**: math regions are detected and sent to a specialized math OCR model.
5. **Content structuring**: text, equations, tables and diagrams are organized into headings, paragraphs, lists and figures.
6. **AI analysis**: the AI understands topics, concepts, difficulty and question-worthy content.
7. **Teacher review**: the teacher corrects uncertain text and approves the content.
8. **Document generation**: notes, question papers, worksheets and answer keys are generated.
9. **PDF/DOCX export**: final documents are exported after teacher approval.

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      ANDROID APP (Kotlin)                   │
│  Jetpack Compose UI · CameraX · OpenCV · ML Kit / Tesseract │
│  On-device: capture, image cleanup, first-pass OCR          │
└──────────────────────────────┬──────────────────────────────┘
                               │  HTTPS / REST (JWT)
┌──────────────────────────────▼──────────────────────────────┐
│                    BACKEND (Spring Boot)                    │
│  Auth · Document service · Question service · Export service│
│  Equation OCR service · AI orchestration (Gemini API)       │
└───────────────┬─────────────────────────────┬───────────────┘
                │                             │
     ┌──────────▼──────────┐       ┌──────────▼───────────┐
     │     PostgreSQL      │       │  File / Object Store │
     │ users, documents,   │       │ scanned images,      │
     │ questions, papers   │       │ generated PDF/DOCX   │
     └─────────────────────┘       └──────────────────────┘
```

**Design idea:** lightweight, latency-sensitive work (camera, image cleanup, basic OCR) runs **on the device**. Heavier work (equation recognition, AI understanding, generation, document export) runs on the **Spring Boot backend**.

---

## 🧰 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Mobile app** | Kotlin, Jetpack Compose | Modern declarative Android UI |
| **Camera** | CameraX | Reliable camera capture and preview |
| **Image processing** | OpenCV | Edge detection, perspective correction, thresholding, denoising |
| **OCR** | ML Kit / Tesseract | Printed and handwritten text recognition |
| **Equation recognition** | Specialized math OCR model | Converts equations to LaTeX / structured form |
| **AI** | Gemini API (or equivalent) | Content understanding, question and notes generation, translation |
| **Backend** | Spring Boot (Java) | REST APIs, business logic, orchestration |
| **Database** | PostgreSQL | Persistent storage of users, content and papers |
| **Documents** | PDF and DOCX libraries | Generate and export final documents |
| **Version control** | Git & GitHub | Source management |

---

## 🧩 Module Breakdown

| # | Module | What it does |
|---|---|---|
| 1 | **Camera Scanner & Document Detection** | Live camera preview, auto edge detection, crop, perspective fix, multi-page capture |
| 2 | **Handwriting Recognition** | Reads handwritten notes with confidence scoring |
| 3 | **Printed Text OCR** | Extracts text from textbooks and printed sheets |
| 4 | **Mathematical Equation Recognition** | Detects and converts equations while preserving symbols |
| 5 | **Diagram & Table Recognition** | Detects tables and figures, keeps them as structured tables or images |
| 6 | **AI Content Understanding** | Identifies topics, concepts, definitions, formulas and difficulty |
| 7 | **AI Question Paper Generator** | Builds papers by pattern, marks, difficulty and question types |
| 8 | **Worksheet Generator** | Creates practice worksheets (MCQ, fill in the blanks, short and long answers) |
| 9 | **Answer Key & Marking Scheme Generator** | Produces model answers and step-wise marking |
| 10 | **Notes & Summary Generator** | Creates concise, structured revision notes |
| 11 | **Multilingual Translation** | Translates content between Marathi, Hindi and English |
| 12 | **Question Bank Management** | Stores, tags, filters and reuses questions |
| 13 | **Previous Year Paper Analysis** | Finds repeated topics, marks distribution and trends |
| 14 | **Document Editor** | Edit text, equations, tables and questions before export |
| 15 | **PDF & DOCX Export** | Generates print-ready PDF and editable Word files |

---

## ✅ Quality & Accuracy Requirements

| Requirement | How AI Lens addresses it |
|---|---|
| Preserve mathematical symbols and equations | Dedicated equation recognition path, rendered back as proper math |
| Recognize Marathi, Hindi and English | Multilingual OCR configuration with language detection |
| Detect incorrect or uncertain OCR | Per-word/line confidence scores; low-confidence text is highlighted for review |
| Preserve diagrams and tables | Detected and stored as structured tables or cropped images |
| Avoid unrelated questions | AI prompts are grounded strictly in the uploaded content, with source references |
| Validate total examination marks | Automatic check that section and question marks add up to the paper total |
| Teacher approval before export | Export is blocked until the teacher explicitly approves |
| Securely process documents | Encrypted transport and storage, access control (see below) |
| Support multi-page and large documents | Page-by-page processing with background jobs and progress tracking |

---

## 🔒 Security & Privacy

- All client–server traffic over **HTTPS**.
- **Token-based authentication** (JWT) with role-based access.
- Each teacher can only access **their own** documents, question banks and papers.
- Scanned images and generated files stored in **access-controlled storage**.
- API keys (Gemini, database credentials) kept in **environment variables / secrets**, never in source control.
- Option for teachers to **delete** their scanned content and generated documents.
- Only the content needed for AI processing is sent to the AI provider.

---

## 🗄️ Database Design (Planned)

Core entities (final schema will be documented in `database/`):

```
users ─────────┐
               │ 1..*
          documents ──── 1..* ──── pages ──── 1..* ──── content_blocks
               │                                       (text / equation /
               │                                        table / diagram,
               │                                        with confidence)
               │
               ├── 1..* ── question_bank ── tags
               │
               └── 1..* ── papers ── 1..* ── paper_sections ── 1..* ── paper_questions
                                   │
                                   └── answer_keys / marking_schemes
```

| Table | Key fields |
|---|---|
| `users` | id, name, email, role, institute, created_at |
| `documents` | id, user_id, title, subject, language, status |
| `pages` | id, document_id, page_no, image_url |
| `content_blocks` | id, page_id, type, text/latex, confidence, bbox |
| `questions` | id, user_id, text, type, marks, difficulty, topic, source_block_id |
| `papers` | id, user_id, title, total_marks, duration, status, approved_at |
| `paper_questions` | paper_id, question_id, section, marks, order |
| `exports` | id, paper_id, format (PDF/DOCX), file_url, created_at |

---

## 🔌 API Overview (Planned)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register`, `/api/auth/login` | Account creation and login |
| `POST` | `/api/documents` | Create a document and upload scanned pages |
| `GET` | `/api/documents/{id}` | Get document with structured content |
| `POST` | `/api/documents/{id}/ocr` | Run OCR / equation recognition |
| `PUT` | `/api/blocks/{id}` | Teacher correction of a content block |
| `POST` | `/api/ai/notes` | Generate notes / summary |
| `POST` | `/api/ai/questions` | Generate questions from content |
| `POST` | `/api/papers` | Generate a question paper (pattern, marks, difficulty) |
| `POST` | `/api/papers/{id}/approve` | Teacher approval |
| `GET` | `/api/papers/{id}/export?format=pdf\|docx` | Export final paper |
| `GET/POST` | `/api/question-bank` | Browse and manage question bank |
| `POST` | `/api/analysis/previous-papers` | Analyze previous year papers |
| `POST` | `/api/translate` | Translate between Marathi, Hindi, English |

> Endpoints are indicative and may change during development.

---

## 📁 Project Structure (Planned)

```
ai-lens/
├── android-app/                 # Kotlin + Jetpack Compose application
│   └── app/src/main/
│       ├── camera/              # CameraX capture + document detection
│       ├── imageprocessing/     # OpenCV pipeline
│       ├── ocr/                 # ML Kit / Tesseract integration
│       ├── ui/                  # Compose screens and components
│       ├── editor/              # Document editor
│       └── data/                # API client, repositories, models
├── backend/                     # Spring Boot services
│   └── src/main/java/.../
│       ├── controller/
│       ├── service/             # OCR, equation, AI, export services
│       ├── repository/
│       └── model/
├── database/                    # Schema, migrations, ER diagram
├── docs/                        # AI integration docs, architecture, test reports
├── samples/                     # Sample scans, question papers, exports
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Android Studio** (latest stable) with Android SDK
- **JDK 17+**
- **PostgreSQL 14+**
- A **Gemini API key** (or equivalent AI provider key)
- Android device or emulator (API 26+ recommended)

### 1. Clone the repository

```bash
git clone <repository-url>
cd ai-lens
```

### 2. Set up the database

```sql
CREATE DATABASE ailens;
CREATE USER ailens_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE ailens TO ailens_user;
```

### 3. Configure and run the backend

```bash
cd backend
export DB_URL=jdbc:postgresql://localhost:5432/ailens
export DB_USER=ailens_user
export DB_PASSWORD=your_password
export GEMINI_API_KEY=your_api_key
./mvnw spring-boot:run
```

### 4. Run the Android app

1. Open the `android-app/` folder in Android Studio.
2. Set the backend base URL in the app configuration (use `http://10.0.2.2:8080` for the emulator).
3. Sync Gradle, then **Run** on a device or emulator.

> ⚠️ Never commit API keys or passwords. Use environment variables or a local, git-ignored config file.

---

## 🧪 Testing & Evaluation

| Test area | What is measured |
|---|---|
| **OCR accuracy** | Character and word accuracy for printed and handwritten text in English, Hindi and Marathi |
| **Equation recognition** | Symbol and expression accuracy across algebra, calculus, geometry and physics formulas |
| **Table and diagram preservation** | Whether structure and figures survive the pipeline |
| **Question relevance** | Share of generated questions that trace back to the source content |
| **Marks validation** | Generated papers always total to the requested marks |
| **Export fidelity** | PDF and DOCX match the approved on-screen document |
| **Performance** | Processing time for single and multi-page documents |

Results will be published as the **OCR Accuracy Test Report** and **Equation Recognition Test Report** in `docs/`.

---

## 🛣️ Development Roadmap

| Phase | Focus | Status |
|---|---|---|
| **1** | UI/UX design and system architecture | ⏳ Planned |
| **2** | Camera scanning and image processing | ⏳ Planned |
| **3** | OCR and handwriting recognition | ⏳ Planned |
| **4** | Mathematical equation recognition | ⏳ Planned |
| **5** | AI question generation and educational tools | ⏳ Planned |
| **6** | Document editor and exports | ⏳ Planned |
| **7** | Integration, testing and APK generation | ⏳ Planned |

---

## 📦 Deliverables

- [ ] Android Studio source code
- [ ] Working APK
- [ ] Backend source code
- [ ] Database design
- [ ] AI integration documentation
- [ ] OCR accuracy test report
- [ ] Equation recognition test report
- [ ] Sample generated question papers
- [ ] PDF and DOCX export
- [ ] GitHub repository
- [ ] Final demonstration

---

## 🔭 Future Scope

- Support for more Indian languages
- Offline mode for on-device OCR and notes
- Auto-evaluation of student answer sheets
- Class-wise performance analytics
- Institute-level accounts with shared question banks
- Integration with learning management systems

---

<div align="center">

*Built to give teachers their time back.*

</div>
