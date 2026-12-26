# Yashasvi Beesam

**B.Tech Computer Science and Engineering (AI & ML) | SRM Institute of Science and Technology | Class of 2028**

[![GitHub](https://img.shields.io/badge/GitHub-Bunny276--luffy-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Bunny276-luffy)
[![Portfolio](https://img.shields.io/badge/Portfolio-Live-000000?style=flat-square&logo=vercel&logoColor=white)](https://portfolio-six-kappa-71.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=flat-square&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0xOSAzYTIgMiAwIDAgMSAyIDJ2MTRhMiAyIDAgMCAxLTIgMkg1YTIgMiAwIDAgMS0yLTJWNWEyIDIgMCAwIDEgMi0yaDE0bS0uNSAxNS41di01LjNhMy4yNiAzLjI2IDAgMCAwLTMuMjYtMy4yNmMtLjg1IDAtMS44NC41Mi0yLjI4IDEuM3YtMS4xMWgtMi43OXY4LjM3aDIuNzl2LTQuOTNjMC0uNzcuNjItMS40IDEuMzktMS40YTEuNCAxLjQgMCAwIDEgMS40IDEuNHY0LjkzaDIuNzVNNi44OCA4LjU2YTEuNjggMS42OCAwIDAgMCAxLjY4LTEuNjhjMC0uOTMtLjc1LTEuNjktMS42OC0xLjY5YTEuNjkgMS42OSAwIDAgMC0xLjY5IDEuNjljMCAuOTMuNzYgMS42OCAxLjY5IDEuNjhtMS4zOSA5Ljk0di04LjM3SDUuNXY4LjM3aDIuNzd6Ii8%2BPC9zdmc%2B)](https://linkedin.com)
[![Academic Standing](https://img.shields.io/badge/CGPA-8.98%2F10.0-1D4ED8?style=flat-square&logo=googlescholar&logoColor=white)](https://github.com/Bunny276-luffy)
[![Email](https://img.shields.io/badge/Email-yashasvibesam%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:yashasvibesam@gmail.com)

Third-year Computer Science and Engineering (AI & ML) undergraduate at SRM Institute of Science and Technology, India (Class of 2028, **8.98/10.0 CGPA**). My work focuses on uncertainty-calibrated deep learning, computer vision forensics, and geospatial backend architectures built over real public infrastructure datasets. Across deployed prototypes, I pair deterministic safety invariants, cryptographic auditability, and reproducible held-out evaluation with automated test suites.

---

## Flagship Systems & Research Prototypes

### 1. NEUROSCAN — Conformal Uncertainty-Aware 2.5D Brain MRI Segmentation Workstation

[![Live App](https://img.shields.io/badge/Live_App-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://ai-health-alpha.vercel.app)
[![Inference Backend](https://img.shields.io/badge/Inference_API-Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)](https://yashasvi2007-neuroscan-backend.hf.space)
[![Source](https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Bunny276-luffy/NEUROSCAN)

Non-clinical research prototype for multi-slice (`2.5D`) brain MRI tumor segmentation, split-conformal risk control, and perturbation-stable radiomics built with PyTorch, ONNX Runtime, FastAPI, and Next.js 16.

- **Dataset & Model:** `UNet25DDropBlock` (`7,763,041` parameters, `Dice + Focal + Sobel Boundary` loss) trained on `TCGA-LGG` (`110` unique patients, `3,929` slices) using strict patient-level disjoint `70/10/10/10` splits, exported as a `29.61 MB` single-file ONNX artifact (`backend/models/brain_unet.onnx`).
- **Held-Out Segmentation & Calibration:** `0.6804` mean Dice (`0.5910` IoU, `23.1 px` HD95, `0.0039` ECE) across `154` tumor-positive slices from `11` held-out test patients (`0.6778` across all `488` test slices).
- **Split-Conformal Safety Margin:** `95.05%` mean pixel sensitivity / empirical coverage (`4.95%` FNR, calibrated `lambda_hat = 0.99914`, `tau_outer = 0.00086`, covering `7.95%` of slice area) under finite-sample risk control (`alpha = 0.10`, calibration bound `0.0993` over `n = 141` calibration slices).
- **Selective Abstention & Stability Filtering:** BALD mutual-information abstention (`0.09953` AURC vs. `0.32217` random baseline; `+0.22264` gain) routed to a persistent SQLite review queue, paired with `5`-perturbation UP-Radiomics filtering (`CV <= 10%`, retaining `60.32%` of biomarkers).
- **Workstation Interface:** Synchronized 3D volumetric, Axial, Coronal, and Sagittal DICOM/TIFF visualization with magic-byte upload validation, OOD rejection, and a strict zero-fallback multi-organ registry (`36` Pytest checks documented in the repository).

*Disclaimer: Non-clinical educational and research prototype only; not cleared for medical diagnosis or treatment.*

---

### 2. EVAKUATOR (`Emergencyintake`) — South India Clinical Triage & Capability-Aware Dispatch Simulation

[![Live App](https://img.shields.io/badge/Live_App-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://emergencyevacuator.vercel.app)
[![Backend API](https://img.shields.io/badge/Backend_API-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](https://evakuator-backend.onrender.com/api/health)
[![ML API](https://img.shields.io/badge/ML_API-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](https://evakuator-ml.onrender.com/health)
[![Source](https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Bunny276-luffy/Emergencyintake)

Non-clinical emergency dispatch simulation combining real OpenStreetMap South India infrastructure, PostgreSQL + PostGIS spatial routing, deterministic clinical safety rules, and automated end-to-end testing across React, Node.js/Express, Socket.IO, and FastAPI.

- **Geospatial Infrastructure:** Ingested `20,481` OpenStreetMap South India hospital records, `626` staged ambulance units, `3,284` traffic signal junctions, and `12,249` named places into `GIST`-indexed PostgreSQL + PostGIS tables.
- **Clinical Triage & Safety Floor:** Integrates `NEWS2`, Shock Index (`HR / SBP`), and split-conformal `ESI` adaptive prediction sets (`alpha = 0.05`, `95.75%` overall coverage, `96.10%` critical coverage, `0 / 260` critical under-triage; `68.25%` holdout accuracy and `0.699` macro-F1 on synthetic clinical cohorts).
- **Vision & Multilingual Intake:** Rule-based OpenCV scene hazard screening for blood, fire, and debris signatures (`84.5%` critical precision, `83.4%` recall, `84.0%` F1 on 5-fold CV) alongside `EN / TE / HI` voice-NLP triage parsing with verified cross-lingual parity.
- **Dispatch Reliability & Testing:** Real Project OSRM road polylines, `200 m / 10-min` Haversine SOS deduplication, `20-min` atomic bed-hold locks, `800 m` green-corridor signal pre-alerts, `IndexedDB` offline outbox replay, `SHA-256` hash-chained `SBAR` handoffs, and `248` automated tests (`81` Pytest, `167` Jest).

*Disclaimer: Non-clinical simulation prototype only; not certified for real-world emergency dispatch or triage.*

---

### 3. CivicTrust (`CGTA---GHMC`) — South India & GHMC Civic Grievance & Forensic Accountability Platform

[![Live App](https://img.shields.io/badge/Live_App-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](https://civictrust-9v8b.onrender.com)
[![Source](https://img.shields.io/badge/Source-GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Bunny276-luffy/CGTA---GHMC)

Independent dual-tier geospatial civic grievance and anti-fraud accountability platform built with Next.js 15, TypeScript, PostgreSQL, and pure-Node.js calibrated ML inference.

- **Municipal Coverage:** Indexes `14,241` OpenStreetMap South Indian municipal and ward offices (`1,345` Major, `12,896` Minor), `19,562` gazetteer places, and `150` GHMC Hyderabad wards across `6` zones and `30` circles for simultaneous Minor + Major routing.
- **18-Stage Verification Pipeline:** Combines webhook-ready SMS/WhatsApp intake simulation with magic-byte validation, Laplacian blur checks, EXIF metadata/freshness (`<= 48 h`), GPS geofencing (`<= 250 m`), `64-bit dHash` duplicate blocking (`Hamming <= 6`), JPEG Error Level Analysis (ELA), Tesseract.js OCR, and Before-vs-After repair verification (`<= 80 m` GPS + luminance delta).
- **Calibrated Forensic Classifier:** `32`-feature Random Forest defect classifier (`civic-forensics-india-v5.2`, `60` trees, `367.1 KB` JSON runtime) achieving `73.91%` accuracy, `73.40%` macro-F1, and `0.9098` multi-class OvR ROC-AUC across `69` unseen test images (`342` verified real images total), paired with a `32`-tree ELA binary classifier (`74.64%` accuracy, `0.8055` ROC-AUC).
- **Privacy & Audit Cryptography:** `AES-256-GCM` PII vault (`HKDF-SHA256`, `96-bit` IV, `128-bit` auth tag) with non-reversible `WB-*` whistleblower pseudonyms and hash-chained `audit_logs` (`HMAC-SHA256` on SQLite, `SHA-256` on PostgreSQL; `prev_hash -> record_hash`).

*Disclaimer: Independent engineering simulation; not an official GHMC or government deployment.*

---

## Additional Upgraded Engineering Systems

| Project | Domain & Verified Capabilities | Stack | Links |
| :--- | :--- | :--- | :--- |
| **VenueFlow** | Deterministic stadium crowd-flow and safety simulator grounded in Little's Law and integer flow conservation across 6 zones and Gates A–E, with alert deduplication, `localStorage` persistence, and RFC 4180 CSV/JSON export. | React 18, Vite, Vitest, FastAPI, Docker | [Live App](https://venueflow-phi.vercel.app) / [Source](https://github.com/Bunny276-luffy/venueflow) |
| **ElectIQ** | Full-stack election-literacy application with interactive stage timeline, voting-process visualizer, 5-question quiz, FAQ accordion, and FastAPI `/api/chat` Gemini proxy enforcing origin-restricted CORS and explicit `503` key-missing handling. | React 18, Vite, FastAPI, Gemini API, Pytest, Docker | [Live App](https://electiq-three.vercel.app) / [Source](https://github.com/Bunny276-luffy/electiq) |
| **EduPilot** | Multi-tier academic assessment and proctored exam platform with JWT RBAC (`Student`/`Faculty`/`Admin`), exam publishing, WebSocket proctoring, integrity-event logging (`tab_switch`, `fullscreen_exit`, `copy_paste_attempt`), and Gemini-backed tutoring. | React 18, Vite, Tailwind CSS, FastAPI, SQLAlchemy 2.0, Alembic, PostgreSQL/SQLite | [Live App](https://edupilot-pi.vercel.app) / [Source](https://github.com/Bunny276-luffy/edupilot) |
| **ImpactLens AI** | Multi-tenant NGO impact tracking platform enforcing PostgreSQL Row Level Security (`ngo_id -> ngos.user_id = auth.uid()`), Supabase Auth JWT middleware, locked registration roles, `/api/admin/*` service-role isolation, and deterministic 4-factor weighted risk scoring (`0–100` to `P1–P4`). | Next.js 15, TypeScript, Tailwind CSS, Supabase (PostgreSQL + RLS) | [Source](https://github.com/Bunny276-luffy/impactlens-ai) |
| **PixelNature** | Browser-based photo editing studio with heuristic Auto-Rescue modes (glare/haze suppression, shadow recovery, multi-scale deblur), dual-resolution Web Worker pipeline (`<= 1400 px` preview, full-res export), live RGB/luminance histogram, and PNG/JPEG/WebP size estimation. | React 18, Vite, Tailwind CSS, Web Workers, Vitest | [Source](https://github.com/Bunny276-luffy/pixelnature) |
| **MedAssist-Java** | Offline-first Java 17 medication adherence prototype (non-clinical) enforcing fail-safe Tess4J OCR (`OCRFailureException`), damaged-label and LASA checks, exact-first formulation-aware matching, `write -> fsync -> atomic rename` JSON persistence, `EN/TE/HI` voice parsing, and 7 JUnit 5 test suites. | Java 17, Maven, Swing, Jackson, Tess4J, JUnit 5 | [Source](https://github.com/Bunny276-luffy/MedAssist-Java) |
| **ResolveAI** | IT incident orchestration system with a 6-stage hybrid AI triage pipeline (OpenAI/Gemini with deterministic rule-based fallback), `HMAC-SHA256` stateless auth, server-side RBAC, risk-gated approval, SLA tracking, atomic JSON persistence, UiPath OData adapter, XSS escaping, and `node:test` coverage. | Node.js, HTML5/CSS3/ES6, Chart.js, UiPath REST | [Source](https://github.com/Bunny276-luffy/Resolve-AI) |
| **ARM (Performix)** | Local-first Python AST analysis and NumPy vectorization workstation targeting Windows Arm64 and Arm64 Cloud VMs, combining optional GGUF LLM planning (`llama-cpp-python`) with deterministic patterns, `ast.parse` dry-run diffs, ZIP/file backups, subprocess numeric checks, auto-rollback, and timing benchmarks. | Python, PySide6 (Qt6), NumPy, llama-cpp-python, Pytest | [Source](https://github.com/Bunny276-luffy/ARM) |
| **LearnPulse AI (`HACKTHON`)** | Adaptive CS learning environment integrating prerequisite DAG bottleneck tracing, hybrid BM25 + dense RAG with citations, Bayesian mastery updates, SuperMemo-2 (`SM-2`) spaced repetition, Ebbinghaus retention tracking, sandboxed Python execution, and a 16-table SQLite schema (`34/34` Pytest tests documented). | Python, Streamlit, Plotly, NetworkX, Pydantic, SQLite, Gemini | [Source](https://github.com/Bunny276-luffy/HACKTHON) |

---

## Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white) |
| **AI / ML & Computer Vision** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) |
| **Frontend & Backend** | ![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) |
| **Databases & Geospatial** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=flat-square&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) |
| **Testing & Deployment** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white) ![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white) |

---

## Contact & Availability

Open to Summer 2027 AI/ML Research Internships, Software Engineering Internships, and systems research collaborations.

- **Email:** [yashasvibesam@gmail.com](mailto:yashasvibesam@gmail.com)
- **Portfolio:** [portfolio-six-kappa-71.vercel.app](https://portfolio-six-kappa-71.vercel.app)
- **LinkedIn:** [linkedin.com](https://linkedin.com)
- **GitHub:** [github.com/Bunny276-luffy](https://github.com/Bunny276-luffy)
