# Anush Choudhary — Portfolio

Personal portfolio website built with vanilla HTML, CSS, and JavaScript. Features GSAP scroll animations, a Bayer-dithered canvas blob on the hero, and a custom cursor.

Live: **https://anush2712.github.io/anush-website/**

Resume (PDF): **https://anush2712.github.io/anush-website/resume/Anush-Choudhary-Resume.pdf**

---

## Projects

### 01 — EMEA Guard · Data & Technology Governance Platform
Simulates the internal platform a multinational bank’s EMEA governance teams would use, with two modules. **Data governance:** one API call takes an access request (e.g. an employee in Germany requesting customer data held in Ireland) through RBAC validation, approvals and 20 configurable rules, raises de-duplicated compliance gaps with SLA deadlines and writes a hash-chained audit entry. **Technology governance:** runs the technology forums of a fictional EU bank entity and its Irish entities, with agendas, generated meeting packs and minutes, one action log with closure evidence and 30-day escalation, 16 KPIs with Red/Amber/Green status, a project portfolio reconciled to the Finance ledger, DORA (Digital Operational Resilience Act) incident classification with reporting deadlines, and 21 automated record checks that flag discrepancies and raise follow-up actions.

- **Stack:** Python, FastAPI, PostgreSQL, Pandas, React, TypeScript, Docker, GitHub Actions
- **Highlight:** 10 jurisdictions · 44 forum meetings · 263 tracked actions · 21 record checks
- **Live demo:** https://anush2712.github.io/emea-guard/
- **GitHub:** https://github.com/Anush2712/emea-guard

---

### 02 — AI LoP Assistant · Offline AI Agent for Construction Pricing · with L&T
Offline desktop AI agent, built with L&T after their procurement team said they priced bills of quantities by hand in Excel, and demonstrated directly to their director. Fine-tuned Qwen3.5 4B with QLoRA (training loss 1.83 → 0.19) and serves 6 swappable local LLM families through Ollama. RAG over 27 file types with 3 search modes; guardrails only answer above 0.9 confidence. A deterministic 4-factor pricing engine (historical rates, commodity indices, location factors) keeps every price traceable, with a retraining loop from user corrections.

- **Stack:** Python, FastAPI, React, TypeScript, Electron, QLoRA, RAG, Ollama
- **Highlight:** Hallucinations cut from 33% to 0% · 94 passing tests
- **Repo:** Private repository · available on request
- **README:** https://anush2712.github.io/anush-website/projects/ai-lop-assistant.html

---

### 03 — Enterprise Agentic AI Platform · HR, IT & Employee Workflow Automation
Agentic AI platform on Microsoft Copilot Studio (conversational agents, contextual reasoning and tool-based execution) automating HR, IT support and employee operations. Built Power Automate workflows and a Dataverse data model for leave management, IT ticketing, onboarding and approvals, with role-based access, audit trails and human-in-the-loop controls. Hybrid RAG on Azure AI Search over 150+ enterprise documents, and Microsoft Graph for Microsoft 365 profiles, calendars and Teams/Outlook notifications. Governed across Dev, Test and Prod with DLP policies; evaluation framework of 100+ test scenarios.

- **Stack:** Copilot Studio, Power Automate, Dataverse, Azure AI Search, Microsoft Graph, ALM / DLP
- **Highlight:** 10+ use cases · 10+ workflows · 8+ Dataverse tables

---

### 04 — NetGuard Lab · Network Reliability & Failure Testing Lab
Learned networking from scratch in under a week, then built a 3-router lab on FRRouting 10.2 running OSPF, wired with veth pairs and a Linux bridge, with 15 automated health checks. A raw-socket ICMP probe pings every 20 ms and measures each outage across 3 failure scenarios, including “silent” failures where the link stays up but drops every packet. Git is the source of truth, with drift detection and a snapshot → apply → health-check → auto-rollback loop that restored full health 5.5 s after a bad change. Validated on Linux and Windows, which caught and fixed a rollback bug.

- **Stack:** Python, Docker, Linux, FRRouting, OSPF / BFD, GitHub Actions
- **Highlight:** BFD cut silent-failure recovery from 33.7 s to 0.81 s, over 40× faster
- **Repo:** Private repository · available on request
- **README:** https://anush2712.github.io/anush-website/projects/netguard-lab.html

