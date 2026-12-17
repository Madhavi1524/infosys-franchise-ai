# FranchiseOps AI – Milestone 3

**Infosys Springboard Internship 7.0 | Batch 4**  
**Mentor:** Mohamedsipli M.

## Project Overview

Milestone 3 completes the FranchiseOps AI project. The application provides business insights using SQL and Retrieval-Augmented Generation (RAG), supports taught questions, includes six intelligent agent simulators, and integrates authentication, user profiles, role-based access control, and an Admin dashboard.

### Technology Stack

- FastAPI
- SQLite
- JWT (PyJWT)
- bcrypt
- Role-Based Access Control (RBAC)
- RAG
- BM25
- FAISS Dense Retrieval
- Reranking
- Google Colab (T4 GPU)
- ngrok

## Team Members and Contributions

| Team Member | Responsibility | Contribution |
|---|---|---|
| Nishanth | Knowledge Base and Integration | RAG builder notebook, website crawling, application integration, final Colab notebook, tests and documentation. |
| Ayush | Taught Questions | Added 50 questions with answers and keywords through Admin → Teach Copilot. |
| Akshita | Copilot Fine-tuning | Improved SQL intents, synonyms, unsupported-question handling and Copilot evaluation. |
| Madhavi | Agent Simulators | Developed and improved six agent simulators using database-driven models. |
| Sidesh | Authentication and Security | Implemented sign-up, JWT sign-in, bcrypt password hashing, account recovery, profile photo and account lockout. |

## Project Structure

```text
Milestone3/
│
├── FranchiseOpsAI_RAG_Builder.ipynb
├── FranchiseOps_AI_v5.ipynb
├── taught_questions.csv
│
├── app/
│   ├── server.py
│   ├── accounts.py
│   ├── sim_fr.py
│   └── other application modules
│
├── tests/
├── docs/
├── screenshots/
└── slides/
```

### Main Files

| File / Folder | Purpose |
|---|---|
| `FranchiseOpsAI_RAG_Builder.ipynb` | Crawls websites, downloads PDFs, extracts text and builds FAISS and BM25 indexes. |
| `FranchiseOps_AI_v5.ipynb` | Final application in a single Google Colab notebook. |
| `taught_questions.csv` | Contains 50 taught questions, answers and keywords. |
| `app/` | Application source code, agents, Copilot, RAG, simulators and frontend. |
| `tests/` | 332 automated tests. |
| `docs/` | Access-control documentation and demo script. |
| `screenshots/` | Project screenshots. |
| `slides/` | Six-slide project presentation in PPTX and PDF formats. |

## 1. How to Run the Project

### A. Run in Google Colab

**Step 1: Build the Knowledge Base**

1. Open `FranchiseOpsAI_RAG_Builder.ipynb`.
2. Select Runtime → Change runtime type.
3. Choose T4 GPU.
4. Select Runtime → Run all.
5. Allow Google Drive access.

The notebook crawls public websites, downloads PDFs, extracts text and builds the FAISS and BM25 indexes.

**Step 2: Run the Final Application**

1. Open `FranchiseOps_AI_v5.ipynb`.
2. Select T4 GPU.
3. Open Secrets from the Colab sidebar.
4. Add the required secrets and enable Notebook access.
5. Select Runtime → Run all.
6. Open the application using the generated link.

### Required Secrets

| Secret | Purpose |
|---|---|
| `JWT_SECRET` | Signs login tokens. A random secret is generated if missing. |
| `ADMIN_PASSWORD` | Password for the Admin account. |
| `ADMIN_EMAIL_ID` | Admin email address. Default: `admin@infosys.com`. |
| `EMAIL_ADDRESS` | Gmail sender address for recovery emails. |
| `EMAIL_PASSWORD` | Gmail 16-character app password. |
| `NGROK_AUTHTOKEN` | Creates a public application link. |
| `HF_TOKEN` | Optional token for faster model downloads. |

**Step 3: Login**

- Admin can sign in using the configured Admin credentials.
- Other users can create accounts using Create an account.
- Demo login credentials are printed when the application starts.

### B. Run on a Local Computer

Install the dependencies:

```bash
pip install fastapi "uvicorn[standard]" python-multipart pandas numpy scikit-learn scipy vaderSentiment requests bcrypt pyjwt pdfplumber reportlab matplotlib langdetect
```

Navigate to the application folder:

```bash
cd Milestone3/app
```

Start the application:

```bash
APP_KIND=Franchise JWT_SECRET=<long-random-string> ADMIN_PASSWORD=<your-password> uvicorn server:app --port 8000
```

Open the application:

```text
http://localhost:8000
```

Without a GPU, the language model and translation features are disabled. SQL answers, agents, BM25 retrieval, taught answers and simulators continue to work.

## 2. Authentication and Role-Based Access Control

The finished application integrates the Milestone 2 authentication system.

### Authentication Features

- User sign-up and sign-in.
- JWT-based authentication.
- bcrypt password hashing.
- Account lockout after five incorrect password attempts.
- Password recovery using an email code or security question.
- User profile with photo, username and password management.
- Admin dashboard for user management.
- Server-side role-based access control.

