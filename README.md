# 🚀 Merchant Autopilot
### **Autonomous AI Revenue Manager for Razorpay Merchants with Human-in-the-Loop Guardrails**

[![Java](https://img.shields.io/badge/Java-21-orange.svg?logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.4.1-brightgreen.svg?logo=springboot)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-18-blue.svg?logo=react)](https://reactjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688.svg?logo=fastapi)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB.svg?logo=python)](https://python.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791.svg?logo=postgresql)](https://www.postgresql.org/)
[![Razorpay](https://img.shields.io/badge/Razorpay-Test%20Mode-0C2340.svg?logo=razorpay)](https://razorpay.com/)
[![License](https://img.shields.io/badge/License-MIT-purple.svg)](LICENSE)

---

**Merchant Autopilot** transforms ambitious revenue goals into high-converting, margin-protected growth campaigns. Powered by a multi-agent autonomous AI system (**Scout**, **Strategist**, and **Executor**), it analyzes customer purchase history, designs hyper-targeted offers, and generates **Razorpay Test Mode payment links**—**strictly after merchant approval**.

> 🛡️ **Zero Rogue Automation**: The AI suggests, optimizes, and prepares campaigns, but **never executes charges or sends payment links without explicit human sign-off**.

---

<p align="center">
  <img width="1897" height="882" alt="Merchant Autopilot Dashboard" src="https://github.com/user-attachments/assets/3983a490-c13a-4323-9eda-6999f5493205" />
</p>

<img width="1917" height="902" alt="Screenshot 2026-08-29 193627" src="https://github.com/user-attachments/assets/6a8cfd5c-3c10-48f3-9187-c83637a8d086" />

<img width="1917" height="896" alt="Screenshot 2026-08-29 193642" src="https://github.com/user-attachments/assets/efede492-b5d5-49b5-895a-bf89fd98e6b5" />

<img width="1512" height="531" alt="Screenshot 2026-08-29 193654" src="https://github.com/user-attachments/assets/5b0d5f9c-6f8a-47bc-91cc-cdc9f7851f50" />

<img width="1917" height="807" alt="Screenshot 2026-08-29 193703" src="https://github.com/user-attachments/assets/2585467b-428a-4777-bec7-e162d51da4b5" />

<img width="1917" height="887" alt="Screenshot 2026-08-29 193715" src="https://github.com/user-attachments/assets/4b1aa7d6-aa76-43a4-a889-47a2861148c4" />

<img width="1917" height="866" alt="Screenshot 2026-08-29 193727" src="https://github.com/user-attachments/assets/ba436596-1ae6-42c0-a0ca-c91d35f72e84" />

<img width="1917" height="890" alt="Screenshot 2026-08-29 193738" src="https://github.com/user-attachments/assets/e2001d06-87d6-48ba-8658-6370df17e213" />

---

## 🌟 Key Features

- 🎯 **Goal Planner & Guardrails**: Input monthly revenue targets with strict business constraints (Max Discount %, Minimum Margin Floor).
- 🕵️ **Scout Agent (Opportunity Discovery)**: Ingests order history, RFM (Recency, Frequency, Monetary) data, and catalog affinity to identify Upsell, Cross-sell, Win-back, and Bundle opportunities.
- 🧠 **Strategist Agent (Campaign Optimization)**: Generates explainable campaign recommendations with predicted conversion rates, confidence scores, and margin impact analysis.
- 🛡️ **Executor Agent & Approval Gateway**: Enforces a strict approval queue. Payment links stay locked until the merchant reviews decision evidence and clicks **Approve**.
- 👤 **Customer Digital Twin**: Predicts each customer's next likely product and purchase confidence score based on category affinity and order history.
- 💳 **Razorpay Test Mode Integration**: Automatically generates trackable payment links upon approval with automatic retry logic on failed or expired links.
- 📊 **Revenue Attribution & Analytics**: Closed-loop analytics measuring predicted vs. realized revenue and attributing earnings back to specific AI strategies.
- 📜 **Tamper-Evident Audit Trail**: Every AI generation, merchant decision, and payment webhook is permanently recorded in the audit log.

---

## 🏛️ System Architecture

```mermaid
flowchart TB
    subgraph Client["🖥️ Client Layer"]
        UI["React 18 Dashboard<br/>(Vite + Tailwind CSS + Lucide)"]
    end

    subgraph CoreBackend["⚙️ Core API Layer (Spring Boot 3.4 / Java 21)"]
        AUTH["JWT Security & Auth"]
        API["REST Controllers"]
        GATE["Approval Gateway<br/>(Execution Safeguard)"]
        AUDIT["Audit & Event Logger"]
        DB[("PostgreSQL / H2 Database")]
    end

    subgraph AIService["🤖 AI Intelligence Layer (FastAPI / Python)"]
        SCOUT["Scout Agent<br/>(RFM & Segment Analyzer)"]
        STRAT["Strategist Agent<br/>(Margin Optimizer & Planner)"]
        TWIN["Customer Digital Twin<br/>(Predictive Product Recommender)"]
    end

    subgraph Payments["💳 Payment Infrastructure"]
        RZP["Razorpay API (Test Mode)<br/>Payment Links & Webhooks"]
    end

    UI -->|JWT Authenticated Requests| AUTH
    AUTH --> API
    API -->|Fetch Transactions & Customers| DB
    API -->|Analyze Catalog & Orders| AIService
    SCOUT --> STRAT
    API -->|Pending Campaigns| GATE
    GATE -->|Only When Approved by Merchant| RZP
    RZP -->|Webhook Status Updates| API
    API --> AUDIT
    AUDIT --> DB
```

---

## 🤖 Multi-Agent Pipeline

| Agent | Responsibility | Output / Actions |
| :--- | :--- | :--- |
| 🕵️ **Scout** | Scans customer segments, purchase velocity, and lapsed days. | Identifies high-affinity cohorts (Champions, At Risk, Lapsed). |
| 🧠 **Strategist** | Balances revenue target against margin floors and discount limits. | Produces ranked strategies with confidence scores & rationale. |
| 👤 **Digital Twin** | Analyzes customer basket affinity and historical order values. | Recommends the next predicted product with confidence ratings. |
| 🛡️ **Executor** | Manages the approval queue and interacts with Razorpay. | Creates payment links only after approval; logs all actions. |

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, Lucide React, React Router 6 |
| **Backend** | Java 21, Spring Boot 3.4.1, Spring Data JPA, Spring Security (Stateless JWT), Hibernate |
| **AI Engine** | Python 3.11+, FastAPI, Uvicorn, Pandas, Scikit-learn, OpenAI API |
| **Database** | PostgreSQL 16 (Production) / H2 In-Memory (Zero-config local development) |
| **Payments** | Razorpay Test Mode API & Webhooks |

---

## ⚡ Quick Start (Local Setup)

### Prerequisites
- **Node.js** 18+ & **npm**
- **Java** 21 & **Maven** 3.9+
- **Python** 3.11+
- *(Optional)* **PostgreSQL** 15+ (Spring Boot falls back to embedded H2 automatically if PostgreSQL is not running)

---

### 1. Start the AI Engine
```bash
cd ai-engine
python -m venv .venv
# On Windows:
.venv\Scripts\activate
# On macOS/Linux:
# source .venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
*AI Engine running at:* `http://localhost:8000` (Docs: `http://localhost:8000/docs`)

---

### 2. Start the Backend API
```bash
cd backend
mvn spring-boot:run
```
*Backend API running at:* `http://localhost:8091` (H2 Console: `http://localhost:8091/h2-console`)

---

### 3. Start the Frontend Dashboard
```bash
cd frontend
npm install
npm run dev
```
*Dashboard running at:* `http://localhost:5173`

---

### 4. Demo Login Credentials
Once the app is running, sign in with the pre-seeded merchant account:
- **Email:** `neha@northstar.example`
- **Password:** `Northstar@123`

---

## 🗄️ Database Setup (Optional: Full PostgreSQL)

By default, the backend runs seamlessly out-of-the-box with an embedded H2 database preloaded with data. To use a production PostgreSQL instance:

1. Create a PostgreSQL database:
   ```sql
   CREATE DATABASE merchant_autopilot;
   ```
2. Apply the schema and seed data:
   ```bash
   psql "$DATABASE_URL" -f database/schema.sql
   python database/seed.py
   psql "$DATABASE_URL" -f database/seed.sql
   ```
3. Set your environment variables (see below) and restart the backend.

---

## ⚙️ Environment Variables

Copy `.env.example` to `.env` or set the following variables:

| Variable | Default (Local) | Description |
| :--- | :--- | :--- |
| `DATABASE_URL` | `jdbc:h2:mem:merchant_autopilot...` | JDBC Connection URL for PostgreSQL or H2 |
| `DB_USERNAME` | `sa` | Database username |
| `DB_PASSWORD` | *(empty)* | Database password |
| `AI_ENGINE_URL` | `http://localhost:8000` | URL of the Python FastAPI AI Engine |
| `RAZORPAY_KEY_ID` | `rzp_test_xxx` | Razorpay Test Mode Key ID |
| `RAZORPAY_KEY_SECRET` | *(optional)* | Razorpay Test Mode Key Secret |
| `JWT_SECRET` | `merchant-autopilot-...` | Secret key for signing JWT auth tokens |
| `VITE_API_URL` | `http://localhost:8091/api` | Backend API URL for the Frontend |

---

## 📡 API Reference

### Backend Endpoints (`/api`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :---: |
| `POST` | `/api/auth/login` | Authenticate merchant and receive JWT | No |
| `POST` | `/api/auth/register` | Register a new merchant account | No |
| `GET` | `/api/dashboard` | Get high-level merchant metrics & revenue overview | Yes |
| `POST` | `/api/goals` | Submit revenue goal to generate AI plan | No / Yes |
| `GET` | `/api/campaigns` | List all campaigns and approval states | Yes |
| `POST` | `/api/campaigns` | Create a new pending campaign | Yes |
| `POST` | `/api/campaigns/{id}/approve` | **Approve a campaign** (Unlocks payment execution) | Yes |
| `POST` | `/api/payments/create-link` | Generate Razorpay Test Mode payment link | Yes |
| `POST` | `/api/payments/verify` | Verify payment status and record attribution | Yes |
| `GET` | `/api/customers` | Fetch customer directory with RFM metrics | Yes |
| `GET` | `/api/customers/{id}` | Fetch single customer Digital Twin & recommendations | Yes |
| `GET` | `/api/audit` | Fetch tamper-evident audit trail | Yes |

### AI Engine Endpoints (`:8000`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/analyze` | Scout Agent analyzes customer & product order data |
| `POST` | `/plan` | Strategist Agent creates optimal multi-campaign plan |
| `POST` | `/digital-twin` | Predicts customer product affinity and conversion confidence |
| `POST` | `/explain` | Generates transparent decision evidence for recommendations |

---

## 🚀 Cloud Deployment

### 1. Frontend ([Vercel](https://vercel.com))
- Connect GitHub repo
- **Root Directory:** `frontend`
- **Build Command:** `npm run build`
- **Output Directory:** `dist`
- **Environment Variable:** `VITE_API_URL=https://your-backend-api.onrender.com/api`

### 2. AI Engine ([Render](https://render.com) / [Railway](https://railway.app))
- **Root Directory:** `ai-engine`
- **Runtime:** `Python 3`
- **Build Command:** `pip install -r requirements.txt`
- **Start Command:** `uvicorn main:app --host 0.0.0.0 --port $PORT`

### 3. Backend API ([Render](https://render.com) / [Railway](https://railway.app))
- **Root Directory:** `backend`
- **Runtime:** `Docker` or `Java`
- **Build Command:** `mvn clean package -DskipTests`
- **Start Command:** `java -jar target/backend-1.0.0.jar`
- **Environment Variables:** `AI_ENGINE_URL`, `DATABASE_URL`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`

---

## 🔒 Security & Safe AI Principles

1. **Human in the Loop**: AI generates strategies; humans authorize transactions.
2. **Margin Protection**: Guardrails guarantee promotions never dip below merchant-specified margin floors.
3. **Stateless AI Execution**: AI engine processes requests ephemerally; data remains safely persisted within PostgreSQL with strict Spring Security ACLs.
4. **Test Mode Enforced**: Razorpay link generation is isolated to Test Mode environments during demo and evaluation.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
