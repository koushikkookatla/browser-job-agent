# Software Requirements Specification (SRS) – Browser Job Agent

## 1. Introduction
### 1.1 Purpose
This document defines the functional and non‑functional requirements for the Browser Job Agent, an open‑source web application that automates job searching, matches job descriptions against a user‑provided resume using an offline LLM, and stores results in a local SQLite database.

### 1.2 Scope
The system will provide a browser‑controlled job search, offline matching, local storage, and an iOS‑style UI.

### 1.3 Definitions, Acronyms, and Abbreviations
- **JD**: Job Description
- **LLM**: Large Language Model
- **GGUF**: Grammar‑Guided Unified Format (model format)
- **SQLite**: Embedded relational database

### 1.4 References
- Project Vision Document
- UI Design Guidelines (iOS aesthetic)

## 2. Overall Description
### 2.1 Product Perspective
Stand‑alone web application (React front‑end, FastAPI back‑end) running locally.

### 2.2 Product Functions
- Browser automation to navigate job boards and extract listings.
- Offline LLM matching of JD + resume → match score.
- Persist results in SQLite.
- UI with right‑hand navigation, hero section, job cards grid, settings pane.

### 2.3 User Characteristics
- Job seekers with a resume file.
- Preference for offline processing.

### 2.4 Operating Environment
- Desktop browsers (Chrome, Edge).
- OS: Windows, macOS, Linux.
- Python 3.10+, Node 18+ (for front‑end).

### 2.5 Constraints
- Must run entirely offline after initial model download.
- Data stays on user’s machine (SQLite).
- UI must follow iOS design language.

## 3. External Interface Requirements
### 3.1 User Interfaces
- **Right‑hand navigation bar**: Back, Home, Settings.
- **Hero section**: Image, tagline.
- **Job cards grid**: Title, company, match score.
- **Settings pane**: Model selection, API key input (optional), resume folder picker, DB status.

### 3.2 Software Interfaces
- **FastAPI** endpoints: `/health`, `/search`, `/match`, `/upload-resume`.
- **React** components communicating via REST.

### 3.3 Hardware Interfaces
- GPU not required; model runs on CPU with GGUF.

### 3.4 Software Interfaces (External APIs) – optional
- OpenAI API key (if user chooses online model). Otherwise, offline only.

## 4. Functional Requirements
| ID | Requirement |
|----|------------|
| FR‑1 | System shall launch headless Chromium via Playwright and navigate to a user‑specified job board URL. |
| FR‑2 | System shall extract job listing elements (title, company, location, description). |
| FR‑3 | User shall upload a resume (PDF/DOCX). System shall extract text. |
| FR‑4 | System shall invoke the offline GGUF LLM with the concatenated JD + resume text and receive a match score (0‑100). |
| FR‑5 | System shall store each job result (title, company, URL, match_score, resume_path) in SQLite database `data/jobs.db`. |
| FR‑6 | UI shall display a hero section with an image and tagline “Your Personal Job‑Search Agent”. |
| FR‑7 | UI shall present job cards in a grid, each showing title, company, and match score. |
| FR‑8 | Settings pane shall allow user to select the GGUF model file path, input an optional OpenAI API key, and choose a resume folder. |
| FR‑9 | First‑run flow shall prompt for model download if missing, verify checksum, and initialise the SQLite DB. |
| FR‑10 | System shall provide a health endpoint `GET /health` returning “OK”. |

## 5. Non‑Functional Requirements
| ID | Requirement |
|----|------------|
| NFR‑1 | **Performance**: Job search + matching shall complete within 30 seconds for a single query on a typical modern CPU. |
| NFR‑2 | **Reliability**: SQLite DB writes shall be atomic; on crash, data loss limited to the last transaction. |
| NFR‑3 | **Security**: No data leaves the user’s machine; optional API key stored locally in `.env`. |
| NFR‑4 | **Usability**: UI must follow iOS aesthetic (rounded corners, soft cyan/magenta gradients, sparkle accents). All interactive elements have a 0.2 s ease fade/scale transition. |
| NFR‑5 | **Compatibility**: Works on Chrome/Edge version 90+. |
| NFR‑6 | **Maintainability**: Code modularised into `src/backend`, `src/frontend`, `models/`. Documentation in `docs/`. |

## 6. Other Requirements
- **License**: MIT.
- **Versioning**: Semantic versioning beginning at `0.1.0`.
- **Contributing**: See `CONTRIBUTING.md`.

---
*End of SRS*.