---

### 05 — Debi’s Anatomy · Bilingual 3D Anatomy Atlas & AI Tutor
Interactive female/male 3D anatomy atlas built with three.js — orbit, isolate, toggle 15 body systems and explode the model into a selectable inventory of 3,000+ meshes. A fully local RAG tutor (Ollama) answers in English or Czech, grounded in the source textbook with page-level citations, memory aids and quizzes. Hybrid search plus a Czech–Latin term glossary lifted Czech retrieval from 1/4 to 4/4.

- **Stack:** React, three.js, RAG, Ollama, Node.js, Vite
- **Highlight:** Retrieval eval: 8/8 gold pages · MRR 0.26 → 0.76
- **Repo:** Private repository · available on request
- **README:** https://anush2712.github.io/anush-website/projects/debis-anatomy.html

---

### 06 — Agentic AI Projects · Prism · ClawBot · OpenClaw
Prism (in progress, private): a financial risk platform across fraud detection, NLP on SEC filings, credit risk and market risk, developed with multiple Claude Code subagents coordinated by a lead agent. ClawBot (experimental): an LLM agent that turns plain-English commands into tool calls driving a physical VEX ClawBot robot, with a plan-act-observe loop and output checks before any action runs. OpenClaw: autonomous agents for systematic trading strategies in the London commodity session.

- **Stack:** Python, Claude Code, LLM Tool Calling, Multi-Agent, Robotics
- **Highlight:** Multi-agent development with Claude Code

---

### 07 — Rizzume · AI Resume Tailoring Platform
Chrome MV3 extension and FastAPI backend that auto-detects LinkedIn job postings and tailors a resume and cover letter, using 4 LLM providers through 1 consistent interface. Every output is grounded in the user’s real experience with FAISS vector search (RAG), structured as 7 modules behind REST APIs. Deployed with Docker on AWS (EC2 and S3) through a GitHub Actions CI/CD pipeline running automated tests.

- **Stack:** Python, FastAPI, RAG / FAISS, Chrome MV3, Docker, AWS, GitHub Actions
- **Highlight:** ~90% reduction in application turnaround time
- **GitHub:** https://github.com/Anush2712/Rizzume

---

### 08 — CostLens · IT Cost & Cloud FinOps Reporting · Simulated Data
Reporting prototype combining 6 data sources (cloud billing, finance, procurement, headcount, portfolio and service tickets) and 120,000 sample and synthetic records, with bronze, silver and gold layers in Microsoft Fabric. Star-schema semantic model for IT total cost of ownership, business-unit showback and unit costs, keeping actuals, forecasts and estimates separate. 18 SQL validation checks flagged 720 data exceptions, including 14% of cloud spend with no owner. Power BI dashboards for 4 business-unit roles. Simulated scope and illustrative results.

- **Stack:** Microsoft Fabric, Power BI, DAX, Power Query, SQL, Python
- **Highlight:** 98.5% reconciliation coverage · designed to cut monthly prep from 75 to 12 min

---

### 09 — IT Operations Lab · Device, SaaS & Access Administration · Self-Directed
Enrolled a test Mac in mobile device management (MDM) and verified a configuration profile applied. Simulated onboarding for 10 test hires across 2 roles and documented the Google Workspace groups and Slack channels each role needed. Wrote a Python script to audit all 10 access records, flagging both deliberately introduced errors (1 missing and 1 excess membership). Resolved a shared-drive access ticket, verified the fix with the test account and wrote a troubleshooting runbook.

- **Stack:** macOS, MDM, Google Workspace, Slack, Python
- **Highlight:** 10 access records audited · 2 of 2 planted errors caught

---

### 10 — DublinBusNet · Real-Time Distributed Transit Tracker
Microservices system tracking Dublin Bus in real time. Python ingestion polls GTFS-RT feeds every 30 s and writes to Redis; TypeScript/Express backend serves the REST API; React + MapLibre frontend renders live bus positions. Built as UCD Distributed Systems capstone demonstrating fault tolerance and async communication.

