# Anush Choudhary — Portfolio

Personal portfolio website built with vanilla HTML, CSS, and JavaScript. Features GSAP scroll animations, a Bayer-dithered canvas blob on the hero, and a custom cursor.

Live: **https://anush2712.github.io/anush-website/**

---

## Projects

### 01 — EMEA Guard · Data Governance & Regulatory Control Platform
Simulates a multinational bank's EMEA Data Governance platform across ten jurisdictions. One API call runs an access request through RBAC validation, approval checks and 20 configurable governance rules, raises de-duplicated compliance gaps, routes them to the accountable owner with an SLA deadline, and writes a hash-chained audit entry.

- **Stack:** Python, FastAPI, PostgreSQL, React, TypeScript, Docker, GitHub Actions
- **Scale:** 10 jurisdictions · 71 regulatory requirements · 604 automated control assessments
- **Live:** [anush2712.github.io/emea-guard](https://anush2712.github.io/emea-guard/) · **Repo:** [Anush2712/emea-guard](https://github.com/Anush2712/emea-guard)

---

### 02 — NetGuard Lab · Network Reliability & Failure Testing Lab
Three FRRouting routers running OSPF in Docker, broken on purpose to measure how long traffic is down, including silent failures. Git-backed router configs with drift detection and a snapshot → apply → health-check → auto-rollback loop.

- **Stack:** FRRouting, OSPF / BFD, Docker, Python, Containerlab
- **Impact:** BFD cut silent-failure outages from 35 s to 0.65 s (~50× faster)
- **Repo:** [Anush2712/netguard-lab](https://github.com/Anush2712/netguard-lab)

---

### 03 — Debi's Anatomy · Bilingual 3D Anatomy Atlas & AI Tutor
Interactive female/male 3D anatomy atlas (three.js) with a fully local English/Czech RAG tutor that cites textbook pages, generates memory aids and quizzes.

- **Stack:** React, three.js, RAG, Ollama, Node.js, Vite
- **Impact:** Retrieval eval 8/8 gold pages, MRR 0.26 → 0.76
- **Repo:** [Anush2712/debis-anatomy](https://github.com/Anush2712/debis-anatomy)

---

### 04 — AI LoP Assistant · Offline Pricing Assistant for Quantity Surveyors
Offline desktop app that prices BOQ items from historical rates (time, location and project-constraint factors) and classifies BOQ descriptions into a 5-level taxonomy. A deterministic engine does the maths; a local LLM only writes the explanation.

- **Stack:** Python, FastAPI, React, TypeScript, Ollama, Electron
- **Repo:** [Anush2712/ai-lop-assistant](https://github.com/Anush2712/ai-lop-assistant)

---

### 05 — Rizzume · AI Resume Tailoring Platform
Chrome MV3 extension that auto-detects LinkedIn job postings and triggers a tailored resume + cover letter pipeline. FastAPI backend integrates FAISS vector search (RAG over resume chunks), LLM-driven bullet rewriting, ATS keyword scoring, and pdflatex compilation. Documented the API contract before implementation so frontend and backend could progress in parallel.

- **Stack:** Chrome Extension, FastAPI, RAG / FAISS, LLM, LaTeX, Docker
- **Impact:** ~90% reduction in application turnaround time
- **Repo:** [Anush2712/Rizzume](https://github.com/Anush2712/Rizzume)

---

### 06 — DublinBusNet · Real-Time Distributed Transit Tracker
Microservices system tracking Dublin Bus in real time. Python ingestion service polls GTFS-RT feeds every 30 s and writes to Redis; TypeScript/Express backend serves the REST API; React + MapLibre frontend renders live bus positions on a map. Built as UCD COMP41720 Distributed Systems capstone demonstrating fault tolerance and async communication patterns.

- **Stack:** Python, TypeScript, GTFS-RT, Redis, React, MapLibre, Docker
- **Role:** Team project — capstone for COMP41720 Distributed Systems
- **Repo:** [frederick2003/DublinBusNet](https://github.com/frederick2003/DublinBusNet-A-Distributed-Real-Time-Public-Transport-Tracker)

---

### 07 — Dublin Bikes Forecasting · Demand Prediction & Live Dashboard
Production demand-forecasting service for Dublin Bikes. Built a Python ingestion pipeline over the live JCDecaux API, engineered features for weather and public holidays, and trained regression models achieving R² ≈ 0.99 on hold-out data. Deployed behind a Flask endpoint with weekly stakeholder accuracy reporting.

- **Stack:** Python, Pandas, scikit-learn, Flask, Time-Series forecasting
- **Impact:** R² ≈ 0.99 on hold-out test data
- **Repo:** [xiaoxiajin/Dublin_Bikes](https://github.com/xiaoxiajin/Dublin_Bikes)

---

### 08 — Taximize · Taxi Demand Operations Platform
Cross-functional Agile build of a predictive platform for taxi demand in high-demand zones. Coordinated delivery in JIRA through sprints and retrospectives; contributed to the Python ML model and Flask service layer. Used AI-assisted tooling (Claude, GitHub Copilot) to accelerate prototyping without dropping review quality.

- **Stack:** Python, scikit-learn, Flask, Agile / JIRA
- **Impact:** Full delivery from requirements to deployment
- **Repo:** [matiasenrique/Taximize](https://github.com/matiasenrique/Taximize)

---

## Tech

- HTML · CSS · JavaScript (no framework)
- GSAP + ScrollTrigger for animations
- Bayer ordered-dithering on Canvas 2D
- GitHub Pages for hosting
