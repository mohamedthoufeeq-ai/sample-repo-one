# RCSA Studio: backend developer onboarding

Dec 24, 2026 · @Mohamed Thoufeeq

RCSA Studio helps a bank team describe its work, list what could go wrong, and show which safeguards are in place. The POC does the first half of that job. Reviews, sign-offs, triggers and versions are still to be built, and most of that is backend work.

This guide is based on BRD draft v1.0 (Dec 14, 2026) and the POC code, which was run end to end on Linux with a stand-in LLM.

## 1. What RCSA is and what this project does

### RCSA in plain terms

RCSA stands for **Risk and Control Self-Assessment**. A business team examines its own work and answers four questions: what do we do, what could go wrong, what stops it, and how much risk is left?

Take a team that pays customer refunds:

| Term | Plain meaning | Refund example |
| --- | --- | --- |
| Process | A piece of work with a goal | Pay a customer refund |
| Step | One action in the process | Agent enters the refund amount |
| Risk (the BRD says “sub-risk event”) | Something that could go wrong at a step | A refund goes to the wrong account |
| Impact and likelihood | How bad it would be, and how probable. Each is Low, Medium or High | High impact, Medium likelihood |
| Inherent risk | The risk level before any safeguard | High |
| Control | A safeguard that prevents or catches the problem | A manager approves refunds over $100 |
| Control effectiveness | How well the safeguard works | Effective |
| Residual risk | The risk level left after safeguards | Low |
| Deficiency (or issue) | A known fault in a control | Approvals were skipped in March |

The chain to remember is **inherent risk − control effectiveness = residual risk**.

### What CIBC wants

Today, CIBC does one RCSA per business unit inside **eGRC**, its existing system for risk and control records. Those RCSAs are not tied to process steps, so nobody can see where a risk sits. RCSA Studio fixes this in four moves:

1. Draw each process as steps, with AI reading existing documents.
2. Tag each step with risks, controls and deficiencies that come from eGRC.
3. Combine all the tags into one draft RCSA with calculated ratings.
4. Send it through review, executive sign-off and monitoring, and keep every version.

eGRC stays the master for risks, controls and issues. RCSA Studio only reads them. It writes back one thing: the finished, signed-off RCSA. The pilot must be ready by April 30, 2027.

*Diagram: The POC covers the first two of five lifecycle stages (RCSA lifecycle in the BRD, and what the POC covers)*

+ 1 Scope · Assessor · Not Started, then · In-Progress (has backend code in the POC)
+ 2 Assess · Assessor · In-Progress (has backend code in the POC)
+ 3 2LOD review · Risk reviewers · Assessment · Completed (no backend yet)
+ 4 Exec sign-off · Executive · Assessment · Completed (no backend yet)
+ 5 Monitor · Program Team · Assessment · Reviewed (no backend yet)
+ Version: Draft, assessors edit
+ Locked, changes only via challenges
+ Live
+ 1 Scope → 2 Assess
+ 2 Assess → 3 2LOD review
+ 3 2LOD review → 4 Exec sign-off
+ 4 Exec sign-off → 5 Monitor
+ 5 Monitor → 2 Assess: a material trigger opens a new version

Stage and status are two separate fields (BR-04). After executive sign-off the RCSA is already in Monitor, but its status stays Assessment Completed until the Program Team confirms.

### Who uses it

| Person in the BRD | What they do | Role in the POC |
| --- | --- | --- |
| Assessor | Works in the business (“1B”, first line). Builds the RCSA | Assessor |
| GORM PM | Portfolio manager in Global Operational Risk Management. Independent reviewer (“2LOD”, second line of defence) of the whole RCSA | GORM PM exists, with no review features |
| Control group | 2LOD specialists who review one risk category, such as Data | None |
| Business Executive | Senior leader who signs off | Executive: a read-only list of RCSAs |
| RCSA Program Team | Sets up RCSAs, manages access, confirms sign-offs. Must never edit content (BR-20) | Administrator, who **can** edit content |
| GORM VP | Decides disputes between assessor and reviewer | None |

### What the POC covers today

| BRD module | State | What exists and what is missing |
| --- | --- | --- |
| 8.1 Add an RCSA | Partial | Name, organization, assessor, reviewer, due date. No reason, no backup assessor. IDs look like ASSMT-000001, not RM-014 |
| 8.2–8.3 RCSA Universe (list of all RCSAs) | Partial | List, search, filters, edit, delete. No pause, extension reason or export |
| 8.4 Users and access | Partial | Add, change, deactivate, remove. A person can hold several roles; the BRD allows one |
| 8.5 Assessor Dashboard | Working | My RCSAs, to-do list, recent activity |
| 8.6–8.7 Processes and capture | Partial | AI drafts a process map from files; full editing; Excel in and out. No taxonomy browser, no explicit Confirm action |
| 8.8–8.9 Tagging and Control Library | Partial | Risks, controls and deficiencies from eGRC data. No “other mitigation” tag |
| 8.10 RCSA AI Builder | Partial | Draft lines, ratings, override, AI descriptions. No accept or reject per line |
| 8.11 RCSA Assist (chatbot) | Partial | Works inside an open RCSA, not on every page |
| 8.12 Review & sign-off | Screen only | Static page, no API |
| 8.13, 8.25–8.27 Challenges and 2LOD review | Not built | Nothing yet |
| 8.14 Triggers | Screen only | Static page, no API |
| 8.15 Executive Summary | Screen only | Static page, no API |
| 8.16–8.17, 8.28 Executive, confirmation and VP views | Not built | Nothing yet |
| 8.19–8.20 Versions, change log, reports | Not built | A request audit log exists, but no versions |
| 8.21 Several people editing | Not built | The last save wins silently |
| 8.22 Notifications | Partial | Admins write in-app messages by hand. No automatic events, no email |