### JWT Authentication

After successful login, the backend generates a JWT containing only the user ID.

The user's role, outlet and account lock status are retrieved from the database for every request. This ensures that changes to user permissions or account status apply immediately.

### User Roles and Permissions

| Role | Access |
|---|---|
| Admin | Full application access and user management. |
| Franchise Owner | Access to franchise operations and reports. |
| Store Manager | Access limited to their assigned outlet. |
| Staff | Access to Copilot and My Profile only. |
| Auditor | Access to auditing and permitted operational features. |

Unauthorized access is rejected by the server with **403 Forbidden**.

Store Managers and Staff can access only their assigned outlet. Sensitive salary and personal information is restricted for Staff and Auditors.

## 3. AI Copilot – SQL and RAG

The AI Copilot answers business questions using multiple layers.

### Working Process

1. **Taught Answers:** Checks whether the question matches an answer taught by the Admin.
2. **SQL:** Converts business questions into read-only SQL queries.
3. **Agents:** Uses the latest findings from six intelligent agents when reasoning is required.
4. **RAG:** Retrieves relevant information from documents using BM25 and dense embeddings.
5. **Reranking:** Uses Reciprocal Rank Fusion and reranking to improve relevant results.
6. **Language Model:** Rephrases the available evidence into a short answer.

### Important Features

- SQL answers include the query and row count.
- RAG answers include numbered references such as `[1]` and `[2]`.
- Sources are displayed below the answer.
- Unsupported questions receive an honest "I do not know" response.
- Store Managers and Staff are restricted to their own outlet data.

## 4. Knowledge Base

The RAG Builder notebook crawls **107 public seed websites** covering:

- Franchise operations
- Labour rules
- FSSAI and HACCP
- Supply chain
- GST
- Customer service
- Marketing
- Audits

### Knowledge Base Process

1. Crawl public seed websites.
2. Follow links up to two levels deep.
3. Download up to 80 PDFs per website.
4. Extract text from downloaded PDFs.
5. Split text into 400-word chunks with 50-word overlap.
6. Build FAISS and BM25 indexes.
7. Save the indexes to Google Drive.

The application loads the saved knowledge base when it starts.

## 5. Taught Questions

The project includes **50 taught questions** related to:

- Franchise operations
- Staffing
- Food safety
- Inventory
- Procurement
- Finance
- Customer service

Each question contains an answer and keywords to support matching with rephrased questions.

The questions are stored in `taught_questions.csv` and loaded automatically when the application starts.

Admins can manage them through:

**Admin → Teach Copilot**

## 6. Copilot Fine-tuning

The Copilot was improved with:

- New SQL intents.
- Additional synonyms.
- Improved table and column matching.
- Better handling of unsupported questions.
- Before-and-after evaluation.

The evaluation uses 109 answerable questions and 31 out-of-scope questions.

### Evaluation Results

| Question Set | Answer Rate Before → After | Verified Correct Before → After |
|---|---:|---:|
| Tuning | 66% → 96% | 25% → 93% |
| Paraphrases | 37% → 100% | 10% → 100% |
| Blind | 57% → 78% | 35% → 74% |
| Overall | 56% → 94% | 23% → 91% |

The evaluation is available through:

**Admin → Copilot Insights**

## 7. Agent Simulators

The project includes six intelligent agent simulators. Each simulator uses database-driven starting values, displays assumptions and provides a range of possible outcomes.

| Agent | Functionality |
|---|---|
| Inventory | Demand seasonality, supplier delays, stock-out probability and reorder strategies. |
| Workforce | Employee attrition, hiring lead time and overtime cost comparison. |
| P&L | Price elasticity, wage inflation, rent inflation and financial scenarios. |
| Marketing | Campaign fatigue, diminishing returns and ROI by channel. |
| Sentiment | Impact of resolving common complaints on customer satisfaction and revenue. |
| Audit | Probability of audit failure based on open findings and compliance progress. |

The simulators do not modify live business data.

## 8. Testing

The project includes **332 automated tests** covering:

- Authentication and account recovery.
- Role-based access control.
- Copilot functionality.
- Simulator consistency.
- Taught question loading.
- Admin-only permissions.
- Outlet-level data restrictions.

### Run Tests

Install the testing dependencies:

```bash
pip install pytest httpx
```

Run:

```bash
pytest Milestone3/tests
```

## 9. Security Features

- No passwords, tokens or secret keys are stored in the repository.
- Secrets are managed using Colab Secrets or environment variables.
- Passwords are hashed using bcrypt.
- Accounts are locked after five incorrect password attempts.
- The same login error is returned for unknown users and incorrect passwords.
- The last Admin account cannot be removed, demoted or locked.
- Sensitive information is restricted based on user roles.
- Free-text reviews have email addresses and phone numbers removed before storage.

## Conclusion

FranchiseOps AI Milestone 3 brings together authentication, role-based access control, SQL-based business analytics, RAG-powered document retrieval, taught questions and intelligent agent simulators in one application.

The project aims to help franchise businesses make informed decisions, retrieve accurate information and monitor their operations through an integrated AI-powered platform.
