# Hi there, I'm Thiago Brandão 👋
### Senior Full-Stack Systems Engineer • Solutions Architect • AI & Cloud Engineer
**16+ years bridging Enterprise IT Infrastructure, Commercial Operations Leadership, Security Hardening & Cloud Software Engineering in the UK.**

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect_with_Thiago-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tmuniz570)
[![Showcase](https://img.shields.io/badge/Flagship_Case_Study-Enterprise_Fleet_ERP-10B981?style=for-the-badge&logo=github&logoColor=white)](https://github.com/tmuniz570/enterprise-fleet-management-showcase)
[![Website](https://img.shields.io/badge/Website-ErroZero_Tech-008080?style=for-the-badge&logo=googlechrome&logoColor=white)](https://tmuniz570.github.io/ErroZero-Website/)
[![HyperionDev Portfolio](https://img.shields.io/badge/Portfolio-HyperionDev_Verified-6366F1?style=for-the-badge&logo=academia&logoColor=white)](https://www.hyperiondev.com/portfolio/101782/)
[![Email](https://img.shields.io/badge/Email-tmuniz570%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:tmuniz570@gmail.com)
[![Location](https://img.shields.io/badge/Location-Birmingham%2C_UK-0A3161?style=for-the-badge)](#)

</div>

---

## 🎯 Executive Profile (Why Hire Me?)

I am a pragmatic, business-first **Senior Full-Stack Systems Engineer and Solutions Architect** based in **Birmingham, United Kingdom**, with **16+ years of experience (since 2010)** across backend architecture, PostgreSQL performance engineering, cloud security/compliance, applied AI agents, and mission-critical IT operations.

What sets me apart is **End-to-End Ownership**: I don't just ship isolated tickets—I have run real UK commercial operations on the ground. I identify revenue leakage, security gaps, and manual bottlenecks, and architect resilient production platforms all the way from Linux kernel tuning, SQL indexing, and UK GDPR/AES-256 governance up to mobile-first PWAs and AI executive copilots.

* 🏗️ **Production Cloud ERP, FinTech & Security Architect:** Sole architect and lead engineer of a live commercial **Fleet Operations, Legal Contract & FinTech Ledger ERP (`v1.22.22`)** operating on **Google Cloud Platform (GCP)** with **210+ tracked production motorcycles**, **300+ audited GPS trackers**, **enforced RFC 6238 TOTP 2FA** (single-use anti-replay), **~3.9ms internal latency**, **append-only AES-256 DB + `rclone crypt` Zero-Trust DR (verified end-to-end restore drill)**, and **UK GDPR / PECR compliance**.
* 🧠 **Applied AI Agents & Zero-Trust Text-to-SQL:** Builder of production **Multi-Turn AI Copilots (Google Gemini Flash/Pro)** featuring **top-level PostgreSQL `READ ONLY` (`statement_timeout=5000ms`) Text-to-SQL sandboxes**, **Multimodal Vision OCR** (PCN traffic fine scanner with contract/duplicate matching & insurance certificate plate cross-checks), live GOV.UK vehicle verification, per-tool RBAC, free-text PII scrubbing, and real-time USD spend caps.
* ⚡ **Engineering Velocity & Test Discipline:** Combining 16+ years of systems engineering fundamentals with modern TDD practices (**86 deterministic test suites** in isolated ephemeral DB sandboxes via GitHub Actions CI `@v7` `--fresh-db`), zero-N+1 SQL optimization, CI secret-hygiene gates, and automated CI/CD hooks.
* 🎓 **Academic & Technical Foundation:**
  * 🎓 **B.Sc. in Systems Analysis & Development** — *UNINASSAU (2016)*
  * 📊 **Postgraduate Specialization in Data Analysis** — *Data Science Academy*
  * 🇬🇧 **Software Engineering Bootcamp** — *The University of Manchester / HyperionDev*
  * 📱 **Mobile Applications Development** — *CESAR School*
  * 🧠 **Data Science & Machine Learning** — *TripleTen & DIO*

---

## 🏆 Flagship Production System (Live in the UK)

### 🏍️ [Enterprise Fleet, FinTech Ledger & AI Operations Platform (`v1.22.22`)](https://github.com/tmuniz570/enterprise-fleet-management-showcase)
> **Live Commercial Production** | *Python 3.10+ • Flask 3.1 (13 Blueprints) • PostgreSQL 14/16 • GCP & GCS • Google Gemini Flash/Pro • GOV.UK (DVLA VES + DVSA MOT) • Rewire GPS • Multi-Site ANPR IoT • Docker*

| Dimension | Production Benchmark | Engineering Highlights |
| :--- | :--- | :--- |
| **Commercial Scale** | **210+ Tracked Motorcycles / 300+ Trackers** | 25 normalized PostgreSQL tables across 11 services managing rentals, hire-purchase (`Financed`), sales, claims, V5C vaults, **multi-branch stock tracking (`B66 3EW`/`B12 0DF`/`B66 4AX`)**, OSM Fleet Live Map, unified payoff parity & `Scrap` exclusions |
| **Performance & Mobile PWA** | **~3.9ms Latency / Deferred Modular JS** | Zero-N+1 batch preloading (-83% queries on `/api/contratos`), **30+ composite B-Tree indexes**, **4-module deferred contract JS (`defer` + `fetchpriority` + lazy `signature_pad`)**, priority split Dashboard + `@container` cards, Safari/HEIC-safe `1600px` `alwaysKeepResolution` uploads & 906 KB lazy PDF |
| **Security, 2FA & Zero-Trust DR** | **Enforced TOTP 2FA & Verified E2EE DR** | Zero-dep RFC 6238 TOTP 2FA + QR SVG, 30d trusted device, Zero-Secrets CI gate, DSAR & Art. 17 anonymization, `logrotate` + `journald` caps + GCP HTTPS Uptime Check, **append-only `--db-only` AES-256 (`--no-owner`) dumps + `rclone crypt` E2EE uploads + real DR restore drill (`3,276` uploads + PG restore + `HTTP 200`)** |
| **AI Copilot & Document OCR** | **13 Tools + SQL + `responseSchema` OCR** | Google Gemini Flash/Pro (`x-goog-api-key` headers) with top-level PG `READ ONLY` + 5s timeout SQL sandbox, **`responseSchema` Structured Output PCN & Insurance OCR**, `8192`-token anti-truncation & PII scrubbing |
| **GOV.UK & Edge IoT** | **Idempotent Sync + Multi-Site <15ms ANPR** | Idempotent DVLA VES + OAuth2 DVSA MOT History (`dvla_v5c_alert_ack_date` persistence, 7d manual tax `Pending DVLA` grace, `In Trade`, `Scrap`, recalls, anti-clocking), **GPS movement alerts (SORN, Expired MOT, Untaxed)** + Multi-site Hikvision ISAPI `alertStream` (`X-LPR-Location`), **per-branch LPR heartbeats**, **branch stock updates** & `LprMutedPlate` |
| **Concurrency & Comms** | **14 Daily Jobs (`00:30–09:05` UK)** | `fcntl.flock` + DB `JobExecutionLock`, `00:30` **Overdue Report**, `00:35` **Daily Closing Sheet**, & `00:40` **Workshop Watchlist (`fpdf2`) A4 PDFs** via Evolution media API, `09:05` **Rewire Rebalance Alert** (zero-noise), `@g.us` group alerts, PCN privacy & readiness Watchdog |
| **Quality Assurance & CI** | **86 Deterministic Test Suites** | 4-worker parallel ephemeral DB/upload isolation (`run_tests.py --fresh-db` in ~50s) enforced via **GitHub Actions CI `@v7`** (`node --check` + zero live API cost) |

👉 **[Read the Complete Engineering Case Study, Mermaid Diagrams & 10 STAR Deep-Dives ↗](https://github.com/tmuniz570/enterprise-fleet-management-showcase)**

---

## 🛠️ Core Technical Stack

### 🧠 AI Agents, LLMs & Data Engineering
![Google Gemini](https://img.shields.io/badge/Google_Gemini-Flash_%2F_Pro_Agents-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![Text-to-SQL](https://img.shields.io/badge/Text--to--SQL-PG_ReadOnly_Sandbox-10B981?style=flat-square)
![LangChain](https://img.shields.io/badge/LangChain_%26_Groq-RAG_Pipelines-1C3C3C?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

### ⚙️ Backend, Databases & Security Engineering
![Python](https://img.shields.io/badge/Python_3.10+-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask_3.1_(Blueprints)-000000?style=flat-square&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy_2.0-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_14%2F16-336791?style=flat-square&logo=postgresql&logoColor=white)
![OpenSSL](https://img.shields.io/badge/OpenSSL-AES--256_PBKDF2-721412?style=flat-square)
![UK GDPR](https://img.shields.io/badge/Compliance-UK_GDPR_%26_eIDAS-0A3161?style=flat-square)
![JavaScript](https://img.shields.io/badge/Vanilla_ES6+_JS_%26_PWA-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

### ☁️ Cloud Infrastructure, DevOps & Edge IoT
![GCP](https://img.shields.io/badge/Google_Cloud-Compute_%26_GCS-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Linux](https://img.shields.io/badge/Ubuntu_LTS-Kernel_Tuning_%26_UFW-FCC624?style=flat-square&logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Nginx-HTTP%2F2_%26_WAF-009639?style=flat-square&logo=nginx&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose_%26_Caddy-Multi--Tenant_SaaS-2496ED?style=flat-square&logo=docker&logoColor=white)
![Gunicorn](https://img.shields.io/badge/Gunicorn_%26_systemd-CI%2FCD_Hooks-499848?style=flat-square&logo=gunicorn&logoColor=white)

---

## 📂 Selected Public Repositories & Case Studies

| Repository | Domain | Highlights |
| :--- | :--- | :--- |
| **[`enterprise-fleet-management-showcase`](https://github.com/tmuniz570/enterprise-fleet-management-showcase)** | **Cloud ERP, FinTech, Security & AI** | Architectural Showcase (`v1.22.22`): Enforced RFC 6238 TOTP 2FA (single-use anti-replay, QR SVG, 2FA password recovery & Root-only reset), Top-level PG `READ ONLY` Gemini Copilot + `responseSchema` Multimodal OCR, GitHub Actions CI `@v7` + 4-worker `--fresh-db` runner (86 suites), Rewire in-stock subscription rebalancing (`09:05` alert), `pg_advisory_lock` boot guard, Multi-Branch Stock/LPR Location Tracking, 4-module deferred contract JS + lazy `signature_pad`, `logrotate`/GCP Uptime Check & **real end-to-end DR restore drill on disposable Ubuntu VM (`3,276` `rclone crypt` uploads + full PG restore)**, GOV.UK sync & Docker SaaS. |
| **[`MyFirstChatUsingGroqLangchain`](https://github.com/tmuniz570/MyFirstChatUsingGroqLangchain)** | **Conversational AI / RAG** | Multi-source RAG assistant built with Python, LangChain & Groq LPU ingesting Web pages, YouTube transcripts, and PDFs. |
| **[`Beta-Bank-Churn-Analysis-and-Predict`](https://github.com/tmuniz570/Beta-Bank-Churn-Analysis-and-Predict)** | **Machine Learning (FinTech)** | Retail banking churn classifier comparing Random Forest, Decision Tree & Logistic Regression with class imbalance tuning (F1 & ROC-AUC). |
| **[`Insurance-Statement-Linear-Regression`](https://github.com/tmuniz570/Insurance-Statement-Linear-Regression)** | **ML & Privacy Engineering** | Insurance claim prediction paired with invertible-matrix privacy obfuscation (`Pandas`, `Scikit-Learn`, `NumPy`). |
| **[`Megaline-Data-Analysis-and-Predict`](https://github.com/tmuniz570/Megaline-Data-Analysis-and-Predict)** | **Statistical Data Science** | Telecom tariff profitability analysis with SciPy hypothesis testing and supervised classification. |
| **[`ErroZero-Website`](https://github.com/tmuniz570/ErroZero-Website)** | **Web & IT Consultancy** | Corporate engineering portfolio for ErroZero Tech — custom software automation, SQL tuning & network infrastructure. |

---

## 💼 Career & Leadership Highlights

* **Operations Manager & Lead Software Systems Engineer — FF Motors (Birmingham, UK)** *(2025 – Present)*
  * Directed commercial fleet operations for a ~200-vehicle dealership while architecting, hardening, and deploying the proprietary cloud ERP, FinTech ledger, Edge ANPR bridge, WhatsApp automation gateway, UK GDPR controls, and Gemini AI Copilot on GCP.
* **Independent Solutions Architect & Systems Consultant — ErroZero Tech** *(2010 – Present)*
  * 16+ years delivering custom software automation, SQL database tuning, network engineering, and Linux/Windows infrastructure for commercial clients.
* **Operations & IT Infrastructure Manager — Pousada Praia Verde / Green Beach** *(2011 – 2021 | 9+ Years)*
  * Led end-to-end IT infrastructure, property management systems (PMS), financial controls, and data-driven occupancy optimization.

---

## 🤝 Open to Opportunities — Let's Connect!

Actively open to **Senior / Lead Full-Stack Software Engineer, Backend Engineer (Python / PostgreSQL), Solutions Architect, and Applied AI Engineer** roles across the **United Kingdom (Birmingham / West Midlands / London / Hybrid / Remote)** and internationally.

* 📍 **Location:** Birmingham, England, United Kingdom *(Full UK Work Authorization)*
* 💼 **LinkedIn:** **[linkedin.com/in/tmuniz570](https://www.linkedin.com/in/tmuniz570)**
* 🌐 **Website:** **[tmuniz570.github.io/ErroZero-Website](https://tmuniz570.github.io/ErroZero-Website/)**
* 🎓 **HyperionDev Portfolio:** **[hyperiondev.com/portfolio/101782](https://www.hyperiondev.com/portfolio/101782/)**
* 📧 **Email:** **[tmuniz570@gmail.com](mailto:tmuniz570@gmail.com)**