Modules 8.18, 8.23 and 8.24 are post-pilot.

### Words that mean something else in the code

These will confuse you when you compare the BRD with the database.

| In the code | What it really is |
| --- | --- |
| `reviewer_user_name` | A person from the Business Executive list, not a 2LOD reviewer |
| `open_triggers` | Unprotected risks plus open deficiencies. It is not the BRD’s trigger (an event with a 30-day clock) |
| `residual_risks` on the summary tile | A count of Medium or High risks on steps with no control. It is not the residual rating |
| Status `Completed` | Set by hand by an administrator. It is not the BRD’s Assessment Completed |
| Process `Confirmed` | Calculated: every tagged risk has a rating. In the BRD, a person confirms |

### What to read in the BRD

Read sections 5.3 (permissions), 6 (lifecycle), 9 (business rules), 10 (data), 11 (integrations) and 12 (non-functional). Then open the section 8 module you are working on. You can skip sections 2 and 3 and appendices A and B for now.

## 2. Technology stack and architecture

The POC is small: a plain JavaScript front end, one Python API, one SQLite file and one outside LLM service.

*Diagram: One Python process holds all the logic, one SQLite file holds all the data (RCSA Studio POC architecture)*

+ Browser · Plain JavaScript pages, no React or Angular
+ Vite on Node, port 5173 · Serves the pages and passes every /api call to Python
+ FastAPI on uvicorn, port 5000 (your area)
  + Request guard · Local-only check, CSRF token, sign-in, size limit, audit entry
  + Routes · 79 endpoints in 11 files; each checks its input and calls below
  + Domain · Rating and to-do rules, no SQL
  + Data layer · Workspace class, hand-written SQL
  + Services · LLM calls, jobs, reading files
+ LLM provider · Any OpenAI-style API, chosen in .env
+ SQLite file in data/ · App tables plus copies of ten eGRC views
+ SQL Server at CIBC · eGRC views, read-only. · Not needed on your laptop
+ Browser → Vite on Node, port 5173
+ Vite on Node, port 5173 → FastAPI on uvicorn, port 5000 (your area): /api calls
+ Request guard → Routes
+ Routes → Domain
+ Routes → Data layer
+ Routes → Services
+ Services → LLM provider
+ Data layer → SQLite file in data/
+ SQL Server at CIBC → SQLite file in data/: copy on Refresh

### Components

| Part | Technology | What it is responsible for |
| --- | --- | --- |
| Frontend | Plain JavaScript, HTML and CSS in `frontend/` | All screens. `app.js` is the main file |
| Web server | Vite 7 on Node.js | Serves the pages and forwards `/api` to Python |
| Backend | Python 3.10+, FastAPI, uvicorn | Every rule, permission check, database write and AI call |
| Database | SQLite, one file: `data/rcsa_workspace.sqlite3` | All app data, plus local copies of the eGRC data |
| eGRC source | SQL Server through `pyodbc` and SQLAlchemy | Read-only import of ten views. SQLAlchemy is used only here, not as an ORM |
| LLM | Any service with an OpenAI-style `/chat/completions` endpoint | Drafts maps, groups controls, writes descriptions, answers chat |
| LLM client | Python’s built-in `urllib` | Sends the requests. There is no OpenAI SDK, LangChain or agent framework |
| Token counting | `tiktoken`, with its data file in `vendor/` | Keeps each request inside the size limits |
| File reading | `pypdf`, `pypdfium2`, `python-docx`, `openpyxl`, `Pillow` | Turns uploads into text or images |
| Packages | `uv` for Python, `npm` for Node | Install pinned versions |
| Tests | `pytest` and Node’s test runner | Checks for the backend and for the main form |

The POC has no vector database, embeddings, message queue, cache server, Docker file or single sign-on. RCSA Assist finds records with SQL keyword search, not RAG.

### Where the backend code lives

| Folder or file | What to look for |
| --- | --- |
| `app.py` | Entry point. Commands: `serve`, `sync-all`, `backup`, `restore`, `mask-data` |
| `rcsa/api/factory.py` | Builds the app and connects everything |
| `rcsa/api/middleware.py` | The request guard that runs around every call |
| `rcsa/api/routes/` | One file per area. Request bodies are checked by hand, not with Pydantic |
| `rcsa/db/workspace.py` and `rcsa/db/stores/` | One `Workspace` class, split across several files. All SQL is here |
| `rcsa/db/schema.py` | Table definitions. Add new columns in `ADDED_COLUMNS` |
| `rcsa/domain/` | Pure rules: `builder.py` (ratings), `progress.py`, `todos.py`, `status_rules.py`, `drift.py` |
| `rcsa/services/process_maps/service.py` | Every LLM call, plus the background jobs |
| `rcsa/services/rcsa_import/` | Reads a finished RCSA workbook from Excel |
| `rcsa/services/audit.py` | The audit log |
| `prompts/*.txt` | All LLM prompts. Restart the app after you edit one |

### Main database tables

