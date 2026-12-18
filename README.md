<h1 align="center">Hi 👋, I'm Mayur Milind Chaudhary</h1>
<h3 align="center">AI Full Stack Developer. From the interface you touch to the intelligence behind it.</h3>

<p align="center">
  <a href="https://mayur-portfolio.mmcmayurmilindchaudharyportfolio.workers.dev/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Portfolio"/></a>
  <a href="https://linkedin.com/in/mayur-chaudhary-0048bb164"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:mayurmchaudhary1998@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://x.com/MayurMChaudhary"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
  <a href="https://www.instagram.com/mayurmilindchaudhary/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>
  <img src="https://komarev.com/ghpvc/?username=MMC1410001&label=Profile%20views&color=0e75b6&style=for-the-badge" alt="Profile views"/>
</p>

---

## 🧠 About Me

I build **full stack products with AI wired through them**: RAG pipelines exposed over MCP, realtime voice agents, multi-agent architectures, and the Python/FastAPI backends and React interfaces that make them usable.

I came into AI through **evaluation**, not hype. Four years of building and testing production software across FinTech, Pharma, consumer goods and enterprise AI taught me to ship systems that are *measurably* correct, so the agents I build come with judge-scored harnesses, cost tracking and tracing attached, not bolted on later.

- 🔭 **Currently at [Atrina Technologies](https://github.com/MMC1410001)**, building full stack data products for Birla Opus (a scheme planner, a dealer scheme calculator and a scheme API at 1 lakh requests a minute), Frappe/ERPNext platforms, and AI features with evaluation built in
- 🤖 **Building:** MCP servers, RAG retrieval systems, realtime voice agents, and LLM evaluation frameworks
- 🌱 **Learning:** Agentic orchestration, production LLM systems, and evaluation-driven AI development
- 👯 **Open to collaborating on:** open-source AI agent tooling, MCP servers, and RAG infrastructure
- 💬 **Ask me about:** RAG · MCP · AI agents · LLM evaluation (LangSmith, RAGAs, DeepEval) · FastAPI · Next.js · Postgres + Redis · BigQuery · Frappe/ERPNext · Playwright · k6
- 📫 **Reach me:** **mayurmchaudhary1998@gmail.com** · 📍 Mumbai, India
- ⚡ **Fun fact:** I started out as a Civil Engineer, and I still think about software as a structure that has to carry load.

---

## 🚀 Featured Projects

### ⚙️ Full Stack, Backend & Data (latest)

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[scheme-rebate-calculator](https://github.com/MMC1410001/scheme-rebate-calculator)** | Dashboard, **simulator and planner** for dealer rebate schemes: last month (locked), this month and next month side by side, pan-India or by zone, region and depot. Change a slab, rate, price or product mix share and dealers are re-slabbed with the credit note impact at once. The engine **works the scheme rules out from the data** (payout formulas tested against the paid column, slab edges recovered from achievement + shortfall), holds ~600,000 rows in memory and recalculates only the scheme parts an edit touches (**0.2 to 0.7 s per edit**). Daily GCS loader container, saved Versions behind Postgres row-level security, Admin / Scheme manager / Viewer roles. pytest, Playwright API + UI, k6. Sanitised copy of client work | `Python` `FastAPI` `pandas` `React` `PostgreSQL` `Docker` |
| **[dealer-scheme-calculator](https://github.com/MMC1410001/dealer-scheme-calculator)** | Tells every dealer which reward slab they have reached, what it earns and how much more to buy for the next. A daily sync reads aggregated sales totals from BigQuery, a framework-free TypeScript rules engine applies each scheme circular from config, and the result ships as a signed-token **iframe** in the dealer's ordering apps, an admin report and an **OAuth2/JWT** dealer status API with rate limits and a Redis cache. **494 Vitest**, Playwright API + three-browser UI suites, k6 (p99 < 15 ms at 150 users), ZAP, Semgrep, gitleaks. Sanitised copy of client work | `Next.js` `TypeScript` `PostgreSQL` `Drizzle` `BigQuery` |
| **[scheme-api](https://github.com/MMC1410001/scheme-api)** | Monthly dealer scheme API over daily SAP exports: a loader inside the API runs at 05:00 IST with retries, upserts every SAP component from GCS into Postgres (newest update wins, 3-month retention, ~6 s a file with parallel downloads and bulk `COPY`), FastAPI serves it behind **OAuth2/JWT** with per-IP rate limits, and a Redis cache holds **1 lakh requests a minute** (1,695 req/s, 1.3 ms median, zero errors in a laptop k6 run). Ships with **360 pytest tests**, Postman, Playwright, k6 and ZAP/bandit/pip-audit suites. Sanitised copy of client work | `Python` `FastAPI` `PostgreSQL` `Redis` `k6` |

### 🤖 AI & Agents

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[mcp-rag-server](https://github.com/MMC1410001/mcp-rag-server)** | RAG exposed as an MCP server, with local embeddings and citation-backed Claude answers | `Python` `MCP` `ChromaDB` |
| **[realtime-voice-agent](https://github.com/MMC1410001/realtime-voice-agent)** | Telephony voice agent with YAML-driven prompt engineering for interruption, language locking and escalation | `Python` `LiveKit` `OpenAI Realtime` |
| **[qa-agent-architecture](https://github.com/MMC1410001/qa-agent-architecture)** | Systems design for a multi-agent AI QA platform with seven lifecycle agents, event-driven orchestration and saga compensation | `Python` `Multi-Agent` |
| **[ai-testcase-generator](https://github.com/MMC1410001/ai-testcase-generator)** | Scrapes a page with Playwright and drafts test cases using a locally-run LLM, wired into n8n | `JavaScript` `Ollama` `n8n` |

### 📊 LLM Evaluation

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[llm-prompt-evaluation-harness](https://github.com/MMC1410001/llm-prompt-evaluation-harness)** | Regression harness for system prompts, with 13 judge-scored metrics, cost/latency tracking and LangSmith tracing | `Python` `LangSmith` |
| **[llm-evaluation-framework](https://github.com/MMC1410001/llm-evaluation-framework)** | Evaluating LLM & RAG apps with RAGAS-style metrics, a plugin system and multi-format reporting | `TypeScript` `RAGAS` |
| **[chatbot-regression-testing-framework](https://github.com/MMC1410001/chatbot-regression-testing-framework)** | LLM-as-judge harness scoring accuracy, truthfulness, semantic similarity and relevance | `Python` `LLM-as-Judge` |
| **[speech-accuracy-testing](https://github.com/MMC1410001/speech-accuracy-testing)** | WER/CER harness for speech-to-text accuracy on code-mixed Hindi and English audio | `Python` `NLP` |

### 🌐 Full Stack

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[frappe-workforce-erp](https://github.com/MMC1410001/frappe-workforce-erp)** | HR, payroll, attendance, OKRs, project delivery and IT ops, spanning **118 DocTypes, 20 reports and 13 portal pages** | `Frappe` `Python` |
| **[scheme-automation](https://github.com/MMC1410001/scheme-automation)** | Spreadsheet ingestion with BigQuery schema validation, GCS upload and Cloud Run triggering | `React` `TypeScript` `Express` `GCP` |
| **[vedic-finance-insights](https://github.com/MMC1410001/vedic-finance-insights)** | Turns sidereal birth charts into deterministic financial scores | `React` `Supabase` |
| **[notesgen](https://github.com/MMC1410001/notesgen)** · **[+ UI](https://github.com/MMC1410001/Utility_With_UI_for_notes)** | Turns course transcripts into structured revision notes, exporting to PDF, HTML, Word, Markdown and Google Docs | `Python` `FastAPI` `Gemini` |

### 🧪 Quality Engineering

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[playwright-test-automation-framework](https://github.com/MMC1410001/playwright-test-automation-framework)** | **1,678 tests** covering API contract & security, browser E2E, accessibility, performance and SEO | `Playwright` `JavaScript` |
| **[k6-performance-testing-framework](https://github.com/MMC1410001/k6-performance-testing-framework)** | Load, stress, soak and spike suites across nine application domains | `Grafana k6` `JavaScript` |

---

## 💼 Experience

**Software Engineer, Full Stack & AI** · *Atrina Technologies* · `Mar 2025 to Present`
> Building Frappe/ERPNext platforms for approvals, OKRs, feedback, subscriptions and credentials. Led the **Birla Scheme Performance Calculator** (a dealer rebate dashboard, simulator and planner: FastAPI and pandas engine that infers scheme rules from the data, React web app, Postgres with row-level security, Docker), writing most of the code and its QA suite. Built two Birla Opus dealer services end to end, each with its full QA suite: the **Birla Scheme Calculator** (Next.js, PostgreSQL, BigQuery sync, scheme rules engine, dealer iframe, admin report and dealer status API) and the **Birla Scheme API** (daily SAP ingestion from GCS into Postgres, FastAPI with OAuth2/JWT and a Redis cache load-tested at **1 lakh requests a minute**), plus a LightGBM demand forecasting proof of concept. Developed **LangSmith + RAGAs evaluation pipelines** in Python/pytest with token-cost accounting. Worked across AI products: **Planmytax.ai** (AI tax filing), **AION** (enterprise chatbot), **JasmineLabs** (meeting transcription AI) and **ValenceAi.io** (Pharma AI). Mentors junior engineers on automation and test design.

**Software Engineer, Automation** · *Smartstream Technologies* · `Nov 2022 to Mar 2025`
> FinTech work across invoice reconciliation, equity and payments for clients including **Credit Suisse** and **Barclays**. Led the full BDD Cucumber to **Playwright + TypeScript** migration, cutting regression cycle time **50%** and reaching **90%** test coverage. Improved pipeline speed **20%** and reliability **15%**; reduced time-to-release **20%**. Migrated QA infrastructure to **AWS EC2**. *Manager appreciation award for process improvement.*

---

## 💻 Tech Stack

**🧠 AI & Intelligence**

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Anthropic](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FFAA00?style=for-the-badge&logo=chromatic&logoColor=black)
![RAGAs](https://img.shields.io/badge/RAGAs-6E4AFF?style=for-the-badge&logo=probot&logoColor=white)
![DeepEval](https://img.shields.io/badge/DeepEval-8A2BE2?style=for-the-badge&logo=testcafe&logoColor=white)
![LiveKit](https://img.shields.io/badge/LiveKit-1FD5F9?style=for-the-badge&logo=livekit&logoColor=black)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)

**🖥️ Frontend**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**⚙️ Backend & Data**

![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Frappe](https://img.shields.io/badge/Frappe%2FERPNext-0089FF?style=for-the-badge&logo=frappe&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=for-the-badge&logo=googlebigquery&logoColor=white)

**☁️ Cloud & Delivery**

![AWS](https://img.shields.io/badge/AWS%20EC2-FF9900?style=for-the-badge&logo=amazonec2&logoColor=white)
![GCP](https://img.shields.io/badge/Cloud%20Run-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Podman](https://img.shields.io/badge/Podman-892CA0?style=for-the-badge&logo=podman&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**🧪 Quality**

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![k6](https://img.shields.io/badge/Grafana%20k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![OWASP ZAP](https://img.shields.io/badge/OWASP%20ZAP-000000?style=for-the-badge&logo=owasp&logoColor=white)

---

## 📊 GitHub Stats

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=MMC1410001&theme=tokyonight" alt="Profile Details"/>
</div>

<div align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=MMC1410001&theme=tokyonight" alt="Top Languages by Repo"/>
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=MMC1410001&theme=tokyonight" alt="Top Languages by Commit"/>
</div>

<div align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=MMC1410001&theme=tokyonight" alt="Stats"/>
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=MMC1410001&theme=tokyonight&utcOffset=5.5" alt="Productive Time"/>
</div>

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=MMC1410001&theme=tokyonight&hide_border=false" alt="GitHub Streak"/>
</div>

---

## 🎓 Education & Certifications

**🎓 Education**
- **PG Diploma in Advanced Computing (PG-DAC)**, CDAC ACTS, Thiruvananthapuram · *2022 · 78.50%*
- **B.E. Civil Engineering**, Datta Meghe College of Engineering, Airoli · *2021 · 76.63%*

**📜 Certifications**

![ISTQB](https://img.shields.io/badge/ISTQB-CTFL-0072C6?style=flat-square)
![Agentic AI](https://img.shields.io/badge/Agentic%20AI-Multi--Agent%20Workflows-8A2BE2?style=flat-square)
![LLM Eval](https://img.shields.io/badge/DeepEval%20%7C%20RAGAs%20%7C%20Ollama-LLM%20Testing-6E4AFF?style=flat-square)
![GenAI](https://img.shields.io/badge/GenAI%20Tools%20%26%20AI%20Agents-412991?style=flat-square)
![ML Testing](https://img.shields.io/badge/ML%20Model%20Testing-FF6F00?style=flat-square)
![IBM](https://img.shields.io/badge/IBM-CI%2FCD-054ADA?style=flat-square)
![Google](https://img.shields.io/badge/Google-IT%20Support%20%2B%20Project%20Mgmt-4285F4?style=flat-square)
![Playwright Cert](https://img.shields.io/badge/Playwright-JS%2FTS%20Automation-2EAD33?style=flat-square)

---

<div align="center">
  <img src="https://raw.githubusercontent.com/platane/snk/output/github-contribution-grid-snake-dark.svg" alt="Snake animation"/>
</div>

<div align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Dev Quote"/>
</div>

---

## 🌐 Connect With Me

<p align="center">
  <a href="https://linkedin.com/in/mayur-chaudhary-0048bb164"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://x.com/MayurMChaudhary"><img src="https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white" alt="X"/></a>
  <a href="https://www.instagram.com/mayurmilindchaudhary/"><img src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram"/></a>
  <a href="https://github.com/MMC1410001"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <a href="mailto:mayurmchaudhary1998@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://mayur-portfolio.mmcmayurmilindchaudharyportfolio.workers.dev/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Portfolio"/></a>
</p>

---

<p align="center"><i>Open to collaborating on AI agents, RAG systems and full stack products. Let's build something.</i></p>
