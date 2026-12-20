# B2B Lead-Generation & CSR Outreach Agentic Pipeline

An autonomous B2B and CSR lead-generation pipeline powered by **LangGraph**, **Google Gemini**, **Serper.dev**, **Pydantic (v2)**, **SQLAlchemy**, **FastAPI**, **Google Sheets API**, and **Gmail API**.

The agent automates end-to-end prospecting: discovering companies matching niche, location, and revenue filters; identifying executive contacts (`CEO > MD > CHRO`); hunting and verifying business emails; drafting personalized NGO CSR partnership outreach emails; syncing drafts to Gmail; and persisting leads to PostgreSQL/SQLite and Google Sheets (or local CSV).

---

## 🛠️ Tech Stack & Key Capabilities

- **LangGraph**: Orchestrates the multi-step `StateGraph` (`LeadState`) with `operator.add` reducers, `MemorySaver` checkpointing, and conditional routing (`should_draft`).
- **Google Gemini (`langchain-google-genai`)**: Performs structured Pydantic extraction (`CompanyList`, `ContactList`, `EmailDraft`) and personalized outreach copywriting.
- **Serper.dev API**: Google Search API used for company discovery, revenue research, LinkedIn executive discovery, and email hunting/pattern verification.
- **SQLAlchemy Database Layer**: Supports **PostgreSQL** (with Render internal `dpg-*` hostname auto-resolution and `psycopg`/`psycopg2` driver fallback) and local **SQLite** (`leads.db`) fallback, plus automatic column migrations.
- **Pydantic (v2)**: Strict schema validation across `Company`, `Contact`, and `EmailDraft` models.
- **Gmail API (OAuth2)**: Creates MIME drafts directly in the user's Gmail Drafts folder (`gmail.compose` scope).
- **Google Sheets API**: Appends lead rows to `Sheet1` (supports Service Account or OAuth2) with automatic fallback to `leads_log.csv`.
- **FastAPI & Web Console**: Interactive prospecting console (`PROSPECTING CONSOLE v2.5`) with live log polling, progress tracking, run history, email draft preview, and CSV download.

---

## 🔄 LangGraph Workflow

```text
[search_companies] ──▶ [get_contacts] ──▶ (should_draft?)
                                              ├── yes (verified email & enabled) ──▶ [draft_emails] ──▶ [create_gmail_drafts] ──▶ END
                                              └── no  ──▶ END
```

1. **`search_companies`**: Runs Serper web search (+ optional revenue search), parses structured `Company` records, and runs domain lookup fallback if missing.
2. **`get_contacts`**: Searches LinkedIn snippets for CEO, MD, and CHRO contacts per company, filters non-person names, sorts by role priority (`CEO > MD > CHRO > Other`), and hunts/verifies emails (including `first.last` / `first_last` pattern synthesis).
3. **`should_draft`**: Skips drafting if `draft_emails_enabled` is `false` or no contact has a verified email.
4. **`draft_emails`**: Generates **one** personalized CSR outreach email per company for the highest-priority contact with a verified email.
5. **`create_gmail_drafts`**: Syncs generated drafts to Gmail Drafts when `sync_gmail_drafts` is enabled.

---

## 📂 Project Architecture

```text
BD_Agent/
├── config.py              # Environment variable loading, validation & startup diagnostics
├── models.py              # Pydantic schemas (Company, Contact, EmailDraft)
├── database.py            # SQLAlchemy models (CampaignRun, LeadRow), Postgres/SQLite & migrations
├── graph.py               # LangGraph LeadState, nodes, conditional edge & MemorySaver checkpointer
├── main.py                # CLI runner with interactive & argument modes
├── web_server.py          # FastAPI app, REST APIs, concurrency guard & background workflow runner
├── run_web.py             # Uvicorn entrypoint with HOST/PORT config & browser auto-launch
├── services/
│   ├── gemini.py          # Company discovery, contact/email hunt & email drafting
│   ├── serper.py          # Serper.dev search wrapper & regex email extraction/de-obfuscation
│   ├── gmail.py           # Gmail OAuth2 service for creating outreach drafts
│   └── google_sheets.py   # Google Sheets API logger with local CSV (leads_log.csv) fallback
├── static/                # Web Console frontend (HTML5, CSS, Vanilla JS)
│   ├── index.html         # Prospecting Console UI
│   ├── style.css          # Dark/light theme styling & responsive layout
│   └── app.js             # Polling, run history sidebar, lead table & draft modal
├── Dockerfile             # Python 3.11-slim container image
├── docker-compose.yml     # Local Docker Compose setup
├── Procfile               # Process file for cloud deployment (web: python run_web.py)
├── requirements.txt       # Python dependencies
└── README.md              # Project documentation
```

---