| Tables | What they hold |
| --- | --- |
| `rcsa_assessments`, `rcsa_assessment_extra_assessors` | One row per RCSA, and its additional assessors |
| `rcsa_generated_processes`, `rcsa_assessment_processes` | Each process map, stored as **one JSON document** in `map_json`, and its link to the RCSA |
| `rcsa_builder_text`, `rcsa_builder_override` | AI descriptions, and the assessor’s rating overrides |
| `rcsa_chat_sessions`, `rcsa_chat_messages`, `rcsa_chat_attachments` | RCSA Assist conversations |
| `rcsa_app_users`, `rcsa_app_user_roles` | Who can sign in, and as what |
| `rcsa_comments`, `rcsa_mentions`, `rcsa_notifications` and related | Comments, tagged people, messages |
| `rcsa_audit_log`, `rcsa_llm_events` | User activity, and measurements of each LLM call |
| `rcsa_snapshots`, `v_RCSA_Tool_eGRC_*`, `v_Staging_eGRC_*` | When each eGRC view was copied, and the copies |

Steps, risk tags and ratings have no tables of their own. They all sit inside `map_json`. Versions, challenges and per-line sign-offs will probably need proper tables, so raise this design question early.

## 3. Run it on your machine

You need Node.js, `uv` and an LLM key. You do not need SQL Server, because the package already contains a masked database.

### Two things to know first

- **Plain `npm start` fails outside CIBC’s network.** Both lock files (the lists of exact package versions) point to a private server, `artifactory.devops.com`. Step 3 below fixes your local copy.
- **Do not delete `data/rcsa_workspace.sqlite3`.** It holds the eGRC copies. With an empty database the RCSA Universe returns an error until someone imports from SQL Server.

### Step 1: install the tools

You need Node.js 20.19+ or 22.12+, and `uv`. `uv` downloads Python for you if it is missing.

Windows (PowerShell):

```powershell
winget install OpenJS.NodeJS.LTS
winget install astral-sh.uv
```

macOS or Linux (install Node.js from nodejs.org first):

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Open a new terminal and check both:

```bash
node -v
uv --version
```

### Step 2: unpack the code

Windows:

```powershell
Expand-Archive .\offshore_package.zip -DestinationPath .\rcsa-studio
cd rcsa-studio
```

macOS or Linux:

```bash
unzip offshore_package.zip -d rcsa-studio
cd rcsa-studio
```

### Step 3: point the lock files to the public registries

Skip this step if your machine can reach the private server. The command is one line and is written to work in PowerShell and bash:

```bash
node -e "const fs=require('fs');const a='https://artifactory.devops.com/artifactory/api/';const fix=(f,r)=>{let t=fs.readFileSync(f,'utf8');for(const [x,y] of r)t=t.split(x).join(y);fs.writeFileSync(f,t);console.log(f,'leftover:',t.split('artifactory').length-1)};fix('package-lock.json',[[a+'npm/remote-npm-public/','https://registry.npmjs.org/']]);fix('uv.lock',[[a+'pypi/remote-pypi-public/packages/packages/','https://files.pythonhosted.org/packages/'],[a+'pypi/remote-pypi-public/simple','https://pypi.org/simple']])"
```

It should print `leftover: 0` twice. Versions and checksums stay the same. Do not commit these two files.

### Step 4: create your settings file

```bash
cp .env.example .env
```

Open `.env` and fill in the three `CHANGE ME` values, using the LLM section below. The app also starts without them, but the AI features return an error.

### Step 5: start

```bash
npm start
```

The first start installs everything. Then open `http://127.0.0.1:5173`. If a port is busy, the app picks the next free one and prints it. Press Ctrl+C to stop.

### Step 6: sign in

There is no password. Type one of these emails:

| Email | Roles |
| --- | --- |
| `admin.admin@test.com` | Administrator, Assessor |
| `user.72dd07df4d6bdb4424c8c980@example.invalid` | All four roles |

To test a single role, add a person in **User Management**. Search for `user` to list the masked people.

### Step 7: check the LLM connection

This uses the app’s own client, so it tests exactly what the app will do:

```bash
uv run python -c "from rcsa.services.process_maps.service import ProcessMapService as S; s=S(); print(s.model, s.request_json('Reply with one JSON object that has the key ok set to true.', 'ping'))"
```

Expect your model name followed by `{'ok': True}`.

### Step 8: walk through the app once

1. As Administrator, use **Create RCSA**, then open the new RCSA from **RCSA Universe**.
2. Choose **Add process**, upload a short made-up procedure as `.txt`, and select **Build process map**.
3. Review the draft map and save it.
4. Open the process, select a step, link a risk and a control, and rate the risk.
5. Select **Build RCSA** and look at the calculated ratings.

Names in the shipped data are masked (`Masked 11366f…`), so searching for words like “fraud” finds nothing. Search by ID instead, for example `CTRL-00000064` or `RISK-00000109`.

### Useful commands

| Command | What it does |
| --- | --- |
| `uv run pytest` | Backend tests. Today 183 pass and 1 fails: `test_assigned_assessments_are_scoped…` was not updated for the new `built` field |
| `node --test tests/test_create_rcsa_form.mjs` | Frontend tests. All 27 pass |
| `uv run python app.py backup` | Copies the database to `data/backups/`. Run it before you experiment |
| `uv run python app.py restore <file> --force` | Puts a backup back. Stop the app first |
| `uv run python app.py mask-data` | Permanently masks the local data. Only needed if you load real data |