- **Stack:** Python, TypeScript, GTFS-RT, Redis, React, Docker
- **Highlight:** Team project · COMP41720 Distributed Systems capstone
- **GitHub:** https://github.com/frederick2003/DublinBusNet-A-Distributed-Real-Time-Public-Transport-Tracker

---

### 11 — Taximize · Backend Platform · Team Project
Microservice-style backend of 8 entity modules with object-oriented design, each layered into model, repository, service, controller and routes. Implemented JWT authentication with access and refresh tokens, PostgreSQL via Sequelize and Redis caching. Built test-first in Jest, with documented practices for CI/CD, security and performance.

- **Stack:** TypeScript, Node.js, Express v5, PostgreSQL, Redis, JWT, Jest
- **Highlight:** 8 modules × 5 layers · test-driven with Jest
- **Repo:** Team repository · private

---

### 12 — Dublin Bikes Forecasting · Demand Prediction & Live Dashboard
Production demand-forecasting service for Dublin Bikes. Python ingestion pipeline over the live API, feature engineering for weather and public holidays, regression models tuned to R² ≈ 0.99 on hold-out data, deployed behind a Flask endpoint with weekly stakeholder accuracy reporting.

- **Stack:** Python, Pandas, scikit-learn, Flask, Time-Series
- **Highlight:** R² ≈ 0.99 on hold-out test data
- **Repo:** Team repository · private

---

### 13 — Business & Finance Analytics · Smart Campus Parking · Financial Modelling · Excel
Analysed parking across a 38,000+ person campus and presented a costed business case with KPIs to non-technical decision-makers, in writing and in person. Compared Bayer CropScience against the Sensex across 13 financial metrics, applying CAPM to estimate the cost of equity and correcting formula errors in the workbook. Built an interactive Excel sales dashboard over a 2,823-row dataset with a 3-layer architecture, interactive filters and a written findings report.

- **Stack:** Excel, Power BI, KPIs, CAPM, Financial Modelling
- **Highlight:** 38,000+ person campus · 13 financial metrics · 2,823-row dashboard

---

### 14 — Web Security Practice · Hands-on Labs · Burp Suite · OWASP
Practised web security in hands-on labs on TryHackMe, PortSwigger Web Security Academy and OWASP Juice Shop, using Burp Suite to intercept and analyse web traffic. Investigated SQL injection and cross-site scripting (XSS) in OWASP WebGoat, and ran a security review of 3 vulnerability types on my own AI application.

- **Stack:** Burp Suite, OWASP, TryHackMe, PortSwigger, SQLi / XSS
- **Highlight:** Preparing for CompTIA Security+

---

### 15 — Self-Balancing Robot · Two-Wheeled Robot for Uneven Terrain · BTech Phase 2
Two-wheeled double-inverted-pendulum robot engineered for agricultural operations. Modelled with Lagrangian dynamics and a state-space model in MATLAB Simulink; tuned PID and LQR controllers via pole placement; fabricated parts by 3D printing and integrated the full electronics, motors and motor drivers. Added a kinematically designed 4-claw gripper for handling fruit, and simulated the working prototype on uneven ground.

- **Stack:** MATLAB Simulink, Control Systems, LQR / PID, Fusion 360, 3D Printing, Electronics
- **Highlight:** Nominated for Best Project — Engineering Thesis

---

### 16 — Concrete 3D Printer & SAE Motorsport · Engineering Builds · BTech
Led a team of 4 over 6 months to design and build a material-extrusion Cartesian 3D printer for concrete construction at Amrita Vishwa Vidyapeetham. Engineered a concrete extruder that eliminates air bubbles for smoother flow and introduced a hexagonal-infill brick, validated with structural and thermal analysis in ANSYS against conventional methods. Also designed chassis and electronics for 2 student racing vehicles with the Supra SAE and BAJA SAE teams.

- **Stack:** ANSYS, Autodesk Inventor, CATIA V5, FEA, Ultimaker CURA, SAE Motorsport
- **Highlight:** Team of 4 · 6 months · 2 SAE racing vehicles

---

## Tech

- HTML · CSS · JavaScript (no framework)
- GSAP + ScrollTrigger for animations
- Bayer ordered-dithering on Canvas 2D
- GitHub Pages for hosting