## 🌟 Key Features

### 1. 🤝 NGO Outreach Email Drafting
- **Personalized Outreach**: Generates concise (<90 words) outreach emails in `formal`, `conversational`, or `bold` tones requesting a 10–15 minute introductory meeting.

### 2. 🎯 Precision Targeting & Filtering
- **Revenue Bounds**: Filter companies by `min_revenue` and `max_revenue` (using employee count as a proxy when revenue data is unavailable).
- **HQ Location Enforcement**: Targets companies headquartered in the specified location rather than branch offices.

### 3. 🔍 Executive Contact & Email Discovery
- **Role Prioritization**: Targets `CEO > MD > CHRO` and enforces one outreach draft per company.
- **Email Verification**: Extracts and de-obfuscates emails from search snippets, skips generic department inboxes (`info@`, `support@`, `sales@`, etc.), and verifies synthesized `first.last` / `first_last` patterns via live search.

### 4. 🗄️ Resilient Storage
- **PostgreSQL & SQLite**: Connects to `DATABASE_URL` (auto-resolving Render internal `dpg-*` hostnames across regions and falling back between `psycopg` and `psycopg2`) or falls back automatically to `sqlite:///leads.db`.

---

## ⚙️ Installation & Setup

### 1. Prerequisites
- Python 3.11+
- [Serper.dev API Key](https://serper.dev) (for Google Search)
- [Google Gemini API Key](https://aistudio.google.com/)

### 2. Virtual Environment Setup
```bash
# Clone the repository
git clone https://github.com/vedantkamtikar/BD_Agent.git
cd BD_Agent

# Create & activate a virtual environment
python -m venv bd_agent
# Windows:
.\bd_agent\Scripts\activate
# Linux/macOS:
source bd_agent/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Environment Configuration
Copy `.env.example` to `.env`:
```bash
# Windows
copy .env.example .env
# Linux/macOS
cp .env.example .env
```

Edit `.env` and configure your variables:
```env
# Required (unless MOCK_LLM=true)
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-1.5-flash
SERPER_API_KEY=your_serper_api_key_here

# Database (Defaults to sqlite:///leads.db if omitted)
DATABASE_URL=sqlite:///leads.db

# Google Sheets Logging (Optional - falls back to leads_log.csv)
GOOGLE_SHEET_ID=your_spreadsheet_id
GOOGLE_APPLICATION_CREDENTIALS=service_account.json

# Gmail OAuth2 Integration (Optional)
GMAIL_CLIENT_SECRETS_FILE=client_secrets.json
GMAIL_TOKEN_FILE=token.json

# LangSmith Tracing (Optional)
LANGCHAIN_TRACING_V2=false
LANGCHAIN_API_KEY=
LANGCHAIN_PROJECT=b2b-lead-generation-agent

# Simulation Mode (Set to true to test without Gemini/Serper/Gmail API calls)
MOCK_LLM=false
```

---

## 🚀 Running the Application

### 1. Web Console (Recommended)
```bash
python run_web.py
```
Open `http://localhost:8000` (auto-launched locally unless `NO_BROWSER=true` or `RENDER` is set).

### 2. Command-Line Interface (CLI)
- **Interactive Mode**:
  ```bash
  python main.py
  ```
- **Automated / Argument Mode**:
  ```bash
  python main.py --niche "Renewable Energy" --location "Mumbai" --limit 5
  ```
  *(Note: CLI defaults `--location` to `"United States"` and `--limit` to `3`; the Web Console defaults `location` to `"India"`.)*

### 3. Docker
```bash
docker compose up --build
```

---

## 🔌 Web API Endpoints

- `GET /` — Serves the Prospecting Console frontend ([static/index.html](static/index.html)).
- `GET /health` — Health check returning `{"status": "ok", "timestamp": ...}`.
- `POST /api/run` — Starts a background lead-gen campaign (`409 Conflict` if another run is active and <10 minutes old).
- `GET /api/status/{thread_id}` — Returns run status, logs, progress percentage/detail, and `lead_rows`.
- `GET /api/runs` — Lists the 50 most recent `CampaignRun` records.
- `GET /api/leads` — Returns leads from the most recently completed run.
- `GET /api/download` — Downloads `leads_log.csv`.

---

## ☁️ Deployment on Render

1. **Create a Web Service**:
   - Connect your GitHub repository.
   - **Environment**: `Python`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `python run_web.py`
2. **Set Environment Variables**:
   - `GEMINI_API_KEY` and `SERPER_API_KEY`
   - `DATABASE_URL` (use the **External Database URL** from your Render Postgres dashboard if services are in different regions)
   - `PORT` = `10000`
   - *(Optional)* Mount `token.json` as a Secret File for headless Gmail Draft sync.
