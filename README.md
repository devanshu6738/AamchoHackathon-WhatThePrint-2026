What The Print – Remote Print Queue System
🧠 Core Idea: 2 Worlds + 1 Brain

What The Print is a distributed remote printing architecture designed to securely bridge cloud coordination with physical hardware printing.

The system operates across two independent environments:

🌍 World 1: Cloud

The cloud handles coordination, validation, job state, and storage.

Infrastructure

Frontend: Vercel

Backend API: Node.js + Express (Render)

Database: Supabase PostgreSQL

File Storage: Supabase Storage

The cloud never directly interacts with printer hardware.

🖥️ World 2: Local Shop PC

The local shop environment handles physical printing.

Components

Windows machine in the print shop

USB printer connected to this machine

Local Node.js Print Agent running in background

The local machine is solely responsible for executing print jobs.

🔐 The Bridge Rule

The cloud backend never directly controls the USB printer.
Only the local print agent prints.

There is:

❌ No tunnel server

❌ No direct cloud-to-printer communication

✅ Strict polling-based architecture

🏗 Infrastructure Summary

1 Cloud Backend Server (Render)

1 PostgreSQL Database (Supabase)

1 File Storage Bucket (Supabase Storage)

1 Frontend (Vercel / Netlify)

1 Local Print Agent on shop PC

1 USB Printer on shop PC

🔄 End-to-End Flow

Customer uploads file from frontend.

Frontend sends multipart upload to backend.

Backend:

Uploads file to Supabase Storage

Creates DB job with status = PENDING

Admin opens dashboard and approves job.

Backend updates job → APPROVED

Local print agent polls DB every few seconds.

Agent:

Claims job (APPROVED → PRINTING)

Downloads file

Prints locally

Agent updates job:

DONE (success)

FAILED (error)

Backend cleanup worker removes:

DONE jobs

Storage files
(after retention window, default 2 minutes)

📊 Job Status Model
Status	Meaning
PENDING	Uploaded, waiting admin approval
APPROVED	Approved, waiting local print agent
PRINTING	Claimed and printing in progress
DONE	Printed successfully
FAILED	Print failed
REJECTED	Admin rejected before printing
Allowed Transitions
PENDING   → APPROVED
PENDING   → REJECTED
APPROVED  → PRINTING
PRINTING  → DONE
PRINTING  → FAILED

Strict transition validation is enforced.

🗄 Data Model
Primary Table: print_jobs

Required Columns:

id (uuid, primary key)

file_url (text, storage path)

status (enum/text)

copies (int)

page_range (text, ALL or ranges like 1-3,5)

created_at (timestamp)

updated_at (timestamp)

Storage bucket holds file binaries (print-files by default).

If status is enforced via enum/check in Supabase, run:

backend/sql/2026-02-22-rejected-status.sql
🔌 API Overview

Base Path:

/api/jobs
Endpoints
Method	Endpoint	Description
POST	/upload	Upload file and create PENDING job
GET	/	List jobs (optional ?status= filter)
GET	/stats	Dashboard stats
GET	/queue/summary	Live queue pressure
GET	/:id	Get single job
GET	/:id/queue	Queue position
PUT	/:id/approve	PENDING → APPROVED
PUT	/:id/reject	PENDING → REJECTED
PUT	/:id/status	Controlled status updates
📁 Project Structure
backend/      → Express API + Supabase integration
frontend/     → React frontend (customer + /admin)
print-agent/  → Local polling + printing worker
⚙️ Environment Setup
1️⃣ Backend (backend/.env)
PORT=3000
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
PRINT_BUCKET=print-files
DONE_RETENTION_MINUTES=2
2️⃣ Frontend (frontend/.env)
VITE_API_BASE_URL=http://localhost:3000
3️⃣ Print Agent (print-agent/.env)
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
POLL_INTERVAL_MS=4000
STALE_PRINTING_MINUTES=10
PRINT_BUCKET=print-files
PRINTER_NAME=
AGENT_LOG_FILE=logs/agent.log
🚀 Local Development
Backend
cd backend
npm install
npm start
Frontend
cd frontend
npm install
npm run dev
Print Agent (Windows Shop PC)
cd print-agent
npm install
npm start
🔁 Windows Auto-Start for Agent

Keep print-agent folder at a stable path.

Press Win + R

Run:

shell:startup

Copy start-agent.bat into the Startup folder.

Restart and verify logs:

logs/agent.log
logs/startup.log
🛡 Architecture Guardrails

Do NOT attempt cloud-to-USB direct print calls.

Printer control must remain inside local print agent.

Keep status transition checks strict.

Prefer polling model unless intentionally redesigning.

Maintain separation of coordination (cloud) and execution (local).

🎯 Design Philosophy

What The Print enforces:

Hardware isolation

Secure job lifecycle

Cloud coordination without hardware exposure

Deterministic job state machine

Failure recovery and cleanup automation
