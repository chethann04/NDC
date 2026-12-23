# MCE No Due Certificate (NDC) Management System

A full-stack **College No Due Certificate Management System** built with **React, TypeScript, Vite, Tailwind CSS, Express, Prisma, and PostgreSQL (Supabase)** — complete with multi-department clearance workflows, PDF certificate generation, public verification, bulk Excel operations, HTTPS email notifications via Google Apps Script, and a hybrid AI assistant.

---

## Key Features

- **Role-Based Access Control (RBAC)**: Supports `SUPER_ADMIN`, `ADMIN`, `DEPARTMENT_OFFICER`, `HOD`, and `STUDENT`.
- **Department & Lab Clearance Queues**: Dedicated views for Central Library, Physics Lab, Chemistry Lab, Department Labs, and teaching departments with branch filters, status tabs (`Pending`, `Dues`, `Cleared`, `All`), search, and bulk clearing.
- **Automated NDC Workflow**: Creates and tracks per-department clearance records, enforces clearance rules, records dues/remarks, and updates overall request approval automatically.
- **PDF Certificate Generation & Public Verification**: Generates downloadable PDF No Due certificates with PDFKit and unique certificate numbers, verifiable publicly at `/verify`.
- **Bulk Student Import & Exports**: Excel/CSV import and analytics export powered by SheetJS (`xlsx`).
- **Audit Logging & Dashboards**: Tracks clearance mutations and administrative actions with interactive `recharts` analytics.
- **HTTPS Email Notifications**: Dispatches clearance and certificate notifications through a **Google Apps Script Web App** over HTTPS (port `443`), bypassing Render Free outbound SMTP blocks (ports `25`, `465`, `587`), with optional **Resend** API support.
- **Hybrid AI Assistant**: Uses **Groq** (`qwen/qwen3.8-27b`) as primary provider with **Google Gemini** fallback for chat and logbook OCR/scanning, plus automatic recovery from Groq `json_validate_failed` responses.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, Zustand, React Router, Axios, Recharts, Lucide React |
| **Backend** | Node.js, Express, TypeScript, Prisma ORM (`5.22.x`), PostgreSQL (Supabase), Zod, Helmet, JWT, PDFKit, SheetJS |
| **Email** | Google Apps Script Web App (`MailApp` over HTTPS) / Resend (optional) |
| **AI** | Groq API (primary) + Google Gemini API (secondary fallback & vision/OCR) |
| **Deployment** | Render (`render.yaml` for backend) + static frontend hosting (e.g., Vercel) |

---

## Repository Structure

```text
.
├── apps-script/                  # Google Apps Script email relay (Code.gs & SETUP_GUIDE.md)
├── NDC-main/
│   ├── client/                   # React + Vite + TypeScript + Tailwind frontend
│   │   ├── src/
│   │   │   ├── components/       # UI components & AI modals
│   │   │   ├── pages/            # Student, Officer, HOD, Admin & Public Verify pages
│   │   │   ├── services/         # Axios API client
│   │   │   └── store/            # Zustand state stores
│   │   └── package.json
│   └── server/                   # Express + Prisma + TypeScript backend
│       ├── prisma/               # Prisma schema & database migrations
│       ├── scripts/              # Utility & verification scripts
│       ├── src/
│       │   ├── controllers/      # Route handlers
│       │   ├── routes/           # /api/v1/* Express routers
│       │   ├── services/         # Email, Notification Queue, Workflow, AI, PDF, Excel
│       │   └── utils/            # Helpers & seed script
│       ├── .env.example
│       └── package.json
└── render.yaml                   # Render Web Service configuration for the backend
```

---

## Local Setup

