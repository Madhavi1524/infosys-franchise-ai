# Franchise AI (FranchiseOps AI)

**Infosys Internship 7.0 · Milestone 4**

An AI operations platform for a multi-outlet franchise business. It watches sales, inventory, staff, marketing, audits and customer feedback, runs scheduled agents that raise tickets and alerts, and gives every user an **AI Copilot** that answers questions in 35 languages from live data, a policy knowledge base and answers taught by the admin.

Milestone 4 packages the whole system into **one Docker image that starts with one command** and adapts its AI to the computer it runs on.

---

## Contents

1. [What Milestone 4 delivers](#1-what-milestone-4-delivers)
2. [Key features](#2-key-features)
3. [Architecture](#3-architecture)
4. [Tech stack and model parameters](#4-tech-stack-and-model-parameters)
5. [The agents](#5-the-agents)
6. [The AI Copilot: how an answer is produced](#6-the-ai-copilot-how-an-answer-is-produced)
7. [Docker: quick start](#7-docker-quick-start)
8. [Docker: the three AI modes](#8-docker-the-three-ai-modes)
9. [Configuration (.env)](#9-configuration-env)
10. [Adding 200+ unanswered questions](#10-adding-200-unanswered-questions)
11. [Tuning the Copilot](#11-tuning-the-copilot)
12. [Benchmarking the three modes](#12-benchmarking-the-three-modes)
13. [Roles and security](#13-roles-and-security)
14. [Project structure](#14-project-structure)
15. [API overview](#15-api-overview)
16. [Troubleshooting](#16-troubleshooting)
17. [Running in Google Colab](#17-running-in-google-colab)
18. [Team](#18-team)

---

## 1. What Milestone 4 delivers

| Task | What was done | Where |
|---|---|---|
| Dockerize the application | One image for the web app, database, knowledge base and AI models. Non-root user, pinned dependencies, healthcheck | `Dockerfile`, `requirements.txt`, `.dockerignore` |
| Run with Docker Compose | One service, two named volumes, optional GPU file, automatic AI mode selection | `docker-compose.yml`, `docker-compose.gpu.yml`, `entrypoint.sh`, `.env.example` |
| Add 200+ unanswered questions | Questions the Copilot could not answer are logged, then taught with answers through the admin screen or a CSV import | Admin → Teach Copilot, `/api/copilot/unanswered`, `/api/copilot/teach/import` |
| Tune the Copilot | Offline evaluation harness, spot checks, a scorecard suite and a mode benchmark | `copilot_eval.py`, `copilot_suite.py`, `spot_check.py`, `benchmark_modes.py`, `bench_offline.py` |
| 8-slide presentation | Tech stack, architecture, Docker modes, tuning results and demo | Submitted separately |

---

## 2. Key features

- **AI Copilot** that answers from live SQL data first, then taught answers and the knowledge base, and only then uses the language model to explain. Numbers never come from the model.
- **Multilingual:** NLLB-200 translates questions and answers in and out (35 languages including Hindi, Tamil, Telugu, Kannada, Malayalam and more).
- **Live agents** running in a separate worker process: outlet performance, inventory, staff attrition, marketing ROI, audits, customer sentiment, anomaly detection and a weekly digest.
- **Command Center** with live updates over Server-Sent Events (SSE), tickets, SLAs and an approval workflow.
- **Digital Twin** to simulate what-if scenarios and propose actions.
- **Reports:** print-ready PDFs and CSV exports, optionally e-mailed.
- **Data Feed Center:** upload files, drop files in an inbox folder or read from a URL. Data is validated, auto-mapped and upserted, then the agents re-run.
- **Knowledge base (RAG):** upload SOPs and policies. Hybrid retrieval with sources cited.
- **Notifications:** in-app, e-mail, Slack, Teams and SMS (when configured).
- **Governance:** data retention, PII inventory and masking, data-subject export and erase, audit log.
- **Time zone:** all dates and times use **India Standard Time (IST)**.

---

## 3. Architecture

```
 Browser (single-page app: ECharts, Leaflet, SSE live updates)
        │  HTTP / SSE
        ▼
 ┌──────────────────────────  Docker container  ─────────────────────────┐
 │  entrypoint.sh  → reads GPU / RAM → AI_MODE_RESOLVED (full|lite|off)  │
 │                                                                        │
 │  FastAPI + Uvicorn  (server.py, port 8000)                             │
 │    ├─ Auth, RBAC, rate limits, security headers (hardening.py)         │
 │    ├─ Copilot: taught → small talk → SQL → RAG → LLM                   │
 │    ├─ gpu.py: Qwen2.5 + NLLB-200 + embedder + reranker                 │
 │    └─ worker.py (separate process): simulator + agents                 │
 │                                                                        │
 │  SQLite (WAL) in /data      Hugging Face model cache in /hf_cache      │
 └────────────────────────────────────────────────────────────────────────┘
        volumes:  app_data → /data      hf_cache → /hf_cache
```

Design ideas:

- **Lightweight core, GPU only where it pays off.** Everything except the language model, translation and embeddings runs on the CPU.
- **Never crash.** If a model does not fit, the system steps down (FULL → LITE → OFF) and the Copilot keeps answering from SQL, the knowledge base and taught answers.
- **Server-driven UI.** Pages are Python functions that return JSON blocks, and the front end renders them and updates only what changed.

---

## 4. Tech stack and model parameters

| Layer | Technology |
|---|---|
| Backend | FastAPI, Uvicorn, JSON API, Server-Sent Events, separate worker process |
| Database | SQLite in WAL mode, one connection per thread, pandas and NumPy |
| Machine learning | scikit-learn: KMeans, Logistic Regression, Isolation Forest, TF-IDF. Prophet forecasting is optional |
| Copilot SQL engine | Whitelisted tables and columns, bound parameters, read-only, query shown to the user |
| RAG | BM25 + dense embeddings fused with Reciprocal Rank Fusion, then a cross-encoder reranker |
| Language and NLP | VADER sentiment, Qwen2.5 LLM, NLLB-200 translation, language detection |
| Front end | Single-page app, ECharts charts, Leaflet maps, live updates over SSE |
| Security | Role-based access (5 roles), signed HttpOnly JWT cookies, per-IP rate limits, security headers, audit log |
| Deploy | Docker image with three AI modes, Docker Compose, Colab T4 for demos |

### Models and parameters

Parameter counts are the published model sizes. Check them on Hugging Face before quoting them.

| Part | Model | Parameters | How it runs |
|---|---|---|---|
| Chat LLM, FULL | `Qwen/Qwen2.5-3B-Instruct` | about 3B | 16-bit (fp16) on GPU |
| Chat LLM, FULL on 22 GB+ GPU | `Qwen/Qwen2.5-7B-Instruct` | about 7B | 16-bit on GPU |
| Chat LLM, LITE on GPU | `Qwen/Qwen2.5-3B-Instruct` | about 3B | 4-bit NF4 (bitsandbytes), double quantization, fp16 compute |
| Chat LLM, LITE on CPU | `Qwen2.5-3B-Instruct` GGUF Q4_K_M | about 3B | llama-cpp-python, context 2048 |
| Fallback LLM | `Qwen/Qwen2.5-1.5B-Instruct` | about 1.5B | used when the 3B model cannot load |
| Translation | `facebook/nllb-200-distilled-600M` | about 600M | fp16 on GPU |
| Embeddings | `paraphrase-multilingual-MiniLM-L12-v2` | about 118M | GPU when available |
| Reranker | `cross-encoder/ms-marco-MiniLM-L-6-v2` | about 22M | max input 384 tokens |
| Sentiment | VADER | rule-based | CPU |

### Settings used in the code

| Component | Settings |
|---|---|
| Qwen (chat) | `max_new_tokens=260`, `temperature=0.2` by default. Insight answers use `temperature=0.0` and `max_new_tokens=60`. Prompt cut at 3,500 tokens. GGUF path: `top_p=0.9`, `repeat_penalty=1.1`, `n_ctx=2048` |
| NLLB | `do_sample=False`, `no_repeat_ngram_size=4`, `repetition_penalty=1.12`, input cut at 200 tokens per segment, output up to 256 new tokens |
| RAG | Chunks of 700 characters with 90 overlap, RRF constant 60, cross-encoder rerank |
| KMeans | k=4 for outlet tiers, k=3 for customer segments, `n_init=10`, `random_state=42` |
| Logistic Regression | `max_iter=500`, reports accuracy and ROC-AUC |
| Isolation Forest | `contamination=0.05` |

---

## 5. The agents

Agents run in `worker.py` on a schedule, or on demand from the Command Center. Each one returns a score, a risk level (High below 60, Medium below 80, otherwise Low), findings and proposed actions.

| Agent | What it does |
|---|---|
| Outlet | KMeans (k=4) on 30-day revenue, orders and customers. Ranks outlets as Excellent, Good, Needs Attention or Critical |
| Inventory | Stock-out risk, reorder thresholds and a 7-day demand forecast (Prophet if enabled, otherwise a weekday-seasonal trend) |
| Staff | Logistic Regression attrition model. Uses an uploaded HR dataset when present, otherwise a bootstrap model |
| Marketing | Campaign ROI = (revenue − budget) / budget, and KMeans (k=3) customer segments: High-Value, Frequent, Churned |
| Audit | Latest audit per outlet: Pass at 80 or above, Warning at 60 or above, Fail below 60 |
| Feedback | VADER sentiment and keyword issue categories |
| Anomaly | Isolation Forest over sales versus baseline, volatility and sentiment |
| Digest | Weekly digest and immediate alerts, e-mailed to the owner when SMTP is set |

---

## 6. The AI Copilot: how an answer is produced

The Copilot tries the cheapest and most reliable layer first:

1. **Taught answers:** questions added by the admin (with fuzzy and typo-tolerant matching).
2. **Small talk and help.**
3. **Exact SQL:** the question is turned into a read-only, parameterised query over a fixed whitelist. Counts, top and bottom N, averages, totals, group-by, filters and ID lookups return real rows.
4. **Knowledge base (RAG):** hybrid retrieval over SOPs and policies, with the source cited.
5. **Language model:** only explains the evidence. It never invents numbers.
6. **"I do not know":** if nothing fits, the question is logged as **unanswered** so an admin can teach it.

Language flow: the question language is detected, translated to English with NLLB-200, answered, then translated back. Translation is off in LITE on CPU and in OFF mode, and the Copilot then asks the user to write in English.

---

## 7. Docker: quick start

**Requirements:** Docker Desktop (Windows: WSL2 enabled), about 15 to 20 GB free disk, and optionally an NVIDIA GPU with the latest driver (plus the NVIDIA Container Toolkit on Linux).

```bash
# 1. Create your settings file
cp .env.example .env          # Windows: copy .env.example .env
# edit .env: set HF_TOKEN and JWT_SECRET_KEY

# 2a. CPU, or any machine
docker compose up -d --build

# 2b. NVIDIA GPU
docker compose -f docker-compose.yml -f docker-compose.gpu.yml up -d --build

# 3. Open the app
#    http://localhost:8000
```

The first start downloads the models in the background (several minutes). Later starts are fast because models are kept in the `hf_cache` volume.

**Check it:**

```bash
docker compose ps                 # wait for (healthy)
docker compose logs -f            # look for: [entrypoint] auto: ... -> full | lite | off
docker stats                      # memory and CPU
```

Then sign in and open **Admin → System check**. It shows the AI mode, the models and the device.

**Stop and clean up:**

```bash
docker compose down               # stop, keep database, chats and models
docker compose down --volumes     # stop and delete everything
```

**GPU test (optional):**

```bash
docker run --rm --gpus all nvidia/cuda:12.1.1-base-ubuntu22.04 nvidia-smi
```

**Publish the image (bonus):**

```bash
docker login
docker tag franchiseops:latest <your-hub-name>/franchiseops:1.0
docker push <your-hub-name>/franchiseops:1.0
```

---

## 8. Docker: the three AI modes

The same image runs on every machine. `entrypoint.sh` resolves `AI_MODE=auto` using `nvidia-smi` and the container's RAM, and `gpu.py` checks again, so a mode that does not fit steps down instead of crashing.

| Mode | Computer | What runs |
|---|---|---|
| **FULL** | NVIDIA GPU with 12 GB or more | Qwen2.5-3B (7B from 22 GB) and NLLB-200, both on the GPU in 16-bit |
| **LITE** | NVIDIA GPU with 4 to 8 GB, or CPU only with 16 GB RAM | Qwen2.5-3B in 4-bit NF4 on GPU. On CPU: GGUF Q4 through llama-cpp-python. Translation in 4-bit on GPU, off on CPU |
| **OFF** | No GPU and less than 16 GB RAM, or a CPU too slow | No language model and no translation. The Copilot still answers from SQL, the knowledge base and taught answers |

Force a mode by setting `AI_MODE=full`, `lite` or `off` in `.env`, then run `docker compose up -d --force-recreate`.

---

## 9. Configuration (.env)

Never commit `.env` and never bake secrets into the image.

| Variable | Purpose |
|---|---|
| `AI_MODE` | `auto`, `full`, `lite` or `off` |
| `HF_TOKEN` | Hugging Face token (faster model downloads) |
| `JWT_SECRET_KEY` | Signs login sessions. If empty, a random one is generated and stored beside the database |
| `ADMIN_PASSWORD` | Admin password. With `DEMO_MODE=1` the demo admin password is used |
| `DEMO_MODE` | `1` shows seeded demo accounts on the sign-in screen. `0` is production mode |
| `NGROK_AUTHTOKEN` | Optional public link |
| `EMAIL_ID`, `EMAIL_PASSWORD` | Gmail app password for e-mail OTP, reports and the daily digest |
| `SLACK_WEBHOOK_URL`, `TEAMS_WEBHOOK_URL`, `TWILIO_*` | Optional chat and SMS alerts |

Other variables set by the compose file: `APP_KIND=Franchise`, `APP_DATA_DIR=/data`, `HF_HOME=/hf_cache`.

**Volumes**

| Volume | Holds |
|---|---|
| `app_data` | SQLite database, saved chats, taught answers, logs |
| `hf_cache` | Downloaded Hugging Face models (downloaded once) |

---

## 10. Adding 200+ unanswered questions

The Copilot logs every question it cannot answer. Milestone 4 requires teaching it at least 200 of them.

1. **Collect:** use the Copilot normally, or run the 20-question benchmark. Open **Admin → Copilot insights** to see the unanswered list (also available at `GET /api/copilot/unanswered`, admin only).
2. **Prepare a CSV** with the columns `question`, `answer` and optionally `keywords`:
   ```csv
   question,answer,keywords
   "How many hours of overtime are allowed in a week?","Staff may work at most 48 hours a week; overtime beyond 9 hours needs Store Manager approval.","overtime,hours,weekly"
   ```
3. **Import:** **Admin → Teach Copilot → Import CSV** (`POST /api/copilot/teach/import`). Up to 500 rows per file. Each row needs a question of 4+ characters and an answer of 10+ characters. Rows that fail are skipped and reported.
4. **Single entries:** add one question at a time in the same screen. Remove with the delete button.
5. **Test:** use **Test them now** on the Teach screen. A taught question also matches rephrased versions and one-typo versions.
6. **Export:** `GET /api/copilot/teach/export` downloads all taught answers as CSV for backup.

Taught answers are stored in the database (`app_data` volume) and are also indexed into the knowledge base, so they appear in answers with a "taught answer" source line.

---

## 11. Tuning the Copilot

All tools below run **without a web server and without any AI model**, so they measure the part of the answer that FULL, LITE and OFF all share. Run them from the `app/` folder with the app's packages installed (or inside the container with `docker compose exec app ...`).

| Tool | Purpose | Example |
|---|---|---|
| `copilot_eval.py` | Answer rate on a question set. Writes `eval_<label>.csv` | `python copilot_eval.py --csv taught_questions.csv --label after` |
| `copilot_eval.py --no-taught` | The "before" measurement with nothing taught | `python copilot_eval.py --csv questions.csv --no-taught --label before` |
| `copilot_eval.py --bench` | Seconds per answer on mixed questions | `python copilot_eval.py --bench 20` |
| `copilot_suite.py` | One scorecard: taught, rephrased, typos, negatives (out-of-scope), live data and gap questions | `python copilot_suite.py taught.csv eval_dir after` |
| `spot_check.py` | 20 automatic spot checks. Exit code 0 only when all pass | `python spot_check.py taught.csv` |
| `bench_offline.py` | OFF-mode start-up time, memory and seconds per answer | `python bench_offline.py taught.csv extra.csv` |
| `selftest.py` | Smoke test of a running app: logs in, opens every page, checks exact answers against the database | `python selftest.py http://localhost:8000 admin@infosys.com '<password>'` |

**Tuning loop:** run `--no-taught` for the baseline, teach the unanswered questions, run the suite again, and compare answer rates. Record both numbers in the presentation.

---

## 12. Benchmarking the three modes

Run the same 20 questions in each mode against the running container:

```bash
python benchmark_modes.py --base http://localhost:8000 --container franchiseops --label FULL
python benchmark_modes.py --base http://localhost:8000 --container franchiseops --label LITE
python benchmark_modes.py --base http://localhost:8000 --container franchiseops --label OFF
```

For each run, the script logs in, waits for the models, reads the mode, model and device from `/api/health`, asks the questions, records seconds per answer and tokens per second, and reads container memory from `docker stats`. It writes `benchmark_<label>.csv`.

Fill this table with your own results:

| Mode | Computer | Device | Model | Load time | Memory | Avg seconds per answer |
|---|---|---|---|---|---|---|
| FULL | | | | | | |
| LITE | | | | | | |
| OFF | | | | | | |

For reference, the earlier reference notebooks measured: a 16-bit 7B model crashed a T4; 4-bit NF4 fitted both models in about 5.5 GB; CPU GGUF Q4 took 5.8 s per answer against 22.2 s for torch FP32 (about 3.8 times faster).

---

## 13. Roles and security

**Roles (Franchise):** Admin, Franchise Owner, Store Manager, Staff, Customer.

| Role | Access |
|---|---|
| Admin | Everything, including Admin, Data Feed Center and Teach Copilot |
| Franchise Owner | All operational pages and the Data Feed Center |
| Store Manager | Workforce, outlets, inventory, sentiment, audit, reports, notifications and the Command Center (scoped to the assigned outlet) |
| Staff | Copilot, approvals, notifications and the Command Center (scoped to the assigned outlet) |
| Customer | Copilot, sentiment and profile |

**Security measures**

- PBKDF2 password hashing, progressive lockout (5 minutes, 15 minutes, then permanent), security-question password reset, optional e-mail OTP.
- HttpOnly signed JWT session cookies.
- Per-IP rate limits on login routes, JSON error handler that never leaks tracebacks.
- Security headers (CSP, frame, permissions policy) and request IDs with a JSON access log.
- Audit log of sensitive actions (exportable by admins).
- Copilot SQL is whitelisted, parameterised and read-only.
- Data retention, PII inventory and masking, data-subject export and erase.
- The container runs as a non-root user. Secrets stay in `.env`, outside the image and Git.
- In production set `DEMO_MODE=0`, a strong `JWT_SECRET_KEY` and your own `ADMIN_PASSWORD`.

---

## 14. Project structure

```
.
├── Dockerfile                 image build (python:3.11-slim, non-root)
├── docker-compose.yml         app service, volumes, healthcheck, restart policy
├── docker-compose.gpu.yml     adds only the NVIDIA GPU reservation
├── entrypoint.sh              resolves AI_MODE=auto from GPU and RAM
├── requirements.txt           pinned dependencies
├── .env.example               copy to .env (never commit .env)
├── .dockerignore
└── app/
    ├── server.py              FastAPI app, API routes, SSE, Copilot endpoint
    ├── worker.py              simulator and agent cycles (separate process)
    ├── gpu.py                 Qwen2.5, NLLB-200, embedder, reranker, FULL/LITE/OFF
    ├── config.py              settings, secrets, paths, IST time zone
    ├── domain_franchise.py    the franchise agents
    ├── live_engine.py         live agent runtime, tickets, approvals, notifications
    ├── copilot_pro.py         Copilot layers, taught answers, unanswered log
    ├── qa.py, analyst.py      exact SQL and question understanding
    ├── rag.py, kb_pack.py     hybrid retrieval and the sample policy pack
    ├── authx.py, live_rbac.py, hardening.py   auth, roles, security
    ├── reports.py, privacy.py, data_feeder.py, mailer.py
    ├── views_*.py             server-driven UI pages
    ├── copilot_eval.py, copilot_suite.py, spot_check.py,
    │   benchmark_modes.py, bench_offline.py, selftest.py   tuning and test tools
    └── static/                index.html, app.js, style.css, vendor/ (bundled libraries)
```

---

## 15. API overview

| Area | Endpoints |
|---|---|
| Health and status | `GET /api/health`, `GET /api/me`, `GET /api/pulse`, `GET /api/stream` (SSE) |
| Auth | `POST /api/login`, `/api/register`, `/api/otp`, `/api/reset`, `/api/logout` |
| Copilot | `POST /api/copilot`, `GET /api/copilot/suggest`, `POST /api/copilot/feedback` |
| Teach (admin) | `POST /api/copilot/teach`, `/teach/delete`, `/teach/import`, `GET /teach/export`, `GET /api/copilot/unanswered`, `GET /api/copilot/insights` |
| Knowledge base | `POST /api/kb/upload`, `/kb/search`, `/kb/import`, `/kb/eval`, `GET /api/kb/export` |
| Operations | `POST /api/run_cycle`, `/api/run_agent`, `/api/ticket/{id}/{action}`, `/api/approval/request` |
| Data | `POST /api/feed/upload`, `/api/feed/url`, `/api/ingest/{table}`, `GET /api/export/{table}.csv` |
| Reports | `GET /api/report/{id}`, `POST /api/report/email` |
| Digital Twin | `POST /api/twin/run`, `/twin/compare`, `/twin/propose` |

Interactive API docs are disabled by default. Set `PUBLIC_DOCS=1` to enable them.

---
<img width="1917" height="917" alt="image" src="https://github.com/user-attachments/assets/0b77d17f-5d4c-4ff3-ba62-0e1794433c12" />
Docker with light mode 
<img width="1637" height="832" alt="image" src="https://github.com/user-attachments/assets/58b9a3aa-dcb6-43b3-b2e7-caed5643989b" />
Ai copiolt with 200+ questions 
<img width="1917" height="862" alt="image" src="https://github.com/user-attachments/assets/d46897d8-9a38-4702-ac7e-d646e32c2c98" />



## 16. Troubleshooting

| Problem | Cause and fix |
|---|---|
| `no configuration file provided` | Run Docker commands from the folder that contains `docker-compose.yml` |
| `Cannot connect to the Docker daemon` | Open Docker Desktop and wait for "Engine running" |
| `pip install` fails during the build | One pinned version is unavailable. Loosen that line in `requirements.txt` (confirm versions with `pip freeze` in a working environment) |
| `could not select device driver "nvidia"` | NVIDIA Container Toolkit or WSL2 GPU support is missing. Use the CPU command |
| Mode is LITE or OFF but you expected FULL | The GPU has less than 12 GB or is not visible. Read the `[entrypoint] auto:` line in the logs |
| Page not loading right after start | Models are loading in the background. Check `docker compose ps` for `(healthy)` |
| Container killed, out of memory | Raise the memory limit in Docker Desktop → Settings → Resources, or use LITE or OFF |
| Port 8000 already in use | Change `"8000:8000"` to `"8001:8000"` in `docker-compose.yml` |
| Translation unavailable | LITE on CPU and OFF mode disable translation. Ask in English |

A model that does not fit never crashes the app: the mode steps down (FULL → LITE → OFF) and the reason is shown in **Admin → System check**.

---

## 17. Running in Google Colab

The original notebook (`FranchiseOps_AI_Final.ipynb`) still works for demos: set the runtime to a T4 GPU, run all cells, and open the printed link. Colab-only features (Google Drive backup, Colab proxy link) are skipped automatically inside Docker.

---

## 18. Team

**Infosys Internship 7.0 · Milestone 4 · Franchise AI**

- Ayush Kumar Singh
- Madhavi Devendra Katekhaye
- Sidhesh Kumar
- Varsha Spoorthi Shree Narravula
- Kaushik B