### Settings: LLM

Restart the app after any change to `.env`.

| Variable | What it controls | Allowed values (default) |
| --- | --- | --- |
| `OPENAI_BASE_URL` | Address of the LLM service. The app adds `/chat/completions` to it | Any `http(s)` address without a key inside it. Required |
| `OPENAI_API_KEY` | Your secret key | From the provider. Required, even if the provider ignores it |
| `MODEL_VERSION` | Model name to request | The provider’s exact model ID. Required |
| `MAX_TOKENS` | Longest answer the model may give | 512–32000 (2000). Use 8000 for models that “think” before answering |
| `TEMPERATURE` | Randomness of answers | 0–2 (0). Keep 0 for repeatable maps |
| `REQUEST_TIMEOUT_SECONDS` | How long to wait for one answer | 1–600 (120) |
| `MAX_CONCURRENT_REQUESTS` | LLM calls at the same time | 1–10 (5). Use 1 or 2 on free tiers |
| `MAP_INPUT_TOKEN_BUDGET` | Largest process-map request | 5000–64000 (12000). Below about 6,700 the app refuses, because the instructions alone need that room |
| `IMPORT_INPUT_TOKEN_BUDGET` | Largest “Existing RCSA” import request | 8000–120000 (40000) |
| `IMPORT_MAX_TOKENS` | Longest answer for that import | 2000–32000 (8000) |
| `CHAT_SESSION_TOKEN_LIMIT` | Size of one chat session before it closes | 1000–64000 (8000) |
| `TIKTOKEN_CACHE_DIR` | Folder of the token-counting data | Leave unset; the file ships in `vendor/` |

`TASK_C_BATCH_SIZE` appears in `.env.example`, but no code reads it. A token is a piece of text of about four characters. LLM limits and prices are counted in tokens.

### Settings: eGRC import from SQL Server

Ignore these until you need fresh data. The values come from the CIBC DA/AI team.

| Variable | What it controls | Default |
| --- | --- | --- |
| `CONN_DLAKE` | ODBC connection string to SQL Server | Read from the config file below |
| `RCSA_CONFIG_PATH` | JSON file that contains `CONN_DLAKE` | `C:\JLab\GORM-ORI\Config\config_data.json` |
| `RCSA_ODBC_DRIVER` | Name of the installed database driver | `ODBC Driver 17 for SQL Server` |
| `RCSA_SQL_SCHEMA` | Schema that holds the views | `dbo` |

### Settings: ports and hosting

| Variable | What it controls | Default |
| --- | --- | --- |
| `RCSA_PORT` | Python API port | First free from 5000 |
| `RCSA_FRONTEND_PORT` | Web port | First free from 5173 |
| `RCSA_HOST` | Network address the web server listens on. **Set it to `127.0.0.1`** on your laptop, because sign-in has no password | All networks |
| `RCSA_ALLOWED_HOSTS` | Extra host names users may type, separated by commas | This machine’s name |
| `RCSA_SECURE_COOKIES` | `1` sends the sign-in cookie over HTTPS only. Set it in the terminal; the app ignores it in `.env` | Off |
| `RCSA_PYTHON` | Path to a different Python | `.venv` in the project |

### Free LLM access

**Get approval before you use any outside service.** BRD rule NFR-04 says no RCSA data may leave CIBC’s environment. This applies even with made-up uploads:

- Every process-map and import request contains CIBC’s process taxonomy (`templates/methodology/md/process-taxonomy.md`).
- Every RCSA Assist message contains RCSA text and matching eGRC records.

Ask your lead whether the project has an approved LLM endpoint for offshore developers. If it does, use that one. Otherwise there are two free routes.

