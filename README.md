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

<!-- client-work:start -->
### 🏢 Client work (sanitised)

Public copies of client projects I worked on at Atrina. Client, product and people names, hosts, keys and all data are replaced with made-up values, and each repo starts with fresh history.

| Project | What it does | Stack |
| :--- | :--- | :--- |
| **[dealer-loyalty-backend](https://github.com/MMC1410001/dealer-loyalty-backend)** | Large backend for a dealer loyalty product assistant, with OTP login, knowledge base, analytics, security layers and over 60 tests. | `Python` `FastAPI` `LLM` `pytest` |
| **[dealer-data-apis](https://github.com/MMC1410001/dealer-data-apis)** | Dealer sales analytics service with charts, product search and cart recommendations, backed by a DuckDB data service, tests and deploy docs. | `FastAPI` `DuckDB` `Redis` `Playwright` |
| **[dealer-support-chatbot](https://github.com/MMC1410001/dealer-support-chatbot)** | Agentic RAG chatbot answering paint product questions from documents, with sessions, feedback, a REST API and a web frontend. | `LangGraph` `Qdrant` `FastAPI` `Next.js` |
| **[enterprise-chat-assistant-prototype](https://github.com/MMC1410001/enterprise-chat-assistant-prototype)** | Large chat platform prototype with spaces, agents, search, admin area, shared chats and several LLM providers. | `Next.js` `Prisma` `MongoDB` `OpenAI` |
| **[voice-ai-platform-core](https://github.com/MMC1410001/voice-ai-platform-core)** | Core engine of a voice AI platform that runs configurable agents with RAG, MongoDB call logs and Gemini, with domain prompts. | `Python` `LiveKit` `Qdrant` `MongoDB` |
| **[scheme-letter-backend](https://github.com/MMC1410001/scheme-letter-backend)** | NestJS backend to create, edit and send monthly promotional scheme letters across 29 regions, with Swagger docs and tests. | `NestJS` `PostgreSQL` `Knex` `Jest` |
| **[knowledge-assistant-ai](https://github.com/MMC1410001/knowledge-assistant-ai)** | AI chat for financial advisers: pick a customer, run a library prompt and see the reasoning steps and answer. | `FastAPI` `React` `Claude` `Docker` |
| **[dealer-analytics-toolkit](https://github.com/MMC1410001/dealer-analytics-toolkit)** | API that reads dealer documents with OCR and matching, including GST and cheque extraction, with fuzzy name matching and AI checks. | `FastAPI` `Tesseract` `EasyOCR` `Gemini` |
| **[fintech-data-engineering](https://github.com/MMC1410001/fintech-data-engineering)** | Collection of data pipelines for a finance company, including Airflow DAGs, customer database ETL, live feeds and marketing data loads. | `Airflow` `Python` `BigQuery` `SQL` |
| **[outbound-caller-exotel](https://github.com/MMC1410001/outbound-caller-exotel)** | Outbound calling agent for a finance company with call routes, batches and recording storage over a cloud telephony provider. | `Python` `LiveKit` `Deepgram` `MongoDB` |

<details>
<summary><b>All 101 other sanitised repos</b>, by type</summary>


**AI agents and voice**

- [fintech-api-backend](https://github.com/MMC1410001/fintech-api-backend): Voice agent backend for a finance app that explains services, checks eligibility and books consultations with a calendar tool.
- [outbound-caller-twilio-v2](https://github.com/MMC1410001/outbound-caller-twilio-v2): Second version of the outbound caller that wins back users who dropped off an assessment, books consultations and stores calls.
- [outbound-caller-vobiz](https://github.com/MMC1410001/outbound-caller-vobiz): Production ready outbound calling agent with single and batch call APIs, call transfer and transcripts saved to MongoDB.
- [pharma-voice-agent](https://github.com/MMC1410001/pharma-voice-agent): Pharma voice agent with per user configuration, Arabic and voice rules, session end handling and saved transcripts.
- [whatsapp-hr-assistant](https://github.com/MMC1410001/whatsapp-hr-assistant): WhatsApp bot where employees log late arrival, early leave or absence in a form, saved to Sheets with emails and reports.
- [whatsapp-pharma-assistant](https://github.com/MMC1410001/whatsapp-pharma-assistant): WhatsApp bot that collects field insights from pharma reps through forms and audio notes, transcribed and summarised by AI.
- [call-center-analytics](https://github.com/MMC1410001/call-center-analytics): Service that transcribes bank call centre recordings, writes minutes of meeting with an LLM and shows a signals dashboard.
- [ecommerce-voice-agent](https://github.com/MMC1410001/ecommerce-voice-agent): Voice agent for an online store that helps callers with orders, products and complaints through a phone or web call.
- [inbound-ivr-voice-agent](https://github.com/MMC1410001/inbound-ivr-voice-agent): Inbound phone voice agent for an ecommerce platform that tracks orders and takes feedback and grievances.
- [ivr-voice-agent](https://github.com/MMC1410001/ivr-voice-agent): Voice agent for a tyre seller that helps callers pick tyres, get care tips and schedule fitting, in several languages.
- [mobility-agent-service](https://github.com/MMC1410001/mobility-agent-service): General voice assistant service with guardrails, a configurable prompt and Google speech, used as a base for mobility use cases.
- [outbound-caller-twilio](https://github.com/MMC1410001/outbound-caller-twilio): Voice agent that places outbound phone calls through a SIP trunk, with batch calling and a config API.
- [tax-filing-assistant-bot](https://github.com/MMC1410001/tax-filing-assistant-bot): Multi agent assistant that reads tax forms and answers income tax filing questions with web search.
- [telecom-ivr-voice-agent](https://github.com/MMC1410001/telecom-ivr-voice-agent): IVR style voice agent for a telecom company, with prompts and guardrails loaded from files.
- [voice-agent-arabic-region](https://github.com/MMC1410001/voice-agent-arabic-region): Voice agent that speaks Arabic and English and explains a voice AI product to business visitors.
- [voice-agent-backend-tyres](https://github.com/MMC1410001/voice-agent-backend-tyres): Voice agent for a premium transport service that answers booking questions, with a script to load data.
- [voice-ai-qa-agent](https://github.com/MMC1410001/voice-ai-qa-agent): Voice agent that answers help questions by searching a vector store, with Flask server and data tools.
- [web-voice-agent-fastrtc](https://github.com/MMC1410001/web-voice-agent-fastrtc): Browser voice agent using realtime web audio and Gemini voices, with a later migration to a pipeline framework.
- [pharma-sales-assistant](https://github.com/MMC1410001/pharma-sales-assistant): Voice assistant for pharma sales teams that speaks in plain sentences and answers product questions on a call.
- [qa-voice-agent-backend](https://github.com/MMC1410001/qa-voice-agent-backend): Voice agent that holds a quality review conversation by phone and answers in plain spoken sentences.
- [telecom-voice-agent](https://github.com/MMC1410001/telecom-voice-agent): Voice agent for telecom customer calls with a configurable assistant and speech pipeline.
- [twilio-voice-agent](https://github.com/MMC1410001/twilio-voice-agent): Voice agent that answers phone calls arriving through a Twilio number, with prompt and guardrail files.
- [tyre-dealer-backend](https://github.com/MMC1410001/tyre-dealer-backend): Small voice agent backend for tyre dealers that answers tyre and maintenance questions and books fitting.
- [voice-agent-backend-auto](https://github.com/MMC1410001/voice-agent-backend-auto): Voice sales and service agent for a car distributor that helps callers explore and buy vehicles.
- [voice-agent-backend-cafe](https://github.com/MMC1410001/voice-agent-backend-cafe): Voice agent for an online coffee and tea store that helps with product choice, orders and tracking.
- [voice-agent-backend-courier](https://github.com/MMC1410001/voice-agent-backend-courier): Voice agent for an online watch and jewellery retailer that handles shopping help and delivery questions.
- [voice-agent-backend-logistics](https://github.com/MMC1410001/voice-agent-backend-logistics): Voice agent for a shipping company that tracks shipments, manages deliveries and handles returns.
- [voice-agent-backend-retail-a](https://github.com/MMC1410001/voice-agent-backend-retail-a): Voice only customer support and styling agent for a luxury fashion retailer.
- [voice-agent-backend-trading](https://github.com/MMC1410001/voice-agent-backend-trading): Voice sales agent for a car dealer that guides callers through models and purchase steps.
- [voice-ai-common-lib](https://github.com/MMC1410001/voice-ai-common-lib): Common base voice agent with shared prompt, speech and Google settings used to start new voice products.

**Backends and APIs**

- [voice-ai-generic-backend](https://github.com/MMC1410001/voice-ai-generic-backend): Backend for a voice AI platform with agent management, call data, configuration sets and Gemini call summaries.
- [project-panel-backend](https://github.com/MMC1410001/project-panel-backend): Admin API to manage voice agents, user assignments, roles, email whitelist and login attempts, with Firebase sign in and health monitoring.
- [bank-kpi-dashboard-backend](https://github.com/MMC1410001/bank-kpi-dashboard-backend): Read only API that shows each bank employee their latest incentive KPIs, with token login and a SELECT only database view.
- [document-verification-api](https://github.com/MMC1410001/document-verification-api): API that checks business documents sent through WhatsApp, extracts fields with AI and verifies them against reference data.
- [document-verification-service](https://github.com/MMC1410001/document-verification-service): Service that takes uploaded business certificates, reads them with Gemini and verifies them against stored registry records.
- [qa-voice-agent-endpoints](https://github.com/MMC1410001/qa-voice-agent-endpoints): API that transcribes sales meetings, receives transcript webhooks and stores summaries, feedback and meeting details.
- [sales-pitch-automation](https://github.com/MMC1410001/sales-pitch-automation): Cloud Run ingest API where partners get a JWT and upload sales visit data to cloud storage, with Postman and QA docs.
- [contact-center-voice-ai-backend](https://github.com/MMC1410001/contact-center-voice-ai-backend): REST backend that stores contact centre voice AI data in MongoDB, with controllers, models and Docker setup.
- [erp-ecommerce-connector](https://github.com/MMC1410001/erp-ecommerce-connector): Service that looks up customers and orders in an ERP and files customer complaints for a voice or chat agent.
- [erpnext-integration-service](https://github.com/MMC1410001/erpnext-integration-service): Endpoint that creates ERP sales leads from conversation text, using an LLM to pull out the details.
- [meeting-minutes-generator](https://github.com/MMC1410001/meeting-minutes-generator): API that lists voice agent session summaries and minutes of meetings from several MongoDB databases.
- [pharma-rep-assessment-api](https://github.com/MMC1410001/pharma-rep-assessment-api): Single endpoint that generates an AI assessment report for a pharma sales rep from their answers.
- [whatsapp-webhook-service](https://github.com/MMC1410001/whatsapp-webhook-service): Webhook service that receives WhatsApp messages and serves interactive form flows.
- [erp-customisations](https://github.com/MMC1410001/erp-customisations): Small service that sends emails through an email provider for custom ERP workflows.
- [sales-agent-sdk-python](https://github.com/MMC1410001/sales-agent-sdk-python): Demo API with key based access that forwards sales agent requests to an ERP.

**Data and ML**

- [bank-kpi-data-ingestion](https://github.com/MMC1410001/bank-kpi-data-ingestion): Daily batch job that loads a bank incentive Excel file into SQL Server, scheduled by SQL Server Agent.
- [face-attendance-system](https://github.com/MMC1410001/face-attendance-system): Face recognition attendance service where employees are registered and later recognised from photos using a vector store.
- [medical-report-scanner](https://github.com/MMC1410001/medical-report-scanner): Service that reads medical report images and PDFs with OCR and Gemini and returns clean extracted text.
- [retail-shelf-detection](https://github.com/MMC1410001/retail-shelf-detection): Service that checks if a shelf photo is usable by testing blur, brightness and resolution, with a trained detection model.
- [route-planner-engine](https://github.com/MMC1410001/route-planner-engine): Streamlit route optimiser for delivery fleets with map output, an architecture diagram and earlier experiments.
- [image-classification-models](https://github.com/MMC1410001/image-classification-models): API that takes a base64 photo and tells whether it shows a shop, using a trained MobileNet model.
- [route-optimization-notebooks](https://github.com/MMC1410001/route-optimization-notebooks): Notebooks that solve vehicle routing with capacity, time window and pickup and delivery limits using map distances.
- [python-sandbox](https://github.com/MMC1410001/python-sandbox): Airflow job that copies tables from Postgres into BigQuery.
- [sales-streamlit-dashboard](https://github.com/MMC1410001/sales-streamlit-dashboard): Small Streamlit dashboard that pulls sales events from BigQuery for retention analysis.

**Frontends and apps**

- [js-learning-sandbox](https://github.com/MMC1410001/js-learning-sandbox): Healthcare platform for India with AI symptom checking, hospital finder, urgent help chatbot and appointment booking.
- [operations-command-center-ui](https://github.com/MMC1410001/operations-command-center-ui): Operations dashboard with many pages for monitoring teams and tasks, backed by Supabase migrations.
- [pharma-ai-platform](https://github.com/MMC1410001/pharma-ai-platform): Marketing and product site for a pharma voice AI platform with a conversational demo, blog, email templates and a database.
- [pharma-ai-web-app](https://github.com/MMC1410001/pharma-ai-web-app): Web app where pharma sales teams chat with AI, review audio logs and read market signals.
- [project-panel-frontend](https://github.com/MMC1410001/project-panel-frontend): Admin panel to manage agents, users and roles with KPI cards and charts.
- [route-planner-ui](https://github.com/MMC1410001/route-planner-ui): Web interface for planning delivery routes with maps, stops and a state store.
- [scheme-letter-frontend](https://github.com/MMC1410001/scheme-letter-frontend): Block based editor for building and distributing regional promotional scheme letters.
- [scheme-letter-studio-web](https://github.com/MMC1410001/scheme-letter-studio-web): Full web studio for designing scheme letters with routed pages, many components and edge deployment config.
- [voice-ai-marketing-site](https://github.com/MMC1410001/voice-ai-marketing-site): Bilingual English and Arabic marketing site for a voice AI product, with solutions, resources, contact form and API routes.
- [voice-ai-platform-dashboard](https://github.com/MMC1410001/voice-ai-platform-dashboard): Dashboard for managing voice AI agents, call logs, analytics and settings with typed services and state.
- [voice-ai-platform-snapshot](https://github.com/MMC1410001/voice-ai-platform-snapshot): Task planner app with login, calendar timeline, weekly planner and gamified progress, with its own server.
- [contact-center-voice-ai-v2](https://github.com/MMC1410001/contact-center-voice-ai-v2): Second version of the contact centre voice AI web app with a state store, contexts and richer analytics screens.
- [dealer-loyalty-frontend](https://github.com/MMC1410001/dealer-loyalty-frontend): Chat style web app for dealers of a paint company with OTP sign in and product questions.
- [fintech-web-widget](https://github.com/MMC1410001/fintech-web-widget): Embeddable web widget that lets visitors of a finance site talk to a voice assistant.
- [japan-market-web-app](https://github.com/MMC1410001/japan-market-web-app): Full stack web app for managing medical health records, with registration, PDF storage and a Postgres database.
- [market-voice-insights](https://github.com/MMC1410001/market-voice-insights): Web dashboard that shows insights from market research voice recordings, with charts and searchable themes.
- [medical-report-scanner-ui](https://github.com/MMC1410001/medical-report-scanner-ui): Web interface to upload medical reports and see the extracted text and fields.
- [outbound-voice-caller](https://github.com/MMC1410001/outbound-voice-caller): Web console to set up and launch outbound AI voice calls and review the results.
- [scheme-automation-system](https://github.com/MMC1410001/scheme-automation-system): Web app to create and approve promotional schemes for a paint company, with a Supabase database.
- [scheme-letter-generator](https://github.com/MMC1410001/scheme-letter-generator): Earlier version of the scheme letter editor for composing promotional letters from reusable blocks.
- [scheme-ui-prototypes](https://github.com/MMC1410001/scheme-ui-prototypes): Interface prototypes for the scheme management product, built as a routed React app.
- [speech-transcription-whisper](https://github.com/MMC1410001/speech-transcription-whisper): Web app to record or upload audio and get a speech to text transcript.
- [bank-kpi-dashboard-frontend](https://github.com/MMC1410001/bank-kpi-dashboard-frontend): Screen where a bank employee sees their own latest incentive KPIs, with typed API client and Docker and nginx packaging.
- [cafe-ordering-flutter-app](https://github.com/MMC1410001/cafe-ordering-flutter-app): Cross platform mobile voice assistant app for a coffee store, built on a realtime voice agent framework.
- [contact-center-voice-ai](https://github.com/MMC1410001/contact-center-voice-ai): Web dashboard for a contact centre voice AI product with call views and configuration screens.
- [fintech-flutter-app-poc](https://github.com/MMC1410001/fintech-flutter-app-poc): Proof of concept mobile app that lets finance customers talk to a voice assistant, for iOS, Android and web.
- [hr-feedback-portal](https://github.com/MMC1410001/hr-feedback-portal): Web portal where employees of a healthcare company give feedback to HR, with a login and admin views.
- [tyre-dealer-flutter-app](https://github.com/MMC1410001/tyre-dealer-flutter-app): Mobile voice assistant app for tyre dealers on iOS, Android and web.
- [document-verification-ui](https://github.com/MMC1410001/document-verification-ui): Streamlit proof of concept to upload a VAT certificate and see AI extracted fields checked against reference data.
- [document-verification-web](https://github.com/MMC1410001/document-verification-web): Small Streamlit page to upload documents to a verification backend and view the result.
- [voice-ai-nextjs-app](https://github.com/MMC1410001/voice-ai-nextjs-app): Base web layer with simple APIs for a voice AI engine, with Docker and production settings.

**LLM apps and RAG**

- [dealer-insights-streamlit](https://github.com/MMC1410001/dealer-insights-streamlit): Streamlit app that creates action nudges for dealers from rules and an optional LLM, and tracks how each nudge performs.
- [pharma-lab-automation](https://github.com/MMC1410001/pharma-lab-automation): Multi step LangGraph system that turns pharma meeting transcripts into summaries, action items and minutes.
- [will-drafting-ai](https://github.com/MMC1410001/will-drafting-ai): AI estate planning site where users draft a will with a caring AI guide, with email checks, lead tracking and consultations.
- [llm-chat-web-ui](https://github.com/MMC1410001/llm-chat-web-ui): Self hosted chat interface for local and cloud language models, with knowledge bases, tools, channels and Kubernetes charts.
- [pharma-knowledge-chat](https://github.com/MMC1410001/pharma-knowledge-chat): Chat API that answers pharma product questions from documents stored in a vector database, with history in MongoDB.
- [prfaq-generator-draft](https://github.com/MMC1410001/prfaq-generator-draft): Streamlit tool where a team of AI agents drafts a press release and FAQ from an idea using a vector store.
- [audit-assistant-ai](https://github.com/MMC1410001/audit-assistant-ai): Streamlit app where a pharma audit team answers a question set and gets an AI written assessment report as PDF.
- [data-science-ai-experiments](https://github.com/MMC1410001/data-science-ai-experiments): Notebooks trying multi agent retrieval augmented generation with several LLM providers and a local vector store.
- [document-insight-extractor](https://github.com/MMC1410001/document-insight-extractor): Streamlit and API tool that reads uploaded PDFs, stores chunks in a vector database and answers questions about them.
- [pharma-brand-analysis](https://github.com/MMC1410001/pharma-brand-analysis): Streamlit tool that records a sales rep's audio about a brand, transcribes it and scores doctor concerns and competition.
- [pharma-rep-assessment](https://github.com/MMC1410001/pharma-rep-assessment): Streamlit app where a pharma sales rep answers field questions and gets an AI written assessment.
- [qa-voice-agent-poc](https://github.com/MMC1410001/qa-voice-agent-poc): Streamlit proof of concept that reviews certificate of analysis sheets with Gemini and exports results to Excel.

**Tools and automation**

- [excel-report-automation](https://github.com/MMC1410001/excel-report-automation): Streamlit tool that merges daily SAP exports from cloud storage into monthly Excel reports, with versioning and a daily sync.
- [claude-code-utilities](https://github.com/MMC1410001/claude-code-utilities): Personal toolkit for Claude Code with Markdown to Word conversion, PNG shrinking, Postman sync and document skills.
- [ark-agent-toolkit](https://github.com/MMC1410001/ark-agent-toolkit): Small scripts that push stock updates to an ERP exchange API and scrape web pages with a headless browser.
- [mongodb-replicaset-setup](https://github.com/MMC1410001/mongodb-replicaset-setup): Docker setup and init scripts that start a secured MongoDB replica set with a keyfile.

</details>
<!-- client-work:end -->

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