### Prerequisites
- **Node.js** v18+
- **PostgreSQL** database (e.g., [Supabase](https://supabase.com/))

### 1. Backend (`NDC-main/server`)

```bash
cd NDC-main/server
npm install
cp .env.example .env
```

Edit `.env` with your real credentials (see [Environment Variables](#environment-variables) below), then run:

```bash
npm run prisma:generate
npm run prisma:push   # or: npm run prisma:migrate
npm run seed          # optional: seed initial departments & test data
npm run dev           # starts API on http://localhost:5000
```

### 2. Frontend (`NDC-main/client`)

```bash
cd NDC-main/client
npm install
npm run dev           # starts Vite dev server on http://localhost:5173
```

---

## Environment Variables

Configure these in `NDC-main/server/.env` for local development and in **Render → Environment** for production (full template in [`NDC-main/server/.env.example`](NDC-main/server/.env.example)):

| Variable | Description |
| :--- | :--- |
| `PORT` | Backend port (default `5000`) |
| `NODE_ENV` | `development` or `production` |
| `CLIENT_URL` | Allowed frontend origin (e.g., `http://localhost:5173` or your Vercel URL) |
| `JWT_SECRET` | Strong secret for signing auth tokens |
| `JWT_EXPIRES_IN` | Token lifetime (e.g., `7d`) |
| `TRUST_PROXY` | Proxy hops to trust on Render/load balancer (default `1`) |
| `DATABASE_URL` | Pooled PostgreSQL connection string (Supabase transaction pooler port `6543` with `?pgbouncer=true`) |
| `DIRECT_URL` | Direct/session PostgreSQL connection string (port `5432`) for Prisma migrations |
| `EMAIL_PROVIDER` | `apps_script` (recommended) or `resend` |
| `GOOGLE_APPS_SCRIPT_URL` | Deployed Google Apps Script Web App URL ending in `/exec` |
| `GOOGLE_APPS_SCRIPT_SECRET` | Shared secret matching `GOOGLE_APPS_SCRIPT_SECRET` in Apps Script Script Properties |
| `EMAIL_SENDER_NAME` | Friendly sender name (e.g., `MCE No Due Portal`) |
| `RESEND_API_KEY` | Optional secondary HTTPS email provider key |
| `GROQ_API_KEY` | Optional Groq API key for primary AI chat |
| `GROQ_MODEL` | Groq model ID (e.g., `qwen/qwen3.8-27b`) |
| `GEMINI_API_KEY` | Optional Google Gemini API key for fallback chat & logbook OCR |
| `GEMINI_MODEL` | Gemini model ID (e.g., `gemini-3.8-flash`) |

> **Never commit `.env` files or API keys to Git.**

---

## Email Setup (Google Apps Script)

Follow [`apps-script/SETUP_GUIDE.md`](apps-script/SETUP_GUIDE.md) to deploy [`apps-script/Code.gs`](apps-script/Code.gs):

1. Create a new project at [script.google.com](https://script.google.com/) and paste `apps-script/Code.gs`.
2. In **Project Settings → Script Properties**, add `GOOGLE_APPS_SCRIPT_SECRET` with a strong random value.
3. Deploy as **Web app** with:
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`
4. Copy the `/exec` Web App URL and set `EMAIL_PROVIDER`, `GOOGLE_APPS_SCRIPT_URL`, `GOOGLE_APPS_SCRIPT_SECRET`, and `EMAIL_SENDER_NAME` in `.env` and Render.

### Verify Email Health

```bash
# Check provider status
curl https://<your-backend>/api/v1/health

# Send a live test email
curl -X POST https://<your-backend>/api/v1/health/send-test-email \
  -H "Content-Type: application/json" \
  -d '{"to":"your_email@gmail.com"}'
```

---

## Deployment

### Backend (Render)
This repo includes [`render.yaml`](render.yaml) configured with:
- **Root Directory:** `NDC-main/server`
- **Build Command:** `npm install --include=dev && npm run build`
- **Start Command:** `npm start`

After creating the service on Render, set the `sync: false` and email/AI environment variables listed above in **Dashboard → Environment**.

### Frontend
Deploy `NDC-main/client` to Vercel, Netlify, or any static host:
- **Build Command:** `npm run build`
- **Output Directory:** `dist`

---

## API Overview

All API routes are mounted under `/api/v1` and organized across:
- `auth` — Login, session & password management
- `students` — Student CRUD & bulk import
- `departments` / `teaching-departments` / `officers` / `section-logins` — Institutional structure & officer mapping
- `ndc` — Clearance requests, officer queues, stats, and bulk clear
- `certificates` & `verify` — Certificate issuance, PDF download & public verification
- `reports` & `audit` — Analytics, exports & audit logs
- `ai` — Assistant context, chat & logbook scanning
- `jobs` & `settings` — Background notification jobs & system settings
- `health` — Server status & live email test endpoint