| Option | Cost and limits | Where your data goes | Fits this app |
| --- | --- | --- | --- |
| **Ollama** (runs on your laptop) | Free, no limits. Needs a capable machine | Stays on your laptop | Yes, but slower |
| **Google Gemini** free tier | Free. Google shows your limits only in AI Studio | Google uses free-tier content to improve its products | Yes, including images |
| OpenRouter `:free` models | [20 requests a minute, 50 a day](https://openrouter.ai/collections/free-models) | Depends on the model’s provider | Possible, but the daily limit is small |
| Groq free plan | [10 requests a minute, 100 a day, 8,000 tokens a minute](https://console.groq.com/docs/rate-limits) | Groq | No, not without a code change |

Groq fails for two reasons. Its network [rejects Python’s `urllib` with error 1010](https://community.groq.com/t/cloudflare-blocking-urllib-request-without-user-agent/860) unless the request sets a `User-Agent`, and this app does not set one. Also, one map request starts at about 4,200 tokens of instructions, so a few calls use up the minute.

Limits were checked on Dec 24, 2026 and change often. The Ollama and Gemini settings below follow each provider’s documentation. They were not tested with a live key, so run Step 7 first.

#### Option A: Ollama, the safest choice

1. Install it from [ollama.com/download](https://ollama.com/download).
2. Create a file named `Modelfile` with these two lines. The second line gives the model enough room for this app’s long prompts.

```text
FROM qwen3-vl:8b-instruct
PARAMETER num_ctx 16384
```

3. Build your local model. The download is about 6 GB; on a small machine use `qwen3-vl:4b-instruct`.

```bash
ollama create rcsa-local -f Modelfile
```

4. Set these values in `.env`:

```text
OPENAI_BASE_URL=http://localhost:11434/v1
OPENAI_API_KEY=ollama
MODEL_VERSION=rcsa-local
MAX_TOKENS=4000
MAX_CONCURRENT_REQUESTS=1
REQUEST_TIMEOUT_SECONDS=600
```

Ollama supports [JSON mode, base64 images and `max_completion_tokens`](https://docs.ollama.com/api/openai-compatibility), which are the features this app uses. A large “Existing RCSA” import will not fit in this model’s 16,384-token window.

#### Option B: Google Gemini free tier

1. Sign in at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) with a Google account and create a key.
2. Check your limits at [aistudio.google.com/rate-limit](https://aistudio.google.com/rate-limit).
3. Set these values in `.env`:

```text
OPENAI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai
OPENAI_API_KEY=<your key>
MODEL_VERSION=gemini-3.5-flash-lite
MAX_TOKENS=8000
MAX_CONCURRENT_REQUESTS=2
```

Use Flash-Lite, not Flash. Developers [report about 500 free requests a day on Flash-Lite and 20 on Flash](https://www.aifreeapi.com/en/posts/google-gemini-api-free-tier). `MAX_TOKENS` is higher because Gemini 3 models [cannot switch off thinking](https://ai.google.dev/gemini-api/docs/openai), and thinking uses the same allowance. Google’s [pricing page](https://aistudio.google.com/docs/pricing) confirms that free-tier content is used to improve its products.

To keep the taxonomy out of the requests, save a copy of the original file and replace its content with this dummy. Restore the original before you commit.

```text
# Process Taxonomy (dummy for local use)

## 4.0 Process Taxonomy

A business process is a set of coordinated tasks that reach one goal.

### 4.1 Customer Service

Helping customers after a sale.

#### 4.1.1 Refunds

Returning money to customers.

| Level 3 process | Definition |
| --- | --- |
| Refund Handling | Receiving, approving and paying refunds. |
```

This protects process maps only. RCSA Assist still sends masked eGRC records, so avoid it on an outside service.

### If something goes wrong

| What you see | Cause and fix |
| --- | --- |
| `403` or a timeout from `artifactory.devops.com` | Step 3 was skipped |
| “Configure a valid OPENAI\_BASE\_URL” | `.env` still has `CHANGE ME`. Edit it and restart |
| “The LLM rate or quota limit was reached” | Free-tier limit. Set `MAX_CONCURRENT_REQUESTS=1` and wait. The app does not retry by itself |
| “The model output token limit was exceeded” | Raise `MAX_TOKENS` |
| “The LLM request failed (HTTP 403)” | Wrong key, or the provider blocks `urllib` (see Groq above) |
| “Refresh User Entitlements from SQL…” | The database is empty. Copy `data/rcsa_workspace.sqlite3` from the zip again |

## 4. Backend flows and API

The API has 79 endpoints. The ones below carry the business logic; the rest are lookups and admin lists. In the tables, `{A}` is short for `/api/rcsa/assessments/{assessment_id}`. The code says “assessment” where the BRD says “RCSA”.

### What happens on every request

**Words first**

- **Endpoint:** one URL plus a method, such as `GET /api/session`, that the backend answers.
- **Session cookie:** a signed value in the browser that says who is signed in.
- **CSRF token:** a secret the page must send with every write, so another website cannot act for the user.
- **Audit log:** a permanent record of who did what.

`rcsa/api/middleware.py` runs these steps around every endpoint:

1. Reject the call unless it comes from this machine. Vite is on the same machine, so it passes.
2. For POST, PUT and DELETE, check the `X-CSRF-Token` header.
3. Read the user’s roles from the database again, so an access change applies at once.
4. Reject the call if nobody is signed in, or if the body is too large.
5. Run the endpoint.
6. Write one row to `rcsa_audit_log`. Handlers add detail with `note(...)`.

The automatic API docs page (`/docs`) is turned off. To call the API from Python, save this as `try_api.py` and run it with `uv run python try_api.py` while the app is running:

```python
import requests

BASE = "http://127.0.0.1:5000"
http = requests.Session()
http.headers["X-CSRF-Token"] = http.get(f"{BASE}/api/session").json()["csrf_token"]
http.post(f"{BASE}/api/auth/login", json={"email": "admin.admin@test.com"})

print(http.get(f"{BASE}/api/rcsa/assessments").json()["summary"])
print(http.get(f"{BASE}/api/rcsa/assessments/ASSMT-000001/builder").json()["summary"])
```

### Flow 1: sign in and manage access

**Words first**

- **Role:** a named set of permissions, such as Assessor.
- **Single sign-on (SSO):** signing in with the company account. The BRD requires it; the POC does not have it.

| Endpoint | Behind the scenes | BRD goal |
| --- | --- | --- |
| `GET /api/session` | Creates the CSRF token | Supports safe writes (NFR-05) |
| `POST /api/auth/login` | Finds the email in the copied Users view, checks the account is enabled, loads its roles, stores the user in the cookie. Ten failures in 15 minutes block the address | Placeholder for SSO (NFR-02, INT-05) |
| `GET /api/admin/users` | Lists people with access, their roles and status | See users and access (US-ACC-01) |
| `POST`, `PUT`, `DELETE /api/admin/users…` | Adds, changes or removes a person in `rcsa_app_users` and `rcsa_app_user_roles`. Administrators only | Manage access (US-ACC-02 to 04) |

### Flow 2: create and assign an RCSA

**Words first**

- **Organizational Profile:** one unit of CIBC’s hierarchy, copied from eGRC. An RCSA belongs to at least one.
- **RCSA Universe:** the list of all RCSAs.
- **Transaction:** a group of database changes that all succeed or all fail.

| Endpoint | Behind the scenes | BRD goal |
| --- | --- | --- |
| `GET /api/rcsa/org-profiles`, `/assessors`, `/reviewers`, `/gorm-pm` | Fill the form’s drop-downs from the eGRC copies | Pick profile and people (US-ADD-01 to 04) |
| `POST /api/rcsa/assessments` | Takes the highest ID plus one and inserts the row in one transaction, so two people never get the same ID. Status starts as Not Started | Add an RCSA (US-ADD-02, 05, 06) |
| `GET /api/rcsa/assessments` | Searches, filters, sorts and pages, and counts totals for the tiles | RCSA Universe (US-UNI-01 to 03) |
| `PUT {A}` | Changes name, assessors, reviewer, due date and status. Saves before and after values to the audit log | Reassign, extend the due date (US-UNI-04, 05) |
| `DELETE {A}` | Deletes the RCSA and everything under it | None. The BRD says retire and keep the history (BR-19) |
| `GET {A}` | Returns the RCSA with its process tiles and counts. **It also writes:** the assessor’s first visit sets the status to In Progress | Start an RCSA (US-DSH-05), process tiles (US-PRC-02) |

### Flow 3: turn a document into a process map with AI

This is the most complex flow in the backend.

**Words first**

- **LLM:** a large language model, the AI service that reads and writes text.
- **Prompt:** the instructions sent to the LLM. **Token:** a piece of text of about four characters.
- **JSON mode:** a setting that makes the LLM answer with valid JSON.
- **Swimlane:** a row on the map for one team or person. The code calls it a `group`.
- **Job and polling:** slow work runs in the background, and the page asks “is it ready?” again and again.
- **Process taxonomy:** CIBC’s standard list of processes in three levels.

What happens after an upload:

1. The endpoint checks the files and starts a background job. It answers at once with a `job_id` (HTTP 202).
2. `documents.py` turns each file into text parts. Scanned pages and images are sent to the LLM as pictures.
3. The text is packed into chunks that fit `MAP_INPUT_TOKEN_BUDGET`. If there are more than 64 chunks, the LLM summarises them first.
4. The chunks go to the LLM in parallel. The prompt carries the taxonomy as a guide to what counts as one process.
5. `validate_map()` checks every answer: known lanes, valid connections, at most 120 steps. A made-up source reference is replaced with the chunk’s real one.
6. The partial maps are merged. The LLM joins different names for the same team.
7. The page polls until the status is `ready`. The user reviews the draft and saves it. **The map is not in the database until that save.**

Jobs live in memory for one hour and disappear when the app restarts. Only two run at a time for all users.

| Endpoint | Behind the scenes | BRD goal |
| --- | --- | --- |
| `POST {A}/process-maps/generate` | Starts the job for 1 to 5 files, each up to 10 MB. A finished RCSA workbook is detected and sent to Flow 4 | Bring in the process from any source (US-CAP-02) |
| `GET {A}/process-maps/jobs/{job_id}` | Returns status, progress text and the draft map | Build and confirm steps (US-CAP-03) |
| `PUT {A}/process-maps/jobs/{job_id}` | Saves edits to the draft in memory | Edit before saving (US-CAP-03) |
| `POST {A}/process-maps/jobs/{job_id}/save` | Inserts the map into `rcsa_generated_processes`. Calling it twice creates only one process | The user decides (BR-14) |

### Flow 4: add processes without drawing them

**Words first**

- **Control Library:** eGRC’s list of active controls.
- **Enterprise-wide risk:** a risk with no process steps, such as a building closure.
- **Grounding:** checking that everything the LLM mentions really exists in the data.

For an existing RCSA in Excel, Python reads the controls, issues and ratings. The LLM only decides which items belong to the same process. IDs that are not in the workbook are dropped. If the workbook already lists Process and Process Step columns, no LLM is used.

| Endpoint | Behind the scenes | BRD goal |
| --- | --- | --- |
| `POST {A}/process-maps/import-rcsa` | Starts the workbook job. Poll it with the same jobs endpoint as Flow 3 | Convert a prior RCSA (INT-04, US-PRC-05) |
| `POST {A}/process-maps/import-rcsa/jobs/{job_id}/save` | Creates one process per group | Same |
| `POST {A}/process-maps/control-library` | Creates a process with one hidden step that only holds tags | Risks with no steps (US-CTL-01, US-PRC-04) |
| `GET /api/rcsa/control-library/controls?q=` | Finds active controls by ID or name, with their risks and open issues | Add a control from eGRC (US-CTL-03, US-TAG-03) |

### Flow 5: edit a map and tag risks, controls and deficiencies

**Words first**

- **Tag (the code says `link`):** a pointer from a step to an eGRC risk, control or issue.
- **Status rules:** only Active risks, Active controls, and issues that are not Closed or Cancelled may be shown.

The page always sends the whole map, not just the change. This is the shape to learn first:

```json
{
  "name": "Handle refund request",
  "groups": [{"id": "g1", "name": "Agent"}],
  "steps": [{
    "id": "s1", "name": "Enter refund amount", "group_id": "g1",
    "source_refs": ["sop.txt"],
    "links": [
      {"type": "risk", "id": "RISK-00000109", "impact": "High", "likelihood": "Medium", "rating": "High"},
      {"type": "control", "id": "CTRL-00000064"}
    ]
  }],
  "connections": []
}
```

The server never trusts the page’s `rating`. It always recalculates it, then removes any link that breaks the status rules.

| Endpoint | Behind the scenes | BRD goal |
| --- | --- | --- |
| `GET {A}/process-maps/{process_id}` | Loads the map and applies the status rules again, so a control retired in eGRC disappears | Map and list views (US-CAP-04, 05) |
| `PUT {A}/process-maps/{process_id}` | Checks the whole map, recalculates inherent risk, overwrites `map_json` | Tag a step (US-TAG-01 to 04), inherent risk is calculated (BR-08) |
| `DELETE {A}/process-maps/{process_id}` | Deletes the process | Remove a process (US-PRC-05) |
| `POST /api/rcsa/process-maps/export`, `/import` | Converts a map to Excel and back. Saves nothing | Edit without drawing skills (US-CAP-04) |
| `GET /api/datasets/{slug}/records`, `/distinct` | Search the eGRC copies; fill the drop-downs | Choose category, then sub-risk (US-TAG-02) |
| `GET /api/rcsa/controls/{control_id}/open-issues` | Lists open issues raised on a control | Show deficiencies where they occur (US-TAG-04) |

### Flow 6: build the RCSA and rate it

**Words first**

- **RCSA line:** one risk, with every process it appears in, its controls and its ratings.
- **Override:** the assessor replaces a calculated rating and explains why.
- **Hash:** a short fingerprint of some data. If the data changes, so does the fingerprint.

Ratings come from plain Python in `rcsa/domain/builder.py` and `graph.py`. **The LLM never decides a rating.** Ratings are not stored; they are recalculated on every call. Only overrides and AI descriptions are saved.

| Rating | Rule in the POC |
| --- | --- |
| Inherent risk | Low = 1, Medium = 2, High = 3. Impact × likelihood: 1–2 is Low, 3–4 is Medium, 6–9 is High. If a risk is rated in several places, the highest wins |
| Control effectiveness | Average of the eGRC control ratings, High = 3 to Low = 1. From 2.5 it is Effective, from 1.5 Partially Effective, below that Ineffective |
| Residual risk | Effective lowers inherent risk by two levels, Partially Effective by one, anything else by none |

Example: High impact × Medium likelihood = 6, so inherent risk is **High**. One control rated High averages 3.0, so it is **Effective**. High minus two levels gives residual risk **Low**.

These rules are the POC’s assumptions. The BRD wants the Program Team to be able to change them without a code release (US-AIB-03, NFR-14).

| Endpoint | Behind the scenes | BRD goal |
| --- | --- | --- |
| `POST {A}/build` | Records when building started, which moves the stage bar to Assess | Stage tracking (BR-04) |
| `GET {A}/builder` | Reads every map, merges repeated risks into one line, looks up control ratings, calculates everything | One draft RCSA (US-AIB-01, BR-21), calculated ratings (US-AIB-03), what is behind a rating (US-AIB-05) |
| `POST {A}/builder/ai` | Starts a job. The LLM writes a short description and note for each risk, 12 at a time | Clearer descriptions (US-AIB-07), AI notes (US-AIB-04) |
| `GET {A}/builder/jobs/{job_id}` | Returns the job’s progress | Same |
| `PUT {A}/builder/lines/{risk_id}/override` | Needs a rationale. Keeps both values and marks the line for challenge | Keep or override (US-AIB-06, BR-10) |
| `DELETE {A}/builder/lines/{risk_id}/override` | Returns to the calculated value | Same |

Each AI description is saved with a hash of the facts it was written from. If a rating or rationale changes later, the old text is no longer shown.

### Flow 7: RCSA Assist, the chatbot

**Words first**

- **Context:** the background text sent to the LLM together with the question.
- **Proposal:** something the bot suggests. It changes nothing until a person accepts it.

For each question the backend does this:

1. Check the user may see this RCSA and the session still has room.
2. Read any attached files. Images are described by the LLM first.
3. Build the context: facts about this RCSA, then up to six risks, six controls and six issues found by keyword.
4. Send the prompt, the context, the earlier messages and the question to the LLM.
5. Look in the answer for a `<process_tile>` or `<process_links>` block. That is how the bot proposes a new process or new tags.
6. Check every proposed ID against the eGRC copies and drop any that does not exist.
7. Save the question and answer together.

| Endpoint | Behind the scenes | BRD goal |
| --- | --- | --- |
| `GET` and `POST {A}/chat/sessions` | List or start a conversation | Assistant where I work (US-AST-01) |
| `GET {A}/chat/sessions/{session_id}` | Returns the messages | Same |
| `POST {A}/chat/sessions/{session_id}/messages` | Runs the seven steps above. The request waits for the LLM; it is not a job | Answers and drafts (US-AST-01, 03) |
| `POST …/messages/{message_id}/create-tile` | Turns the proposed process into a real one, once | The user decides (US-AST-02, BR-14) |
| `POST …/messages/{message_id}/attach-links` | Adds the proposed tags. A control also brings its open issues | Suggested tags (US-TAG-05, US-AST-02) |

### Flow 8: eGRC data

**Words first**

- **View:** a read-only query in SQL Server that looks like a table.
- **Snapshot:** a full copy of a view, taken at one moment.

| Endpoint | Behind the scenes | BRD goal |
| --- | --- | --- |
| `GET /api/datasets` | Lists the ten datasets with row counts and last refresh time | Show how fresh the data is (INT-02) |
| `POST /api/datasets/{slug}/refresh` | Reads the whole view from SQL Server and replaces the local copy in one transaction. A failure keeps the old copy | eGRC feeds (INT-01) |
| `PUT /api/datasets/{slug}/records/{row_id}` | Edits the local copy only, with a version check that stops lost updates | None. The BRD treats eGRC data as read-only |

The POC refreshes when an administrator clicks a button. The BRD proposes daily feeds.

### Flow 9: dashboard, comments and monitoring

**Words first**

- **AI drift:** a slow change in how well the LLM performs, often after a new model or prompt.

| Endpoint | Behind the scenes | BRD goal |
| --- | --- | --- |
| `GET /api/rcsa/assigned-assessments` | The user’s RCSAs, with progress worked out from the maps | See only my RCSAs (US-DSH-01, 02) |
| `GET /api/rcsa/assessor-overview` | Runs the rules in `todos.py` live, plus recent audit entries | My to-do, recent activity (US-DSH-03, 04) |
| `GET {A}/tracking`, `POST {A}/tracking/comments` | Merges audit entries and comments into one timeline. Tagging a person with @ sends them in-app mail | Partly the change log (US-VER-04) |
| `GET` and `POST /api/notifications` | Shows messages; administrators write them by hand | Notifications (US-NTF-01), without automatic events |
| `GET /api/audit/logs`, `/export` | Searches or downloads the audit log | Audit trail (NFR-06) |
| `GET /api/admin/ai-drift` | Compares this month’s LLM calls with the last three months | Supports AI governance (NFR-03) |
| `POST /api/query` | Runs any SQL an administrator types, **including changes** | None. Remove it before the pilot |

## 5. Known gaps and questions to raise

The POC is a demo, not a base that is ready for production. These are the points that matter most for backend work.

### Problems in the current code

The first eight were confirmed by running the app. The rest come from reading the code.

| Problem | Why it matters |
| --- | --- |
| `GET /api/rcsa/assessments` has no role check. An Assessor can list every RCSA, not only their own | Breaks NFR-02 and section 5.3 |
| Two people editing one map: the last save silently wins | Breaks BR-12 and NFR-09 |
| Deleting the newest RCSA frees its ID, and the next RCSA gets it | Breaks BR-01 |
| AI risk descriptions are saved at once, with no accept step | Breaks BR-14 and US-AIB-08 |
| An administrator can clear the audit log, and can change data through Database Query | Breaks BR-25 and NFR-06 |
| Creating an RCSA with an empty name succeeds | US-ADD-02 needs required fields |
| “Existing RCSA” uploads over 8 MB fail, although the screen allows 10 MB | `body_limit()` in `middleware.py` has no entry for this endpoint |
| `RCSA_SECURE_COOKIES` in `.env` has no effect | The app reads it before it loads `.env` |
| Sign-in needs only an email address | SSO is required (NFR-02, INT-05) |
| One rate-limit error (HTTP 429) from the LLM fails the whole map job | There is no retry, except when summarising long documents |
| Jobs are held in memory, two at a time for all users | They are lost on restart and will not work with several servers |
| Rating rules are fixed in code | NFR-14 wants them configurable |

### Largest backend pieces still to build

The pilot scope needs these, roughly in order of dependency:

1. Stages, statuses and versions, with frozen snapshots (sections 6 and 8.19).
2. A field-level change log with before and after values (BR-25).
3. Permissions per role and per RCSA (section 5.3).
4. Submit, 2LOD review, challenges and escalation (8.12, 8.13, 8.25, 8.26).
5. Executive sign-off and sign-off confirmation (8.16, 8.17).
6. Triggers with the 30-day clock (8.14).
7. Executive Summary figures, reports and exports (8.15, 8.20).
8. Automatic notifications, email, SSO and scheduled eGRC feeds (8.22, section 11).

### Questions for the BRD owner

The BRD contradicts itself or leaves something open here. Ask before you design tables.

- [ ] When are control groups assigned? Workflow W1 says at setup. BR-27 and US-ADD-04 say at submission.
- [ ] How many Organizational Profiles can one RCSA have? W1 says one. BR-02 and US-ADD-01 say one or more.
- [ ] What are the challenge types? US-CHL-01 lists “request for evidence”, while US-REV-05 lists “observation”.
- [ ] What is the control effectiveness scale? US-AIB-06 includes Ineffective, but the glossary lists only Effective and Partially Effective.
- [ ] Is GORM VP an assignable role? The role list in US-ACC-02 leaves it out.
- [ ] What are the official rules for inherent risk, residual risk and the overall control environment? BR-09 says the last one is still to be defined.
- [ ] What format does the export to eGRC use (INT-03), and what is the interface to the existing RCSA AI Generator (INT-07)?

### Questions for your project lead

- [ ] Is there an approved LLM endpoint for offshore developers?
- [ ] Will the pilot extend this POC, or rebuild it on another stack? NFR-01 names Modif on Azure, and the POC uses a single SQLite file.
- [ ] Who supplies test data with readable, made-up names? Masked names make the AI features hard to judge.
